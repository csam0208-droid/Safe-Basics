# Technology Stack

**Analysis Date:** 2026-03-11

## Languages

**Primary:**
- JavaScript (CommonJS) - All runtime tooling: `.claude/get-shit-done/bin/gsd-tools.cjs` and all lib modules

**Secondary:**
- Bash - Session-start hook: `.claude/hooks/session-start.sh`
- Markdown - All command definitions, agent prompts, workflow files, templates, and references under `.claude/`

## Runtime

**Environment:**
- Node.js 22.x (detected: v22.22.0 on this system)
- No browser runtime — all tools run as CLI processes invoked by Claude Code hooks

**Package Manager:**
- npm 10.x (detected: 10.9.4 on this system)
- Lockfile: not present (no `package-lock.json` — this repo carries no npm dependencies)

## Frameworks

**Core:**
- None — vanilla Node.js only; all modules use CommonJS `require()` with built-in Node.js modules exclusively

**Testing:**
- Not detected — no test framework configured in this repository

**Build/Dev:**
- None — `.cjs` files are pre-bundled and committed directly; no build step required

## Key Dependencies

**Critical:**
- Node.js built-ins only: `fs`, `path`, `os`, `child_process` (`execSync`, `spawn`), `net/fetch` (native Node.js fetch for Brave Search API)
- `get-shit-done-cc` npm package — the GSD framework itself, distributed via npm and checked for updates via `npm view get-shit-done-cc version` at session start (`.claude/hooks/gsd-check-update.js`)

**Infrastructure:**
- No third-party npm packages installed in this project; `.claude/package.json` contains only `{"type":"commonjs"}` to set module resolution mode

## Configuration

**Environment:**
- `BRAVE_API_KEY` — optional; enables web search via Brave Search API (`https://api.search.brave.com/res/v1/web/search`); falls back to Claude Code's built-in WebSearch if unset
- `CLAUDE_CONFIG_DIR` — optional; overrides default config directory detection (supports multi-account setups and non-Claude runtimes)
- `CLAUDE_CODE_REMOTE` — optional; when set to `"true"`, triggers `npm install` on session start via `.claude/hooks/session-start.sh`
- Key file: `~/.gsd/brave_api_key` — alternative location for Brave API key
- Key file: `~/.gsd/defaults.json` — user-level GSD config defaults (model profile, granularity, etc.)

**Build:**
- No build config files — tools are pre-bundled `.cjs` files
- `.claude/settings.json` — Claude Code hooks configuration (SessionStart, PostToolUse, statusLine)
- `.planning/config.json` — per-project GSD config (created by `gsd-tools.cjs config-ensure-section`)

## Platform Requirements

**Development:**
- macOS, Linux, or Windows (any platform with Node.js)
- Claude Code CLI (or compatible: OpenCode, Gemini Code) to invoke slash commands and hooks
- Optional: Brave Search API key for web search capability

**Production:**
- Runs inside Claude Code sessions as hook scripts and subagent tools
- Distributed as the `get-shit-done-cc` npm package (global install)
- Project-level install: `.claude/` directory checked into the project repository
- GSD version: 1.22.4 (`.claude/get-shit-done/VERSION`)

---

*Stack analysis: 2026-03-11*
*Update after major dependency changes*
