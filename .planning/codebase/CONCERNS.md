# Codebase Concerns

**Analysis Date:** 2026-03-11

## Tech Debt

**Custom YAML frontmatter parser instead of a real YAML library:**
- Issue: `extractFrontmatter` in `.claude/get-shit-done/bin/lib/frontmatter.cjs` is a hand-rolled indentation-tracking parser (~85 lines of stack-based logic) instead of using an existing YAML library like `js-yaml`.
- Why: The project has zero npm dependencies (`package.json` is `{"type":"commonjs"}`), so a library cannot be added without changing the distribution model.
- Impact: The parser does not handle multi-line string values, quoted strings with escaped quotes, complex nested YAML, or edge-case whitespace. Malformed frontmatter silently returns an empty object. Users who hand-edit PLAN.md or SUMMARY.md frontmatter can produce silent parse failures with no error surfaced.
- Fix approach: Either accept `js-yaml` as a zero-runtime-dependency build-time bundle, or add robust fallback error messaging when frontmatter parses to an empty object on a file that should have content.

**`parseMustHavesBlock` uses hardcoded indent-counting instead of the general parser:**
- Issue: `.claude/get-shit-done/bin/lib/frontmatter.cjs` lines 159–230 parse `must_haves` blocks by counting exact indentation (4-space, 6-space, 8-space, 10-space levels) rather than delegating to `extractFrontmatter`.
- Why: The `must_haves` structure requires 3-level nesting that the general parser does not fully support.
- Impact: Any change to the indentation convention in generated PLAN.md templates breaks artifact and key_links verification silently. The magic indent counts (4, 6, 8, 10 spaces) are undocumented.
- Fix approach: Extend `extractFrontmatter` to handle deep nesting properly, then retire `parseMustHavesBlock`.

**Regex-based STATE.md mutation is fragile:**
- Issue: `cmdStateUpdate`, `cmdStatePatch`, `stateReplaceField` in `.claude/get-shit-done/bin/lib/state.cjs` all modify STATE.md via regex substitution on raw markdown text. STATE.md fields are matched by two different patterns (`**Field:**` bold format vs plain `Field:`) with no authoritative format.
- Why: STATE.md is a human-readable markdown document, not a structured data store.
- Impact: If a field value contains characters that look like a field header (e.g., a value with `**` or `:` that matches the bold pattern) the regex can match the wrong line and corrupt the file. Fields that are not found return `{ updated: false }` silently — the caller often ignores this.
- Fix approach: Add a YAML frontmatter section to STATE.md for all machine-readable fields and read/write only that section programmatically. The markdown body can remain human-readable prose.

**`cmdPhaseRemove` renumbers all subsequent phases by directory rename:**
- Issue: `.claude/get-shit-done/bin/lib/phase.cjs` `cmdPhaseRemove` renames every phase directory on disk after the removed phase, and rewrites every phase header in ROADMAP.md. This is an O(n) destructive operation.
- Why: Sequential phase numbering is a core GSD constraint.
- Impact: If renaming fails partway through (disk error, permission issue), the phase directory names and ROADMAP.md go out of sync. Any in-flight git branches referencing old phase numbers become stale. There is no transaction or rollback.
- Fix approach: Add a pre-flight check that validates all target directory names are available before beginning any renames; capture the full rename plan and apply atomically or roll back.

**`gsd-tools.cjs` CLI router is a monolithic 592-line switch statement:**
- Issue: `.claude/get-shit-done/bin/gsd-tools.cjs` routes ~50 commands via a single `switch` block. Adding a new command requires editing the router file directly.
- Why: Bundled single-file distribution; no build step.
- Impact: The router file itself is a change hotspot. Merge conflicts when the framework is updated are likely to appear here.
- Fix approach: Replace the switch with a command registry map (`{ 'state load': handler, ... }`) that allows commands to self-register.

## Known Bugs

**`cmdCommit` returns `nothing_to_commit` reason on actual git errors:**
- Symptoms: When a git commit fails for any reason other than "nothing to commit" (e.g., a pre-commit hook rejects the commit, or there is a merge conflict), the code at `.claude/get-shit-done/bin/lib/commands.cjs` line 252 still returns `{ reason: 'nothing_to_commit' }`.
- Trigger: Run a commit when a pre-commit hook is configured and fails. The caller receives `reason: nothing_to_commit` and silently skips, masking the real error.
- Root cause: The fallback `output` call at line 252 uses the wrong reason string.
- Workaround: Users observe missing planning commits; re-running the workflow makes the next commit succeed if the transient hook issue is resolved.

**`gsd-check-update.js` version comparison uses string equality:**
- Symptoms: A version like `1.9.0` installed and `1.10.0` latest would not show an update because `'1.9.0' !== '1.10.0'` — this works correctly. However if `npm view` returns a version with trailing whitespace or a dist-tag suffix the comparison silently evaluates to `update_available: true` incorrectly or misses a real update.
- Files: `.claude/hooks/gsd-check-update.js` line 67 — `installed !== latest` with no semver comparison.
- Trigger: Unusual npm registry responses or pre-release versions.
- Workaround: Run `/gsd:update` manually if the update badge seems wrong.
- Root cause: No semver library available; string equality is used instead.

**`gsd-context-monitor.js` reports wrong hook event name on non-Gemini runtimes:**
- Symptoms: The hook at `.claude/hooks/gsd-context-monitor.js` line 131 uses `process.env.GEMINI_API_KEY` to decide whether to emit `AfterTool` vs `PostToolUse` as the `hookEventName`. If both keys are set (multi-runtime setup) or if `GEMINI_API_KEY` is set for unrelated reasons, the wrong event name is emitted.
- Trigger: Any environment where `GEMINI_API_KEY` is set but Claude Code is the active runtime.
- Workaround: The hook fails silently (`process.exit(0)`) so the worst outcome is missing context warnings, not a crash.
- Root cause: Runtime detection by environment variable is an unreliable proxy for the actual hook event model.

## Security Considerations

**`isGitIgnored` constructs a shell command with unsanitized path:**
- Risk: `.claude/get-shit-done/bin/lib/core.cjs` line 140 passes `targetPath` into a shell command string after stripping non-alphanumeric characters. The stripping removes dangerous characters but also silently mangles valid path characters, potentially causing the check to return incorrect results for paths with unicode, spaces, or special characters.
- Files: `.claude/get-shit-done/bin/lib/core.cjs` (line 140), called from `.claude/get-shit-done/bin/lib/commands.cjs` `cmdCommit`.
- Current mitigation: The character allowlist (`[^a-zA-Z0-9._\-/]`) removes most injection vectors. However, paths with unicode or parentheses are silently truncated, causing `isGitIgnored` to check a wrong path and potentially return `false` when the real path is gitignored.
- Recommendations: Use `execSync` with an `args` array (via `spawnSync`) to pass `targetPath` directly without shell interpolation, identical to how `execGit` uses the `escaped` array.

**`cmdWebsearch` exposes the Brave API key to child processes via environment inheritance:**
- Risk: `.claude/get-shit-done/bin/lib/commands.cjs` `cmdWebsearch` reads `process.env.BRAVE_API_KEY` and makes HTTP requests. The key is inherited by any child process spawned by the Node.js process. While no child processes are spawned in this function specifically, the key is available to all `execSync` calls in the same process.
- Files: `.claude/get-shit-done/bin/lib/commands.cjs` (lines 320–380).
- Current mitigation: The key is only used for outbound HTTPS requests to Brave's API.
- Recommendations: Acceptable risk given the usage pattern. No change needed unless the process starts spawning untrusted child processes.

**`session-start.sh` runs `npm install` in the project root on remote environments:**
- Risk: `.claude/hooks/session-start.sh` runs `npm install` unconditionally when `CLAUDE_CODE_REMOTE=true` and a `package.json` exists. This executes arbitrary install scripts from `package.json` without any integrity check.
- Files: `.claude/hooks/session-start.sh` (lines 10–13).
- Current mitigation: The `CLAUDE_CODE_REMOTE` guard limits exposure to remote sandbox environments only.
- Recommendations: Acceptable for the current use case (remote dev environments are already trusted). Document that users who place malicious `package.json` scripts in their project root could trigger them on session start.

## Performance Bottlenecks

**`cmdHistoryDigest` reads every SUMMARY.md across all phases on every call:**
- Problem: `.claude/get-shit-done/bin/lib/commands.cjs` `cmdHistoryDigest` (lines 99–197) traverses all phase directories (including archived milestone phases) and reads every `*-SUMMARY.md` file, extracting and merging frontmatter fields into a digest.
- Cause: No caching. Called during workflow initialization (e.g., `init execute-phase`) which runs on every phase start.
- Measurement: Linear in total number of summary files across all phases and milestones. A project with 50 phases and 200 summaries triggers 200+ file reads synchronously on the main thread.
- Improvement path: Cache the digest to a file in `.planning/cache/history-digest.json` and invalidate when any SUMMARY.md is newer than the cache file.

**`gsd-statusline.js` scans the todos directory on every statusline render:**
- Problem: `.claude/hooks/gsd-statusline.js` calls `fs.readdirSync` on the Claude todos directory and then `fs.statSync` on each file every time the statusline is rendered (after every tool use).
- Cause: The statusline runs as a PostToolUse hook (every tool invocation) and cannot cache across calls.
- Measurement: Proportional to number of session todo files. In long sessions with many tool calls this runs hundreds of times.
- Improvement path: The statusline already writes a bridge file to `/tmp`; the todos could similarly be cached in a short-lived tmp file.

**`gsd-check-update.js` spawns a background child process on every session start:**
- Problem: `.claude/hooks/gsd-check-update.js` spawns a detached Node.js subprocess that calls `npm view get-shit-done-cc version` with a 10-second timeout on every session start.
- Cause: No check interval — runs unconditionally every session start even if the cache was written 5 minutes ago.
- Measurement: Each session start triggers an npm registry HTTP request. On slow networks this can add latency to session initialization.
- Improvement path: Check the `checked` timestamp in the cache file and skip the network call if the cache is less than 1 hour old (already writes a `checked` field but never reads it to skip the spawn).

## Fragile Areas

**The custom YAML frontmatter parser in `frontmatter.cjs`:**
- Files: `.claude/get-shit-done/bin/lib/frontmatter.cjs` (lines 11–84)
- Why fragile: The indentation-based stack parser has known gaps: it does not handle multi-line string values, does not handle YAML anchors/aliases, does not handle quoted values with internal `:` characters (partially handled only for reconstruction, not parsing), and converts an object to an array on-the-fly in a mutation-based way that can produce wrong results.
- Common failures: A PLAN.md frontmatter field with a `:` in the value (e.g., a URL in `key_decisions`) causes the line to be parsed as a nested key. A multi-line `description:` value is truncated to the first line.
- Safe modification: Test changes with frontmatter files that include URLs, multi-word values with colons, and arrays longer than 3 items.
- Test coverage: No automated tests exist for the parser.

**`reconstructFrontmatter` applies quoting heuristics that can produce invalid YAML:**
- Files: `.claude/get-shit-done/bin/lib/frontmatter.cjs` (lines 86–148)
- Why fragile: Values are quoted with double-quotes only if they contain `:` or `#` or start with `[` or `{`. Values that contain `"` themselves are not escaped before being wrapped in double-quotes. A value like `Use "quotes" here` would produce `key: "Use "quotes" here"` which is invalid YAML.
- Common failures: Key decisions or notes containing quoted terms written to frontmatter produce unparseable YAML on the next read cycle.
- Safe modification: Avoid values with embedded double-quote characters in all frontmatter fields.
- Test coverage: None.

**`cmdPhaseRemove` makes irreversible filesystem and ROADMAP.md changes with no dry-run:**
- Files: `.claude/get-shit-done/bin/lib/phase.cjs` (line 448+)
- Why fragile: Phase removal renames all subsequent directories and rewrites ROADMAP.md with new phase numbers. There is no dry-run mode, no confirmation prompt (the `--force` flag skips the prompt), and no rollback path. A phase with completed summaries can be removed; those summaries are deleted from disk.
- Common failures: Running phase remove on the wrong phase number deletes work with no undo.
- Safe modification: Always run on a clean git working tree so `git checkout` can recover deleted directories.
- Test coverage: None.

**STATE.md regex mutation can silently no-op when fields are not found:**
- Files: `.claude/get-shit-done/bin/lib/state.cjs` (functions `cmdStatePatch`, `cmdStateUpdate`, `stateReplaceField`)
- Why fragile: When a field is not found in STATE.md by regex, the functions return `{ updated: false }` or `null`. Most callers (`writeStateMd` etc.) do not check the return value, so the STATE.md is written back unchanged. This means a STATE.md that deviates from the expected template format silently loses all field updates.
- Common failures: User manually edits STATE.md and changes `**Status:**` to `Status:` (or vice versa) — subsequent automated updates to `Status` silently do nothing.
- Safe modification: Treat STATE.md as append-only for human edits; only use `gsd-tools` for machine updates.
- Test coverage: None.

## Scaling Limits

**`@file:` tmpfile protocol for large JSON outputs:**
- Current capacity: Outputs up to ~50KB are returned inline. Larger outputs are written to a tmpfile at `/tmp/gsd-*.json` and the path is returned as `@file:/tmp/gsd-*.json`.
- Limit: Callers must detect the `@file:` prefix and read the file. If a caller does not handle this protocol, it receives a file path string instead of JSON, causing silent parse failures downstream.
- Symptoms at limit: Workflow steps that expect JSON receive a string starting with `@file:` and `JSON.parse` or `jq` calls fail.
- Scaling path: All callers in the GSD workflow files already handle this via `if [[ "$INIT" == @file:* ]]; then INIT=$(cat "${INIT#@file:}"); fi`. The risk is new callers written without awareness of the protocol.

**`gsd-tools.cjs` has no automated tests:**
- Current capacity: Manual validation via `validate consistency` and `validate health` commands.
- Limit: Regressions in core operations (phase add/remove, frontmatter parse/write, STATE.md updates) go undetected until a user encounters them.
- Scaling path: Add a `test/` directory with Node.js test runner (built-in since Node 18) unit tests for each `lib/*.cjs` module. The files are pure functions with no external dependencies, making them easy to unit test in isolation.

## Dependencies at Risk

**No npm dependencies — all parsing is hand-rolled:**
- Risk: The zero-dependency policy means the project cannot use well-tested libraries for YAML parsing (`js-yaml`), semver comparison, or markdown parsing. All of these are implemented as bespoke code in `lib/frontmatter.cjs` and hook scripts.
- Impact: Any YAML or markdown edge case not handled in the hand-rolled parsers is a silent bug. The YAML parser in particular has known limitations documented under Fragile Areas above.
- Migration plan: Evaluate bundling `js-yaml` (the parser alone is ~15KB minified) into the distribution. This would require adding a build step but would eliminate the custom YAML parser entirely.

**Node.js built-in `fetch` required (Node 18+):**
- Risk: `cmdWebsearch` in `.claude/get-shit-done/bin/lib/commands.cjs` uses the global `fetch` API available since Node 18. Users on Node 16 or earlier will get a `ReferenceError: fetch is not defined` when Brave Search is configured.
- Impact: Brave Search silently fails with an unhandled error rather than a clean "not available" message.
- Migration plan: Add a Node version check at the top of `cmdWebsearch`, or use `https.request` as a fallback.

## Missing Critical Features

**No automated test suite:**
- Problem: The entire `bin/` and `hooks/` codebase has zero test files. There is no `jest.config`, no `vitest.config`, no `*.test.js` files anywhere in `.claude/`.
- Current workaround: Manual validation via `validate consistency` and `validate health` CLI commands, plus runtime observation.
- Blocks: Confident refactoring of fragile areas (frontmatter parser, STATE.md regex mutations, phase renumbering) without risk of silent regression.
- Implementation complexity: Medium. All `lib/*.cjs` functions are pure (take `cwd` as parameter) and could be tested with Node's built-in test runner and a temp directory fixture.

**`gsd-check-update.js` never uses the cached `checked` timestamp to skip redundant checks:**
- Problem: The update cache file at `~/.claude/cache/gsd-update-check.json` records a `checked` Unix timestamp, but `gsd-check-update.js` never reads this value before spawning the background npm check. Every session start triggers a network request.
- Current workaround: The background process is detached and does not block session start.
- Blocks: Offline usage — the 10-second npm timeout adds latency to each session start in environments without npm registry access.
- Implementation complexity: Low. Read the cache file at startup; if `checked` is less than 3600 seconds ago, skip the spawn entirely.

## Test Coverage Gaps

**Frontmatter parser (`extractFrontmatter`, `reconstructFrontmatter`, `parseMustHavesBlock`):**
- What's not tested: Edge cases including values with colons, nested objects deeper than 2 levels, inline arrays, mixed quote styles, multi-line values, and round-trip fidelity (parse then reconstruct then parse again).
- Files: `.claude/get-shit-done/bin/lib/frontmatter.cjs`
- Risk: Silent data corruption in PLAN.md and SUMMARY.md frontmatter fields. Any field that fails to round-trip is silently lost.
- Priority: High
- Difficulty to test: Low — pure functions, no I/O.

**Phase lifecycle operations (`cmdPhaseAdd`, `cmdPhaseInsert`, `cmdPhaseRemove`):**
- What's not tested: Phase numbering after removal and renumbering, decimal phase insertion ordering, collision detection when a directory already exists.
- Files: `.claude/get-shit-done/bin/lib/phase.cjs`
- Risk: Corrupt phase numbering or directory state after any of these operations on an unusual input.
- Priority: High
- Difficulty to test: Medium — requires a temp `.planning/` directory fixture.

**STATE.md field update operations:**
- What's not tested: `cmdStatePatch` and `cmdStateUpdate` behavior when fields are absent, when the file uses mixed bold/plain format, when values contain regex-special characters.
- Files: `.claude/get-shit-done/bin/lib/state.cjs`
- Risk: Silent no-op updates leave STATE.md stale, causing downstream workflow commands to operate on incorrect state.
- Priority: High
- Difficulty to test: Low — pure string manipulation on in-memory content.

**Hooks (all three `.js` files in `.claude/hooks/`):**
- What's not tested: `gsd-context-monitor.js` debounce logic, `gsd-statusline.js` rendering with missing session or todos directory, `gsd-check-update.js` with a malformed cache file.
- Files: `.claude/hooks/gsd-context-monitor.js`, `.claude/hooks/gsd-statusline.js`, `.claude/hooks/gsd-check-update.js`
- Risk: Hook errors are silently swallowed (`process.exit(0)` on catch), so failures go unnoticed.
- Priority: Medium
- Difficulty to test: Medium — require stdin simulation and mock filesystem for the statusline/monitor.

---

*Concerns audit: 2026-03-11*
*Update as issues are fixed or new ones discovered*
