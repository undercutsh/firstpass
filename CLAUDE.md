# CLAUDE.md

## Git attribution

Never add attribution lines to commit messages or pull request descriptions: no `Co-Authored-By: Claude ...`,
no `Claude-Session: ...` trailer, and no "Generated with Claude Code" footer or session link. Write commit
messages and PR bodies as plain text with no AI attribution.

## GitHub Actions budget (hard rule)

Actions minutes are a shared, capped budget. Keep usage at the minimum.

- No new workflow, and no new trigger on an existing one, without a written justification in the PR. Default answer is no.
- Workflows here are `workflow_dispatch` only. Never add `push`, `pull_request`, `schedule` or deploy-preview triggers.
- No preview deploys. Cloud hosts (Vercel, Cloudflare etc.) build and deploy on their own side, not through Actions.
- Run checks locally before pushing (the checks listed in CONTRIBUTING.md, e.g. `node scripts/validate-sitemap.js --check` and `node --test 'scripts/**/*.test.js'`). Trigger CI manually only before a release or when something looks risky.
- Batch work: push a couple of times a day at most, not per small change. Squash related changes into one push and one PR.
- Any workflow that does exist needs `concurrency` with `cancel-in-progress`, `timeout-minutes`, and path filters where triggers exist.

### Checklist before adding or changing a workflow
1. Can it run locally or on the host side instead?
2. Is it manual-only?
3. Does it have a timeout and cancel-in-progress?
4. Is the justification written in the PR?
