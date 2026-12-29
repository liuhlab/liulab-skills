# lab-project: from raw bench notes to an offline project site

The skill loads on its own when you start an experimental project repo, organize raw lab
records, write bench SOPs, build an offline project site, export printable A4 protocols, or
publish a release to LIMS. You can also call it directly:

```text
/lab-project Organize our raw lab records and build an offline SOP site.
```

## Three project paths

Every lab project starts on one of three paths, based on what files you already have:

| Path | What you start with | What happens first |
| --- | --- | --- |
| Retrospective audit | Scanned notebooks, slide decks, or bench images in `records/` | Parse raw files in chunks, check past errors, then write clean SOPs |
| Prospective design | No local bench data yet | Review papers, published recipes, and vendor options in parallel |
| Hybrid | Both, or a design project once bench data arrive | Add new record logs beside existing design pages without erasing history |

## The six stages, in order

0. **Start the repo.** Copy `liulab-project-template` into a private repo and run `init-repo`.
   Four short answers set the LIMS slug, title, goal, and language (`zh` or `en`).
1. **Map and research.** Build a Wayfinder map and split the reading across parallel agents.
   Large PDFs are read in 40-page chunks. Slide decks and skipped pages are listed in
   `records/README.md`. Lasting notes stay in `docs/research/` on `main`.
2. **Grill in waves.** Filter out false alarms first. Then settle the validation bar, shared
   terms in `GLOSSARY.md`, and site layout across two or three short rounds.
3. **Write and review.** Author pages in parallel lanes with clear file ownership. Chinese or
   bilingual pages use `unslop-zh` alone. English-only pages use `technical-writing` and
   `unslop`. A two-part review checks standards and scope before merge.
4. **Check layout and A4 PDFs.** View the offline site in light and dark mode at desktop width,
   check every SVG diagram, and run `pixi run pdf` to inspect printed A4 sheets.
5. **Deploy to LIMS.** Run `pixi run check` on a clean `main` branch, then run
   `pixi run deploy`. Clean up open worktrees, branches, and helper agents when done.

## Where files live

Each folder has one job so bench SOPs stay clean and raw files never bloat git:

| Folder | What belongs there |
| --- | --- |
| `original_protocols/` | Tracked reference protocols and vendor manuals. Never edit them in place. |
| `records/` | Raw PDFs, slide decks, and images (gitignored). Only `records/README.md` is tracked. |
| `docs/` | The five-tab offline site: Overview, Background, Protocols, Experiments, Issues and Logs. |
| `scripts/` | Repo build, check, PDF, and deploy scripts only. |
| Domain folder (optional) | Runnable lab code when needed, such as `opentrons/` or `analysis/`, tested under `tests/`. |

Internal notes in `docs/agents/`, `docs/adr/`, and `docs/research/` stay on `main` with
search turned off. They never appear in site menus or LIMS bundles.

## Rules for wet-lab pages

- **Never guess short names.** Check every buffer or reagent code against raw records and
  `GLOSSARY.md` before spelling it out.
- **Keep unquoted vendors equal.** Do not pick a winner before quotes or tests arrive. Mark
  missing prices and pack sizes as pending quote.
- **Mark untested numbers.** Write `待实测` (or pending measurement) instead of guessing a
  yield or time. Avoid hand-typed totals in prose that go stale when a table changes.
- **Keep bench SOPs clean.** Put next-run steps in `docs/protocols/`. Move open blockers and
  past error audits to `docs/issues/`.
- **Store shared tables in one place.** Keep shared recipes and thresholds in `docs/data/` or
  one included snippet instead of copying them across pages.
- **Track decision changes.** If a settled choice changes later, update the closed decision
  ticket or add a short ADR under `docs/adr/`.

## Publishing a private site to LIMS

Keep `main` source-only. Built HTML (`site/`) and exported PDFs (`site/pdf/`) stay gitignored
and never land on `main`. Do not turn on GitHub Pages for a private repo, because GitHub Free
rejects it.

Set `LIMS_SITE_URL` and a shared publish-only `LIMS_PUBLISH_TOKEN` once as org-level secrets
for private repos. New project repos then inherit working upload secrets with no per-repo
copying. Never add an empty repo secret, because it hides the org secret from Actions.

When `main` is clean and `pixi run check` passes, `pixi run deploy` builds the site and any
configured A4 PDFs, then pushes `gh-pages` with a `Source-Commit` trailer. GitHub Actions runs
`publish-lims.yml` and uploads the bundle to `<LIMS_SITE_URL>/api/v1/projects/<slug>/releases`
using `LIMS_PUBLISH_TOKEN`. Omit `--direct` in normal deploys so a run does not upload twice:
`scripts/deploy_gh_pages.py` always pushes `gh-pages` first, and `--direct` adds a local upload
on top. Use `--direct` only when Actions is disabled or a no-op. To upload from your machine
without pushing `gh-pages` or triggering Actions, run `python3 scripts/publish_lims.py --source site`.
