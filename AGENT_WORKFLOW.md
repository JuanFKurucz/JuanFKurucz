# Agent Workflow

This file defines the default issue-to-PR loop for repositories using the generic Harness Eng repo adapter.

## Preconditions

1. Select one ready issue.
2. Confirm every listed dependency is closed or explicitly marked as satisfied by the human operator.
3. Read the root `AGENTS.md`, any deeper `AGENTS.md` files for touched paths, and `harness.config.json`.
4. Check for an existing branch or PR for the same issue before creating new work.

## Branch

1. Start from the target default branch declared in `harness.config.json`.
2. Pull or fetch the latest default branch before editing.
3. Create one issue-scoped branch using the repository branch naming convention.
4. Keep unrelated untracked files, local experiments, and user changes out of the branch unless the issue explicitly includes them.

## Implementation

1. Implement the smallest change that satisfies the issue acceptance criteria.
2. Keep edits within the files implied by the issue, the repo adapter, and `harness.config.json`.
3. Prefer deterministic seed files, schemas, fixtures, and local scripts over one-off manual changes.
4. Do not widen merge policy, tool access, hosted automation, or agent autonomy unless the issue explicitly requests it.

## Verification

1. Run the local pre-commit hook or configured fast command before committing.
2. Run the PR verification command from `harness.config.json` before opening or updating a PR.
3. For shared config, schemas, templates, automation, or high-risk paths, run the broadest relevant local gate.
4. Treat hosted GitHub checks as supporting evidence until the target repo has reliable required workflows; local `ci:pr` evidence remains authoritative.
5. If a command is unavailable, record the exact command, failure mode, and substitute evidence.

## PR

1. Open exactly one PR for the issue.
2. Link the issue with a closing keyword.
3. Include exact commands and results, risk notes, review assumptions, and rollback steps.
4. Keep the PR branch current with the target default branch when requested by review, merge policy, or a detected conflict.

## Review And Merge

1. Resolve actionable review comments or document why they are out of scope.
2. Merge only when local gates, review state, issue linkage, and rollback evidence are documented.
3. Use the merge strategy declared by the repository policy or `harness.config.json`.
4. Do not rely on absent, skipped, or unavailable hosted workflows as the only merge evidence.

## After Merge

1. Mark the issue done when the PR merges.
2. Move the next unblocked issue to ready when its dependencies are satisfied.
3. Sync the local default branch before starting another issue.
4. Leave unrelated local or generated artifacts untouched.

## Scaling Patterns

These optional patterns come from a battle-tested reference repository. Adopt any that fit as the repo grows; none are required and none carry product-specific coupling.

- **Generated registry / barrel files.** When many parallel branches add modules that must be listed in a shared index (e.g. a `src/**/index` barrel), auto-generate that index from the filesystem and check it in CI (a `barrels:check` style step) instead of hand-editing it. This removes the top merge-conflict hotspot for parallel agents.
- **Tiered CI scripts.** Layer verification as named scripts — `ci:fast` (lint, format, typecheck, unit) ⊂ `ci:pr` (adds build plus integration/e2e) ⊂ `ci:full` / `ci:hosted` (adds the full hosted-parity gate). Tell agents which tier maps to which change type, and document where the local tier differs from the hosted tier so nothing is missed.
- **Three-layer merge gate.** (1) bypassable local hooks for fast feedback, (2) a programmatic gate that emits a commit-pinned GREEN/RED verdict, and (3) server-side branch protection. Distinguish an infra or never-ran job from a real red check so agents neither merge on a fake green nor block on infra noise.
- **WIP and lane caps.** Bound active PRs globally and per lane (for example: core/domain, data/content, UI/e2e, CI/process) so parallel work does not outrun review or collide on integration hotspots. Serialize edits to shared files such as `package.json`, root styles, and the top-level app entry.
- **Park-and-retry review handling.** A transient review-quota or bot error must never close a PR or spawn a fresh branch. Park the PR, retry on a backoff, and fall back to the local green gate plus available review as the signal. Encode this decision (and duplicate-PR detection) in a small, unit-tested function rather than prose.

## Boundaries

- This workflow does not grant permission to add installers, hosted workflows, hook enforcement, MCP access, release automation, or worker spawning.
- This workflow does not override repository-specific `AGENTS.md`, `harness.config.json`, explicit human instructions, or issue acceptance criteria.
