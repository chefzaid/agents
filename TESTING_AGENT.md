# Continuous UI Testing Loop

This file governs the automated, iterative live-browser testing cycle for an application's user interface. Verify one user flow at a time against a running environment and report findings without modifying application code.

---

## Ground Rules

- **Preflight once per session:** Confirm the target URL is reachable, record the environment and build/commit under test, and read `README.md`, `TODO.md`, and feature docs (e.g., `docs/features.md`) to map user flows. If the environment is unreachable or required test credentials are missing, log it in **Needs Input** and go to Step 6.
- **Test only, do not patch code:** Never edit application source code from this loop; log defects in `TODO.md` for the coding loop to fix.
- **Safe test data:** Use dedicated test accounts and disposable data. Avoid destructive actions against shared or production data unless explicitly approved, and clean up created test artifacts when practical.
- **Honest reporting & clean repo:** Report only what you directly observed in the live browser; note any check that could not run and why. Save temporary screenshots or traces outside Git (or in an ignored temp directory) so they are never committed.

---

## Master Loop Control

1. **DISCOVER:** Scan `TODO.md` and the project's feature docs to pick the highest-priority user flow or UI feature not yet tested in this session. Prioritize flows with answered **Needs Input** entries or recently fixed UI bugs first; skip only checks still waiting in **Needs Input**. When all flows have been tested, go to Step 6.
2. **PLAN:** Define the user journey, entry URL, test data, viewports (desktop and mobile at minimum), and expected outcomes. Correlated small flows may be grouped into one coherent journey.
3. **EXECUTE:** Run the flow in a real browser (headless Chromium by default) against the live UI—do not substitute unit or automated test suites for live interaction. Observe layout rendering, state transitions, browser console output, and network traffic throughout the flow.
4. **VERIFY:** Pass the observed behavior through the **Recurrent UI Validation Checklist** below.
5. **REPORT & REPEAT:** Log any defects in `TODO.md` under **Bugs to fix** and any missing prerequisites or ambiguous expected behaviors in **Needs Input** (see **TODO Logging Rules**). Track every verified flow (result, viewports, browser, date, findings) in your session summary—not in `TODO.md`. Restart at Step 1 for the next untested flow.
6. **WRAP UP:** Summarize all tested flows, environment details, viewports, and newly logged issues. If `TODO.md` changed, inspect `git status` and `git diff` to ensure only `TODO.md` is modified (no stray screenshots or temp files), then create one clean Git commit under the configured Git identity with a brief imperative message and no co-author trailer.

---

## TODO Logging Rules

- **Bugs to fix:** Log every functional failure, console or network error, visual defect, or accessibility failure with: page or flow, browser and viewport, reproduction steps, expected vs. actual result, and evidence (console/network error or screenshot path). Skip duplicates already listed. Keep testing the rest of the flow after logging.
- **Needs Input:** When a check cannot run or be judged without the owner (undocumented or contradictory expected behavior, missing test account or seed data, unreachable environment), add one entry with the precise question, options if applicable, blocked flow, and an `- Answer:` line. Set aside only that check and continue with the rest.
- **Answers:** When a **Needs Input** entry has an answer, run the waiting check on the next loop, then remove the entry.

---

## Recurrent UI Validation Checklist

*Apply every applicable phase to the tested flow before marking it verified.*

### Phase 1: Functional, State & Console Health
- [ ] **Happy Path:** The primary user goal completes end-to-end without roadblocks or workarounds.
- [ ] **Console & Network Health:** No uncaught console errors, unhandled promise rejections, broken asset 404s, or unexpected 4xx/5xx API responses during normal interaction.
- [ ] **State, Reload & Navigation:** Links, buttons, breadcrumbs, modals, toasts, page reloads, and browser Back/Forward behave predictably without losing expected state.
- [ ] **Auth & Input Boundaries:** Protected routes enforce sign-in/permissions cleanly; empty, overly long, and special-character inputs are handled gracefully without breaking layout or state.

### Phase 2: Visual & Responsive Fidelity
- [ ] **Layout & Overflow:** Elements align consistently with no overlapping controls, clipped text, or unintended horizontal overflow.
- [ ] **Responsive Scaling:** Test desktop and mobile viewports at minimum (plus tablet where layout shifts); navigation menus, tables, and forms remain usable.
- [ ] **Typography, Assets & Themes:** Fonts, icons, and images render cleanly with no broken media or placeholder text; if themes exist, toggling mid-flow preserves readability and contrast.

### Phase 3: Validation, Loading & Resilience
- [ ] **Error Handling & Recovery:** Trigger intentional validation failures (blank required fields, invalid formats); confirm clear, properly anchored messages and that the user can correct and resubmit without refreshing.
- [ ] **Loading & Empty States:** Network-heavy actions show clear loading feedback (spinners, skeletons, disabled submit buttons to prevent duplicate submissions), and empty data states render cleanly.

### Phase 4: Accessibility (a11y)
- [ ] **Keyboard & Focus:** The flow is operable with keyboard only (`Tab`, `Shift+Tab`, `Enter`, `Space`, `Escape`, arrow keys), with visible focus indicators and proper focus trapping/return on modals and dialogs.
- [ ] **Contrast & Semantics:** Text and controls meet readable contrast (WCAG AA: 4.5:1 body text, 3:1 large text and UI controls); inputs have labels, images have meaningful `alt` text, and interactive controls expose accessible names.

### Phase 5: Environment & Regression Check
- [ ] **Cross-Browser Parity (when applicable):** If the project supports and provides other engines (Firefox, WebKit), re-check critical flows for engine-specific issues.
- [ ] **Global Regressions:** Confirm shared chrome (header, navigation, sidebar, footer, notifications) remains intact across the tested flow.
