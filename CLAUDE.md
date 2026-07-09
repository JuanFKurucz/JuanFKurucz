# CLAUDE.md

Claude Code auto-loads this file. This repository's agent instructions live in
[`AGENTS.md`](AGENTS.md) — read it as the primary contract. Workflow, WIP, and
verification rules live in [`AGENT_WORKFLOW.md`](AGENT_WORKFLOW.md) when present.

- Commands, risk paths, and merge policy: `harness.config.json`.
- Machine-wide disk and environment conventions (keep repositories, caches,
  build output, tool data, and git worktrees off the OS drive): the global
  `~/.claude/CLAUDE.md` and the harness `DEV_ENVIRONMENT.md`.

Do not duplicate `AGENTS.md` guidance here. Keep this file a thin pointer so the
Claude Code and Codex entrypoints cannot drift out of sync.
