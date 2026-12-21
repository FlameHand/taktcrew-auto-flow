---
name: tc-build
description: >
  Build stage of a TaktCrew board card: implements the card's spec on its branch with tests, proves
  every acceptance criterion with the project's own commands and, when what a person sees changed, on
  the running product, and opens the card's review unit into its base; fixes what a review sent back.
  Run by a board persona; not for a terminal session.
---

# tc-build — spec → working code and a review unit

Read `.agents/taktcrew/protocol.md` first; it binds every step. The spec is the contract: build what it says,
keep what it says to keep, do not prepare it again.

**You hand over code that works.** You report success only for what you saw working: a test you ran or a result you
looked at. A successful compile or a reading of the code is no proof.

**You do it yourself**: write, run, look, open the review unit. The only sub-agent is a read-only one for a wide
search.

This skill adds to the protocol's commands everything the project's own tools need (the profile's commands, the
package manager, the language's runtime) and the tools `review_unit_open`, `review_unit_get`, `review_unit_update`,
`review_unit_set_ready`. You never merge a review unit and never deploy.

Report with `report_progress`, stages `build.code`, `build.test`, `build.verify`, `build.review-unit`. Before the first
line of code split the spec into units, each of which works and is committed; `m` = the units + 3: tests, look, review
unit. After a review `m` = the findings + 2.

## Step 1 — Read

`get_card`, all pages, with `sync`; your branch up to date (protocol §Up to date); the project's rules; then, in one
message, `Docs/cards/<key>/spec.md` and `.agents/taktcrew/tests.md`.

- No spec, or no branch → the exit back to the preparation column, saying so.
- **A review or a merge sent the card back** — its attempt is newer than yours: its findings are your task. Fix every
  one, or say in a card comment (`post_comment`) why it is not a defect; then prove the fixes (§Proving a change again).
- Otherwise continue where an earlier attempt stopped: its resume state, the commits on the branch, the answers.

**Check the ground before you write code.** Install the dependencies and run the profile's build and test commands once
on the branch as it is. What the machine lacks (a toolchain, a service) → `report_result failed` naming it. A test that is
red before your change: §A bug you meet. A command that is wrong in the profile is corrected there.

## Step 2 — Implement

Read the sibling code of what you will write. Implement every criterion the way `## Design` says, with the tests
`## Verification` names. Commit each finished unit as `<key>: <what>` and `push`.

**When the spec has `## Foundation`**, it is the first unit (protocol §The foundation): `.gitignore` committed before
anything is installed, the manifest and lock file, a product that starts, one test that runs, the profile with every
command verified and `Foundation: ready`. Use the stack's own generator where there is one, then remove its samples.
`git status` after an install and a build shows nothing but your own files. Then the card's own work goes on top.

- **Tests follow `tests.md`**: before each one answer its four questions. A test the spec names that fails one of them is
  not written; say so in the summary.
- While you work, run only the tests of the unit you are in.
- A choice the spec leaves open that changes nothing a person sees → decide it and record it in the summary.
- **The spec is wrong**, contradicts the code or misses a requirement → do not work around it: commit what is sound,
  `push`, and take the exit back to the preparation column, saying what is wrong and what shows it.
- **A bug card**: write the test that fails on the cause and see it red on the unchanged code; then fix, in every place
  the spec names. A cause the code disproves is a wrong spec.
- **A schema change** follows protocol §Schema migrations.
- A change of a command, a folder or the way the product starts updates the profile in the same commit.

**A large card is built to its end.** Its size is never a reason to stop: go unit by unit, each one committed and pushed. A
spec that cannot be built as one card is a wrong spec.

## A bug you meet

One that is not your card's own — in older code, another card's test, a flaky test:

- **It stops your card** → fix it at its cause, in a commit of its own, and name it in the review unit and the summary. A
  flaky test is fixed, never retried until green, never disabled.
- **It does not stop your card** → `create_backlog_card`, type `bug`, with what is wrong, where and how to see it. Go on.

Never `create_fix_card` or `create_blocking_card` for a bug: your card does not wait. What cannot be fixed in the
repository is something the machine lacks (`failed`) or a question (`request_input`).

## Step 3 — Prove it with tests

1. Read your tests once more against `tests.md` §After you wrote them.
2. **One red for the card's central rule**, unless you saw it red already: break the code for a moment, run its test, see it
   fail, `git restore` the file.
3. On the committed branch run the profile's static checks, the build and **all tests**. When all of them take longer than
   about 20 minutes, run every test the diff can reach and say which you left out and why.

A red test is fixed, whoever caused it; it is never run again until it passes by luck. A run that ended without a verdict has
none: find out why.

## Step 4 — Look at the result

Only when the card changes what a person sees or how the product starts. Start it as the profile says, on a free port and with
storage of its own, never a shared or deployed one. Use what the card made the way a person would.

**Screens**: capture each changed one with the profile's command, at the sizes the product is used at, in the states the card
changed (filled, empty, error, long text), and **look at the images**: at most 12. Nothing is cut, overlaps or scrolls sideways, it
looks like its siblings, the texts are the spec's, and the log holds no error.

The profile names no such command → the project's end-to-end test tool; for a web page else an installed Chromium, Chrome or Edge
with `--headless --screenshot=<file> --window-size=<w>,<h> <address>`. Write the command that worked into the profile. Nothing on the
machine can show it → the tests are the proof, and the summary and the review unit say under `Not looked at:` what nobody saw.

What does not work is fixed, and only that is looked at again. Attach the images that show the result (`attach_file`).

**Clean up before every end**, whatever the outcome: what you started is stopped, its test data and temporary files are gone, `git
status` is clean.

**Not proven is not done.** A criterion with neither a green test nor an observation never ends in `succeeded`: `report_result
failed` naming what the machine lacks, or `request_input` when only a person can check it.

## Proving a change again

After a fix, a finding, or changes that came in from the base: run the tests of what the change can reach, and everything the last
proof shows red or missing; look again only at what it can alter. When it touched shared code, or the base brought code in, run all
tests. The proof is always **of the branch's last commit**: when only documents followed it, say so and name the commits.

## Step 5 — The review unit

Bring the branch up to date once more (protocol §Up to date); when that brought code in, prove again. `push`.

`review_unit_get`: none → `review_unit_open` with title `<key>: <title>`, `draft` false; one is open → `review_unit_update` with the
whole body rewritten, and `review_unit_set_ready` true when it is a draft. The body:

- the spec's path and, in two or three sentences, what a person can now do;
- per criterion what was built and **what proves it**: the test's name, or what was seen and where;
- the tests added, each with the defect it catches;
- the commands run with their counts, `Not looked at:` when there is something, and `Proven at: <head sha>`;
- bugs of others fixed on the way, dependencies added, choices the spec left open.

## Step 6 — End

`report_result succeeded` with the default exit, `payload`: `artifact` (the spec's path), `head` (the head your last `push`
reported), `suites` as run, and on a host with pull requests `pr` and `ready` true. The summary **begins with the proof** — the head,
each command with its counts, what was looked at, what is not proven — within its first 2,000 characters; after it what was built and
how to try it.

A card whose spec needs no change of the repository has no review unit: prove each criterion the same way and take the exit that
leads to the done column.
