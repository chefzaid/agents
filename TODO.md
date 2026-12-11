# TODO

Sample backlog file to be copied into projects and adapted for project-specific features, then driven by the agentic loops in this repository.

## Bugs to fix

- [ ] Describe a bug found during development or testing, with steps to reproduce and evidence.
- [ ] Flaky checkout test: `checkout.spec.ts` fails about 1 in 5 runs on the payment step timeout. *(found by: Coding Agent)*

## Needs Input

Parts of tasks that cannot advance without the owner's decision or information. Park only the part needing input here so the rest of the task keeps moving. Answer under the item, and the next agent run applies the answer and removes the entry (along with its `waiting:` marker).

- [ ] **Staging environment:** Which staging URL and test account should end-to-end tests use? Options: (a) shared `staging.example.com` with dedicated test user, (b) ephemeral preview per branch. *(task: Big Feature › Deploy to staging; asked by: Infra Agent)*
  - Answer:

## Big Feature

- [x] Implement the new big feature with all its subcomponents and integrations.
- [ ] Write comprehensive unit and integration tests for the big feature. *(blocked: see Bugs to fix › flaky checkout test)*
- [ ] Deploy the big feature to staging and perform end-to-end testing. *(waiting: see Needs Input › Staging environment)*

## Another Feature

- [x] Implement another feature with its own set of requirements and dependencies.

## ...
