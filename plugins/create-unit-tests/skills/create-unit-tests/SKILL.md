---
name: create-unit-tests
description: "Create unit tests for the code you changed in the working tree (or since a base branch) in any project, then run only the affected tests. Detects the test framework and conventions of each project. Proposes the test cases for approval before writing them. Use after implementing a feature or fix, or when the user runs /create-unit-tests."
user-invocable: true
argument-hint: "[base-branch] (optional — diff against a branch instead of the working tree)"
---

# create-unit-tests

Generate and run **unit tests for the code you just changed**, in any repository.
This skill is **assisted, not automatic**: it handles the mechanical parts (detecting
changes, finding the test setup, locating or scaffolding the test file, running only the
affected tests), but the **test cases are proposed for the user to review and approve**
before they are written. Never write test files without showing the proposed cases first:
the goal is tests that encode intended behavior, not tautologies that pass by construction.

Scope: **unit tests only.** Integration/e2e tests and CI configuration are out of scope.

**Project rules win.** Before anything else, read the project's agent instructions
(`CLAUDE.md`, `AGENTS.md`) and any testing docs. If they define test locations, naming,
commands or a project-specific testing skill, follow them over this skill.

## Step 1 — Detect changed source files

Collect changed files from **two** sources and union them (deduplicated). `git diff`
alone never lists new untracked files, and a new feature usually **adds** files.

- Tracked changes:
  - If an argument was given, treat it as a base branch: `git diff --name-only <base-branch>...HEAD` plus `git diff --name-only HEAD` (uncommitted).
  - Otherwise: `git diff --name-only HEAD` (staged and unstaged vs HEAD).
- New untracked files: `git ls-files --others --exclude-standard`.
- Keep only application source code (e.g. `.ts`, `.tsx`, `.js`, `.py`, `.cs`, `.go`, `.java`, `.php`, `.rb`, `.rs`).
- **Exclude**: existing test files, config, build output, generated code, migrations,
  type-only files, barrel files that only re-export, and DTOs/interfaces/models with no logic.

If nothing testable changed, tell the user and stop.

## Step 2 — Group by package and detect its test setup

Map each file to its owning package: the nearest ancestor with a manifest
(`package.json`, `pyproject.toml`/`setup.cfg`, `*.csproj`/`*.sln`, `go.mod`, `pom.xml`/
`build.gradle`, `composer.json`, `Cargo.toml`, `Gemfile`). In a monorepo, process **one
package at a time** and say which one you are working on.

For each package, detect — from config and from the tests that already exist, never by
guessing:

- **Framework and runner**: e.g. Jest/Vitest/Mocha (`jest.config.*`, `vitest.config.*`,
  `devDependencies`, `scripts.test`), pytest/unittest, xUnit/NUnit/MSTest (test `.csproj`),
  `go test`, JUnit, PHPUnit/Pest, RSpec/Minitest, `cargo test`.
- **Location convention**: next to the source (`foo.spec.ts`, `foo_test.go`), a mirror
  folder (`test/`, `tests/`, `__tests__/`, `spec/`), or a separate test project (.NET).
- **Naming convention**: `*.test.ts` vs `*.spec.ts`, `test_*.py` vs `*_test.py`,
  `FooTests.cs`, etc.
- **Style**: how existing tests build fixtures, mock dependencies, and assert (read 1–2
  existing test files of that package).

If the package has **no test setup at all**, stop for that package and tell the user what
would be needed (framework, config, script). Do not install dependencies or create test
infrastructure without explicit approval.

## Step 3 — Locate or scaffold the test file

**Always check for existing tests first — never assume there are none.** Besides the
conventional path, search for any test file that already imports or references the changed
source (it may live elsewhere or be named differently), e.g.
`grep -rl "<source-basename>" <package> --include='<test-glob>'`.

Classify each changed source file:

| Case | What you found | Action |
|------|----------------|--------|
| **A. No test exists** | No file covers this source | Create the test file at the conventional path |
| **B. Test exists with real cases** | Real `describe`/`it`/test functions with assertions | **Extend** it: add only the missing cases |
| **C. Test exists but is a stub** | Only a placeholder like `it('should be defined')` | Treat coverage as empty and add real cases to that file |

Never delete or rewrite existing passing tests. Never create a second test file for a
source that already has one.

## Step 4 — Review coverage, then propose the gaps (require approval)

1. **Read the existing test file** (cases B and C) and list what is **already covered**:
   functions, branches and error paths with assertions today.
2. **Read the changed source**: exported functions, branches, validations, error paths,
   edge cases. Consider the **intent** of the change (from the conversation or the diff).
3. **Compute the gap**: what the change introduced or modified that is not covered yet.
   Do not propose cases that already exist.
4. **Present the proposal**, per file: create or extend, what is already covered, and each
   new case (what it asserts and why). **Wait for approval or adjustments before writing.**

If the change is already fully covered, say so and propose nothing: that is a valid outcome.

Guidelines for the cases:
- Test behavior through the public interface, not internal calls.
- Mock only system boundaries (network, database, filesystem, clock, randomness,
  third-party SDKs); use real value objects/DTOs.
- Expected values are literals worked out independently, never recomputed the way the code
  does it.
- Pick inputs where behavior changes: limits and their neighbors, each side of every
  condition, error paths. Use the framework's data-driven form (`test.each`,
  `@pytest.mark.parametrize`, `[Theory]`, table-driven tests) for variants of one scenario.
- Name each test after the scenario and its expected outcome.

Only after approval, write the tests following the package's existing style.

## Step 5 — Run only the affected tests

Run the package's runner scoped to the changed code — do **not** run the full suite:

| Runner | Scoped command (from the package directory) |
|--------|---------------------------------------------|
| Jest | `npx jest --findRelatedTests <changed-source-files...>` |
| Vitest | `npx vitest related --run <changed-source-files...>` |
| pytest | `pytest <test-files...>` |
| .NET | `dotnet test <test-project> --filter "FullyQualifiedName~<TestClass>"` |
| Go | `go test ./<pkg>/... -run '<TestName>'` |
| PHPUnit / Pest | `vendor/bin/phpunit <test-files...>` / `vendor/bin/pest <test-files...>` |
| RSpec | `bundle exec rspec <spec-files...>` |
| Cargo | `cargo test <test-name-filter>` |

Notes:
- Prefer invoking the runner directly; check that `npm test` (or equivalent) really runs
  the test runner before relying on it.
- If the tests need services (Docker, a database), say so before running.
- **Verify tests actually ran.** A scoped run can select zero tests when the import path or
  filter is wrong. Do not use `--passWithNoTests` or similar. Check the test count in the
  output and confirm that every source file that was supposed to be covered had at least
  one test executed; flag any that did not. A green exit with zero tests is a false pass.
- Report the result (pass/fail with the failing assertions). If tests fail, show the real
  output — never hide or paper over failures, and never weaken an assertion just to make it
  pass without explaining why the new expectation is right.

Repeat steps 3–5 for each affected package.
