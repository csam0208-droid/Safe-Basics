# Codebase Structure

**Analysis Date:** 2026-03-11

## Directory Layout

```
Safe-Basics/
├── .claude/                        # GSD framework installation root
│   ├── agents/                     # Subagent role definitions (*.md)
│   ├── commands/
│   │   └── gsd/                    # Slash command definitions (*.md)
│   ├── get-shit-done/
│   │   ├── bin/                    # Node.js CLI tools
│   │   │   ├── gsd-tools.cjs       # Main CLI entry point (CommonJS bundle)
│   │   │   └── lib/                # CLI module library
│   │   ├── references/             # Guidance documents loaded as context
│   │   ├── templates/              # .planning/ file blueprints
│   │   │   ├── codebase/           # Templates for codebase map docs
│   │   │   └── research-project/   # Templates for research project docs
│   │   └── workflows/              # Multi-step procedural workflows
│   ├── hooks/                      # Claude Code lifecycle hook scripts
│   ├── package.json                # CommonJS module type declaration
│   └── settings.json               # Claude Code hooks + statusline config
└── .planning/                      # Runtime project state (per-project)
    └── codebase/                   # Codebase analysis documents (this dir)
```

## Directory Purposes

**.claude/agents/:**
- Purpose: Specialized subagent definitions; each file is a named agent role
- Contains: `gsd-executor.md`, `gsd-planner.md`, `gsd-verifier.md`, `gsd-plan-checker.md`, `gsd-codebase-mapper.md`, `gsd-debugger.md`, `gsd-phase-researcher.md`, `gsd-project-researcher.md`, `gsd-research-synthesizer.md`, `gsd-roadmapper.md`, `gsd-nyquist-auditor.md`, `gsd-integration-checker.md`
- Key files: `gsd-executor.md`, `gsd-planner.md` — highest-frequency agents
- Subdirectories: None

**.claude/commands/gsd/:**
- Purpose: All GSD slash commands; each file becomes `/gsd:<name>` in Claude Code
- Contains: ~30 `.md` command files
- Key files: `new-project.md`, `plan-phase.md`, `execute-phase.md`, `map-codebase.md`, `verify-work.md`, `progress.md`, `health.md`, `update.md`
- Subdirectories: None (flat)

**.claude/get-shit-done/bin/:**
- Purpose: Compiled Node.js CLI — the only executable runtime in the framework
- Contains: `gsd-tools.cjs` (main entry, dispatches to lib), `lib/` (modular operations)
- Key files: `gsd-tools.cjs` — invoked by all workflows via `node .claude/get-shit-done/bin/gsd-tools.cjs`
- Subdirectories: `lib/`

**.claude/get-shit-done/bin/lib/:**
- Purpose: Internal modules for `gsd-tools.cjs`; each module handles a domain
- Contains: `core.cjs` (shared utils, model profiles, output helpers), `init.cjs` (workflow bootstrapping), `phase.cjs` (phase CRUD), `roadmap.cjs` (roadmap parsing/updates), `state.cjs` (STATE.md read/write), `config.cjs` (config.json management), `milestone.cjs` (milestone archiving), `verify.cjs` (verification suite), `template.cjs` (file scaffolding), `frontmatter.cjs` (YAML frontmatter CRUD), `commands.cjs` (standalone utility commands)
- Key files: `core.cjs` — foundation imported by all other lib modules

**.claude/get-shit-done/references/:**
- Purpose: Authoritative guidance documents; loaded as `@` references into commands and agents
- Contains: `model-profiles.md`, `questioning.md`, `verification-patterns.md`, `tdd.md`, `checkpoints.md`, `phase-argument-parsing.md`, `planning-config.md`, `git-planning-commit.md`, `git-integration.md`, `ui-brand.md`, `decimal-phase-calculation.md`, `continuation-format.md`, `model-profile-resolution.md`
- Key files: `model-profiles.md` — defines agent model assignments per profile tier

**.claude/get-shit-done/templates/:**
- Purpose: Blueprint documents for files created in `.planning/` at runtime
- Contains: `project.md`, `roadmap.md`, `state.md`, `summary.md`, `phase-prompt.md`, `milestone.md`, `context.md`, `discovery.md`, `requirements.md`, `verification-report.md`, `UAT.md`, `DEBUG.md`, `VALIDATION.md`, `config.json` (default config), `continue-here.md`, `retrospective.md`, `research.md`
- Key files: `config.json` — default workflow configuration template
- Subdirectories: `codebase/` (7 analysis doc templates), `research-project/` (research-specific templates)

**.claude/get-shit-done/templates/codebase/:**
- Purpose: Templates for codebase map documents written by `gsd-codebase-mapper` agents
- Contains: `architecture.md`, `structure.md`, `stack.md`, `integrations.md`, `conventions.md`, `testing.md`, `concerns.md`

**.claude/get-shit-done/workflows/:**
- Purpose: Reusable multi-step procedures loaded into commands via `@` references
- Contains: Workflow `.md` files corresponding to major commands
- Key files: `execute-phase.md`, `plan-phase.md`, `new-project.md`, `execute-plan.md`, `map-codebase.md`, `transition.md`

**.claude/hooks/:**
- Purpose: Node.js and shell scripts registered as Claude Code lifecycle hooks
- Contains: `gsd-statusline.js` (statusline renderer), `gsd-context-monitor.js` (PostToolUse context warning injector), `gsd-check-update.js` (background version check), `session-start.sh` (remote env setup)
- Key files: `gsd-context-monitor.js` — bridges statusline metrics to agent-visible warnings via `/tmp/claude-ctx-{session}.json`

**.planning/codebase/ (runtime):**
- Purpose: Codebase analysis documents produced by `/gsd:map-codebase`
- Contains: `ARCHITECTURE.md`, `STRUCTURE.md`, `STACK.md`, `INTEGRATIONS.md`, `CONVENTIONS.md`, `TESTING.md`, `CONCERNS.md`
- Generated: Yes (by `gsd-codebase-mapper` agents)
- Committed: Yes (committed by `map-codebase` orchestrator)

## Key File Locations

**Entry Points:**
- `.claude/commands/gsd/new-project.md` — project initialization slash command
- `.claude/commands/gsd/plan-phase.md` — phase planning slash command
- `.claude/commands/gsd/execute-phase.md` — phase execution slash command
- `.claude/get-shit-done/bin/gsd-tools.cjs` — CLI runtime entry point

**Configuration:**
- `.claude/settings.json` — Claude Code hooks and statusline registration
- `.claude/package.json` — CommonJS module type (`{"type":"commonjs"}`)
- `.claude/get-shit-done/templates/config.json` — default `.planning/config.json` template
- `.planning/config.json` — per-project runtime config (model profile, workflow flags, gates)

**Core Logic:**
- `.claude/get-shit-done/bin/lib/core.cjs` — shared utilities, model profile table, output helpers
- `.claude/get-shit-done/bin/lib/init.cjs` — workflow bootstrapping (`init execute-phase`, `init plan-phase`, `init new-project`)
- `.claude/get-shit-done/bin/lib/phase.cjs` — phase directory management
- `.claude/get-shit-done/bin/lib/roadmap.cjs` — ROADMAP.md parsing and updates
- `.claude/get-shit-done/bin/lib/state.cjs` — STATE.md read/write
- `.claude/get-shit-done/bin/lib/frontmatter.cjs` — YAML frontmatter CRUD for plan/summary/verification files

**Key Workflows:**
- `.claude/get-shit-done/workflows/execute-phase.md` — wave-based parallel execution orchestration
- `.claude/get-shit-done/workflows/plan-phase.md` — research → plan → verify loop
- `.claude/get-shit-done/workflows/new-project.md` — project initialization flow
- `.claude/get-shit-done/workflows/execute-plan.md` — single-plan execution (loaded by `gsd-executor`)

**Key Agents:**
- `.claude/agents/gsd-executor.md` — implements PLAN.md tasks, commits, writes SUMMARY.md
- `.claude/agents/gsd-planner.md` — decomposes phases into parallel-optimized PLAN.md files
- `.claude/agents/gsd-verifier.md` — goal-backward phase verification, writes VERIFICATION.md
- `.claude/agents/gsd-codebase-mapper.md` — codebase analysis, writes .planning/codebase/ docs

**Key References:**
- `.claude/get-shit-done/references/model-profiles.md` — agent model assignment per profile tier
- `.claude/get-shit-done/references/ui-brand.md` — output formatting style guide for all orchestrators

**Documentation:**
- `.claude/get-shit-done/references/` — all developer-facing guidance documents

## Naming Conventions

**Files:**
- `kebab-case.md`: All command, workflow, agent, template, and reference files
- `gsd-<role>.md`: Agent definition files (e.g., `gsd-executor.md`, `gsd-planner.md`)
- `gsd-<name>.js` or `gsd-<name>.cjs`: Hook and tool scripts
- `*.cjs`: CommonJS Node.js modules (enforced by `.claude/package.json`)
- `UPPERCASE.md`: Top-level project state files in `.planning/` (e.g., `STATE.md`, `ROADMAP.md`, `PLAN.md`, `SUMMARY.md`)

**Directories:**
- `kebab-case`: All directories
- Plural for collections: `agents/`, `commands/`, `workflows/`, `templates/`, `references/`, `hooks/`
- `NN-slug/` pattern: Phase directories in `.planning/phases/` (e.g., `01-setup/`, `02-api/`)

**Special Patterns:**
- `NN-NN-plan-name.md`: Plan files within a phase directory (wave-plan numbering, e.g., `01-02-database-schema.md`)
- `@./.claude/get-shit-done/...`: `@` prefix loads file content as context in Claude Code
- `$ARGUMENTS`: Placeholder in command files for user-provided arguments
- `<files_to_read>` block: Signals mandatory file loading to subagents at start of execution

## Where to Add New Code

**New Slash Command:**
- Primary definition: `.claude/commands/gsd/{command-name}.md`
- Workflow (if complex): `.claude/get-shit-done/workflows/{command-name}.md`
- Reference in command via: `@./.claude/get-shit-done/workflows/{command-name}.md`

**New Agent Role:**
- Definition: `.claude/agents/gsd-{role-name}.md`
- Add model profile entry in: `.claude/get-shit-done/bin/lib/core.cjs` → `MODEL_PROFILES` object
- Document profile in: `.claude/get-shit-done/references/model-profiles.md`

**New gsd-tools.cjs Subcommand:**
- Implement in relevant lib module under: `.claude/get-shit-done/bin/lib/`
- Add dispatch case in: `.claude/get-shit-done/bin/gsd-tools.cjs` main dispatch block
- Document in header comment block of `gsd-tools.cjs`

**New Reference Document:**
- Implementation: `.claude/get-shit-done/references/{name}.md`
- Load in commands/workflows/agents via: `@./.claude/get-shit-done/references/{name}.md`

**New Template:**
- Implementation: `.claude/get-shit-done/templates/{name}.md`
- For codebase map templates specifically: `.claude/get-shit-done/templates/codebase/{name}.md`

**New Hook:**
- Script: `.claude/hooks/gsd-{name}.js`
- Register in: `.claude/settings.json` under appropriate lifecycle event (`SessionStart`, `PostToolUse`, `statusLine`)

**Utilities (shared Node.js):**
- Add to relevant existing lib: `.claude/get-shit-done/bin/lib/core.cjs` (for cross-module utilities)
- Or create new module: `.claude/get-shit-done/bin/lib/{domain}.cjs`
- Export from module, import in `gsd-tools.cjs` dispatch or other lib files

## Special Directories

**.claude/get-shit-done/:**
- Purpose: Core GSD framework resources (workflows, templates, references, bin tools)
- Source: Copied from GSD npm package during installation; also serves as project-local override
- Committed: Yes

**.claude/agents/:**
- Purpose: Subagent definitions available to Claude Code's Task tool
- Source: Copied from GSD npm package; project can add custom agents
- Committed: Yes

**.planning/ (runtime, created per-project):**
- Purpose: All runtime project state — planning documents, phase directories, todos, debug sessions
- Source: Created by `/gsd:new-project`, populated by all subsequent GSD commands
- Committed: Yes (planning docs are version-controlled artifacts)

**.planning/phases/ (runtime):**
- Purpose: One subdirectory per roadmap phase, containing PLAN.md files and execution artifacts
- Structure: `phases/NN-slug/NN-NN-plan.md`, `phases/NN-slug/NN-NN-plan/SUMMARY.md`, `phases/NN-slug/NN-VERIFICATION.md`
- Committed: Yes

**.planning/codebase/ (runtime):**
- Purpose: Codebase analysis documents written by `gsd-codebase-mapper` agents
- Generated: Yes (by `/gsd:map-codebase`)
- Committed: Yes

---

*Structure analysis: 2026-03-11*
*Update when directory structure changes*
