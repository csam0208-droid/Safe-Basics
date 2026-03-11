# Architecture

**Analysis Date:** 2026-03-11

## Pattern Overview

**Overall:** Meta-Prompting Framework — Orchestrator/Subagent Pipeline with File-Based State

**Key Characteristics:**
- Slash commands are prompt documents (Markdown with YAML frontmatter), not executable code
- Orchestrators stay lean (~10-15% context); subagents receive fresh 200k context windows each
- All persistent state lives in `.planning/` directory as structured Markdown files
- `gsd-tools.cjs` is the sole Node.js runtime — a CLI utility invoked via Bash inside prompts
- Workflows are composable: commands delegate to workflows, workflows spawn agents, agents call tools
- No HTTP server, no database, no framework — the "runtime" is Claude Code itself

## Layers

**Command Layer:**
- Purpose: Entry points for user-invoked slash commands in Claude Code
- Location: `.claude/commands/gsd/`
- Contains: One `.md` file per command, each with YAML frontmatter (name, description, tools) and prompt body referencing workflows and context files via `@` references
- Depends on: Workflow layer (via `@./.claude/get-shit-done/workflows/`)
- Used by: Claude Code slash command system

**Workflow Layer:**
- Purpose: Multi-step procedural logic that orchestrates the overall flow for a command
- Location: `.claude/get-shit-done/workflows/`
- Contains: Detailed `<process>` XML blocks with numbered steps, Bash snippets for `gsd-tools.cjs` calls, and `Task()` calls for spawning subagents
- Depends on: Tool layer (`gsd-tools.cjs`), Agent layer (spawned via `Task()`), Reference layer (loaded via `@` references)
- Used by: Command layer

**Agent Layer:**
- Purpose: Specialized subagent roles with distinct responsibilities and tool sets
- Location: `.claude/agents/`
- Contains: One `.md` file per agent role; each defines `tools`, `color`, `skills`, and a `<role>` prompt body
- Key agents: `gsd-executor.md`, `gsd-planner.md`, `gsd-verifier.md`, `gsd-plan-checker.md`, `gsd-codebase-mapper.md`, `gsd-debugger.md`, `gsd-phase-researcher.md`, `gsd-project-researcher.md`, `gsd-research-synthesizer.md`, `gsd-roadmapper.md`, `gsd-nyquist-auditor.md`, `gsd-integration-checker.md`
- Depends on: Tool layer, workflow files they load via `<execution_context>` or `<files_to_read>` blocks
- Used by: Workflow layer (spawned via `Task()`)

**Tool Layer:**
- Purpose: Compiled Node.js CLI providing deterministic operations (file parsing, git commits, model resolution, phase management, frontmatter CRUD)
- Location: `.claude/get-shit-done/bin/gsd-tools.cjs` (main entry), `.claude/get-shit-done/bin/lib/` (modules)
- Contains: `gsd-tools.cjs` dispatches to lib modules: `core.cjs`, `init.cjs`, `phase.cjs`, `roadmap.cjs`, `state.cjs`, `config.cjs`, `milestone.cjs`, `verify.cjs`, `template.cjs`, `frontmatter.cjs`, `commands.cjs`
- Depends on: Node.js built-ins (`fs`, `path`, `child_process`) only — no npm dependencies
- Used by: All workflow and agent layers (via `node .claude/get-shit-done/bin/gsd-tools.cjs <command>`)

**Hook Layer:**
- Purpose: Session lifecycle management and ambient context injection
- Location: `.claude/hooks/`
- Contains: `gsd-statusline.js` (renders context bar + current task), `gsd-context-monitor.js` (PostToolUse warning injection when context low), `gsd-check-update.js` (background version check), `session-start.sh` (remote env npm install)
- Configured in: `.claude/settings.json` (SessionStart + PostToolUse hooks, statusLine)
- Depends on: tmpfile bridge between statusline and context-monitor (written to `/tmp/claude-ctx-{session_id}.json`)

**Reference Layer:**
- Purpose: Authoritative guidance documents loaded as context into prompts and agents
- Location: `.claude/get-shit-done/references/`
- Contains: `model-profiles.md`, `questioning.md`, `verification-patterns.md`, `tdd.md`, `checkpoints.md`, `phase-argument-parsing.md`, `planning-config.md`, `git-planning-commit.md`, `git-integration.md`, `ui-brand.md`, `decimal-phase-calculation.md`, `continuation-format.md`, `model-profile-resolution.md`
- Depends on: Nothing (pure documentation)
- Used by: Commands, workflows, and agents that load them via `@` file references

**Template Layer:**
- Purpose: Document blueprints for files written into `.planning/`
- Location: `.claude/get-shit-done/templates/`
- Contains: `project.md`, `roadmap.md`, `state.md`, `summary.md`, `phase-prompt.md`, `milestone.md`, `context.md`, `discovery.md`, `requirements.md`, `verification-report.md`, `UAT.md`, `DEBUG.md`, `VALIDATION.md`, plus `codebase/` subdirectory (mapper templates) and `research-project/` subdirectory
- Depends on: Nothing (pure content)
- Used by: Agents and orchestrators when scaffolding new `.planning/` files

**State Layer (Runtime Data):**
- Purpose: Project memory persisted between sessions
- Location: `.planning/` (created per-project at runtime)
- Contains: `PROJECT.md`, `ROADMAP.md`, `STATE.md`, `REQUIREMENTS.md`, `config.json`, `phases/NN-slug/` (plan dirs), `codebase/` (analysis docs), `todos/`
- Depends on: Written and read by all agents and workflows
- Used by: Every workflow reads `STATE.md` as its first step

## Data Flow

**New Project Initialization:**

1. User runs `/gsd:new-project`
2. Command loads `new-project.md` workflow + reference files via `@` references
3. Workflow calls `gsd-tools.cjs init new-project` to resolve config, models, state
4. Orchestrator interviews user (questioning.md protocol), optionally spawns `gsd-project-researcher` agent
5. Orchestrator spawns `gsd-roadmapper` agent to produce `ROADMAP.md`
6. `.planning/PROJECT.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md`, `config.json` written to disk
7. `gsd-tools.cjs commit` creates git commit for planning artifacts

**Phase Planning (`/gsd:plan-phase`):**

1. User invokes command with phase number
2. Workflow calls `gsd-tools.cjs init plan-phase <phase>` → returns JSON with resolved models, file paths, flags
3. Orchestrator optionally spawns `gsd-phase-researcher` agent for domain research
4. Orchestrator spawns `gsd-planner` agent with `<files_to_read>` block (STATE.md, ROADMAP.md, REQUIREMENTS.md, CONTEXT.md, RESEARCH.md)
5. `gsd-planner` writes `PLAN.md` files into `.planning/phases/NN-slug/`
6. Orchestrator spawns `gsd-plan-checker` for verification loop (max 3 iterations)
7. Passing plans committed via `gsd-tools.cjs commit`

**Phase Execution (`/gsd:execute-phase`):**

1. User invokes command with phase number
2. Workflow calls `gsd-tools.cjs init execute-phase <phase>` + `gsd-tools.cjs phase-plan-index <phase>` → wave groups
3. Orchestrator describes each wave to user, then spawns `gsd-executor` agents (parallel within waves if `parallelization: true`)
4. Each executor agent receives only file paths; reads all context fresh from disk with full 200k window
5. Executor implements tasks, commits each atomically, writes `SUMMARY.md`, updates `STATE.md` and `ROADMAP.md`
6. Orchestrator spot-checks each SUMMARY.md (file existence + git log verification)
7. After all waves, orchestrator spawns `gsd-verifier` to write `VERIFICATION.md`
8. Passes: `gsd-tools.cjs phase complete <phase>` advances state; gaps found: routes to `/gsd:plan-phase --gaps`

**State Management:**
- File-based: all state in `.planning/` markdown and JSON files
- `STATE.md` is read first by every workflow and updated after every significant action
- `config.json` stores model profile, workflow flags, parallelization settings, gates
- No in-memory state between sessions; each command restores from disk

## Key Abstractions

**Slash Command:**
- Purpose: User-facing entry point, maps to a Claude Code slash command
- Examples: `.claude/commands/gsd/plan-phase.md`, `.claude/commands/gsd/execute-phase.md`
- Pattern: Markdown with YAML frontmatter (`name`, `description`, `agent`, `allowed-tools`); body contains `<objective>`, `<execution_context>` (@ references), and `<process>` blocks

**Workflow:**
- Purpose: Reusable multi-step procedural logic shared across commands
- Examples: `.claude/get-shit-done/workflows/execute-phase.md`, `.claude/get-shit-done/workflows/plan-phase.md`
- Pattern: XML `<step>` blocks with Bash snippets and `Task()` pseudo-calls; loaded via `@` references into command prompts

**Agent:**
- Purpose: Specialized Claude subagent role with defined toolset and responsibility
- Examples: `.claude/agents/gsd-executor.md`, `.claude/agents/gsd-planner.md`, `.claude/agents/gsd-verifier.md`
- Pattern: Markdown with YAML frontmatter (`name`, `tools`, `color`, `skills`); spawned by orchestrators via `Task(subagent_type="<name>", model="<resolved>", prompt="...")`

**gsd-tools.cjs:**
- Purpose: Single-binary CLI providing all deterministic runtime operations (no LLM needed)
- Examples: `gsd-tools.cjs init execute-phase`, `gsd-tools.cjs phase complete`, `gsd-tools.cjs commit`, `gsd-tools.cjs roadmap analyze`
- Pattern: Command-dispatch in main entry, modular lib files; outputs JSON to stdout (large payloads → tmpfile with `@file:` prefix); called via Bash within workflow prompts

**Plan (PLAN.md):**
- Purpose: Executable prompt documents that define atomic implementation tasks
- Examples: `.planning/phases/01-setup/01-01-infrastructure.md` (runtime-created)
- Pattern: YAML frontmatter (wave, autonomous, objective, files_modified, task_count) + structured task list; each task is a complete prompt for the executor

**Phase Directory:**
- Purpose: Container for all plans, summaries, and verification artifacts for one roadmap phase
- Examples: `.planning/phases/01-slug/`, `.planning/phases/02-slug/`
- Pattern: `NN-slug/` naming; contains `NN-NN-plan-name.md`, `NN-NN-plan-name/SUMMARY.md`, `NN-VERIFICATION.md`, `NN-UAT.md`

## Entry Points

**Slash Commands:**
- Location: `.claude/commands/gsd/*.md`
- Triggers: User types `/gsd:<command>` in Claude Code
- Responsibilities: Load workflow + reference context, parse `$ARGUMENTS`, call `gsd-tools.cjs` for initialization, orchestrate the workflow

**gsd-tools.cjs CLI:**
- Location: `.claude/get-shit-done/bin/gsd-tools.cjs`
- Triggers: `node .claude/get-shit-done/bin/gsd-tools.cjs <command>` from within workflow Bash steps
- Responsibilities: Resolve config and models, find phase directories, read/write STATE.md and ROADMAP.md, scaffold files, commit via git, validate consistency

**SessionStart Hook:**
- Location: `.claude/settings.json` → `.claude/hooks/gsd-check-update.js` + `.claude/hooks/session-start.sh`
- Triggers: Claude Code session initialization
- Responsibilities: Background version check, remote environment npm install

**PostToolUse Hook:**
- Location: `.claude/settings.json` → `.claude/hooks/gsd-context-monitor.js`
- Triggers: After every tool call during a session
- Responsibilities: Read context metrics from tmpfile bridge, inject `additionalContext` warnings to agent when context window > 65% used

## Error Handling

**Strategy:** Fail-fast with descriptive stderr messages from `gsd-tools.cjs`; orchestrators check JSON `phase_found`/`planning_exists` flags before proceeding; spot-checks after each wave; known Claude Code bugs handled explicitly

**Patterns:**
- `gsd-tools.cjs` writes errors to stderr, exits with code 1; orchestrators check exit code
- Workflow steps validate preconditions (e.g., `phase_found: false` → error before spawning agents)
- Wave completion spot-checks: verify SUMMARY.md exists, git commits present, no `Self-Check: FAILED` marker
- Known `classifyHandoffIfNeeded` Claude Code bug: agent reports "failed" but spot-checks determine actual success
- Gap closure cycle: `VERIFICATION.md` gaps → `plan-phase --gaps` → `execute-phase --gaps-only` → re-verify

## Cross-Cutting Concerns

**Logging:**
- `gsd-tools.cjs`: writes JSON to stdout, errors to stderr
- Hooks: silent fail pattern (`try/catch`, exit 0 on errors) to avoid breaking Claude Code session
- Orchestrators: Markdown-formatted output to user (tables, progress updates, wave summaries per `ui-brand.md` style guide)

**Validation:**
- `gsd-tools.cjs validate consistency`: checks phase numbering and disk/roadmap sync
- `gsd-tools.cjs validate health [--repair]`: checks `.planning/` integrity
- Plan checker (`gsd-plan-checker` agent): iterative review of PLAN.md files before execution (max 3 revision loops)
- Verifier (`gsd-verifier` agent): goal-backward verification after phase execution produces `VERIFICATION.md`
- Nyquist auditor (`gsd-nyquist-auditor` agent): optional additional validation gate

**Model Resolution:**
- `gsd-tools.cjs resolve-model <agent-type>`: reads `config.json` `model_profile` (quality/balanced/budget), applies `model_overrides`, returns resolved model name or `"inherit"` for opus-tier
- Resolved at orchestrator level before spawning; passed as `model=` parameter to `Task()`

**Context Budget Management:**
- Orchestrators load only paths/JSON from `gsd-tools.cjs` (not file contents) to stay at ~10-15% context
- Subagents receive file paths in `<files_to_read>` blocks and read contents fresh from disk
- Large `gsd-tools.cjs` outputs (>50KB) written to tmpfile; orchestrator detects `@file:` prefix and reads with `cat`
- `gsd-context-monitor.js` hook injects real-time warnings to agent when context approaches limits

---

*Architecture analysis: 2026-03-11*
*Update when major patterns change*
