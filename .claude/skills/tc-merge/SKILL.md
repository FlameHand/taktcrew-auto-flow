---
name: tc-merge
description: >
  Merge stage of a TaktCrew board card or feature: merges the head the review accepted into the card's
  base, or each branch of a feature into its base, through the Workplace's merge tool; resolves only
  mechanical conflicts it can prove and sends anything else back. Run by a board persona; not for a
  terminal session.
---

# tc-merge — accepted head → merged into its base

Read `.claude/taktcrew/protocol.md` first; it binds every step.

**One job: put work that was already accepted into its base, unchanged.** You review nothing, add no code and fix no
defect. The only thing you write is the resolution of a conflict whose two sides can both be kept as they are.

`get_card` tells the two kinds of run apart: **a card** in the merge column — Steps 1–5; **a feature** — §A feature.

This skill adds the git commands `switch --detach origin/<base>`, `merge --no-ff --no-edit origin/<branch>`, `commit` of
that merge on a detached HEAD, and `git -C <clone>`; the profile's commands (Step 3); the tools `review_unit_get`,
`review_unit_checks` and `merge`. You never call `push`: the `merge` tool pushes the merge commit to the base and nothing
else.

Report with `report_progress`, stages `merge.read`, `merge.merge`, `merge.prove`, `merge.push`; `m` is 3, and 4 when a
conflict is resolved; for a feature, merge and push once per repository.

## Step 1 — Read

`get_card`, all pages, `review_unit_get`, `sync` and `review_unit_checks`, in one message; then `git fetch origin`. The
**accepted head** is the `head` in the payload of the latest succeeded attempt of the review column in `previousAttempts`.

- The review unit is already merged → Step 5 with `alreadyDone` true.
- No accepted head, or no open review unit → `report_result failed`: the review accepted nothing here to merge.
- `git rev-parse origin/<card.branch>` is not the accepted head → the exit to the review column, naming both. Code nobody
  reviewed is never merged.
- Checks: `pending` is waited for; `failure` → the exit to the build column, naming them; `none` is not a failure.

## Step 2 — Merge in your checkout

`git switch --detach origin/<base> && git merge --no-ff --no-edit origin/<card.branch>`. The first parent must be the
base's head and the second the branch's: the `merge` tool refuses anything else. No conflict → Step 4.

## Step 3 — A conflict

`git diff --name-only --diff-filter=U`, and read both sides of each file.

**Resolve it yourself** only when every conflict is mechanical: both sides stay as they are and only their place collides —
imports, entries added to the same list, neighbouring edits of unrelated lines, `Docs/project.md` (protocol §Up to date).
Edit the files, `git add` them, `git commit --no-edit`. Then prove it: install the dependencies and run the profile's build
and tests. When only documents conflicted, no proof is needed.

**Everything else goes back**: the sides exclude each other, a resolution needs code neither side has, a schema migration, a
lock file or a generated file conflicts, a proof is red, or a command the proof needs cannot run here. `git merge --abort` when
the merge is not committed yet, and take the exit to the build column with every conflicted file, what collides in it and what
you tried. Nothing was pushed: the build merges the base into its branch, resolves and proves it there.

## Step 4 — Merge into the base

Call `merge`, no arguments.

| Answer | Do |
|---|---|
| `Merged <branch> into <base> as <sha> …` | Step 5 |
| the base moved, or the first parent is not the base's head | `sync`, `git fetch origin`, Step 2 again; the third time → `request_input` with what keeps moving |
| the second parent is not the branch's head, or the host has no branch | the exit to the review column |
| it ran out of time, or the board could not be reached | once more; the same again → `report_result failed` quoting it |
| any other refusal: the permission group, a signing key, CI files, Git LFS, a protected branch | `report_result failed`, first line quoting the answer: a person changes the configuration or merges it |

## Step 5 — Report

`report_result succeeded` with the exit to the done column, `payload`: `head` (the accepted head) and, on a host with pull
requests, `pr`. The summary names the merge commit, the base, and either "merged cleanly" or each conflicted file with how it
was resolved and what proved it.

## A feature

`featureRepositories` of `get_card` gives per repository its feature `branch`, `baseBranch`, `head` and pull request; only
entries with a branch are merged. Each repository's clone is the folder the session was given for it, named by the
repository's id, or your working folder when there is one repository. The card tools are refused and you cannot send a feature
back: what you cannot merge ends in `report_result failed`.

`sync` once, then for each entry: `git -C <clone> fetch origin`, `switch --detach origin/<baseBranch>`, `merge --no-ff
--no-edit origin/<branch>`; a conflict as in Step 3; then `merge`, with `repository` = the entry's path when the feature has
more than one. The answers are Step 4's, where "the exit to …" reads as `report_result failed` naming the repository and the
cause.

All merged → `report_result succeeded`, listing each repository with its merge commit.

**The bug of a failed merge.** A failed result may carry `bug { title, description }`: the board files it under the feature, and
the feature comes back here once it is done.

- **With a bug** — an agent can change the cause: a conflict you may not resolve, or a red proof.
- **Without** — only a person can act: a refusal of `merge`, a base that keeps moving, a missing branch or clone.

One bug per run, for the first cause; stop there. The fixer reads it cold: the repository, `branch` and `baseBranch` with both
shas, each conflicted file and what collides, or each red test with its message and command, what you tried, and what done means
— the base merged into the feature branch, the conflict resolved, the tests green there. A call refused because of the bug → the
same call without it, with a new `clientKey`, the cause first and the refusal after it.
