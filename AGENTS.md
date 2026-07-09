# AGENTS.md

## Repo Mission

Describe the documentation set, audience, and source-of-truth boundaries in one or two concrete sentences.

## Workflow

- Work on one issue per branch and PR.
- Use `harness.config.json` as the source of truth for docs commands, risk paths, and merge policy.
- Treat navigation, redirects, publishing config, generated docs, and source-of-truth policy pages as higher-risk changes.
- Prefer local `ci:pr` evidence over hosted CI status until the target repo has reliable hosted workflows.
- Do not add installers, hosted workflows, hook enforcement, MCP access, publishing automation, or worker spawning unless the issue explicitly requests it.

## Verification

- Run the configured markdown, link, spelling, or prose checks after docs edits.
- Run the configured site build command when navigation, links, generated content, or publishing config changes.
- Include exact command results, link/build evidence when available, risk notes, and rollback steps in the PR body.
