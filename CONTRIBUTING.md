# Contributing to Undercut (firstpass)

Thanks for helping. Undercut is a small, honest project — the bar for
contributions is: **make a claim or a behavior you can prove.**

## Code of conduct

Be respectful and constructive. That's the whole policy.

## How to contribute

1. **Open an issue first** for anything non-trivial — a bug, a feature, or a
   methodology change. Let's align before you write code.
2. **Branch → PR → squash-merge.** Work on a feature branch, open a PR against
   `main`, and keep it reviewable. We squash-merge.
3. **Reference the evidence.** If your change affects the routing policy, the
   evaluation methodology, or any claim the README/tests make, state what data
   or reasoning supports it.

## The two hard rules

- **No unearned trust signals.** Don't add ratings, "as seen in" rows,
  certification or "verified" badges, or compliance claims that aren't
  backed by a real artifact. This project's credibility is its raw published
  data; keep it honest. (The "routed with undercut" badge is a distribution
  mark that says where the work was routed, not a claim about quality, and
  it stays plain: no scores, checkmarks or benchmark numbers.)
- **Deterministic graders only.** The eval harness never uses an LLM to judge
  another LLM. Keep it that way.

## Running the harness

```sh
cd evals
node src/main.js --mock            # plumbing check, no API key, no spend
node src/main.js --verify-only     # confirm model slugs resolve (needs key)
node src/main.js --flagtest        # dispatcher flagging reliability
```

Mock mode needs no API key and is what the (manual-only) CI workflow runs. See `evals/README.md` for the
full methodology.

## What CI checks

When triggered manually, `.github/workflows/evals.yml` (job `mock-evals`).
Fast static checks run first, then the eval harness. Run all of these from
the repo root (except the `evals/` ones, noted below) before pushing so you
aren't surprised by a red check:

```sh
node scripts/check-plugin-version.js          # .claude-plugin/plugin.json version matches CHANGELOG.md
node scripts/validate-sitemap.js --check      # sitemap.xml matches site/*.html
node scripts/validate-jsonld.js --check       # <script type="application/ld+json"> blocks on site/*.html are valid
node scripts/generate-changelog-feed.js --check  # site/changelog.xml matches CHANGELOG.md
node scripts/spellcheck.js                    # site copy (site/*.html) against scripts/wordlist.txt
node scripts/sync-models-md.js --check        # skills/firstpass/models.md matches evals/src/config.js
node scripts/validate-og-images.js --check    # every companion page's og:image points at its own card
node scripts/build-api-data.js --check        # site/api/_lib/snapshot.js matches the files the public API serves
node scripts/validate-openapi.js --check      # site/openapi.json matches site/api/ handlers and their real responses
node scripts/validate-mcp.js --check          # MCP tools return data.js's data; server card + ai-catalog entry in sync
node --test 'site/api/**/*.test.js'           # public API + MCP handlers + lead.js
```

`build-api-data.js` also regenerates the snapshot when run without
`--check` — run it after editing any file the public API serves
(`site/clients.json`, `site/segments.json`, `site/pricing.md`,
`site/teams-availability.json`, `skills/firstpass/*.md`, `testing/`).
`validate-mcp.js --write` likewise regenerates the MCP tools' output
schemas and `site/.well-known/mcp/server-card.json` — run it after
changing `site/openapi.json` or the package version.

Four of these (`validate-sitemap.js`, `validate-jsonld.js`,
`generate-changelog-feed.js`, `sync-models-md.js`) also write/fix the file
in place when run *without* `--check` — handy if a check fails because you
touched `site/*.html`, `CHANGELOG.md`, or `evals/src/config.js` without
updating the generated file. `check-plugin-version.js` and `spellcheck.js`
have no auto-fix mode; fix the flagged file by hand (bump `plugin.json`,
or add a real word to `scripts/wordlist.txt` if the "typo" is a genuine
addition to the vocabulary).

### Link-preview images

Every companion page listed in `site/clients.json` has its own 1200x630
Open Graph card at `site/og/<slug>.png`; the non-companion utility pages
(`404`, `about`, `privacy`, `terms`, `accessibility`, `status`, `setup`,
`data`, `developers`, `brand`) and the home page share the default
`site/og-image.png`. After adding a client to `site/clients.json`,
regenerate the cards and point the new page's meta at its own:

```sh
python3 scripts/build-og-images.py   # needs cairosvg, pillow, and the two OFL brand faces
```

`validate-og-images.js` is pure node and reads the committed PNGs, so CI
does not need python — but it will fail if you add a companion page and
leave the copy-pasted default `og:image` in its `<head>`.

Then, from `evals/`:

```sh
node --test 'src/**/*.test.js'                # unit tests (policy.js, tasks.js)
node src/main.js --mock --seeds 1             # mock harness, all vendors/arms/suites
node src/main.js --mock --seeds 1 --policy probe  # policy parity (probe vs v1 vs latest sanity)
```

## Local development

### Eval harness

From `evals/`, everything below runs with no API key and no network access
(except the `gsm8k`/`humaneval` benchmarks, which fetch from HuggingFace):

```sh
cd evals
node src/main.js --mock --seeds 1                    # what CI runs (all vendors/arms/suites)
node src/main.js --mock --seeds 5 --suites mechanical # more seeds, one suite — faster iteration
node --test 'src/**/*.test.js'                        # unit tests (policy.js, tasks.js, runner.js, ...)
```

`--seeds N` re-runs each arm N times with the mock LLM and reports pass rate
across seeds; CI uses `--seeds 1` for speed, `evals/README.md`'s reproduce
steps use `--seeds 5` for the published numbers. See `evals/README.md` for
the full flag reference (`--vendors`, `--arms`, `--suites`, `--policy`,
`--benchmark`, `--compare`, ...).

**Adding a new eval suite category** (e.g. alongside the existing `code`,
`reasoning`, `mechanical`, `debug`, `refactor`, `security`): follow the
`mechanical.js` / `refactor.js` / `debug.js` pattern in `evals/src/suites/`.

1. Create `evals/src/suites/<name>.js` exporting an array of tasks built
   with `makeTask` from `../tasks.js`, each with a deterministic grader
   (`gradeJsonSubset` or `gradeExact` — never an LLM judge).
2. Import it in `evals/src/main.js` and add it to the `SUITES` map there
   (`{ ..., <name>: <name>Suite }`).
3. Add a row for it to the suite table in `evals/README.md`.
4. Run `node src/main.js --mock --seeds 1 --suites <name>` to sanity-check
   the new suite in isolation, then `node --test 'src/**/*.test.js'` and a
   full `node src/main.js --mock --seeds 1` before opening a PR.

A new suite category is a MINOR bump (see `AGENTS.md` → Versioning) and
needs a `CHANGELOG.md` entry.

### Site preview

`site/` is static HTML/JS with no build step — any local file server works:

```sh
cd site
python3 -m http.server 8000    # or: npx serve .
```

Then open `http://localhost:8000/`. This serves the pages exactly as
authored, but skips `site/vercel.json`'s headers/redirects and
`site/middleware.ts`'s markdown content-negotiation (`Accept: text/markdown`
and AI-crawler user agents get served `.md` alternates instead of HTML) —
those only run on Vercel. If you're touching either of those, verify with
`vercel dev` instead, or check the deployed preview from your PR.

## Relevant docs

- `README.md` — what it is, measured results
- `testing/README.md` — methodology + all evidence
- `RESULTS.md` — the evaluation write-up
- `skills/firstpass/` — the actual skill (SKILL.md + models.md)
- `evals/` — the benchmark harness
## GitHub Actions usage

CI (`evals.yml`) is manual-only (`workflow_dispatch`) to conserve the shared Actions budget. Run the checks above locally before pushing, batch pushes to a couple per day, and do not add workflows or preview deploys without written justification. See `CLAUDE.md`.
