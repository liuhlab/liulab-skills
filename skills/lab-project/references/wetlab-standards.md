# Wet-lab documentation and judgement standards

Judgement rules for drafting and reviewing experimental project documentation. Deterministic
checks belong to `pixi run check` and `scripts/conformance.py` (offline HTML verification,
broken relative links, unrendered LaTeX or bare carets, micro sign `µ`, CJK-aware `GLOSSARY.md`
length and `_Avoid_` scanning, `<= 300 KB` image caps, `< 100 MB` site budget, `records/`
hygiene, and single-source LIMS slug agreement). Pass the standards below to authors and to
the `code-review` Standards subagent.

## 1. Never guess domain acronyms

Verify every lab shorthand, reagent code, and buffer abbreviation against primary records in
`records/` or `original_protocols/` and against `GLOSSARY.md` before spelling it out. A
two-letter buffer name in a bench notebook often collides with an unrelated stain, dye, or
clinical acronym; guessing corrupts a protocol silently.

- Record every verified abbreviation once in `GLOSSARY.md`.
- Add colliding or deprecated phrasings under `_Avoid_:` in `GLOSSARY.md` so
  `scripts/conformance.py` flags drift across pages.

## 2. Keep vendor candidates parallel until quotes arrive

In `prospective-design` and `hybrid` projects, treat all unquoted commercial candidates as
equal options. Never elevate one vendor over another in recommendations, hero summaries, or
SOP steps before lab testing or formal pricing settles the choice.

- Mark missing prices, pack sizes, and lead times explicitly as pending quote (`待询价` or
  `pending quote`).
- Separate vendor datasheet claims from in-house verified performance, naming the source for
  every claimed yield, purity, or binding metric.
- Avoid prescribing permanent commercial positive-control stocks or extra QC steps that were
  not agreed in Stage 2 grilling.

## 3. Mark unmeasured values explicitly; never fabricate numbers

Follow `lab-setup` defaults: record configuration, never hand-typed measurements or invented
ranges.

- Use explicit pending markers (`待实测` in Chinese/bilingual pages, or `TBD, pending
  measurement` in English pages) whenever a yield, concentration, recovery, or timing has not
  been measured in the lab yet.
- Never write hand-typed summary totals in prose (such as "39 references" or "3 source typos")
  that go stale when a table gains or loses a row. Omit fragile prose counts, or compute them
  from structured data in `docs/data/`.
- Cite the exact page, slide, batch, or DOI beside every quantitative threshold or historical
  measurement.

## 4. Separate future-oriented bench SOPs from blockers and archive

Keep the five-tab reader-intent boundary strict so a biologist at the bench reads only what
the next run needs:

- **`docs/protocols/` (Bench SOPs)**: strictly future-oriented instructions, reagent tables,
  and printable A4 cards for the next run. Strip past batch troubleshooting, historical error
  debates, and resolved detours out of step sequences.
- **`docs/issues/` (Active blockers and audit archive)**: track open blockers and unresolved
  deviations clearly at the top, and place historical batch audits and ruled-out false alarms
  in a separate archived section so solved issues never look active.
- **`docs/experiments/` (Runs and pilots)**: record batch runs, pilot plans, and
  `待实测` result templates tied to dates and lots.

## 5. Maintain single-source parameter tables

Never copy-paste reagent formulations, buffer recipes, incubation times, or QC gate thresholds
across overview, background, protocol, and roadmap pages. Duplicated tables drift on the first
parameter edit and introduce silent contradictions between pages.

- Store shared parameter tables once in `docs/data/` (YAML or CSV rendered into pages or SVGs)
  or in one canonical Markdown snippet included with `pymdownx.snippets` (`--8<--` paths
  relative to repo root, validated by `check_paths: true`).
- Link secondary pages back to the canonical table instead of restating numbers inline.

## 6. Record only real build-log prompts

When a project maintains a build log under `docs/logs/`, record only real user prompts (merged
per stage where helpful) and real session outcomes. Never fabricate synthetic prompts,
reconstructed questions, or idealized conversations to fill gaps in a build log.

## 7. Update closed decisions or add an ADR on spec drift

Stage 2 grilling tickets and `docs/adr/` entries record settled project decisions (validation
bars, formulation choices, inventory scope, or QC gates). If later authoring or bench results
require changing a settled decision:

1. Update the closed decision ticket with a comment noting the change and its evidence, or
   write a short ADR in `docs/adr/` (with `search: exclude: true`).
2. Update every affected canonical table and page in the same pull request.

Never override a settled decision silently in a prose edit.

## 8. Route prose skills strictly by document language

Match the repository's `docs/agents/writing.md` contract without exception:

| Document language | Skills to apply | Rule |
| --- | --- | --- |
| Chinese or bilingual (Chinese + English) | `unslop-zh` **alone** | Never stack `unslop` on Chinese or bilingual prose |
| English-only | `technical-writing` + `unslop` | Apply concise Diataxis structure, explicit units, and plain prose |

## Reviewer checklist for `code-review`

When reviewing an experimental project pull request, verify all seven checks beyond
`pixi run check`:

- Every lab abbreviation matches primary records and `GLOSSARY.md`.
- Unquoted vendors stay parallel and carry explicit pending-quote labels.
- Untested values carry `待实测` / pending-measurement markers, with zero invented numbers or
  stale hand-typed prose counts.
- `docs/protocols/` stays free of retrospective troubleshooting clutter.
- Shared parameters live in one canonical table or snippet with no cross-page contradictions.
- Any build log quotes only real prompts.
- Any change to a closed Stage 2 decision has a ticket update or an ADR.
