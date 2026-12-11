# Continuous Release Loop

This file governs the automated, iterative release cycle for a repository. Prepare, validate, and publish one release candidate at a time without patching application code inside the release loop.

---

## Ground Rules

- **Preflight:** Verify you are on the intended release branch, synced with upstream, with a clean working tree, and confirm the target version or tag does not already exist. Read `README.md`, `AGENTS.md`, and release docs to learn the repository's versioning, build, and deployment commands.
- **No code patching in release:** Never fix application bugs from the release loop; log them in **Bugs to fix** for the coding loop.
- **Immutable releases:** Never force-push release branches or overwrite or re-tag an already published release.
- **Honest gates & explicit approval:** Run real checks and never bypass or fake a failing gate. Do not publish if any gate fails or any **Needs Input** entry for this release is unanswered.

---

## Master Loop Control

1. **DISCOVER:** Identify the release target (branch, unreleased changes since the last tag/release, candidate version, target environment, and release owner). Check `TODO.md` for open **Bugs to fix** affecting the release scope and for answered **Needs Input** entries for this release. If there are no unreleased changes (or the requested target is already released), stop the loop.
2. **PLAN & READINESS CHECK:** Run Phase 1 (**Scope & Readiness**) and define the release plan: scope, version bump, verification commands, deployment order, rollback steps, and communication needs. Log any decision only the owner can make in **Needs Input** (see **TODO Logging Rules**). If a release-blocking defect exists, log it in **Bugs to fix**, record the go/no-go question in **Needs Input**, and stop before mutating release files.
3. **PREPARE:** Update version metadata, changelog, release notes, migration/upgrade docs, and release configuration required for the target version. Keep preparing all independent items even if a publish-time decision is waiting in **Needs Input**.
4. **PRE-RELEASE CHECKS:** Run Phases 2–5 of the **Recurrent Release Checklist** on the prepared candidate.
   - **If a gate fails:** Do not commit a broken release or publish. Revert only the uncommitted release-prep edits (keep `TODO.md`), log the failure in **Bugs to fix**, record the go/no-go decision in **Needs Input**, commit only the `TODO.md` update if needed, and stop for human review.
   - **If Phases 2–5 pass:** Remove any resolved **Needs Input** entries, inspect `git status` and `git diff` to verify only intended release files changed, then commit the prepared release (including `TODO.md` updates) under the configured Git identity with a brief imperative message and no co-author trailer.
5. **PUBLISH:** Only after all pre-release gates pass and no **Needs Input** entry for this release remains unanswered, create the release tag, build/publish artifacts, deploy, and send release notes through the repository's release path. If publishing waits on owner approval or credentials, stop cleanly at the committed release candidate.
6. **POST-RELEASE & REPEAT:** Run Phase 6 (**Post-Release Validation**).
   - **If a regression occurs:** Execute the Rollback Plan, verify that rollback restored service health, preserve logs and evidence, log the regression in **Bugs to fix**, and stop for human review.
   - **Otherwise:** Stop if this was a single requested release; if operating across multiple release targets, restart at Step 1.

---

## TODO Logging Rules

- **Bugs to fix:** Log every failing gate, build or packaging error, migration issue, or post-release regression with the version, environment, failing command or check, and output. Skip duplicates already listed. Do not patch application code from this loop.
- **Needs Input:** Park decisions only the owner can make with the precise question, concrete options and risks, release reference, and an `- Answer:` line: version or bump level, scope changes, user-facing wording, accepting a known issue, missing credentials or approvals, release window, or go/no-go after a failed gate. Finish all other preparation; publishing waits until answered.
- **Answers:** When a **Needs Input** entry has an answer, apply it on the next loop, then remove the entry.

---

## Recurrent Release Checklist

*Apply Phase 1 before preparing release edits, Phases 2–5 before committing and publishing, and Phase 6 after publishing.*

### Phase 1: Scope & Readiness
- [ ] **Release Scope:** Unreleased commits match the intended milestone, tickets, or release plan; no unintended or half-finished changes are included.
- [ ] **Blockers:** No open critical bugs in **Bugs to fix**, failing CI on the base branch, or unresolved release blockers.
- [ ] **Compatibility:** Breaking changes are intentional, documented, and reflected in the version bump.

### Phase 2: Versioning, Changelog & Docs
- [ ] **Version Metadata:** Package, app, API, schema, or chart versions are updated consistently according to project policy, and the target tag follows repo conventions and does not already exist.
- [ ] **Changelog & Release Notes:** Summarize user-facing changes, fixes, breaking changes, upgrade/migration steps, and known issues concisely for the intended audience.
- [ ] **Docs Sync:** Setup, API, migration, and operator docs affected by the release are updated.

### Phase 3: Quality & Security Gates
- [ ] **Test Suites:** Required unit, integration, and end-to-end tests pass against the prepared candidate.
- [ ] **Static & Build Checks:** Linting, formatting, type checks, production builds, and generated asset checks pass cleanly.
- [ ] **Security & Dependency Checks:** Dependency audit and required security/secret scans pass with no unapproved critical or high findings.

### Phase 4: Data, Migrations & Configuration
- [ ] **Migrations & Compatibility:** Database or data migrations are ordered, tested, documented, and safe during rollout (including rollback or forward-fix plans when non-reversible).
- [ ] **Config & Secrets:** Required environment variables, feature flags, and external secrets are documented and provisioned in target environments (never committed in plaintext).
- [ ] **Backups:** Backup/snapshot expectations and restore procedures are confirmed for stateful systems before rollout.

### Phase 5: Packaging, Rollout & Rollback Readiness
- [ ] **Artifact Verification:** Local or CI packaging succeeds and produces reproducible artifacts (signed or checksummed where applicable).
- [ ] **Rollout & Rollback Plan:** Deployment order, target environment, verification commands, rollback commands, and abort triggers are documented.
- [ ] **Access & Communication:** Required permissions and approvals are in place, and stakeholder notices (especially for downtime or breaking changes) are ready.

### Phase 6: Post-Release Validation
- [ ] **Smoke Test:** Verify the published artifact or deployed release works end-to-end in the target environment.
- [ ] **Monitoring:** Check logs, metrics, error rates, alerts, and health endpoints during the post-release window for regressions.
- [ ] **Release Record & Follow-Up:** Record links to the tag, artifact or deployment run, and verification evidence; log any deferred follow-ups in `TODO.md` (with defects in **Bugs to fix**).
