# Good First Issues

Starter tasks grounded in the current codebase. Each one is self-contained and
leaves the intentionally defective `sample-project/` target untouched. Read
[`CONTRIBUTING.md`](../CONTRIBUTING.md) before opening a PR, and run `npm test`
and `npm run build` from the repository root.

---

## 1. Add a CI workflow for backend tests and the frontend build

**Why:** [`README.md`](../README.md#limitations) states there is no CI; every
check is run manually. The root `package.json` already exposes `test` and
`build`.

**Scope:**

- Add `.github/workflows/ci.yml` triggered on pushes and pull requests.
- Use Node.js 18 (the minimum stated in the README).
- Install with `npm run install:all`, then run `npm test` and `npm run build`.
- Do not add `npm run test:sample` as a required check — one sample-project test
  is intentionally failing.

**Acceptance criteria:**

- The workflow runs on `push` and `pull_request`.
- A failing backend test or broken frontend build fails the workflow.

---

## 2. Add frontend component tests

**Why:** `frontend/package.json` has no `test` script, and the README lists the
missing frontend test suite as a known limitation. The React components in
`frontend/src/components/` and pages in `frontend/src/pages/` have no direct
test coverage.

**Scope:**

- Add a lightweight test setup for the Vite/React frontend (for example Vitest
  with React Testing Library, or another small standard choice) and a `test`
  script in `frontend/package.json`.
- Start with pure/rendered components that need no backend, such as
  `SeverityBadge`, `FindingCard`, or `NotFoundPage`.
- Keep runtime behaviour and styling unchanged.

**Acceptance criteria:**

- `npm --prefix frontend test` runs and passes.
- At least one component test asserts rendered output for a critical-severity
  finding or the not-found page.
- Root `npm test` still passes.

---

## 3. Return a clean 403 for disallowed CORS origins

**Why:** In `backend/src/server.js`, the `cors` origin callback rejects unknown
origins with `cb(new Error(...))`, which flows into the generic error handler
and returns HTTP 500. The `CHANGELOG.md` known-issues list records that the
request is refused but the status code is unhelpful.

**Scope:**

- Change the CORS rejection path so a disallowed `Origin` gets a clean 403 (or
  is rejected without CORS headers) instead of 500.
- Keep allowed origins (`localhost:5173`, `127.0.0.1:5173`,
  `FRONTEND_URL` list) and requests with no `Origin` header working as before.
- Add a backend test covering allowed, disallowed, and no-origin requests.

**Acceptance criteria:**

- A request with an untrusted `Origin` does not return 500.
- Existing backend tests pass and the new test fails on the old behaviour.

---

## 4. Add module-level tests for Code Health findings

**Why:** `backend/tests/engine.test.js` only covers the aggregator, severity
ranker, and action plan builder. The five analysis modules under
`backend/src/modules/` have no direct tests.

**Scope:**

- Add tests for `backend/src/modules/codeHealth.js` using small temporary
  fixtures (not `sample-project/`, whose defects are intentional).
- Cover the clear detection paths: `TODO`/`FIXME` markers, `console.log` in
  non-test files, and duplicated 5-line blocks.
- Follow the existing `node:test` + `node:assert/strict` style.

**Acceptance criteria:**

- `npm test` discovers and passes the new tests.
- Tests do not modify tracked files or leave temporary directories behind.

---

## 5. Replace the duplicated-block heuristic with token-aware comparison

**Why:** `detectDuplicatedBlocks` in `backend/src/modules/codeHealth.js` trims
lines, strips comments, and compares 5-line n-grams. The README limitations
section notes that this heuristic produces false positives and lists AST-aware
comparison under future improvements.

**Scope:**

- Replace or tighten the line-based n-gram check so whitespace/formatting
  differences do not cause false positives, without adding a heavyweight
  parser unless clearly justified.
- Keep the existing finding shape (`title: 'Duplicated code block detected'`,
  category `code-health`, severity `medium`) so the report and aggregator stay
  unchanged.
- Confirm the seeded duplicate in `sample-project/src/services/itemService.js`
  is still reported.

**Acceptance criteria:**

- A re-run against `sample-project/` still reports the duplicated block.
- A new unit test proves formatting-only differences are handled as intended.
- `npm test` and `npm run build` pass.
