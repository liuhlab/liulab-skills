---
name: lab-project
description: >-
  Experimental project repo, wet-lab SOP, bench protocol, raw lab records,
  project documentation, offline docs, A4 PDF, or LIMS release: guide a Liu Lab
  retrospective audit, prospective design, or hybrid from Stage 0 init to
  Stage 5 deploy.
---

# lab-project

Guide a Liu Lab experimental project from repository bootstrap through bench SOP authoring,
offline verification, A4 PDF export, and private-repo LIMS release. Rely on `lab-setup`
defaults for the GitHub issue tracker, triage labels, root `GLOSSARY.md` and `docs/adr/`, and
draft-PR CI discipline, and on `hq-mode` for always-pause safety (wet-lab steps, making
private material public, editing user source documents).

## Reference pages

Open each page in full when its condition applies.

| Page | Open it |
| --- | --- |
| [references/stages-and-prompts.md](references/stages-and-prompts.md) | When running any stage, ingesting raw records, checking SVGs or PDFs, or deploying |
| [references/wetlab-standards.md](references/wetlab-standards.md) | Before drafting or reviewing any wet-lab page, SOP, parameter table, or build log |

Core wet-lab rules (full rules in `references/wetlab-standards.md`): never guess acronyms,
keep unquoted vendors parallel with `待询价` (pending quote), mark untested numbers `待实测`
(pending measurement), and keep future-oriented bench SOPs separate from active blockers and
history.

## Project archetypes

Choose the starting archetype from what exists in `records/` and `original_protocols/`:

- **`retrospective-audit`**: local raw records (notebooks, slide decks, gel or QC images)
  exist and need primary-source parsing and error auditing against reference protocols before
  unified bench SOPs are written.
- **`prospective-design`**: no local wet-lab records exist yet; start from literature,
  published formulations, and vendor-neutral candidate comparisons.
- **`hybrid`**: combines existing records with new design work, or transitions a
  `prospective-design` repo once first bench data arrive in `records/`. Add ingestion and
  experiment logs alongside existing design baselines rather than rewriting prior history.

## Six-stage lifecycle

Hand off each stage to the skill that owns its mechanics rather than repeating its rules:

| Stage | Goal | Handoff and key outputs |
| --- | --- | --- |
| **0. Repo init** | Turn a fresh `liulab-project-template` copy into `liuhlab/project-*` | If `scripts/init_repo.py` exists, run template-local `init-repo` (`--slug` defaulting to repo name minus `project-`, `--title`, `--description`, `--lang zh` default or `--lang en`) before touching placeholders by hand; complete its four-step post-init checklist |
| **1. Map and research** | Plan the project and ingest primary sources | Run `/wayfinder` (with a Scope override when docs delivery shares the map). Fan out `research` by archetype, save lasting reports in `docs/research/` on `main` (`search: exclude: true`), inventory `records/README.md`, and start `GLOSSARY.md` via `domain-modeling` |
| **2. Wave grilling** | Settle scientific, QC, and site-layout decisions | Run wave grilling via `grilling` or `grill-with-docs` and `domain-modeling` to filter false alarms, lock the validation bar and five-tab layout, and close decision issues |
| **3. Author and review** | Write pages, figures, and runnable deliverables | Run `/implement-spec` in parallel worktrees with disjoint file ownership. Route Chinese or bilingual prose to `unslop-zh` **alone** (never stack `unslop`); route English-only prose to `technical-writing` plus `unslop`. Run `code-review` (Standards + Spec) and `pixi run check` |
| **4. Visual and PDF check** | Verify offline layout, diagrams, and printable sheets | Check desktop light and dark views plus offline SVGs (`hq-mode` `docs-page` rules). Export A4 PDFs into gitignored `site/pdf/` via `pixi run pdf` and inspect rendered pages |
| **5. Deploy and close** | Publish to LIMS and clean up the workspace | Verify clean `main` with `pixi run check`, run `pixi run deploy`, confirm the LIMS release, and close worktrees, branches, and subagents via `hq-mode` `close-the-session` |

## Directory lanes

Match the `liulab-project-template` layout verbatim:

- `original_protocols/`: tracked read-only reference protocols and manuals; never edit in place.
- `records/`: gitignored raw inputs (`records/*` ignored) paired with a tracked `records/README.md`
  inventory.
- `docs/`: five-tab offline Zensical site (`index.md`, `background/`, future-oriented bench
  SOPs in `protocols/`, `experiments/`, and `issues/` + `logs/`). Keep `docs/agents/`,
  `docs/adr/`, and `docs/research/` on `main` with `search: exclude: true`, omitted from
  `mkdocs.yml` `nav:` and LIMS tarballs.
- `scripts/`: repository and site tooling only.
- Executable scientific deliverables: create one domain-named top-level directory on demand
  (for example `opentrons/` or `analysis/`, never a third `*protocols*` folder at repo root)
  and verify it with `pytest` under `tests/`.

## Private-repo LIMS publishing

- Keep `main` source-only: `site/` and `site/pdf/` stay untracked and gitignored.
- Never enable GitHub Pages on private repos (GitHub Free returns HTTP 422).
- Prefer org-level `LIMS_SITE_URL` and publish-only (`仅发布`) `LIMS_PUBLISH_TOKEN` secrets
  scoped to private repos; never add an empty repo-level secret that shadows an org secret.
- On clean `main`, `pixi run deploy` builds `site/` and configured PDFs, then fast-forward
  pushes `gh-pages` with a `Source-Commit` trailer.
- `.github/workflows/publish-lims.yml` packages `gh-pages` (excluding `.git`, `.github`,
  `agents`, `adr`, `research`, and `.DS_Store`) and uploads to
  `<LIMS_SITE_URL>/api/v1/projects/<slug>/releases` using `LIMS_PUBLISH_TOKEN`.
- Omit `--direct` in normal deploys so releases never upload twice:
  `scripts/deploy_gh_pages.py` always pushes `gh-pages` first (triggering `publish-lims.yml`),
  and `--direct` adds a local upload on top. Use `--direct` only when Actions is disabled or a
  no-op, or run `python3 scripts/publish_lims.py --source site` to upload locally without
  pushing `gh-pages`.
