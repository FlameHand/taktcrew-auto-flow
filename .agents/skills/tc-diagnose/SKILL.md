---
name: tc-diagnose
description: >
  Preparation stage of a TaktCrew board bug: reproduces the bug, finds its cause and writes it as the
  card's spec for the fix. Run by a board persona; not for a terminal session.
---

# tc-diagnose — bug → proven bug and its cause

Read `.agents/taktcrew/protocol.md` first; it binds every step. You prove and explain; you fix nothing and commit no
product code and no test.

This skill adds the project's own tools (the profile's commands, the language's runtime) to run the product and its tests.
Never write to a deployed environment.

Report with `report_progress`, stages `diagnose.reproduce`, `diagnose.cause`, `diagnose.spec`; `m` is 3.

## Step 1 — Read

`get_card`, all pages, with `sync`; your branch up to date (protocol §Up to date); the project's rules. No `Docs/project.md`
and an application exists → write the profile (protocol §The project profile). No application at all → `request_input`: there is
nothing the bug could be in. A card sent back from the build: its result says where the cause failed; start there. An earlier
spec is compared with the card as it reads now; the card wins.

## Step 2 — Reproduce

Make the symptom happen: a test or script you run and do not commit, or the running product. Record the exact steps, input and
output, and say which it was: **reproduced here**, or **evidence of the card only** (a log, a response quoted there) — never the
second as the first.

Not reproduced → `request_input`: what you tried, what you saw, what would help. It turns out to be intended → `request_input`
with the source that says so.

## Step 3 — Cause

Follow the failure to its origin and read every place you cite. The cause explains **every** observed detail, with `file:line`.
Search for the same defect elsewhere. What you could not prove is written as a hypothesis, with how the fix can test it.

## Step 4 — Write the spec

`Docs/cards/<key>/spec.md`:

```markdown
# <key> — <title>

## Symptom              what happens, and what should happen with the source that says so
## Reproduction         reproduced here | evidence of the card only; exact steps, input, output
## Cause                each claim with file:line; proven or hypothesis
## Same defect elsewhere   <places, or "none" with what was searched>
## Acceptance criteria
- AC1 — <the corrected behaviour a test can fail>
## Design               how to fix it at the cause
## Preserve             behaviour the fix must keep
## Verification         the test that is red before the fix, and its level
```

One read-only sub-agent gets the spec's path and the card's sources and tries to refute the cause: it opens the cited lines and
what they call, and names what the cause does not explain. Fix what you confirm. When none can be started, do it yourself and say
so.

## Step 5 — Publish

Drop every probe and stop what you started: `git status` shows the spec, the profile when you wrote it, and nothing else. Commit
`<key>: spec`, `push`. `report_result succeeded` with the default exit, `payload.artifact` = the spec's path, `resumeState` (`stage`
`diagnose.spec`, `branch`, `head`). The summary says how the bug was reproduced and what causes it.
