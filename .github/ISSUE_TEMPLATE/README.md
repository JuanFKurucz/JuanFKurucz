# Issue Templates

This directory contains generic GitHub issue forms for repositories that install the Harness Eng repo adapter.

- `task.yml`: scoped implementation or maintenance work.
- `bug.yml`: reproducible defects or regressions.
- `feature.yml`: new or expanded product behavior.
- `docs.yml`: documentation changes, corrections, or gaps.
- `config.yml`: issue-template configuration.

Every task, bug, feature, and docs form captures a consistent core so an agent can pick up work without extra context: `Summary`, `Acceptance criteria`, `Verification and test plan`, `Risk`, `Area / domain` (routing against the repo `domain:*` labels), and `Agent suitability` (whether an `agent:worker` can implement it autonomously). Each form also links back to `AGENT_WORKFLOW.md` and the harness operating model.

Target repositories may narrow labels, wording, risk options, or required fields after installation. Keep forms deterministic and aligned with `AGENTS.md`, `AGENT_WORKFLOW.md`, and `harness.config.json`.
