# Testing Patterns

**Analysis Date:** 2026-03-11

## Test Framework

**Runner:**
- No test framework detected — no `jest.config.*`, `vitest.config.*`, or `*.test.*` files found
- No `package.json` scripts section (`.claude/package.json` contains only `{"type":"commonjs"}`)

**Assertion Library:**
- Not applicable — no automated test suite exists

**Run Commands:**
```bash
# No test commands configured
```

## Test File Organization

**Location:**
- No test files present in the codebase

**Naming:**
- Not applicable

**Structure:**
```
.claude/
  get-shit-done/
    bin/
      gsd-tools.cjs         (CLI entry point — no test file)
      lib/
        core.cjs             (no test file)
        phase.cjs            (no test file)
        state.cjs            (no test file)
        frontmatter.cjs      (no test file)
        commands.cjs         (no test file)
        config.cjs           (no test file)
        milestone.cjs        (no test file)
        roadmap.cjs          (no test file)
        verify.cjs           (no test file)
        template.cjs         (no test file)
        init.cjs             (no test file)
  hooks/
    gsd-check-update.js      (no test file)
    gsd-context-monitor.js   (no test file)
    gsd-statusline.js        (no test file)
```

## Test Structure

**Suite Organization:**
- No test suites exist. If tests are added, the codebase structure suggests Node.js with CommonJS modules — Jest or Node's built-in test runner (`node:test`) are natural fits.

**Patterns:**
- Not established

## Mocking

**Framework:**
- Not applicable

**What Would Need Mocking:**
Based on actual code patterns, any future tests would need to mock:
- `fs` module: all lib files use `require('fs')` extensively for file reads/writes
- `path` module: path construction is pervasive
- `child_process.execSync`: used in `core.cjs` for git operations (`execGit`, `isGitIgnored`)
- `process.env`: hooks read `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_REMOTE`, `GEMINI_API_KEY`
- `process.stdin`: hooks read from stdin (`gsd-context-monitor.js`, `gsd-statusline.js`)
- `os.tmpdir()`: used by statusline and context monitor for bridge files
- `Date`: `cmdPhaseComplete`, `cmdStateAdvancePlan` use `new Date().toISOString()`

**What NOT to Mock:**
- `extractFrontmatter` — pure YAML parsing function, test directly
- `reconstructFrontmatter` — pure serialization, test directly
- `normalizePhaseName`, `comparePhaseNum` — pure string/number utilities, test directly
- `generateSlugInternal` — pure string transform, test directly
- `escapeRegex` — pure function, test directly

## Fixtures and Factories

**Test Data:**
- No fixture infrastructure exists
- If added, natural fixture types would be:
  - Sample `.planning/STATE.md` files with varying field formats
  - Sample YAML frontmatter strings for `extractFrontmatter`/`reconstructFrontmatter`
  - Sample `ROADMAP.md` files for phase parsing
  - Temp directories simulating `.planning/phases/` structure

**Location:**
- Not established — would suggest `tests/fixtures/` for shared fixtures

## Coverage

**Requirements:**
- No coverage target — no automated testing configured

**Configuration:**
- Not applicable

**View Coverage:**
```bash
# No coverage tooling configured
```

## Test Types

**Unit Tests:**
- Not present
- High-value candidates for unit testing:
  - `extractFrontmatter` in `.claude/get-shit-done/bin/lib/frontmatter.cjs` — complex YAML parser
  - `comparePhaseNum` in `.claude/get-shit-done/bin/lib/core.cjs` — phase sorting algorithm
  - `normalizePhaseName` in `.claude/get-shit-done/bin/lib/core.cjs`
  - `stateExtractField` / `stateReplaceField` in `.claude/get-shit-done/bin/lib/state.cjs`
  - `loadConfig` in `.claude/get-shit-done/bin/lib/core.cjs` — config migration logic

**Integration Tests:**
- Not present
- High-value candidates:
  - `cmdPhaseRemove` — complex multi-file mutation across dirs and ROADMAP.md
  - `cmdPhaseComplete` — updates STATE.md, ROADMAP.md, REQUIREMENTS.md in sequence
  - `cmdStatePatch` — batch STATE.md field updates

**E2E Tests:**
- Not present
- Manual testing is the current approach (CLI invocations via `node gsd-tools.cjs`)

## Common Patterns

**If Adding Tests — Async Testing:**
```javascript
// Hooks use stdin pattern — would need stream mocking
it('should handle context metrics', (done) => {
  const proc = spawn('node', ['gsd-context-monitor.js']);
  proc.stdin.write(JSON.stringify({ session_id: 'test-123' }));
  proc.stdin.end();
  proc.stdout.on('data', (data) => {
    expect(JSON.parse(data)).toHaveProperty('hookSpecificOutput');
    done();
  });
});
```

**If Adding Tests — Error Testing:**
```javascript
// CLI commands call process.exit(1) on error
it('should error without required arg', () => {
  // Mock process.exit and process.stderr
  const exitSpy = jest.spyOn(process, 'exit').mockImplementation(() => {});
  const stderrSpy = jest.spyOn(process.stderr, 'write');

  cmdFindPhase('/some/cwd', null, false);

  expect(stderrSpy).toHaveBeenCalledWith(expect.stringContaining('phase identifier required'));
  expect(exitSpy).toHaveBeenCalledWith(1);
});
```

**If Adding Tests — File System:**
```javascript
// Use tmp directory pattern with cleanup
const os = require('os');
const fs = require('fs');
const path = require('path');

let testDir;
beforeEach(() => {
  testDir = fs.mkdtempSync(path.join(os.tmpdir(), 'gsd-test-'));
  fs.mkdirSync(path.join(testDir, '.planning', 'phases'), { recursive: true });
});

afterEach(() => {
  fs.rmSync(testDir, { recursive: true, force: true });
});
```

**Snapshot Testing:**
- Not used — no snapshot infrastructure

---

*Testing analysis: 2026-03-11*
*Update when test patterns change*
