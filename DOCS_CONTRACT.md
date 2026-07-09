# Docs-Only Verification Contract

Target repositories using this adapter should provide the following local checks when available.

| Command | Purpose |
| --- | --- |
| `npm run lint:md` | Markdown style and structure checks. |
| `npm run check:links` | Internal and external link checks. |
| `npm run check:spelling` | Spelling, terminology, or prose checks. |
| `npm run build` | Static docs site build or preview generation. |
| `npm run ci:pr` | PR-level documentation verification. |

If the target repository uses a different toolchain, keep the same logical command names in `harness.config.json` and document the translated commands in the PR body.
