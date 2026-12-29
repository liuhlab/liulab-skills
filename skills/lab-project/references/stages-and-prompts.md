# Stages and prompt templates

Operational guide for Stages 0 through 5 of a Liu Lab experimental project repository created
from `liulab-project-template`. Follow `SKILL.md` for archetype routing and directory lanes,
and `wetlab-standards.md` for wet-lab judgement rules.

## Stage 0: Repository initialization

Create a private `liuhlab/project-*` repository from `liulab-project-template` and clone it
locally. When `scripts/init_repo.py` is present, invoke template-local `init-repo` before
editing any placeholder by hand.

### Stage 0 prompt template

```text
Initialize this fresh copy of liulab-project-template with init-repo:
- --slug: <slug> (defaults to repo name minus project-, immutable in LIMS)
- --title: "<Project Title>"
- --description: "<One-line experimental goal and deliverable>"
- --lang: <zh|en> (default zh)
Run --plan first, ask before passing --force on any CHANGED file, then run `pixi run check`.
```

Complete the four-step post-init checklist returned by `init_repo.py`:

1. Clone lab labels with `gh label clone liuhlab/liulab-project-template --force --repo <owner>/<repo>`.
2. Register the immutable `<slug>` in LIMS (`/projects/new/` or
   `python manage.py register_project <slug> --name "<title>"` in `liulab-lims`) before the
   first publish.
3. Prefer organization-level `LIMS_SITE_URL` and shared publish-only (`仅发布`)
   `LIMS_PUBLISH_TOKEN` secrets (scoped to private repos) so new `project-*` repos inherit
   working credentials without per-repo copying. Do not create an empty repo-level secret that
   shadows an org secret. When setting a secret via CLI (`gh secret set`), verify non-empty
   single-line input (no embedded newlines) and avoid blank interactive submissions. Leave
   GitHub Pages disabled on private repositories.
4. Confirm `pixi run check` passes before opening Stage 1.

## Stage 1: Wayfinder map, raw-record ingestion, and research

### Stage 1 prompt template

```text
/wayfinder Create a wayfinder:map for <project>.
Archetype: <retrospective-audit | prospective-design | hybrid>.
Validation bar: <measurable experimental acceptance criteria>.
Deliverables: <parsed records or literature baseline, audit/comparison, validation roadmap, concise bench SOPs>.
Out of scope: <items deferred to later runs>.
Notes: include a Scope override so documentation delivery stays inside this map, keep
original_protocols/ and records/ read-only, and persist lasting research notes in
docs/research/ on main.
```

### Archetype research fan-out

Split Stage 1 into 3 to 4 parallel `research` subagents, sizing each to one focused session:

- **`retrospective-audit`**: split large scanned lab notebooks into roughly 40-page PDF chunks
  per subagent, assign one subagent to unpack PPTX slide text and embedded media, and run a
  parallel benchmark of reference protocols in `original_protocols/` or primary literature.
- **`prospective-design`**: run parallel tracks for raw-material and vendor candidates,
  published preparation protocols and formulation parameters, and primary-literature mechanism
  or QC physics.
- **`hybrid`**: combine relevant tracks above. When a `prospective-design` project later
  receives first wet-lab data in `records/`, add raw-record ingestion and experiment-log tracks
  beside the existing design baselines.

### Chunked raw-record ingestion rules

- **Never modify source files.** Keep `original_protocols/` and `records/` strictly read-only.
- **Keep `records/README.md` complete.** List every file in `records/` with size, date or
  provenance, parsed page or slide ranges, skipped non-project slide or page ranges (so later
  sessions never re-read unrelated material), and any unarchived external attachments.
- **Check the manifest before importing libraries.** Inspect `pyproject.toml` before writing a
  helper script that imports third-party Python packages; prefer Python stdlib or existing
  scripts under `scripts/` so ingestion never crashes on missing dependencies.
- **Compress figures once.** Extract needed figures from decks or notebooks and compress each
  image to `<= 300 KB` before saving under `docs/assets/`.

### Research persistence on `main`

Save lasting research reports under `docs/research/<topic>.md` on `main` with
`search: exclude: true` frontmatter and exact page, slide, or DOI citations. Do not leave
reports cited by project docs only on throwaway `research/*` branches, because branch deletion
breaks provenance links. Seed initial domain terms in `GLOSSARY.md` via `domain-modeling`.

## Stage 2: Wave-based human-in-the-loop grilling

### Stage 2 prompt template

```text
/wayfinder <map-issue> grill in waves.
Synthesize Stage 1 research first and rule out false alarms before asking me.
Group unsettled decisions into 2 to 3 waves (validation bar, SOP notation, QC and scale-up,
five-tab site information architecture) using grilling and domain-modeling.
```

Close each `wayfinder:grilling` ticket with concrete resolution comments, record canonical
terms and `_Avoid_` collision rules in `GLOSSARY.md`, and break the settled decisions into
disjoint implementation tickets.

## Stage 3: Parallel authoring and two-axis review

### Stage 3 prompt template

```text
/implement-spec Run tickets in parallel worktrees with disjoint file ownership.
Follow docs/agents/writing.md and wetlab-standards.md: load unslop-zh alone for Chinese or
bilingual pages, or technical-writing plus unslop for English-only pages.
Run `pixi run check` per lane, then run `code-review` (Standards + Spec) on the full diff
before merging.
```

- **Disjoint ownership**: split tickets by clear file lanes (for example, records/audit/figures
  in one worktree and future-oriented bench SOPs in another).
- **Testing split**: verify Markdown lanes with `pixi run check`; apply `tdd` and `pytest`
  tests under `tests/` to repo scripts, calculators, and runnable deliverables (such as
  `opentrons/` or `analysis/`).
- **Review loop**: point the `code-review` Standards subagent at `docs/agents/writing.md` and
  `references/wetlab-standards.md`, then land one targeted fix commit before merging.

## Stage 4: Visual, SVG, and A4 PDF verification

### Stage 4 prompt template

```text
Run a short visual and print verification pass before deploy:
1. Inspect the built offline site at 1280 px width in both light and dark modes.
2. Check every offline SVG diagram for theme contrast and an 11 px minimum text floor.
3. Export A4 PDFs with `pixi run pdf` and visually inspect the rendered pages.
```

- **Offline diagrams**: render complex timelines, roadmaps, and workflows as theme-aware
  offline SVGs (following `hq-mode` `docs-page` rules) rather than CDN Mermaid or ASCII text
  boxes. Never downgrade a planned diagram silently.
- **Config-driven A4 PDFs**: declare `{ html = "...", query = "?print=full", output = "..." }`
  entries under `[tool.liulab.project].pdf_targets` in `pyproject.toml`, then run
  `pixi run pdf`. PDFs write to gitignored `site/pdf/` so `main` stays free of binary PDFs.
- **No-target default**: when `pdf_targets` is empty, `pixi run pdf` exits cleanly without
  probing Chrome.

## Stage 5: Guarded deploy and session closeout

### Stage 5 prompt template

```text
On a clean main branch, run `pixi run check`, then run `pixi run deploy` to build site/ and
configured PDFs and push gh-pages. Verify publish-lims.yml uploads the release to
`<LIMS_SITE_URL>/api/v1/projects/<slug>/releases`, then close out worktrees, branches, and
subagents via hq-mode close-the-session.
```

- **Clean-tree and branch guards**: `scripts/deploy_gh_pages.py` refuses dirty trees and
  non-`main` branches unless `--allow-dirty` or `--allow-branch` is passed explicitly, and
  skips commits when the built site diff is empty.
- **Avoid double-uploads and handle local uploads**: follow `SKILL.md` for the private-repo
  publishing invariants. Omit `--direct` during normal deploys because
  `scripts/deploy_gh_pages.py` always pushes `gh-pages` first (triggering `publish-lims.yml`),
  and `--direct` adds a local upload on top. Pass `--direct` only when Actions is disabled or a
  no-op; to upload locally without pushing `gh-pages` or triggering Actions, run
  `python3 scripts/publish_lims.py --source site` directly. Partial credentials (only one of
  `LIMS_SITE_URL` or `LIMS_PUBLISH_TOKEN` set) fail with exit code 1.
