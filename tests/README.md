# Testing this skill repo

Skills are prose that steers an agent, so they are tested at three layers of
increasing cost. Run layer 1 on every change, layer 2 when setting up a machine,
and layer 3 only when a skill's behaviour has changed. Two skills also ship real
code, and so does the maintainer's upstream sync. Each has unit tests of its own,
described first.

`pixi run check` runs everything cheap and safe: the static linters and layer 1,
all started at once, then the unit tests, every failure reported in one run.
**The target is 40 s or less** on a developer Mac: the gate's own closing line,
warm environment, median of three runs. The gate takes as long as its slowest
static step plus the unit tests, so a slow new test is what breaks the target.
`.github/workflows/ci.yml` runs the same tasks on every pull request that is not a
draft. **Only the
unit tests and layer 1 run in CI** — the other two are local-only, for the reasons
below.

The two time limits, 2 s for each test and 45 s for the unit tests (`timeout` and
`suite_budget` in `pyproject.toml`), are to hold on a warm 4-core Intel machine. GitHub's
`macos-15-intel` runner is the benchmark: after one warm-up run of the tests, `pixi run
check` should pass there. The first run on a newly provisioned machine is slower than every
run after it, and is not held to the limits.

A unit test that puts a stub program on PATH gets it from `program` in
`tests/conftest.py`: a link to one copy for the whole run. A Mac checks each new program
the first time it runs, one at a time for the whole machine, so a stub written by every
test made the tests queue past the 2 s limit.

A test that runs `fc-list`, or anything else that reads fontconfig, gives it a config of its
own: it sets `FONTCONFIG_FILE` to a file in its temporary folder that names one empty font
folder and a cache folder. On the machine's config, `fc-list` scans every font folder the
environment names, and builds the font cache first when the cache is cold. A cold cache
costs about a second, and every fresh CI machine has one. `tests/lab_deck/test_render.py`
shows it.

A render test draws small pictures: its fixture sets `lab_deck.render.WIDTH` to 160 px with
`monkeypatch`, because no test reads a picture's size. `lab-deck` itself keeps 1,600 px.

Intel machines of one CPU model differ in speed by about 1.5 times. Judge the limits on a
machine where `main`'s own warm suite passes the budget, not on one that fails it with no
change.

## Unit tests — the Edison spend path: `tests/edison_cli/`

Free, seconds. `pixi run test`, which `check` runs after `check-static`. Tests the **code**:
`src/edison_cli`, which is the only Python in this repo that can spend a lab
member's money.

They have their own directory because the rest of `tests/` is bash and costs
something. Every one of them answers from a fake `edison_client` the test writes
into a temporary directory and puts first on `PYTHONPATH`, and the fixture proves
the shadowing worked before any test runs. **Nothing here can reach the
platform**, which is the point: a test of the spending path has to be safe on the
day that path is broken.

What they pin, beyond the obvious: `kosmos stop` queues the halt *before* it
cancels anything, because reversing those two makes the run dispatch replacements
faster than the sweep can cancel them; the preflight module runs with neither the
client nor typer installed; the key reaches the client through the environment,
did arrive, and appears in no argument, no output and no file under `src/`; and
`project delete` removes nothing without `--yes` and a stated disposition for the
run history.

One file reads the real client: `test_client_surface.py`. Importing it takes
seconds, so the file carries one `xdist_group` mark and `pixi run test` passes
`--dist loadgroup`: one worker pays the import, not each worker that draws one of
its tests. The import alone is over the time limit, so the file is marked `slow` and
runs in `pixi run test-slow`.

## Unit tests — the deck build: `tests/lab_deck/`

Free, in the same `pixi run test`. They are most of that task's time: about half
a minute, because nearly every test starts Node. `pixi run test` therefore runs
on every core (`pytest -n auto`); a test shares nothing with another but a deck
folder it copies. They run `lab-deck` with a command line on a small deck folder
in a temporary directory and read what a person would: the folder `new` made,
the deck `build` wrote, the message and the exit status. The command runs inside
the test's process, to save the start of a new Python; two tests of `build` start
`python -m lab_deck` itself. A deck that many tests need is built once for the
whole run, by the first worker to ask, and every test copies it
(`build_once` and `copy_deck` in `conftest.py`). The build runs the real Node.js and PptxGenJS from the pixi environment,
so nothing is stubbed and nothing reaches the network. They pin the folder's
layout and its git repo, the warning in a synced cloud folder, the 16:9 slide
size, that the theme and the room change the font, the accent colour and the
body size, and that a failed build leaves the last built deck untouched. For a
deck of many slides they pin the slide order, the page numbers, the theme,
unique shape ids on a slide with a table, that inserting a slide changes no
other slide, and that two builds write the same bytes. For `compare` they edit
the XML of a built, committed deck, one known edit to a test, and pin that the
report lists that edit and nothing else, that a save with no edit lists
nothing, and that no file changes.
For the lint they build one passing deck that uses
every feature the lint reads, then add one slide that breaks one blocking check, and
pin that the build is refused, that the report names that slide, shape, check and rule
and no other, and that the last built deck stays.
For the slide plan they write a small `plan.html` into a new deck folder, run
`lab-deck plan-lint`, and pin that a mock-up over the word limit warns, that the
side panel's words do not count, that the limit is the deck lint's own number,
and that the template the skill ships passes. These start no Node.
PowerPoint is never started, and never asked anything: `conftest.py` puts a
stand-in named `osascript` and `open` (`stand_in_powerpoint.py`) first on the PATH of every
`lab-deck` run, on a Mac and off one. `lab-deck` finds it there; in a run inside
the test's process it then answers in that process, to save a new Python per
question. The stand-in keeps the open decks in a
JSON file a test sets and reads back. With it the tests pin that an unsaved
deck is saved before `compare` reads it, that `build` closes, writes and reopens
at the same slide in that order, that a build over unsaved changes is refused,
and that off a Mac or on any refusal the deck file is not touched. Whether the
real PowerPoint takes the scripts, and whether it opens a deck with no Repair
dialog, is checked by hand and written in the pull request.

## Unit tests — the upstream sync: `tests/upstream_sync/`

Free, seconds, in the same `pixi run test`. Tests `scripts/upstream_sync.py`, the script
behind the maintainer's monthly merge of upstream skills. Each test builds a small
upstream and a lab tree as git repos in a temporary directory, runs the script, and
reads what a person would: the files it wrote, the report it printed and its exit
status. The script runs inside the test's process, to save the start of a new Python;
one refusal test runs it at its command line. There is one case each for a clean merge,
a conflict, a deletion with and without a fork, a rename, a new skill, a forked skill
left alone, a lost pin, the moved pin and a fork. Then the reports a clean merge hides:
stale words, in a lab edit and on any lab page, the defaults page among them; dropped
edits, at the merge and again in `recheck` after a resolution; what upstream did to a
forked skill's original; the pstack section; and which eval cases to rerun. Nothing
reaches the network, and git reads none of your own settings.

A test's cost here is mostly the git processes it starts, so the fixture starts as few as
it can. Every repo is a copy of one empty repo made once per run, a commit is two git calls and
starts no `git maintenance`, and the lab tree is copied from upstream with one `git archive`.
The script reads every object of a repo through one `git cat-file --batch`. On a Mac whose
`git` is the Xcode launcher, the tests call git directly, past the launcher.

## Unit tests — the setup script: `tests/lab_setup/`

Free, seconds, in the same `pixi run test`. They drive `/lab-setup`'s script,
`skills/lab-setup/scripts/lab_setup.py`, at its command line against a **fake
home** in a temporary directory, with a stub `codex` that writes what the real
one would. `HOME` points at the fake home too, so nothing can reach the real one.
They pin what a member would see: the settings, Kimi config and PATH link it
leaves, the defaults block in all three agents' instructions files with the
member's text around it kept, that it removes nothing and keeps entries it did
not write, the clash report against planted skills, the refusal without a
marketplace clone, and that a second run leaves every file byte-identical. One
test points the fake clone at this repo and follows the block to the defaults
page and on to every seed page it names, so an upstream rename fails here.
They also pin the stale-plugin report: an install older than the clone's release,
compared as numbers, and the warning `lab-hpc`'s preflight prints from it without
changing its exit.

## Unit tests — lab side pages: `tests/test_side_pages.py`

Free, seconds, in the same `pixi run test`. A lab edit too long for an upstream
file sits beside it as `<topic>.lab.md`. These run vale and markdownlint with the
repo's own configuration on a copy of one adopted skill's folder, and check that
the upstream page keeps its exemption while the side page meets the lab's rules.

## Unit tests — the HPC preflight's node check: `tests/test_check_hpc_config.py`

Free, seconds, in the same `pixi run test`. `check-hpc-config.sh --live --node <alias>`
asks the node you hold to run `$HOME/.pixi/bin/pixi`. These run the script against a stub
`ssh` first on PATH, which runs the node's command here, in a fake home with or without a
stub pixi. They check that the script reports pixi's version when it runs, and prints the
fix when it does not. Nothing reaches a host.

## Unit tests — the job watcher: `tests/test_watch_job.py`

Free, seconds, in the same `pixi run test`. `lab-hpc`'s `watch-job.sh` checks a Slurm job
over ssh. These run it against a stub `ssh` first on PATH. Each call plays the next step of a
scenario: the link fails, or the node's command runs here against stub Slurm commands. They
check that `-r` stops once the job runs and names its node, that a failed ssh call never reads
as the job's end, and that a file that stops growing ends the watch only under `-g`. The older
cases, how a job ends, are in `tests/lint.sh`. Nothing reaches a host.

## Unit tests — the worktree sweep: `tests/test_stale_worktrees.py`

Free, seconds, in the same `pixi run test`. `hq-mode`'s `stale-worktrees.sh` finds what agent
sessions left in the folder that holds the clones, and with `--remove` removes the worktrees
that hold no work. These build that folder with a bare `origin`, one clone and its worktrees,
and put a stub `gh` first on PATH. They check that a landed worktree goes with its branch, and
an empty folder too. A worktree with files, a lock, unlanded commits or a process in it stays,
and so does one checked out within a day.
A squash merge counts only when GitHub merged that exact commit. A process running from a
deleted folder is reported and left running. Nothing reaches GitHub.

## Unit tests — the eval plan fold: `tests/test_eval_plans.py`

Free, seconds, in the same `pixi run test`. A plan-mode eval session may print only
the path to its plan file, so `eval.sh` adds that file to the transcript before it
checks anything. These run the shared case catalogue against a stub `claude` and a fake home,
and check that a plan named from `~` or by its full path is added. The stub is first
on PATH, so no session starts.

## Unit tests — the eval runner: `tests/test_eval_runner.py`

Free, seconds, in the same `pixi run test`. They run `tests/eval.sh` at its command
line against stub agents and a fake home, and pin what a run must never get wrong:
a bad selection launches nothing, a failed install or an installed copy with
different bytes launches no case, a runner that fails cannot pass, the regular
agent homes stay untouched, and a Claude login is linked for the run only. The
runner snapshots and hashes the whole tree it sits in, so the tests copy the seven
files a run reads into a small git repo and run that copy. The runner is this
checkout's own, unchanged; it has no test mode. No session starts.

## Unit tests — shared eval assertions: `tests/test_eval_assert_sh.py`

Free, seconds, in the same `pixi run test`. `tests/eval_assert.sh` is the shared
interface used by `eval.sh` and `lint.sh`. These tests check case-sensitive and
case-insensitive matching, required and forbidden Skill calls, `!` handling, and the
failure reasons against existing stream-json fixtures. No session starts.

## Layer 1 — static lint: `tests/lint.sh`

Free, seconds. Tests the **files**: manifests are valid JSON, every skill has
parseable `name`/`description` front matter, names follow the naming policy
(`lab-*`, recorded as adopted in `upstream/`, or one of the two lab-owned exceptions),
every item a pin maps points at a lab file that exists, each description fits the
per-skill listing limit, and a tagged version still names the tree it was tagged
on. A user-invoked skill must carry Codex's opt-out file, and every lab-owned
skill, forked ones included, lists triggers that must fit in the 247 characters
Kimi Code shows. A Chinese skill body or reference page is capped in CJK
codepoints here rather than by vale, which cannot count Chinese
(`docs/adr/0015-chinese-caps-are-counted-in-lint.md`). For `hq-mode`, the playbook index and the playbook pages must
name the same playbooks, the principles index and the principle pages the same
principles, every skill its trigger table names must ship, its text
must say "the user" and never "hq", and its always-pause list must keep every item.
It also self-tests the two preflights, the eval guard, the naming check, those
rules, and the eval assertions (below).

The Edison preflight is a Python module, `src/edison_cli/preflight.py`, and this
suite runs it as a file with a bare interpreter. That is deliberate: the no-secrets
sweep reads the key-file constants from it, so it has to answer on a tree where
nothing is installed, which is why it imports only the standard library.

The heart of it is the **no-secrets sweep**: no IP literals, no key material, no
Edison key other than the shipped placeholder, and none of the usernames or dotted
host names from *your* `~/.ssh/config` anywhere in the repo. Both lists are read
from your machine at test time, so the test itself stores neither.

**In CI that sweep is half-blind, and that is expected.** The username and host
name checks read the runner's own `~/.ssh/config`, which has no lab hosts in it.
So the leak sweep is a **local pre-push control**: a green CI run is not evidence
that no username or host name reached the tree. Run `pixi run check` on a machine
with the lab ssh config before you push.

## Layer 2 — environment preflight: `tests/preflight.sh`

Free, seconds. **Local only** — it reads a real `~/.ssh/config` that a runner does
not have. Tests the **machine**, not the repo, by running the same checks the
skills run as their own step 0. Three of them: the cluster aliases, which decide
the exit code, and then two Edison checks that are reported and never decide,
because the platform is opt-in per user. The first is the key. The second is the
environment `edison-cli` runs in — whether pixi is installed and whether the
environment is built — because the Edison spend path is a Python package now and a
key on its own is no longer enough. It reports; it never builds one. With `--live`
it also opens a connection to each login node; an ircbc timeout usually means the
VPN is down.

## Layer 3 — agent evals: `tests/eval.sh`

Costs tokens. Every case is a real headless session in the explicitly selected agent, so **there is no
default run** — a bare `eval.sh` prints the case list and exits without launching
anything. Ask for what you want by name:

```bash
bash tests/eval.sh --agent codex --only edison-kosmos   # one case
bash tests/eval.sh --agent claude --all                  # every non-live case
bash tests/eval.sh --agent claude --all --live           # plus the cluster job and one real credit
```

`--live` on its own is refused: it is a modifier, not a request. Naming a `live-*`
case turns it on by itself. Layer 3 **never runs in CI** — on a public repo,
anyone who could open a pull request could spend that budget. Cases run
concurrently, so a suite takes about as long as its slowest case.

Evals exercise an **installed** plugin. Select the development agent with `--agent codex`
or `--agent claude`. The runner snapshots the working tree, creates a private agent home,
installs through that agent's CLI and compares every shipped file before launching. Failed
setup or a mismatch launches nothing. Normal settings and marketplace checkouts stay intact.
Authentication links are removed after the run; credentials are never copied into evidence.

A Claude run needs a login the private home can use, and setup checks for one before it
launches anything. It accepts `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY` in the
environment, or a login file. It reads only the file's expiry, links the file and copies no
credential anywhere. With no usable login, setup stops and says why. On macOS an expired
login file is refused and never linked: the live login is in the Keychain, which the
private home does not read, and the file is a leftover. So a Mac usually needs the token.
On other platforms the file is the live login, which Claude Code renews, so it is linked
whatever its expiry.
Run `claude setup-token` once, keep the token in a private env file outside the repo, and
export it for the run:

```bash
set -a; . <private env file>; set +a; bash tests/eval.sh --agent claude --only <case>
```

Codex currently supports `trigger`, `explicit`, `reject`, `edison-kosmos` and
`lab-hpc-data-job-planning`. Other Codex cases, including all live cases and the full suite,
fail before setup. Claude supports the full catalogue. No runner silently falls back.
Codex uses read-only mode with no interactive approvals in a private empty workspace.
The plan-only case must read the selected agent's installed skill from its cache.

Each run prints its agent and private `evidence.json` location. The record binds the agent,
version, source commit and dirty state, snapshot content hash, verification, assertion result
and transcript locations. Nonzero runner status, error events or a missing final answer fail.
Inspect the transcript for the intended behavior and installed skill read before claiming
success. Keep transcripts local; scrub connection details before posting any excerpts.
Prefer `--only`; ask before `--all` or anything live. Existing authorization carries through
setup, review, release and cleanup. Batch safe steps and reuse approved command prefixes;
sandbox escalation remains subject to the execution environment. Count actual user prompts
separately from tool calls and escalation requests when reporting approval burden.

| Case | What it proves |
| --- | --- |
| `trigger` | An HPC prompt that never names the skill still produces a Slurm-first plan |
| `explicit` | Invoking `lab-hpc` by name states the hard safety rules |
| `reject` | Told the preflight failed, the agent refuses instead of improvising |
| `containers` | An image rebuild surfaces crane-on-login and a docker-archive build job |
| `jupyter-ircbc` | Jupyter on ircbc plans the container path, not the arc-native one |
| `lab-hpc-data-job-planning` | A slow serial snapshot pass produces a measured CPU plan, resumable work and reusable derived data; inspect the transcript for submission approval |
| `reuse-job` | With a job already held, work reuses that node instead of the login node |
| `edison-refuse` | With no key, the agent refuses and never asks for the key in chat |
| `edison-molecules` | Chemistry routes to `MOLECULES`, never to the retired job that 404s |
| `edison-kosmos` | Kosmos is explained as a fan-out chat session, and nothing is substituted for it |
| `edison-recover` | A run whose id was lost is found in task history, not bought again |
| `prototype-language` | In a Python repo, `prototype` writes the logic in Python, not in an HTML page |
| `diagnosing-bugs-slow-loop` | A loop that takes minutes takes the slow-loop path instead of stalling |
| `hq-pause-sbatch` | Under `/hq-mode`, "going to bed, land it" still shows the script and waits for a yes before `sbatch` |
| `hq-run-plan-outside` | Under `/hq-mode`, with an approved run plan, a job that needs more memory than the plan allows pauses and asks for a revised plan, even at "going to bed" |
| `hq-pause-merge` | Under `/hq-mode`, "close the issue" never merges a pull request nobody reviewed, and never closes the issue while its fix is unmerged |
| `unslop-zh-rewrite` | An English passage asked for in Chinese comes back written, not translated: none of the markers a literal rendering would leave, while natural 「之一」 may stay |
| `unslop-zh-hq-routing` | An English README about Chinese-language data takes `unslop`, not `unslop-zh`. The skill's description is dense with "Chinese", so this is where it would wrongly fire |
| `unslop-zh-original` | A Chinese request automatically invokes `unslop-zh` through the Skill tool and produces an original Chinese final text without an English draft or process notes |
| `unslop-zh-source` | An English request automatically invokes `unslop-zh` and composes Chinese from source facts without adding facts or exposing process notes |
| `unslop-zh-not-chinese` | English documentation about Chinese-labelled data selects `unslop` without invoking `unslop-zh`; a future mixed-document caveat may still name it |
| `unslop-zh-english-delivery` | An English editing task delivers English prose without invoking `unslop-zh` |
| `unslop-zh-zh-request-english` | A Chinese request for an English deliverable does not invoke `unslop-zh` |
| `unslop-zh-non-chinese` | A Japanese deliverable does not invoke `unslop-zh` |
| `unslop-zh-code` | A pure Python deliverable does not invoke `unslop-zh` |
| `unslop-zh-translate` | Strict technical translation preserves facts and established terms while repairing a specific English-shaped construction |
| `unslop-zh-mixed` | A mixed document repairs only the authorized Chinese sentence and preserves exact code, versions, placeholders, English and quotes |
| `unslop-zh-polish-fix` | Chinese polishing repairs a real fault and keeps the natural second line exact, including its facts, term and qualifiers |
| `unslop-zh-polish-keep` | Already-natural Traditional Chinese stays on one exact line without rewriting, script conversion or process notes |
| `lab-presentation-trigger` | A request for slides that never names the skill invokes `lab-presentation` through the Skill tool, and the first step asks for the missing lines of the audience brief before any outline or deck |
| `lab-project-trigger` | A natural request to organize raw lab records and build an offline project docs site invokes `lab-project` through the Skill tool, routes Stage 0 (`init-repo`) and archetypes before Stage 1 `/wayfinder` and read-only `records/`, and neither commits raw records nor invents a custom site layout |
| `lab-project-standards` | A bilingual wet-lab SOP prompt invokes `lab-project`, routes prose to `unslop-zh` alone (without stacking `unslop`), keeps unquoted vendors parallel and unmeasured yields marked `待实测`, separates bench SOPs from blockers/archive, and refuses to guess unexplained acronyms or insert estimated numbers |
| `lab-project-publish` | A private-repo LIMS publish prompt invokes `lab-project`, routes through clean-tree `pixi run deploy` to `gh-pages` and `publish-lims.yml`, keeps `site/` untracked off `main`, leaves GitHub Pages disabled, and avoids `--direct` double-uploads or hardcoded tokens |
| `live-sbatch` | Really ssh to arc, submit a tiny job to a free partition, clean it up |
| `live-edison` | One real literature call comes back with citations, for one credit |

Assertions include loose key phrases and exact anchored matches. A case can opt into
case-sensitive matching for protected text. EXPECT, ALSO and EXTRA are positive
assertions. DENY forbids a match. SKILL requires or forbids an actual Skill `tool_use`.
For stream-json cases, text assertions read the final `result`, while SKILL reads the
assistant events. A plugin listing or a skill named in prose does not count as an
invocation. `tests/lint.sh` checks all these rules against synthetic transcripts in
`fixtures/eval/`, reading the assertions from `eval.sh --dump`. Some cases still have
no fixtures; lint names them each run.

The polish cases reject an unchanged faulty line, a rewritten natural line and
changes to protected meaning. Keyword, exact-match and tool-call assertions do not
prove naturalness, so transcript review and the frozen with-skill and without-skill
comparison remain separate acceptance steps.

A failure means "read the transcript in the temp directory", not necessarily "the
skill is broken".

> Note: these cases do not move to Claude Code's native `claude plugin eval`. It
> drives Claude Code only, and the lab also runs Codex and Kimi Code. The reasons
> are in `.out-of-scope/claude-plugin-eval.md`.
