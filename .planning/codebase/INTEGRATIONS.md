# External Integrations

**Analysis Date:** 2026-03-11

## APIs & External Services

**Web Search:**
- Brave Search API - Optional web search during research phases
  - SDK/Client: Native Node.js `fetch` (no npm package); implemented in `.claude/get-shit-done/bin/lib/commands.cjs` (`cmdWebsearch`)
  - Auth: `BRAVE_API_KEY` environment variable, or `~/.gsd/brave_api_key` file
  - Endpoint: `https://api.search.brave.com/res/v1/web/search`
  - Behavior: When key is absent, silently skips — Claude Code's built-in WebSearch tool is used as fallback

**Package Registry:**
- npm registry - Update checks at session start
  - Client: `execSync('npm view get-shit-done-cc version')` in `.claude/hooks/gsd-check-update.js`
  - Auth: None (public npm package lookup)
  - Behavior: Runs in background on every session start, caches result to `~/.claude/cache/gsd-update-check.json`; non-blocking (child process detached)

## Data Storage

**Databases:**
- None — no database connections of any kind

**File Storage:**
- Local filesystem only
  - Project planning docs: `.planning/` directory (ROADMAP.md, STATE.md, phase directories)
  - GSD config: `.planning/config.json`
  - Codebase analysis: `.planning/codebase/`
  - Session cache: `~/.claude/cache/` (update check results, context metrics bridge file at `/tmp/claude-ctx-{session_id}.json`)
  - User-level GSD config: `~/.gsd/` directory

**Caching:**
- Local file cache only: `~/.claude/cache/gsd-update-check.json` (update check results, TTL managed by hook logic)
- Context bridge: `/tmp/claude-ctx-{session_id}.json` written by `gsd-statusline.js`, read by `gsd-context-monitor.js`

## Authentication & Identity

**Auth Provider:**
- None — no user authentication system

**OAuth Integrations:**
- None

## Monitoring & Observability

**Error Tracking:**
- None — errors written to stdout/stderr only

**Analytics:**
- None

**Logs:**
- stdout/stderr only — no external log aggregation
- Context usage monitoring: `gsd-context-monitor.js` (PostToolUse hook) reads session metrics from `/tmp/` bridge file and injects warnings into Claude's conversation at 35% and 25% remaining context thresholds

## CI/CD & Deployment

**Hosting:**
- Not applicable — this is a meta-framework that runs inside Claude Code sessions, not a deployed application

**CI Pipeline:**
- None detected — no `.github/workflows/`, no CI configuration files

## Environment Configuration

**Development:**
- Required env vars: None required (all features degrade gracefully)
- Optional env vars:
  - `BRAVE_API_KEY` — enables Brave Search web queries
  - `CLAUDE_CONFIG_DIR` — custom config directory override (multi-account or non-Claude runtime)
  - `CLAUDE_CODE_REMOTE` — set to `"true"` to trigger `npm install` at session start
- Secrets location: `~/.gsd/brave_api_key` file (alternative to env var), never committed

**Staging:**
- Not applicable

**Production:**
- GSD installed globally via `npm install -g get-shit-done-cc` or pinned per-project in `.claude/`
- No secrets required for core operation; Brave API key optional

## Webhooks & Callbacks

**Incoming:**
- None

**Outgoing:**
- None

## Supported AI Runtimes

The GSD framework detects and supports multiple AI coding assistant runtimes by probing config directories in this order:
1. `.config/opencode` (OpenCode)
2. `.opencode` (OpenCode alternate)
3. `.gemini` (Gemini Code)
4. `.claude` (Claude Code — default)

Config directory detection is implemented in `.claude/hooks/gsd-check-update.js` (`detectConfigDir` function) and respects `CLAUDE_CONFIG_DIR` environment override.

---

*Integration audit: 2026-03-11*
*Update when adding/removing external services*
