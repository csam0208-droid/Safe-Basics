# Coding Conventions

**Analysis Date:** 2026-03-11

## Naming Patterns

**Files:**
- `kebab-case` for all JavaScript source files (`gsd-check-update.js`, `gsd-context-monitor.js`, `gsd-statusline.js`)
- `.cjs` extension for CommonJS bundled library modules (`core.cjs`, `phase.cjs`, `state.cjs`, `frontmatter.cjs`)
- `gsd-tools.cjs` as main CLI entry point
- `kebab-case` for shell scripts (`session-start.sh`)

**Functions:**
- `camelCase` for all functions (`cmdPhasesList`, `extractFrontmatter`, `loadConfig`)
- `cmd` prefix for top-level command handler functions (`cmdStateLoad`, `cmdPhaseAdd`, `cmdFindPhase`)
- `Internal` suffix for shared helper functions not exposed directly via CLI (`findPhaseInternal`, `resolveModelInternal`, `generateSlugInternal`)
- Helper functions named by action: `stateExtractField`, `stateReplaceField`, `writeStateMd`

**Variables:**
- `camelCase` for all local variables (`phaseDir`, `roadmapContent`, `normalizedAfter`)
- `UPPER_SNAKE_CASE` for module-level constants (`MODEL_PROFILES`, `WARNING_THRESHOLD`, `CRITICAL_THRESHOLD`, `STALE_SECONDS`, `DEBOUNCE_CALLS`, `AUTO_COMPACT_BUFFER_PCT`)
- No underscore prefix convention observed

**Keys/Fields:**
- `snake_case` for JSON output fields and config properties (`model_profile`, `commit_docs`, `branching_strategy`, `phase_number`, `files_modified`)
- `snake_case` for YAML frontmatter keys (`gsd_state_version`, `current_phase`, `last_activity`)

## Code Style

**Formatting:**
- No formatter config present (no `.prettierrc`, `eslint.config.js`, or `biome.json`)
- 2-space indentation throughout
- Single quotes for strings in JavaScript
- Semicolons required
- Opening braces on same line as statement

**Linting:**
- No linter config detected in project
- `set -euo pipefail` in bash scripts for strict error handling

## Import Organization

**Order (observed in bin/lib/*.cjs):**
1. Node.js built-in modules (`fs`, `path`, `os`, `child_process`)
2. Local relative modules (`./core.cjs`, `./frontmatter.cjs`, `./state.cjs`)

**Pattern:**
- Destructured requires: `const { execSync } = require('child_process');`
- Named imports from local modules: `const { output, error, safeReadFile } = require('./core.cjs');`
- No external npm dependencies in hook scripts — built-in Node.js modules only

## Error Handling

**Strategy:**
- CLI commands use `error(message)` helper which writes to stderr and calls `process.exit(1)`
- Hooks use `process.exit(0)` on all errors — silent fail pattern to never block tool execution
- File operations wrapped in try/catch with empty catch blocks when failure is acceptable: `catch {}`
- Specific error messages for argument validation: `error('phase and description required for phase insert')`

**Patterns:**
```javascript
// CLI command pattern — error exits process
function cmdFindPhase(cwd, phase, raw) {
  if (!phase) {
    error('phase identifier required');
  }
  // ...
}

// Hook pattern — silent fail, never block
try {
  const data = JSON.parse(input);
  // ...
} catch (e) {
  // Silent fail -- never block tool execution
  process.exit(0);
}

// File operation — tolerate missing files
try {
  stateRaw = fs.readFileSync(path.join(planningDir, 'STATE.md'), 'utf-8');
} catch {}
```

**Early Guards:**
- Guard clauses at top of functions before main logic
- Missing file/directory checks before proceeding: `if (!fs.existsSync(roadmapPath)) { error('ROADMAP.md not found'); }`

## Logging

**Framework:**
- No logging library — `process.stdout.write()` for structured JSON output
- `process.stderr.write()` for error messages only

**Patterns:**
- Structured JSON output via shared `output(result, raw, rawValue)` helper
- Raw mode (`--raw`) outputs plain string value; default outputs JSON
- Large payloads (>50KB) written to temp file, path returned prefixed with `@file:`
- Comments explain non-obvious behavior with issue/PR references: `// See #775`, `// See #884`

## Comments

**When to Comment:**
- Explain why, not what: `// Required on Windows for proper process detachment`
- Document non-obvious thresholds: `// Claude Code reserves ~16.5% for autocompact buffer`
- Explain workaround rationale: `// --no-index checks .gitignore rules regardless of whether the file is tracked`
- Reference issue numbers for context: `// Timeout guard: if stdin doesn't close within 3s (e.g. pipe issues on Windows/Git Bash), exit silently instead of hanging. See #775.`

**Section Separators:**
- Box-comment section headers used in larger files:
  ```javascript
  // ─── Phase utilities ──────────────────────────────────────────────────────────
  ```

**JSDoc:**
- Used sparingly for key shared utilities:
  ```javascript
  /**
   * Write STATE.md with synchronized YAML frontmatter.
   * All STATE.md writes should use this instead of raw writeFileSync.
   */
  function writeStateMd(statePath, content, cwd) { ... }
  ```
- Not required for every function — applied when the contract needs documentation

## Function Design

**Size:**
- Utility helpers short (10–30 lines): `safeReadFile`, `generateSlugInternal`, `toPosixPath`
- Command handlers can be longer (50–200 lines) for complex operations like `cmdPhaseRemove`, `cmdPhaseComplete`

**Parameters:**
- `(cwd, options, raw)` pattern for command functions — `cwd` always first, `raw` always last
- Options object for functions with multiple optional params: `cmdStatePatch(cwd, patches, raw)`
- Destructure options object at top of function: `const { type, phase, includeArchived } = options;`

**Return Values:**
- CLI command functions do not return values — they call `output()` or `error()` and exit
- Internal helpers return computed value or `null` on failure
- `output(result, raw, rawValue)` consolidates all stdout writes and process exit

## Module Design

**Exports:**
- Named exports only, collected at bottom of each file:
  ```javascript
  module.exports = {
    cmdPhasesList,
    cmdPhaseNextDecimal,
    ...
  };
  ```
- No default exports

**Module Organization:**
- Each lib file groups related operations with a JSDoc header: `/** Phase — Phase CRUD, query, and lifecycle operations */`
- Internal helpers (not exported) defined above command functions in the same file
- `core.cjs` is the foundation — all other lib files require from it, never from each other (except `state.cjs` requiring `frontmatter.cjs`)

---

*Convention analysis: 2026-03-11*
*Update when patterns change*
