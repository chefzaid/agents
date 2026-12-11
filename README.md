# Agents

Reusable Markdown operating loops for AI agents.

This repository keeps agent prompts and loops in plain text so they can be applied across projects, versioned, reviewed, and improved over time.

## Available Agents

| File                                 | Purpose                                                              |
| ------------------------------------ | -------------------------------------------------------------------- |
| [CODING_AGENT.md](CODING_AGENT.md)   | Continuous loop for feature work, bug fixes, and coding quality gates. |
| [TESTING_AGENT.md](TESTING_AGENT.md) | Continuous loop for live-browser UI testing and regression checks.   |
| [RELEASE_AGENT.md](RELEASE_AGENT.md) | Continuous loop for release preparation, gating, and validation.     |
| [INFRA_AGENT.md](INFRA_AGENT.md)     | Continuous loop for declarative infrastructure and safe rollouts.    |

## How To Use

1. Check out this repo in the workspace alongside the project you want to work on.
2. Copy [TODO.md](TODO.md) into your project and adapt it with your backlog. Keep its two coordination sections:
   - **Bugs to fix** — where every loop logs out-of-scope defects, test failures, or drift instead of widening its current task.
   - **Needs Input** — where loops park only decisions or prerequisites that require the owner (with options and an `Answer:` line). Fill in `Answer:` and the next run picks it up.
3. Point your AI agent at the loop you want to run, for example: *"Follow `agents/CODING_AGENT.md` on `my-app` until no eligible task remains."*
4. Review the agent's commits along with **Bugs to fix** and **Needs Input** between runs. The loops hand off through `TODO.md` (`TESTING_AGENT`, `RELEASE_AGENT`, and `INFRA_AGENT` log code defects rather than patching app code; `CODING_AGENT` fixes them).

## Authoring Guidelines

When adding or updating an agent file:

- Start with a clear title, goal, and concise ground rules (preflight, honest verification, scope boundaries).
- Keep loop steps sequential, unambiguous, and equipped with explicit stop/retry boundaries.
- Separate the main loop from recurring validation checklists.
- Keep checklists concrete, verifiable, and proportionate—avoid dogmatic rules or project-specific tool names unless the agent targets a single stack.
- Keep each agent file self-contained so it can be referenced directly on its own.

## License

This repository is released under the [MIT License](LICENSE).
