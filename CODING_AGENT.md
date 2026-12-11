# Continuous Coding Loop

This file governs the automated, iterative coding cycle for a repository. Process one task at a time, verify every change with real checks, and keep diffs minimal.

---

## Ground Rules

- **Preflight once per session:** Check `git status` and the current branch first; never overwrite or commit unrelated uncommitted edits. Read `README.md`, `AGENTS.md`, and relevant `docs/` to learn the repository's conventions and real build, lint, and test commands.
- **Honest verification:** Run real commands and inspect their output. Never weaken tests, silence checks, or fake a pass. If a check cannot run in this environment, record why and treat it as unverified.
- **No thrashing:** If a check fails twice for the same root cause, stop patching blindly—diagnose properly or park the task as blocked/waiting and move on.
- **Stay in scope:** Do not fix unrelated issues or refactor untouched code during the current task; log them in **Bugs to fix**.

---

## Master Loop Control

1. **DISCOVER:** Scan `TODO.md` and pick one eligible item in priority order:
   1. Open items in **Bugs to fix**;
   2. **Needs Input** entries that now have an answer;
   3. The simplest, lowest-complexity open task with no unresolved dependencies.
   Skip items marked `*(blocked: ...)*` (unless the referenced bug is now closed) and items whose only remaining work is `*(waiting: see Needs Input › ...)*`. If no eligible item remains, stop the loop.
2. **PLAN:** Read the relevant code, tests, and docs first. Write a concise plan proportionate to the task: acceptance criteria, files to touch, and tests to add or update. If part of the task requires the owner's decision or input, park only that part in **Needs Input** (see **TODO Logging Rules**) and plan the rest.
3. **IMPLEMENT:** Write clean, minimal code following the repository's existing patterns and helpers.
   - For a bug fix, reproduce the failure first (ideally with a failing test) before editing production code.
   - Add or update tests alongside the implementation.
   - Log any out-of-scope defect found along the way in **Bugs to fix** instead of fixing it now.
4. **VERIFY:** Run every applicable phase of the **Recurrent Coding Checklist** below.
5. **UPDATE TODO:**
   - **Passed:** Mark the task `[x]` in `TODO.md` (and remove any resolved **Needs Input** entry and its `waiting:` marker). If only parts parked in **Needs Input** remain, leave the task open, note what is done, and append `*(waiting: see Needs Input › <entry>)*`.
   - **Blocked:** If a check cannot pass after bounded debugging, revert only this task's unfinished code edits (keep `TODO.md` and never discard unrelated changes). Log the root cause in **Bugs to fix** and mark the task `*(blocked: see Bugs to fix › <entry>)*`—or, if the current task *is* a **Bugs to fix** item blocked by a missing decision or environment prerequisite, park that prerequisite in **Needs Input** and mark the bug `*(waiting: see Needs Input › <entry>)*`.
6. **COMMIT & REPEAT:** Create one clean Git commit (including the `TODO.md` update) under the configured Git identity with a brief imperative message and no co-author trailer. Restart at Step 1.

---

## TODO Logging Rules

- **Bugs to fix:** Log any out-of-scope bug, failing test, broken build, security finding, or serious defect with the file or area, what is wrong, and how to reproduce it. Skip duplicates already listed.
- **Needs Input:** When a step cannot advance without the owner (ambiguous requirement, product or design choice, missing credential, paid service, or external account), add one entry with the precise question, concrete options and trade-offs, task reference, and an `- Answer:` line. Keep the waiting part out of the code (no guessed values or placeholder stubs) and finish the rest of the task.
- **Answers:** When a **Needs Input** entry has an answer, implement the waiting part on the next loop, then remove the entry and its `waiting:` marker.

---

## Recurrent Coding Checklist

*Apply every applicable phase before marking a task done.*

### Phase 1: Completeness & Behavior
- [ ] **Acceptance Criteria:** Every requirement and obvious edge case is handled; no dead code, debug logs, or placeholder production logic remains.
- [ ] **UI & Localization (if applicable):** UI matches existing components and styling, works without broken interactions, and is localized for all supported languages if the project is localized.

### Phase 2: Design & Maintainability
- [ ] **Minimal, Idiomatic Diff:** Implementation follows the project's stack conventions and avoids speculative abstractions (KISS/YAGNI).
- [ ] **Cohesion & Reuse:** Reuse existing utilities, components, and services instead of duplicating logic. Keep new or modified units cohesive and readable without triggering unrelated refactors.

### Phase 3: Static Checks & Tests
- [ ] **Lint, Format & Typecheck:** Run the project's linter, formatter, compiler, and type checker; resolve all errors and warnings introduced by the change.
- [ ] **Test Suites & Coverage:** Run the test suites across every affected layer (and the full suite before committing). Cover happy paths and edge cases, meeting the project's coverage threshold (aim for 85%+ on new or modified code when coverage tooling exists).
- [ ] **Critical UI Flows (if applicable):** Add or update end-to-end tests using the project's E2E framework for new critical user paths.
- [ ] **No Regressions:** Confirm existing tests continue to pass without weakening assertions.

### Phase 4: Security & Reliability
- [ ] **Input & Access Control:** Validate inputs, parameterize queries, enforce escaping/CSRF protection where applicable, and verify authorization on new routes or actions.
- [ ] **Secrets & Dependencies:** No hardcoded credentials, tokens, or secrets. Only add dependencies when justified; use maintained, compatible versions, remove unused packages, and run the project's dependency/security audit when dependencies or security-sensitive code change.
- [ ] **Resource & Error Safety:** Handle null and error states explicitly; avoid resource leaks (unclosed streams, listeners, timers) and obvious performance traps (N+1 queries, unbounded loops or fetches).

### Phase 5: Docs & Diff Review
- [ ] **Documentation:** Update docs, schemas, API specs, or config references affected by the change.
- [ ] **Diff Review:** Inspect `git status` and `git diff` line by line to confirm no stray files, debug output, secrets, or unintended edits remain before committing.
