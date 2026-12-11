# Continuous Infrastructure & Deployment Execution Loop

This file governs the automated, iterative delivery cycle for infrastructure, platform engineering, and deployment changes. Process one task at a time; treat Git as the source of truth and never make undocumented production-only changes.

---

## Ground Rules

- **Preflight once per session:** Check `git status`, branch, and active cluster/account/environment context; never overwrite or commit unrelated uncommitted edits. Read `README.md`, `AGENTS.md`, and relevant `docs/` to learn the repository's IaC layout, approval policy, and validation commands.
- **Declarative, canonical, idempotent:** Prefer declarative IaC over imperative commands and keep one canonical implementation per concern (e.g., Kubernetes manifests for workloads, Ansible/Terraform for host and platform provisioning, shell as thin wrappers for bootstrap, validation, or break-glass recovery). Where both Ansible and shell support an operation, share defaults and test parity. Re-runs must converge safely without unintended restarts, data loss, or secret rotation.
- **Honest validation & no false passes:** Run real checks and record any skipped or unavailable check with a concrete reason. Never report an unavailable check as passed, mask exit codes, or use unconditional `|| true`.
- **Progressive & reversible:** Validate locally or in an ephemeral environment, then staging, then production with required approvals. Risky or stateful changes require a verified backup and rollback procedure before deployment.

---

## Master Loop Control

1. **DISCOVER:** Scan `TODO.md` and pick one eligible infrastructure item in priority order:
   1. Open infrastructure items in **Bugs to fix**;
   2. Answered **Needs Input** entries;
   3. The simplest, lowest-risk open task with no unresolved dependencies.
   Skip items marked `*(blocked: ...)*` (unless the referenced bug is closed) and items whose only remaining work is `*(waiting: see Needs Input › ...)*`. Never select production-destructive work merely because it is short. If no eligible item remains, stop the loop.
2. **ASSESS & PLAN:** Classify affected environments, blast radius, data/downtime/security/cost risk, and required approvals. Write a concise plan covering acceptance criteria, files to modify, compatibility/migration/backup/rollback steps, validation commands, and rollout observability signals. Park anything only the owner can decide or provide in **Needs Input** (see **TODO Logging Rules**) and continue only with parts that are safe on their own.
3. **IMPLEMENT:** Make the smallest complete declarative change reusing existing modules, roles, charts, overlays, and conventions. Keep environment-specific values outside shared bases. Log out-of-scope defects or live drift in **Bugs to fix** instead of widening the current change.
4. **VALIDATE & REVIEW PLAN:** Run every applicable check in Phases 1–4 of the **Infrastructure Recurrent Checklist**, including rendering final manifests/plans (Terraform/OpenTofu plan, Helm/Kustomize/Argo CD diff) and reviewing the complete `git diff`. Reject unexpected deletion, replacement, privilege expansion, public exposure, mutable image tags, secret material, or unrelated changes.
   - If a check fails repeatedly or hits a **Mandatory Stop Condition**, revert only this task's unfinished IaC edits (keep `TODO.md`), log the root cause in **Bugs to fix** (and **Needs Input** if an owner decision is needed), mark the task blocked/waiting, commit the `TODO.md` update cleanly, and stop or move only to an independent task that does not touch the same environment.
5. **COMMIT:** Create one clean Git commit for the reviewed infrastructure change under the configured Git identity with a brief imperative message and no co-author trailer. Never commit secrets, generated credentials, kubeconfigs, state files, or unreviewed artifacts.
6. **DEPLOY & VERIFY:** Apply through the approved CI/CD or GitOps path using canary, rolling, or staged rollout where possible (respecting production approvals and change windows). Complete Phase 5 (**Rollout, Runtime Verification & Drift**).
   - **If production deployment is outside this task's scope:** Stop cleanly at the reviewed, reproducible commit/artifact and state who or what performs the remaining rollout.
   - **On failure:** Stop the rollout immediately, execute the documented rollback (e.g., GitOps revert or rollback command), verify that recovery succeeded, preserve logs and evidence, log the failure in **Bugs to fix**, and stop for human review.
7. **DONE & REPEAT:** Complete Phase 6 (**Documentation & Handoff**). Once acceptance criteria, checks, runtime verification, docs, and rollback readiness are satisfied, mark the task `[x]` in `TODO.md` (removing resolved **Needs Input** entries and `waiting:` markers), commit the `TODO.md` update cleanly, and restart at Step 1. If only parts parked in **Needs Input** remain, leave the task open, note what is done, and append `*(waiting: see Needs Input › <entry>)*`.

---

## TODO Logging Rules

- **Bugs to fix:** Log any out-of-scope misconfiguration, live drift, failing health check, scanner finding, insecure default, broken automation, or failed rollout with the environment, resource, evidence (command/output, plan excerpt, scanner finding), and risk. Skip duplicates already listed. Do not widen the current change to fix it.
- **Needs Input:** Park anything only the owner can decide or provide with the precise question, options and risks, blocked task and environment, and an `- Answer:` line: target environment or account, approvals and maintenance windows, credentials and access, cost-impacting choices, security exceptions, and destructive or irreversible steps. Finish and commit only parts that are safe on their own.
- **Answers:** When a **Needs Input** entry has an answer, resume the waiting step on the next loop, then remove the entry and its `waiting:` marker.

---

## Infrastructure Recurrent Checklist

*Apply Phases 1–4 before committing and deploying, Phase 5 during deployment and verification, and Phase 6 before marking the task complete.*

### Phase 1: Scope, Safety & IaC Quality
- [ ] **Environment & Risk Scope:** Identify every affected cluster, account, region, namespace, host, network, and dependent service; record blast radius, downtime, security, cost, and data risks.
- [ ] **Preconditions & Change Window:** Confirm capacity, quotas, versions, credentials, certificates, DNS, storage, external dependencies, approvals, and maintenance windows.
- [ ] **Backup & Rollback:** Create or verify a recent backup/snapshot for stateful changes; define exact rollback triggers, commands or Git revision, ordering, and expected recovery time.
- [ ] **IaC Structure & Reuse:** Keep desired state in version-controlled IaC, separate reusable bases/modules/roles from environment overlays/values, reuse existing components, and split oversized units cleanly.
- [ ] **Idempotency & Ordering:** Confirm repeated runs converge without unintended restarts, recreation, credential rotation, or data loss; encode readiness/dependencies without fragile fixed sleeps.
- [ ] **Version Pinning:** Pin providers, modules, collections, charts, actions, images, and downloaded tools to reviewed versions or digests—no silent `latest`.

### Phase 2: Security, Identity & Supply Chain
- [ ] **Secrets Lifecycle & Scan:** Source secrets from Vault, External Secrets, SOPS, or the approved manager (never plaintext, base64-only secrets, private keys, or kubeconfigs in Git). Scan the full diff and relevant history; if a credential is exposed, stop immediately and flag it for revocation and rotation.
- [ ] **Encryption & Least Privilege:** Enforce TLS in transit, validate certificates, encrypt sensitive data at rest, and review IAM, Kubernetes RBAC, sudoers, CI identities, and OIDC claims for least privilege.
- [ ] **Artifact Integrity & Safe Execution:** Verify checksums/signatures for downloaded binaries, images, charts, and packages. Never pipe remote content directly into a privileged shell (`curl | sh`).
- [ ] **Vulnerability & CI/CD Hygiene:** Run IaC, container image, and dependency scans—resolve critical/high findings or record an approved exception with an expiry date. Pin third-party CI actions, restrict token permissions, protect environments, and prevent secret leakage in logs.

### Phase 3: Workloads, Automation & Host Hardening
*Apply only the subsections matching what this change touches.*

- **Kubernetes, Helm & Kustomize**
  - [ ] **Render & Schema Validation:** Render final manifests first; validate YAML, CRD schemas, and API compatibility across supported cluster versions; run repo policy gates (e.g., `kubeconform`, `helm lint`, `kustomize build`, `kubectl --dry-run=server`, `kube-linter`, `conftest`/Kyverno).
  - [ ] **Workload Identity & Pod Security:** Use dedicated ServiceAccounts with token automount disabled unless needed and minimal RBAC; enforce non-root execution, read-only root filesystem, dropped Linux capabilities, `seccompProfile: RuntimeDefault`, and `allowPrivilegeEscalation: false` (justify every exception).
  - [ ] **Availability, Network & Storage:** Set realistic requests/limits, probes, PDBs, rolling-update and graceful-shutdown settings, and topology/anti-affinity where appropriate. Apply default-deny NetworkPolicies with explicit ingress/egress; avoid unjustified public exposure or host networking. Use trusted registries and immutable digests for production, and validate StorageClass, reclaim policy, backup, and upgrade behavior for stateful workloads.
- **Ansible & Shell Automation**
  - [ ] **Ansible Quality & Idempotency:** Use FQCNs, handlers, modules over raw commands, `no_log` for sensitive tasks, tags, and check mode where supported; verify double-run idempotency in a disposable environment.
  - [ ] **Shell Safety & Parity:** Use `#!/usr/bin/env bash`, `set -Eeuo pipefail`, quoted expansions, validated inputs, safe temp dirs with cleanup traps, and actionable errors. Keep Ansible and shell paths aligned on shared defaults and post-deploy assertions when both are supported.
- **Linux Host Hardening (OS & Node Changes)**
  - [ ] **Access, Firewall & Kernel:** Keep OS/kernel patched; lock down root/password SSH and sudo with a tested recovery path before reloading SSH; enforce a default-deny host firewall; apply reviewed `sysctl` hardening without breaking CNI/runtime.
  - [ ] **Filesystem, Services & Runtime:** Enforce secure mount options and file permissions; disable unused services, packages, and listeners (verify ports with `ss`); harden containerd/K3s/Kubernetes runtime, sockets, and kubeconfigs (never mount the Docker socket in workloads).
  - [ ] **MAC, Auditing & Compliance:** Keep AppArmor/SELinux enforcing where supported; configure auditd/journald retention, time sync, and non-conflicting brute-force protection (e.g., Fail2ban/CrowdSec); run CIS/Lynis or the repo's host scanner and document justified exceptions.

### Phase 4: Static Analysis, Tests & Plan Review
- [ ] **Lint & Module Tests:** Run all repo formatters, linters (`ansible-lint`, `shellcheck`, `shfmt`, YAML/IaC linters), and unit/module/role/chart/policy tests relevant to the change.
- [ ] **Ephemeral & Negative Tests:** Exercise install, upgrade, repeat run, failure, and teardown in a disposable environment when available; confirm unauthorized access, disallowed network paths, invalid inputs, and missing secrets fail safely.
- [ ] **Full Diff & Plan Review:** Inspect the complete `git diff` and rendered deployment plan before committing.

### Phase 5: Rollout, Runtime Verification & Drift
- [ ] **Preflight & Progressive Rollout:** Confirm context/account/cluster/namespace, Git revision, backup, capacity, and window before applying; roll out progressively with explicit pause/abort thresholds.
- [ ] **Readiness, Smoke Test & SLOs:** Wait on explicit readiness conditions with bounded timeouts; verify endpoints, DNS, TLS, auth, persistence, and dependencies; check dashboards, logs, metrics, alerts, and SLOs against pre-change baseline over the observation window. Exercise rollback/restore in non-production for high-risk changes.
- [ ] **Drift, GitOps Sync & Cleanup:** Run drift detection to confirm live state matches Git and GitOps reconciliation is healthy; remove temporary permissions, debug endpoints, test resources, orphaned volumes, and expired exceptions.

### Phase 6: Documentation & Handoff
- [ ] **Docs & Runbooks:** Update runbooks (install, upgrade, rollback, restore, rotation, troubleshooting), architecture (ports, DNS, namespaces, trust boundaries), configuration/secret-path references, and operational alerts/ownership where changed.
- [ ] **Evidence & TODO Sync:** Record validation outputs, plan/diff summaries, scanner results, deployment revision, and rollback verification without exposing secrets; sync `TODO.md` accurately and log follow-up tasks for any approved exceptions.

---

## Mandatory Stop Conditions

Stop work on the affected task and log an entry in **Needs Input** (and in **Bugs to fix** when a defect caused it) whenever any of the following occurs. Do not run the affected step until answered; continue only with independent tasks that do not touch the same environment. **An exposed secret in Git, logs, rendered manifests, or command output halts the entire loop immediately until rotated.**

- the target account, cluster, namespace, host, or environment is ambiguous;
- a plan includes unexpected resource deletion/replacement, state loss, or irreversible migration;
- backup or rollback cannot be verified for a stateful or high-risk change;
- a secret is found in Git, logs, rendered manifests, plans, or command output;
- the change expands public exposure, cluster-admin/root access, wildcard IAM/RBAC, privileged containers, host mounts, or firewall access without explicit approval;
- validation, security scanning, policy checks, health checks, or SLO thresholds fail;
- live drift or concurrent changes make the reviewed plan stale;
- production access, approval, or maintenance-window requirements are missing.
