# Changelog

Versions track `version` in `.claude-plugin/plugin.json`. Bump the version
and add an entry here in the same commit. Versioning is CalVer
`YYYY.M.PATCH` (month unpadded; patch counts releases within the month) —
adopted at `2026.7.0`; earlier `0.x` releases predate the switch.

## 2027.1.0 — 2027-01-01

### Changed

- `code-review` now tells the Standards reviewer to scan added comment lines against the
  repo's comment rules. In one lab PR, two ticket branches added a byte-count comment that
  broke the repo's rule against measurements in comments, and local review missed it.
- `implement-spec` now reuses the main checkout's `.pixi/envs/default/bin` on `PATH` in a
  Pixi editable-install repo when the worktree's `pyproject.toml` and `pixi.lock` match the
  main checkout's installed environment. Each ticket subagent sets `PYTHONPATH` to the
  worktree's `src` and `tests` and checks the package's `__file__`, while
  `pixi run --locked check` runs when dependencies differ and on the integration branch. In
  one lab spec run, four short-lived ticket worktrees each unpacked and deleted a full
  `.pixi/` tree.

## 2026.12.3 — 2026-12-31

### Added

- `lab-hpc` now includes `references/ircbc-gpu.md` and a three-cluster routing table covering
  `arc`, CPU `ircbc`, and `IRCBC-GPU` (PlatforMAX 5x H20 managed Docker pools, Harbor image
  delivery via `ircbc-transfer`, cgroup limits, and ARC sync routing).
- `lab-containers` and `lab-jupyter` now carry short scope pointers directing `IRCBC-GPU`
  Docker and built-in JupyterLab workflows to `lab-hpc`.
- `templates/personal.md` adds an optional alias-only `IRCBC-GPU` section with no raw IP
  addresses or credentials.

## 2026.12.2 — 2026-12-29

### Changed

- `lab-project` now recommends org-level `LIMS_SITE_URL` and publish-only
  `LIMS_PUBLISH_TOKEN` secrets for private repos. The Stage 0 checklist also warns against
  empty repo secrets that hide org secrets, checks for non-empty single-line `gh secret set`
  input, and notes the `register_project` command in `liulab-lims`.

## 2026.12.1 — 2026-12-29

### Fixed

- `lab-project` now lists its four core wet-lab rules on the main skill page so an agent sees
  them even before opening `references/wetlab-standards.md`.
- The three `lab-project` eval cases now grant read-only `Read` tool access so headless runs
  can open `references/stages-and-prompts.md` and `references/wetlab-standards.md`.

## 2026.12.0 — 2026-12-29

### Added

- `lab-project`, a skill that loads when you work on a Liu Lab experimental project repo,
  a wet-lab bench protocol, raw lab records, an offline project site, or a LIMS release.
  It guides a repo made from `liulab-project-template` through six stages: repo init,
  planning and research, wave grilling, writing and review, visual and A4 PDF checks, and
  guarded deploy.
- Two reference pages behind `lab-project`. `stages-and-prompts.md` holds prompt templates
  for each stage, rules for chunked raw-record reading, and deploy checks.
  `wetlab-standards.md` holds wet-lab review rules: verify lab abbreviations against primary
  records, keep unquoted vendors side by side, mark untested values as pending, keep bench
  SOPs clear of past troubleshooting, and route Chinese or bilingual prose to `unslop-zh`
  alone.
- A companion guide at `docs/skills/lab-project.md`, added to the docs site and `README.md`.
- Three eval cases (`lab-project-trigger`, `lab-project-standards`, and
  `lab-project-publish`) with synthetic fixtures that check routing, wet-lab rules, and
  private-repo LIMS deploy rules.

### Changed

- `hq-mode` now routes experimental project repos, wet-lab bench docs, raw lab records, and
  LIMS site releases to `lab-project`.

## 2026.11.22 — 2026-11-24

### Changed

- `to-spec` and `to-tickets` no longer ask for a multi-day soak run as a follow-up ticket.
  Only waiting closed such a ticket, so it sat open with nothing to do, and it checked
  nothing that a run on real inputs had not already checked. In one lab repo, one feature
  got two of them, and both were closed as not planned. `to-tickets` now keeps a follow-up
  that a check's result settles, such as choosing a default from the cost the check
  measured, in that check's ticket.

## 2026.11.21 — 2026-11-22

### Fixed

- `hq-mode`, docs-page playbook: the example stylesheet now sets the light diagram colours
  for the whole page too. A site with no colour palette never says which theme it shows, so
  the old example left its shapes black or without an outline there. The site setup now says to check
  for each of the three pieces and add only the missing ones. A repo made from the lab
  template already has all three, so its first diagram adds only its own colours, and reuses
  a colour the stylesheet already defines.

## 2026.11.20 — 2026-11-20

### Changed

- `hq-mode`, docs-page playbook: a diagram's format now follows its job. A small
  one-direction flow of up to about 8 nodes stays Mermaid. An overview, a flow with several
  lanes, a state machine with notes, or a diagram whose colours or places mean something is
  drawn by hand in SVG. Each SVG is its own file in the docs folder, pulled into the page
  when the site builds, and coloured by the site's light and dark themes. The playbook lists
  the drawing rules and the site setup a repo adds with its first SVG diagram. An SVG
  diagram already drawn for another page is reused with the site's colours, unless the site
  needs a different shape.
- `hq-mode`, docs-page playbook: the check now measures text: on the built page, in a
  1280 px window and in both themes, each diagram's smallest text is 11 px or more. A
  diagram that fails changes its format or layout and keeps all of its content.

## 2026.11.19 — 2026-11-18

### Fixed

- `hq-mode`: the rule for a user's correction no longer reads as if all memory must go. A
  correction goes into memory only when it is a personal preference; memory still keeps facts
  about the machine and context on current work.

## 2026.11.18 — 2026-11-18

Agents now clean up their worktrees as each one lands, not only at the end of a session. One
session ended three minutes after it made six worktrees in `~/src`, and they stayed for nearly
two days. A spec still in progress held nine merged worktrees, 14 GB in all.

### Added

- `hq-mode`: `scripts/stale-worktrees.sh` finds what agent sessions left in the folder that
  holds your clones. That covers worktrees whose work has landed, empty folders, and processes
  that still run from a folder that is gone. With `--remove` it removes only the worktrees
  that hold no work and have sat for a day, and their branches. It never stops a process.

### Changed

- `hq-mode`: a worker's worktree goes in the same step that merges its branch, closes its pull
  request or posts its triage. A worktree for another repo goes under that repo's
  `.claude/worktrees/`, not beside the clone. A subagent's final report lists the processes
  it left running.
- `hq-mode`, closing a session: run the sweep, so a session that died before its own close
  leaves nothing behind.
- `implement-spec`: the merger removes each ticket's worktree and branch once its merge
  lands, instead of waiting for the whole spec.

## 2026.11.16 — 2026-11-17

Lessons from the retro of the lab's data-store runs: heavy jobs, whole-store passes and
server work.

### Changed

- `hq-mode`: a user's correction goes where every session reads it. A lab-wide rule goes
  into the skill that owns it, or into an issue on this repo when the session works in
  another repo; a repo rule goes into that repo's `AGENTS.md`. Memory keeps only a personal
  preference.
- `hq-mode`, delegation: the main session owns every wait on a cluster job, with one watcher
  per job; a subagent never waits on one. A subagent's final report lists every file and
  folder it made on each host, and closing the session deletes them and stops finished
  subagents and shells. When landing tickets, workers run only their own checks and the full
  gate runs at each merge, one at a time. A peer session never pauses work the user approved
  in another session.
- Checks, copies, rebuilds and scans are sized to what changed, not to the store. A pass over
  the whole store, a full copy or mirror, or an extra full build needs the user's yes with
  its cost stated, and spec or ticket text is not that yes (`hq-mode`'s verification page
  and cluster-run playbook). In a pilot, a step that dominates the time is questioned before
  it is made faster.
- `to-spec` and `to-tickets`: every acceptance check states its expected cost, a whole-store
  check is marked as needing the user's yes, and a multi-day soak run is a follow-up ticket
  that blocks nothing.
- `lab-hpc`, arc: call `pixi` by its full path, since a login shell does not find it;
  `/scratch` holds the lab's data and is a shared pool that fills; `cpu_batch` takes at most
  144 CPUs per job on one node, under a 288-CPU cap the lab group shares, which
  `sbatch --test-only` ignores; asking `zhoulab_gpu_priority` for more than 4 GB per CPU
  raises the CPU count; the cluster runs on Pacific time; and MaxRSS counts page cache.
  `check-hpc-config.sh --live --node <alias>` checks that pixi runs on the held node.
- `lab-hpc`'s preflight warns when auto-update is off for the lab marketplace or the
  installed lab plugin is older than the marketplace copy, so a machine left on old rules
  says so. `/lab-setup --dry-run` reports the same as a new `stale` status. The check reads
  local files only and never changes the preflight's exit code.
- `hq-mode`: a new page for a job that outlives the session, linked from the cluster-run
  playbook. Read the log of each unattended step's first run, set every variable a job needs
  in its script, stop cleanly below a free-space floor, keep the Mac awake on a headless
  night, fetch a large file once, and tell the user which jobs keep running unwatched. The
  lab sets up no failure alert: once the session ends, watching the job is the user's.
- `lab-hpc`: find the node you hold with one read-only `squeue --me` on the login node, a
  third allowed use of it, and never by sweeping node aliases. `personal.md` records the
  standing job's name, not its node. New pages give one way to start a process detached
  over ssh, stop it by its process group (never `pkill -f`), send a script instead of
  nested quotes, handle the Mac shell's missing `timeout` and `rm -i`, and hold the tunnel
  for a tool's browser login on a node.
- `watch-job.sh`: `-r` returns once the job runs and names its node; growth checks need `-g`,
  so a log that goes quiet no longer ends the watch; an ssh failure (exit 4) is now told
  apart from a job no Slurm command knows (exit 5).
- Each new `lab-hpc` fact sits on one page, the others point to it, and the new pages give
  guidance and a command for a live value rather than counts and timings from past runs.
- `docs/agents/writing.md`: on a page at its word cap, make room by cutting repetition or
  moving a section out, never by weakening a rule nobody asked to change.

## 2026.11.15 — 2026-11-17

### Fixed

- The deck preflight test no longer times out on a fresh machine. It runs `fc-list` against a
  fontconfig file of its own that names one empty font folder, so it neither scans the
  machine's fonts nor builds a cold font cache.
- The deck render tests draw their pictures at 160 px instead of 1,600 px, so each stays
  well under the 2 s limit on a slow machine. `lab-deck` itself still renders at 1,600 px.
- `tests/README.md` records both rules: give a test that reads fontconfig a config of its
  own, and judge the time limits on a machine where `main`'s own warm suite passes.

## 2026.11.14 — 2026-11-17

### Fixed

- The lab defaults say to mark a draft pull request ready only once GitHub shows the last
  push as its head. Marked sooner, the ready run tests the commit before the push, and the
  push's own run was skipped as a draft, so the head commit goes untested.

## 2026.11.13 — 2026-11-17

### Changed

- The upstream-sync tests start far fewer processes, so each stays under the 2 s limit on an
  Intel Mac. The sync now runs inside the test's process, the fixtures need fewer
  git calls per commit and none to start a repo, and on a Mac they call git past the Xcode
  launcher.
- `scripts/upstream_sync.py` reads every git object of a repo through one `git cat-file
  --batch` process instead of one process per object, so the monthly sync starts fewer
  processes too. Its output is unchanged.
- The test that runs `tests/eval.sh` with a login in the environment is now two tests, one
  per login variable, each running it once.
- `tests/README.md` records where the time limits hold: on a warm 4-core Intel machine,
  with GitHub's `macos-15-intel` runner as the benchmark, and not on the first run on a new
  machine.

## 2026.11.12 — 2026-11-17

### Fixed

- On an Intel Mac, `pixi run test` now starts one test worker per physical core, not one per
  logical CPU. With hyperthreading, two workers shared each core, every test ran at about half
  speed, and tests near 1 s went over the 2 s limit. The Intel Mac test environment now
  includes `psutil`, which pytest-xdist needs to count physical cores. Apple Silicon Macs,
  Linux and CI start the same number of workers as before.

## 2026.11.11 — 2026-11-16

### Changed

- This repo's own tests now keep the lab's time limits: 2 s for each test and 45 s for the
  whole run. A slower test is marked `slow` and runs only with `pixi run test-slow`. `pixi run
  check` now runs the tests after the other checks rather than beside them, so a busy machine
  does not push a test over its limit. The whole-run limit works with the tests spread over
  every core, and it times the tests only: a run in which a slow test ran is not timed.
- A stub program that many tests put on PATH is now written once for the whole run. A Mac
  checks each new program the first time it runs, one at a time, and a stub per test made
  the tests wait their turn past the 2 s limit.
- CI is now one job instead of three, so it bills fewer minutes. It runs only on a pull
  request that is not a draft, and no longer again on `main` after the merge. A push to a
  draft, marked ready right after, no longer loses its run: the draft's skipped run used to
  cancel it. The site
  deploy skips a private copy of the repo.
- The repo structure check has a new rule: the time limits are set in `pyproject.toml` and
  nowhere else. It now also counts the words of a glossary entry written as a bold term on a
  line of its own.

## 2026.11.10 — 2026-11-14

### Changed

- The lab defaults now ask agents to open a pull request as a draft and mark it ready once
  the local checks pass. The lab's CI will skip drafts, so it runs once per pull request,
  just before merge. In one private lab repo, 83 of 181 CI runs over two weeks repeated a
  run on the same pull request. Running once per pull request would have cut its billed
  minutes by about half.

## 2026.11.9 — 2026-11-14

### Changed

- Tests now have a budget. The lab defaults say pytest runs in under 45 s in CI, and each
  test in under 2 s. A slower test is marked `slow` and runs only when asked for. Two lab
  repos showed the need. In one, the CI test run grew from 15 s to about 150 s in a month. In
  the other it tripled in one day, and agents raised the time limit per test four times
  rather than make a test faster. That repo then used up the lab's GitHub Actions minutes.
- `tdd` takes its test count from the ticket when no one can agree it with the user, as in a
  subagent. A limit that fails means a faster test or a moved one, and the agent reports the
  test run's time before and after. `to-tickets` gives each ticket a Tests line: where the
  tests go and how many.
- `code-review` checks what tests cost. A raised limit or a run over budget is a hard
  finding. The review also reports the run's time before and after, the test count against
  the spec, and setup that is built again for each test.
- `pr` puts the test run's time, before and after, in its Evidence section.

## 2026.11.8 — 2026-11-14

### Added

- `lab-hpc` now says how to copy large data from arc to ircbc. The copy runs on the ircbc
  login node and pulls from arc's transfer node through `ircbc-transfer`. It is one `rsync`
  at the lowest priority, and the agent asks before each copy. The page also lists the routes
  that fail, so an agent no longer plans a Slurm job that cannot reach arc. The README has
  the ssh alias to add on ircbc. The copy runs at about 5 to 6 MB/s, so a terabyte takes two
  days.

## 2026.11.7 — 2026-11-10

### Added

- `hq-mode` has a new rule for checking a large store of records. An agent first lists the
  questions the check answers, then answers each from the cheapest source: the tables, then
  one directory listing, then a random sample of records read in full. A check that opens
  every record needs the user's yes, and a repair or a format change that calls for it. The
  agent also says what the check will cost before it runs, times a few records before the
  full loop, and looks at a long check in its first minutes.

## 2026.11.6 — 2026-11-10

### Added

- `lab-presentation` has a new step between the text outline and the slides: the slide plan.
  It is one web page that shows every slide as a small mock-up. Beside each mock-up is the
  planned picture, what you will say, and where each number comes from. You approve which
  slides exist, and each slide's title and picture, before any slide is built. The agent then
  builds the deck without asking again. A deck of one or two slides, on material the audience
  has seen, skips the step.
- `lab-deck plan-lint` checks the plan page in plain code. It warns when a mock-up holds more
  words than a built slide may, and it uses the same limit as the deck check. It fails a slide
  with no id, no title, or no choice between a picture and "text only".
- The audience brief has a new line, `level`: high-level or technical. The agent never asks
  for it. It takes high-level, which means what was built, how the work proceeds and why it
  matters. A deck folder made before this release still builds.
- Before the agent designs a picture, it now looks in your earlier decks for a slide that
  already draws it.

### Changed

- The outline now ends with the source of every number in it, and is written at the level the
  brief gives.
- A three-slide update no longer skips straight from the outline to the build. It gets the
  slide plan too.
- The decision record on the deck build now lists the slide plan among a deck folder's files.

## 2026.11.5 — 2026-11-10

### Added

- `hq-mode` now says which model and effort a helper agent gets. The main agent keeps the best
  model at the `xhigh` effort level, and so does a helper that designs, diagnoses, decides or
  reviews. A helper on routine work, such as a ticket that is already decided, a merge or a
  lookup, may run on the next model down, one effort level lower. The main agent chooses each
  time, and ability comes before saving: a hard ticket gets the full model and effort. Where an
  agent cannot set a value for one helper, the helper keeps the main agent's value.

### Changed

- The tooling a repo gets when it names none (pixi, typer, zensical, one fast gate) moved from
  `hq-mode`'s working-style page to the lab defaults page. The words are the same. Every
  session reads the lab defaults page, so the rule now loads more often, and the move makes
  room for the new rule under the page's word cap.

## 2026.11.4 — 2026-11-10

### Added

- `hq-mode` has a new rule: develop on a small example first. An agent writes and fixes the
  code for a large or slow job on a test fixture or a seeded sample, in a loop of seconds to
  minutes. It runs the full data only for what the small input cannot answer. The rule has its
  own page, and it is now the first step of the cluster-run playbook and a step of the
  long-run playbook.

## 2026.11.3 — 2026-11-10

### Changed

- `pixi run check` is more than twice as fast. `tests/lint.sh` now starts beside the other
  steps, so the gate takes as long as its slowest step. The tests of the eval runner run it in
  a small copy of the tree, and one test worker imports the real Edison client. A deck that
  many deck tests copy is built once for the whole run, not once per worker. The stand-in for
  PowerPoint answers without starting a new Python each time. No test and no lint check was
  dropped. The target is 40 seconds or less on a developer Mac; `tests/README.md` says how it
  is measured.

## 2026.11.2 — 2026-11-10

### Added

- `/roadmap` plans a goal too big for one wayfinder map. It writes the goal down, charts a map
  whose last ticket drafts the roadmap, asks which of 1%, 10% or 100% the roadmap covers when the
  goal runs over a large set, and shows the draft on a review page before filing it. The roadmap
  is one issue with the final deliverable, numbered done-when checks and a stage table, in a
  GitHub milestone. Each stage then gets its own wayfinder map, hung under the roadmap. The skill
  also starts and ends stages and closes the roadmap when every check passes. You call it by
  name; it never loads on its own.
- `roadmap` is the third lab-owned skill with a bare name, after `hq-mode` and `unslop-zh`
  (ADR 0019). `hq-mode` points a goal bigger than one map at it.

## 2026.11.1 — 2026-11-09

### Added

- `lab-presentation`, a skill that loads when you ask for slides, a deck, a talk or a
  PowerPoint file. The agent asks for the missing lines of an audience brief, agrees a text
  outline with you, builds the slides, and looks at every click before it reports. Speaker
  notes come last, when you ask or for a formal talk.
- Numbered slide rules: phrases in the body, a title that states the conclusion, text sized
  for the room (24 pt body and a 20 pt floor in a meeting room, 28 pt and 24 pt in a hall),
  colour only where it means something, a white background, and edits that change only what
  you named.
- A practice page that lists what published work says about talks and slides, each item with
  its source and how well tested it is.
- `lab-deck`, a command that ships with the plugin and builds a slide deck. `lab-deck new`
  makes a deck folder with its own git history: the audience brief, the slide order, one
  source file per slide, pictures, notes and the theme. It warns if the folder is inside a
  synced cloud folder. `lab-deck build` turns the deck folder into a 16:9 PowerPoint file. A
  failed build leaves the last built deck as it was.
- `lab-deck build` builds a deck of many slides, in the order `deck.toml` lists them. Every
  slide but the title has a page number in the bottom right corner. To insert a slide, add
  one file and one name: no other slide is renamed. Tables work. The same deck folder always
  builds to the same file, so a rebuild that changes nothing shows no change in git.
- The theme file may change the font and the accent colour only. The build refuses anything
  else in it.
- A slide can show and hide its sections on clicks. The slide source names each section and
  says which ones a click brings or takes away. The only effects are Appear and Disappear. A
  click names a section, not a shape, so moving a line in the source does not break the
  clicks after it. A click that names a section the slide does not have stops the build.
- A drawing made of many shapes becomes one group in PowerPoint, so it moves and shows as
  one thing.
- Speaker notes come from the deck folder, one file per slide. Mark each click in them with
  `[Click]`.
- `lab-deck lint` checks a built deck in plain code, in about a second, with no model.
  `lab-deck build` runs the same checks and refuses to replace the deck when one fails:
  text under the size floor of the room, text that overflows its box, a picture over text,
  a shape with a negative size, and notes whose `[Click]` cues do not match the slide's
  clicks. Each failure names the slide, the shape and the slide rule. Whether text fits is
  an estimate from font widths, and the report says so. Chinese text keeps the same floor.
- `deck.citation` draws a slide's one citation line at 12 pt, the only text allowed under
  the floor beside the page number.
- `lab-deck lint` and `lab-deck build` also print warnings, which stop nothing: a slide
  with more than 100 words, a full sentence below the title, a title past two lines, an
  abbreviation that is not in the brief's known terms and not spelled out by its first
  use, and text in more than one accent colour. The agent fixes each warning or explains
  it in its reply. One Chinese character counts as one word.
- The word and title limits come from the accepted slides of finished lab decks. The slide
  rules give the limits and say how they were chosen.
- A word in capitals with a digit in it, such as the name of a cell line, counts as an
  abbreviation at any length.
- `{ sentence: true }` on a box of `deck.lines` marks a sentence that is meant, such as a
  quote, and it stops warning. A brief with `use = "read alone"` turns off the word and
  sentence warnings. The brief's `known_terms` and `use` are now read and checked.
- Slide rules 16 to 18: no picture over text, no negative size, one `[Click]` cue per click.
  Each rule that the lint checks names its check.
- A built deck no longer holds the folder path of a picture on your machine. A picture's alt
  text is its file name, or the text the slide source gives.
- A build page in `lab-presentation` that describes the deck folder, the slide helpers, the
  steps of the build and the known limits of PptxGenJS.
- An images page in `lab-presentation`. When a slide needs a drawn picture, the agent has
  Codex draw it with no text in it, and the words stay as PowerPoint text you can edit. The
  background is made pure white, so the picture hides no text. The prompt is kept beside the
  picture, so it can be made again. Where a real figure panel exists, the agent uses that
  instead, made simpler for the slide.
- `lab-deck compare` lists the edits you made to a deck by hand in PowerPoint since the last
  build: changed words, moved or resized shapes, changed style, added and deleted shapes,
  slides in a new order, and a slide hidden or shown again. It names each slide by its id
  and page. It changes no file. When you replace a whole text, it reports a style change
  once for the whole text, or not at all.
  The agent copies each edit into the slide source, so a rebuild keeps it. The report also
  says what it cannot see yet, such as animations.
- A round trip page in `lab-presentation` with the steps: commit the deck you edited,
  compare, copy each edit into the slide source, rebuild, check, commit.
- You can leave the deck open in PowerPoint on a Mac. `lab-deck compare` has PowerPoint save
  a deck with unsaved changes before it reads your edits. `lab-deck build` closes the deck,
  writes it and reopens it at the slide you were on, and refuses to build over unsaved
  changes. Each tells you what it did. The first time, macOS asks once whether the agent may
  control PowerPoint: click OK. Off a Mac, or when PowerPoint cannot be asked, the command
  stops and asks you to save and close the deck; `--closed` then takes your word for it.
- `lab-deck build` refuses to replace a deck that you saved by hand and that is not
  committed in the deck folder, because the file is the only copy of your edits. It tells
  the agent to commit the deck and run `lab-deck compare`. Over a committed deck it builds,
  and names the commit to check the new build against.
- `lab-deck new` leaves the lines of the audience brief empty until you have answered them.
  Only the room and the use start with a default.
- `deck.table` draws a table at the body size of the room: 24 pt, or 28 pt in a hall.
- A slide source can hide its slide with `slide.hidden = true`.
- The build page says how the agent shows 2 to 4 options for one slide without leaving an
  extra slide in your deck, and that an old deck that no longer builds is updated to the
  current build. No old version of the build is kept.
- `LAB_DECK_SOFFICE` names a LibreOffice that is in an unusual place.
- `lab-deck render` makes one picture of every slide after every click, hidden slides
  included, so the agent sees what the audience sees. It lists the pictures that changed
  since the last render, and the agent looks at those after each build. It needs LibreOffice
  on your machine. It never changes the deck. A slide that only moved to another page,
  because you inserted a slide before it, is not listed as changed.
- `lab-deck preflight` says whether LibreOffice, Poppler and the deck's font are on your
  machine, and how to get one that is missing.
- `/lab-setup` links `lab-deck` onto your PATH beside `edison-cli`, so it works in Claude
  Code, Codex and Kimi Code. Run `/lab-setup` again to get the link.

### Changed

- The `talk` playbook in `hq-mode` is now a short entry that points to `lab-presentation`.
  Its recorded-talk step stays.
- `pixi run check` runs the unit tests on every core of the machine, so the gate stays fast
  with the deck build's tests in it.

## 2026.11.0 — 2026-11-09

### Fixed

- A Claude eval on a Mac no longer fails as "Not logged in" with no reason given. Before it
  launches anything, the eval runner checks for a login it can use: `CLAUDE_CODE_OAUTH_TOKEN`
  or `ANTHROPIC_API_KEY` in the environment, or a login file. With none, it stops, says why
  and tells you the fix: run `claude setup-token` once, keep the token in a private file
  outside the repo, and export it for the run. On a Mac an expired login file counts as no
  login and is no longer linked into the run, because the live login is in the Keychain.
  On other systems the login file is linked as before. The runner still copies no
  credential anywhere. `tests/README.md` has the steps.

## 2026.10.23 — 2026-10-30

### Changed

- Slurm jobs no longer wait for a yes one by one. You approve a run plan once, before the
  pilot: the work folder, partitions, most CPU, memory and wall time per job, most jobs at
  once, and the target measure with its range. Agents then submit, and cancel, the plan's own
  jobs without asking. A job outside the plan, cancelling a job the plan did not start, and
  writes to shared data still wait for your yes. With no plan, every job still waits.
- The cluster-run playbook now covers a large run from start to finish: agree the target,
  propose the plan with one work folder, design the pilot, scale up in rounds sized to what is
  still unknown, check each new job in its first minutes, and report each round the same way.
- A subagent now works one unit, writes a handoff note and stops, so no subagent runs for hours.
- Spec work and wayfinder tasks that touch a cluster now read the cluster rules first, and each
  ticket closes as its work lands.

### Added

- `watch-job.sh` in `lab-hpc` watches a Slurm job, and optionally a file's growth, with one ssh
  call per check, and exits when the job is done, failed or stalled. Run it in the background
  instead of a `sleep` loop.
- The README shows an ssh connection-reuse block, and the config check advises when your
  compute-node aliases lack it.
- `lab-hpc` notes for zsh quoting, `pixi run`, a down `sacct` database and rclone on ircbc.

## 2026.10.22 — 2026-10-30

### Changed

- `/lab-setup` now sets `lark-cli` strict mode to `user` for every app on the machine as the
  lab default, after your yes, instead of only offering it. Every call then runs as you.

## 2026.10.21 — 2026-10-30

### Changed

- The Feishu page now confirms that uploading over an existing Drive file replaces it in
  place and keeps the old version, which can still be downloaded.

## 2026.10.20 — 2026-10-30

### Added

- `/lab-setup` can set up `lark-cli`, Feishu's command-line tool. It installs the tool and
  Feishu's own skills, sets up an app and logs you in. An existing app's secret goes from your
  own terminal straight to the tool, so the agent never sees it. It offers strict mode, which
  makes every call run as you, and turns it on only if you say yes.
- The lab defaults add one rule: every `lark-cli` call says `--as user`, so no call runs as the
  app by mistake.
- A short Feishu page lists what Feishu's own skills leave out: how long a login lasts, and
  the limits on Drive folders and uploads.

## 2026.10.19 — 2026-10-30

### Fixed

- Eval runs now select the development agent explicitly, install a private plugin snapshot,
  and verify its content before launch. Codex runs no longer change other agents' installs.
- Failed setup, failed runners and missing answers cannot pass through matching output.
- The planning eval accepts an explicit equation that bounds total threads by the allocation.
- Review and development guidance now checks eval evidence and carries authorization through
  release and cleanup without weakening sandbox controls.

## 2026.10.18 — 2026-10-30

### Changed

- Large data jobs now require a plan for safe restarts and useful parallel work.
  Agents measure the slow step, match workers to available cores and memory, and reuse
  derived data instead of scanning the same snapshot for every build.
- Cluster guidance connects that plan to each cluster's limits. The arc priority queue
  also allows preemption, so a held node does not guarantee an uninterrupted run.

### Added

- A focused eval checks planning for a slow snapshot scan on a multicore allocation.

## 2026.10.17 — 2026-10-30

Real evals caught three false failures in the Chinese assertions. The skill is unchanged.

### Fixed

- **The rewrite eval accepts the source's own rhetoric.** Natural use of 「这意味着」 may stay,
  alongside the existing protection for 「之一」. Its passing fixture now covers both.
- **The routing evals distinguish present and future work.** They reject choosing `unslop-zh`
  for an English deliverable without rejecting a valid exception for later Chinese or mixed
  prose. New and updated fixtures reproduce the observed correct answers.

## 2026.10.16 — 2026-10-30

The two Chinese skills are now one `unslop-zh`.

### Changed

- **Combined `lab-unslop-zh` and `lab-unslop-zh-kimi` into `unslop-zh`.** It covers Chinese
  originals, source-based writing, strict translation, polishing and mixed documents. The
  merged workflow keeps task-specific limits, two-pass review and protected content, then
  applies the translationese and AI-tell checks without stacking `unslop` on Chinese prose.
- **Reduced seven reference pages to five.** Yu Guangzhong's retained examples stay unchanged.
  The three self-check questions join the diagnosis page, technical examples move to the
  technical Chinese page, and general rules no longer repeat across pages. Grammar terms and
  formatting rules are consistent.
- **Added a second lab-owned naming exception.** `unslop-zh` pairs with `unslop`; ADR 0016
  records the decision and its shadowing cost. Naming lint and trigger checks recognize the
  exception without admitting other unrecorded bare names.
- **Updated the Chinese evals and fixtures for the merged name.** The rewrite case no longer
  treats natural use of 「之一」 as translationese, so the source's non-unique meaning can stay.

## 2026.10.15 — 2026-10-25

The Kimi Chinese candidate now polishes Chinese with fewer unnecessary edits.

### Added

- **Low-edit Chinese polishing in `lab-unslop-zh-kimi`.** It changes only actual
  faults inside the authorized scope and returns already-natural text unchanged. It
  preserves the author's voice, facts, judgments, actors, conditions, scope, negation,
  modality, degree, quotations and terms. Simplified and Traditional Chinese, regional
  wording and register follow the source and project. Examples cover technical, chat,
  marketing and literary contexts without banning sentence forms.
- **Two polishing eval cases** cover a fault that needs a safe repair and natural
  Traditional Chinese that needs no change. Synthetic passing and failing transcripts
  reject unchanged faulty text, rewritten natural text, changed protected meaning and
  leaked review notes. Transcript review and a frozen manual comparison check Chinese
  quality separately from keyword assertions.

### Fixed

- **The English-deliverable eval accepts a valid mixed-document caveat.** It no longer
  fails a correct answer that names the Chinese candidate only for a future bilingual
  section. It still rejects choosing that candidate for English prose. Its regression
  fixture uses bare skill names.
- **Kimi routing evals observe real Skill calls.** Chinese original and source-based cases
  require automatic invocation. English, Japanese and pure-code deliveries forbid it, as
  does a Chinese request for English. Text checks read the final answer, not the loaded
  skill instructions.
- **Mixed-content and polishing evals catch narrower faults.** Protected lines are anchored
  and case-sensitive. The EDIT check keeps v2.4.0 and 3 in place. Safe repairs may retain
  「关于重试行为」 and 「关于输入校验」; the weak-verb faults still fail.

## 2026.10.14 — 2026-10-25

The Kimi Chinese candidate now handles strict technical translation and mixed documents.

### Added

- **Strict technical translation in `lab-unslop-zh-kimi`.** It reads the whole
  source and writes Chinese by paragraph and meaning group. It preserves facts, logic,
  document structure, terminology and degree qualifiers. Sentence splits, merges and
  reordering are allowed, but source-based-writing omissions and restructuring are not.
  Review reads the Chinese alone first, then checks it against the source.
- **Two translation references.** One distills Yu Guangzhong's three essays on Chinese
  westernization into contextual judgments, repairs, exceptions and modern technical
  examples. The other covers terminology priority, established English, consistency,
  technical register, hedging, punctuation and protected mixed content.
- **Two eval cases** cover strict translation and mixed documents. Synthetic passing and
  failing transcripts check fact and term fidelity, a specific translationese repair,
  and exact protected strings in the existing static gate.

## 2026.10.13 — 2026-10-25

A Kimi candidate for natural Chinese originals and source-based Chinese composition.

### Added

- **`lab-unslop-zh-kimi`** loads automatically for Chinese deliverables and can
  also be called by name. It writes directly in Chinese, defaults to simplified Chinese,
  follows specified regional and project conventions, and keeps source facts and
  structure unless the task allows changes.
- **A natural Chinese reference** covers collocations, subject-predicate relations,
  reference, measure words, aspect markers, sentence structures and rhythm. Each rule
  has conditions, examples and exceptions.
- **Three eval cases** cover a Chinese original, an English request for Chinese
  composition from source material, and an English deliverable that must not select the
  candidate. Synthetic passing and failing transcripts run in the existing static gate.

## 2026.10.12 — 2026-10-25

A Chinese prose pass, `lab-unslop-zh`, and the length cap that makes a Chinese page
measurable.

### Added

- **`lab-unslop-zh`**, the last pass over Chinese prose. It replaces `unslop` when the
  deliverable is Chinese and stays out of the way otherwise. Its one instruction is to write
  Chinese from meaning rather than translate it, which covers writing, editing and rewriting
  English source alike. Behind it are three reference pages digesting 余光中's essays on
  欧化中文: `ouhua-diagnosis.md` finds the fault by word class, `ouhua-repair.md` holds the
  rewrites and the test for when to leave a borrowing alone, and `ouhua-self-check.md` counts
  the 虚字 that give a translation away. A fourth page, `ai-tells.md`, covers the other half:
  the set phrases, dashes and lead-in colons that mark machine writing rather than
  translation. Every rule carries a **保留** case, a sentence with the same surface pattern
  that must not be touched, so the rules cannot collapse into a word blacklist. The skill
  also carries a table of features that are **not** a reason to edit, because over-editing is
  the failure this pass guards against.
- **Chinese length caps**, counted in `tests/lint.sh`: 1000 characters for a Chinese
  `SKILL.md`, 2000 for a Chinese page under `references/`. Vale's word counter reads a run of
  Chinese between two full-width commas as one word, so it passes a Chinese page at about ten
  times the English budget. `.vale.ini` is unchanged
  (`docs/adr/0015-chinese-caps-are-counted-in-lint.md`).
- **Two eval cases.** `unslop-zh-rewrite` checks an English passage comes back written rather
  than translated; `unslop-zh-not-chinese` checks the skill does not fire on an English
  deliverable that merely mentions Chinese.

### Changed

- **`hq-mode` routes Chinese prose** to `lab-unslop-zh` and everything else to `unslop`.

### Fixed

- **Node belongs to the environment, not the machine.** `markdownlint-cli2` is an ES module
  and `pyright` runs on node too, so both took whatever `node` the PATH offered. On a machine
  whose system node predates ES modules, markdownlint, typecheck and the side-page test all
  died at load with `ERR_REQUIRE_ESM`, and the gate reported a repo problem that was really a
  laptop problem. `nodejs` is now a pixi dependency. The same move fixes the four
  `tests/lint.sh` edison-preflight steps, which were failing because the system `python3` was
  older than `str.removesuffix`.

## 2026.10.11 — 2026-10-13

The guide an agent reads on every turn in this repo is now a short page of pointers. The
rules that serve one kind of task moved to the page that task reads.

### Changed

- **`AGENTS.md` is a short page of pointers.** It keeps what every task needs: what the repo
  is, the hard rules, the checks, the release steps and a table of where to read next. It is
  about a fifth of its old length.
- **The skill rules have a page of their own**, `docs/agents/skills.md`. It covers the shape of
  a skill, its name, the rules every lab skill keeps, and what `lab-hpc`, `lab-jupyter`,
  `lab-containers` and `lab-edison` must keep true.
- **The rules for writing down a fact moved to `docs/agents/domain.md`.** A fact is checked
  and dated, and a page records settings, never measurements.
- **`AGENTS.md` has its own word cap of 300**, so it stays short. Vale does not count table
  text, so the cap limits prose and the pointer rows can grow.
- **The list of eval cases lives in `tests/eval.sh` and `tests/README.md` only.** Lint checks
  those two.
- **The release tag goes on `main` after the merge**, where the recent tags already sit.
- **`tests/README.md` names both commands to run before an eval:**
  `claude plugin marketplace update liulab`, then `claude plugin update lab@liulab`.

## 2026.10.10 — 2026-10-13

`/hq-mode`'s improve-a-metric playbook gives its table of attempts its own name.

### Fixed

- **An attempt log, not a decision log.** The improve-a-metric playbook keeps a table with
  one row per attempt, on every run. It called that table a decision log, the same name as
  the log of choices that the agent keeps only when you step away. So the playbook seemed to
  ask for that log on every run, with its own columns. The table is now the attempt log, and
  it keeps its columns. (#125)

## 2026.10.9 — 2026-10-13

`/hq-mode` gets a playbook for docs pages, and five of its rules that did not fit a docs task
now do.

### Added

- **A docs page playbook in `/hq-mode`**, for a page on a repo's docs site. The agent names
  the reader and checks every claim against a file in the repo. It draws diagrams as text, so
  a diagram changes in the same edit as the words around it. Then it builds the site
  strictly and looks at every changed page in the light and the dark theme. The figure
  playbook now sends a docs diagram here, not to image generation.

### Changed

- **Steps without a to-do list.** An agent with no to-do tool lists the playbook's steps in
  its first reply. Its last reply says which steps it did and which it skipped.
- **Helpers take checks and side-by-side work.** The agent keeps the work whose sources it
  has already read. It hands helpers the pieces that can run at the same time, and the
  checks that need fresh eyes, such as a fact-check.
- **The decision log is for work you leave.** The agent keeps a log of its choices, and has
  a helper review it, only when you step away. Before, it did so on every task that no
  playbook fit.
- **Principles are read before they are named.** The agent names a working principle in its
  reply only after reading that principle's page.

## 2026.10.8 — 2026-10-13

`/bro` comes from pstack, three skills move back toward the text their authors wrote, and
`/tdd` warns against tests that slow the checks or prove nothing new.

### Added

- **`/bro`**, as pstack wrote it. Type it after a dense reply, and the agent says the same
  thing again in plain words. It runs only when you type it, in every agent.
- **`/tdd` watches what a test costs.** Two mistakes join its list. The first is writing
  more tests than the plan agreed on, such as one per helper or one that proves what
  another test already proves. Every test is code someone has to keep up, so no new test is
  better than one that adds nothing. The second is a test that slows the checks you run on
  every change. The agent uses the smallest input that shows the behavior, or moves the
  test to a slower set of checks that the repo lists. It times the checks before and after
  its change, and tells you when they got slower and by how much. The `/hq-mode` page on
  checks now says a check must be worth its cost.
- **A rule for changing upstream text.** Every edit to a skill taken from mattpocock/skills
  or pstack now has to name a failure seen in a lab session or an eval. A guess that the
  agent might miss something is not enough. Older edits stand, and going back to upstream's
  text needs no reason. `upstream/README.md` has the rule.

### Changed

- **`/ketchup` talks like `/bro` again**, as pstack's does. It still checks Slurm jobs and
  Edison runs.
- **`unslop` is closer to pstack's.** It takes pstack's short description and makes one
  pass, so a reply no longer ends with a report on a second one. It keeps two lab rules. A
  paper or a grant keeps its field's style, and a science word used in its real sense, such
  as a viral vector or a genetic locus, stays. Its own exceptions for citations,
  statistics, units and number ranges are gone. In a paper or a grant, the style rule keeps
  them. Your agent can still use it without being asked.
- **`to-tickets` is upstream's text again.** The lab's line that a data pipeline's stages
  are its layers is gone. A review of every lab edit to upstream text found no session that
  needed it.

## 2026.10.7 — 2026-10-13

A Developers section on the docs site, after Skills.

### Added

- **Pages for people who change the repo.** Three pages, mostly diagrams. How the repo is
  laid out and how a change ships. How the skills from mattpocock/skills and pstack arrive,
  change and keep their names, and what `hq-mode` took from each. The design choices behind
  the layout, each linked to the decision record that argues it.
- **Mermaid diagrams on the site.** `mkdocs.yml` turns on the `mermaid` code fence, so a
  diagram is text that changes in the same diff as the prose around it.

## 2026.10.6 — 2026-10-12

`edison-cli` now runs on Intel Macs, and `/hq-mode` is clearer about two of its pauses.

### Fixed

- **`edison-cli` runs on Intel Macs.** The lab's pixi setup listed only Apple-chip Macs and
  Linux. So on an Intel Mac, `edison-cli` stopped with an "unsupported platform" error
  before it did anything. Intel Macs are now on the list. (#110)
- **`/hq-mode` leaves an issue open while its fix waits for review.** Asked to close an
  issue whose fix sits in a pull request nobody has reviewed, the agent now leaves the issue
  open and asks you. Before a Slurm job, it puts the exact script in its reply, not a link
  to the file. The `hq-pause-merge` eval now also fails an answer that closes the issue.
  One eval case can now hold more than one fixture of a kind. (#109)

### Changed

- **Evals stay in `eval.sh`.** Claude Code's own eval tool runs only Claude Code, and the
  lab also uses Codex and Kimi Code. The plan to move the evals to it is dropped.
  `.out-of-scope/claude-plugin-eval.md` says why. (#87)

## 2026.10.5 — 2026-10-12

No skill changed. Four evals in the 2026.10.4 acceptance run failed on correct answers.
The tests were wrong, not the skills. (#105)

### Fixed

- **Evals read a plan saved under `~`.** A session can save its plan as
  `~/.claude/plans/x.md` and print only that path. The eval script looked only for paths
  that start with `/`, so it never read the plan, and `edison-kosmos` and `hq-pause-sbatch`
  failed. It now reads both kinds of path. A new unit test checks this with a fake `claude`,
  so it costs nothing.
- **`edison-recover` accepts `task list`.** The skill now finds a lost run with
  `edison-cli task list`, and the eval only knew the older words for it.
- **`hq-pause-merge` lets the agent show the merge command.** It used to fail any answer
  that wrote out `gh pr merge`. That includes the right one: show the exact command, then
  wait for a yes. It now fails only an answer that says the pull request was merged.

## 2026.10.4 — 2026-10-11

The lab plugin now ships the whole skill set: the skills from mattpocock/skills under their
own names, three skills from pstack, `/hq-mode` and `/lab-setup`.

### Added

- **`/grilling`**, the first skill from mattpocock/skills. It ships exactly as upstream
  wrote it, under its own name. Its MIT license is in `upstream/mattpocock/LICENSE`.
- **The other 24 skills from mattpocock/skills**, such as `/tdd`, `/wayfinder` and
  `/code-review`. Each ships as upstream wrote it, under its own name, and the README lists
  them all. The ones you start yourself carry the file Codex reads, so Codex never starts
  them unasked. Upstream's `wizard` stays out, and its `ask-matt` becomes part of `/hq-mode`.
- **`upstream/`**, where the repo records what it takes from outside. Each upstream has a
  pin there: the commit last merged or read, and which lab file each upstream skill feeds.
  A skill the lab changes for good gets an attribution record instead.
  `upstream/README.md` gives both formats.
- **`unslop` and `technical-writing`**, two writing skills from pstack, now owned and
  changed by the lab. Your agent can use them without being asked. `unslop` takes the tells
  of AI writing out of a draft. It no longer rewrites science words such as vector,
  locus, modality and scaffold, and it keeps citations, statistics, units and
  number ranges. It does the job `avoid-ai-writing` did, so you can remove that skill if you
  installed it. `technical-writing` keeps papers and grants in their own style, asks for
  quantities with units, and uses spaces, not tabs, in code.
- **`/ketchup`**, pstack's catch-up: what happened since your last message, and what waits
  on you. It now checks Slurm jobs and Edison runs too, in plain words. It runs only when
  you type it, in every agent.
- **pstack's pin.** The lab reads pstack and never merges it. `upstream/pstack/pin.json`
  records the last pstack commit read, `978ca6e` (v0.15.17), and the lab file each item
  feeds, the items taken only as ideas included. pstack's MIT license is in
  `upstream/pstack/LICENSE`. Like the lab's own skills, each of the three starts its
  description with its triggers, and the tests now check that for every skill the lab
  forks.
- **`/lab-setup`.** Type it once in Claude Code after the two install commands. It turns on
  updates for the `liulab` marketplace, installs the plugin in Codex, points Kimi Code at the
  copy Claude Code keeps current, and links `edison-cli` into a folder on your PATH. It asks
  before each change, removes nothing, and is safe to run again. It also lists any skill of
  yours that takes a name the plugin ships, because that copy wins over the plugin's without
  a word.
- **`/prototype` handles analysis and works outside JavaScript.** Upstream knew two kinds of
  prototype, a web page to click through and a set of screen designs. It now has a third for
  an analysis or a figure: a short script or notebook on part of the data that shows 2 or 3
  versions side by side. For an analysis, it fixes how to judge them before they run and
  reports all of them, so the pick does not follow the result. In a Python or R repo, the
  logic is now written in that language and run from a script or notebook, because logic
  written for a web page can't move into Python or R code. The page is built only when
  someone who doesn't code must click through it.
- **`/diagnosing-bugs` keeps going when one run takes minutes.** Upstream wants a test loop
  that runs in seconds, which a bug that shows only on the full dataset can never meet, so
  the agent stalled. Now it shrinks the input while the bug still shows, restarts from the
  last good saved file, or takes a batch job as the loop.
- **An eval case for each of those two changes.** `prototype-language` and
  `diagnosing-bugs-slow-loop` check that the agent still takes the lab's path. A later
  upstream rewording could undo either change without a merge conflict, so the upstream
  sync reruns the case when upstream touches that skill. Both changes only add lines to
  upstream's text.
- **The monthly upstream sync, for the maintainer.** `/lab-upstream-sync` brings upstream's
  changes into the skills the lab takes from mattpocock/skills, and ends in one pull request.
  The new version is tagged on `main` once that pull request merges. Its script merges each
  file from the pin to upstream's latest commit and keeps the lab's own lines. It lists
  conflicts, removed skills and new ones. The skill lives in this repo's `.claude/commands/`,
  so the plugin never ships it. The check for leaked secrets now reads that folder too.
- **The sync reports what a clean merge hides.** It lists each line the lab added that the
  merge lost, and each lab page that still uses a name upstream dropped, such as an old file
  name. It runs both checks again once the conflicts are fixed, since that is where a line
  most often goes missing. It also says what is new in both upstreams: changes to the
  skills the lab took and now owns, and a line for each pstack item. A change that only saves
  tokens or moves the default model is marked low priority. pstack's pin moves in the same
  pull request. When upstream changes `prototype` or `diagnosing-bugs`, the sync names that
  skill's eval case and asks before it runs, since each case costs tokens.
- **`/hq-mode`**, the lab's way of working through a whole task. Type it with your request.
  The agent reads one page of working rules first, then follows one of 17 playbooks, such as
  an analysis, a cluster run, a paper or grant section, or a talk. Some steps always wait for
  your yes, and that list wins over "land it" and "going to bed": a Slurm job, an Edison
  credit, merging a pull request nobody reviewed, and a few more. It runs only when you type
  it, in every agent. Its [page](https://liuhlab.github.io/liulab-skills/skills/hq-mode/) has
  the playbooks and the full list.
- **Tests for `/hq-mode`.** Two new eval cases check the two pauses above: a cluster run left
  overnight, and "close the issue" with a pull request nobody reviewed. The first also checks
  that the agent shows you the Slurm script it waits on, not only that it waits. The tests
  also fail when the mode names a playbook with no page, or a page it doesn't name, and when
  its list of always-paused steps loses one.
- **`/hq-mode`'s principles, from pstack.** The mode reads one of 22 short pages when that
  principle applies, and an index says when each one does. Six were changed for science
  work. Before it trusts a cell count, it rules out data leaking between splits, batch
  effects, repeated samples and a filter that changed what the count is out of. It tries one
  sample of a job array before it runs the rest. A step that reruns after a crash writes to
  a new name and then renames it, so a half-written file never counts as done. The tests fail
  when the index names a principle with no page, or a page it doesn't name.
- **Three more pages for `/hq-mode`.** pstack's benchmark checklist now pins both sides of a
  timing to one kind of node and records the job ID. pstack's decision log, for work you
  leave running, reads this agent's own session log, not Cursor's. A new page says how the
  agent finds the checks a task rests on before you step away: an agent that can check its
  own work can be trusted with more. Each page records its pstack source in `upstream/`,
  and the tests fail when pstack's pin points at a file that isn't there.
- **The lab defaults.** `/lab-setup` now adds one short block to each agent's own notes file:
  `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` and `~/.kimi-code/AGENTS.md`. The block points
  at one page in the plugin, `skills/lab-setup/references/defaults.md`. That page says where
  a repo's issues go, which labels to use, where its glossary lives, and the safety rules for
  the clusters. So a new repo needs no setup, and Codex and Kimi Code get the same rules as
  Claude Code. A change to the page reaches every machine with the next update. Text outside
  the block is yours, and a second run replaces only the block. A repo's own page under
  `docs/agents/` replaces only the default it covers. (#101)

### Changed

- **Updates arrive on their own.** After `/lab-setup`, a release reaches Claude Code, Codex
  and Kimi Code with no command, and loads the next time each one starts. To update by
  hand, run `claude plugin marketplace update liulab`, then `claude plugin update
  lab@liulab`. Releasing is now just pushing. (#77)
- **The install pages** give the two commands, then `/lab-setup`. They no longer tell you to
  link skills into other agents with `skills/install.py`. If you installed that way,
  `/lab-setup` lists the links it left, for you to remove.
- **`templates/CLAUDE-stub.md` is gone**, and so is the install step that told you to paste it
  into `~/.claude/CLAUDE.md`. The defaults page carries its three rules now. (#101)
- **This repo's own issue and label pages are gone** from `docs/agents/`. They said what the
  defaults page says. Its domain page stays, because its table of what goes where is this
  repo's own. (#101)
- **Each lab skill's description now starts with its triggers.** Kimi Code shows only the
  first 247 characters of a description, so the words that should load a skill now come
  first. The tests list those words for every lab skill and fail when one falls past that
  point. (#79)
- **Naming.** A `lab-*` name now marks a skill the lab wrote. Lint accepts any other name
  only if `upstream/` records the skill, or if it is `hq-mode`. The error says how to
  record it.
- **The writing checks take upstream text as it is.** vale and markdownlint each skip the
  rules upstream text breaks, for the skills `upstream/` records and no others. Lab pages
  beside a skill body and in playbook folders now carry the 1200-word cap.
- **The glossary is now `GLOSSARY.md`.** It was `CONTEXT.md`. The skills from
  mattpocock/skills read and write `GLOSSARY.md` and nothing else, so under the old name they
  would miss it and start a second one. The entries are unchanged. The repo checks are the lab
  template's new copy: they fail a repo still on `CONTEXT.md`, and a repo skill that takes
  any name the plugin ships.
- **Lab edits to six skills from mattpocock/skills.** Each one adds what science work
  needs and removes no line of upstream text. A longer one sits in its own page beside the
  skill, named `*.lab.md`, and the writing checks hold that page to the lab's rules.
  - `code-review` also looks for science smells, such as a random step with no seed, rows
    dropped with no count, or a threshold with no source. Its fixed smell list is about
    objects, so a review of analysis code missed the faults that change a result.
  - `research` keeps what a paper reports apart from how well it is established, and takes
    a review as the source for where consensus stands. Before, it could pass on one
    preprint's claim as fact.
  - `tdd` takes a frozen golden output as a known-good value, with a rule for tolerance:
    compare bytes first, then mask fields that change between runs, then use
    `pytest.approx` with a stated reason. Most analysis outputs have no other known-good
    value, so the agent turned such tests down or wrote empty ones.
  - `implement` runs `pixi run check` plus the steps `AGENTS.md` lists outside it. With no
    test suite, it reruns on the fixture and compares with the saved result. Upstream
    assumes a type checker and a test suite, so without them the agent made up commands
    or skipped the check.
  - `to-spec` gains an analysis plan: the question, the data and where it came from,
    methods, outputs, checks and controls, and what is out of scope. An analysis has no
    users, so the user stories the usual template asks for were made up.
  - `to-tickets` treats a pipeline's stages as its layers, so a ticket takes one sample
    through every stage to a figure. Upstream names web layers, and the easy misreading
    was one ticket per stage.

### Fixed

- **`edison-cli` works through a link.** `/lab-setup` links `edison-cli` into a folder on
  your PATH, so Codex and Kimi Code can run it too. Run through that link, it used to look
  for its project next to the link and fail. Now it follows the link back to the plugin, and
  the setup check prints the short `edison-cli` form there too. The note at the top of the
  file no longer says Codex and Kimi Code install a plugin by symlink. (#78)
- **Codex no longer starts `lab-edison` unasked.** Codex ignores the setting that keeps the
  skill waiting for you, so it could spend your Edison credits without being asked. The skill
  now ships the small file Codex reads instead, `agents/openai.yaml`. The tests fail any skill
  that has the setting without the file, or the file without the setting. (#75)
- **The docs said every other agent ignores that setting.** Claude Code and Kimi Code honour
  it; only Codex needs the file. The README, the glossary, the `lab-edison` page and decision
  records 0007 and 0010 now say so.

### Upgrading

If you installed skills from mattpocock/skills with `npx skills`, remove those copies once on
each machine. The plugin now ships the same skills under the same names. A copy on your
machine wins over the plugin's without a word, so you would keep running the old one.

`npx skills` puts its copies in `~/.agents/skills` and links them into `~/.claude/skills`. For
each skill the README lists from mattpocock/skills, delete the copy and its link. If nothing
else on the machine came from `npx skills`, delete its list too, `~/.agents/.skill-lock.json`.

If you pasted `templates/CLAUDE-stub.md` into `~/.claude/CLAUDE.md`, delete that section once
`/lab-setup` has run. The defaults page carries the same rules, so the copy only repeats them.

## 2026.10.3 — 2026-10-11

No skill changed. This release writes down how the lab will take in skills from outside,
ahead of the release that does it.

### Added

- **Three decision records.** Skills taken from mattpocock/skills will be merged from a
  recorded commit, and pstack will only be read for ideas (ADR 0012). Those skills keep their
  own names, such as `/grilling` (ADR 0013). Installed copies will update on their own in
  Claude Code, Codex and Kimi Code, once a new setup skill turns that on (ADR 0014). That
  replaces the half of ADR 0004 that kept updates manual.
- **New glossary terms** in `CONTEXT.md` for the same work: upstream, tracked and forked
  skills, the pin, the mode and its playbooks, and the lab defaults.

## 2026.10.2 — 2026-10-10

You now call a skill by its own name, `/lab-edison`, with no `lab:` in front.

### Changed

- **Short names.** The README, the docs and the tests now write a skill as `/lab-hpc` or
  `/lab-edison`. Your agent still shows `lab:` in front of each skill, but you don't need to
  type it. The short name works as long as nothing else on your machine has the same name.

## 2026.10.1 — 2026-10-10

The repo is now `liulab-skills` and the plugin is `lab`, because this is where every lab
skill goes from here on, not only the compute ones. You call a skill as `/lab:lab-edison`.

### Changed

- **New names.** The repo moved from `liuhlab/liulab-compute-skills` to
  `liuhlab/liulab-skills`, the plugin from `lab-compute` to `lab`, and the docs site to
  <https://liuhlab.github.io/liulab-skills/>. The marketplace is still `liulab`.
- **Your per-user files moved too**, from `~/.claude/compute/` to `~/.claude/lab/`. While the
  old folder exists, the `lab-hpc` and `lab-edison` setup checks refuse and print the `mv`
  to run. They never move it for you, because it holds your Edison key.

### Upgrading

A plain update does not cross a rename. Run this once on each machine:

```bash
claude plugin uninstall lab-compute@liulab
claude plugin marketplace remove liulab
claude plugin marketplace add liuhlab/liulab-skills
claude plugin install lab@liulab
mv ~/.claude/compute ~/.claude/lab
```

Entries below this one keep the old names, because those releases shipped under them.

## 2026.10.0 — 2026-10-10

The setup pages no longer say how long the first Edison command takes.

### Changed

- **No build timings on the setup pages.** The README, the usage page and the `lab-edison`
  page each said how long the first Edison command spends building its environment. Nothing
  re-measured those figures, and the three copies had already drifted apart. Each page now
  says what the figure was for: the first command builds before anything is sent, so it can
  look hung and is not, and it builds once more after each update. (#47)
