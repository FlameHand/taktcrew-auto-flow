# TaktCrew Auto Flow

The skills behind **Auto Flow (Demo)**, the starting flow template of [TaktCrew](https://taktcrew.dev). AI personas take a card from an idea
to merged code: **Prepare → Build → Review → Ready to merge → Done**.

The pack knows no language and no framework. The agents read them from your repository, or choose them with the first card, and keep what
they learned in `Docs/project.md`. It runs on **Claude** and on **Codex**. Take it as it is, then make it yours.

## Start

1. **Put the pack into your repository.** For a new project press **Use this template** on GitHub. For an existing one copy `.claude/`
   (Claude), `.agents/` and `.codex/` (Codex) to the repository's root. Commit to the **default branch** and push. Check that `.gitignore`
   does not exclude these folders.
2. **Create a project** on the board from the template **Auto Flow (Demo)**, connect the repository and give the project a slot on a
   [Workplace](https://taktcrew.dev/docs/workplace). That computer needs Git and the tools of your project: its language, its engine.
3. **Create a card**, say what you want, and move it to **Prepare**. The agents do the rest and ask when they need you.

**In an empty repository begin with one card, or one feature, and let it finish.** It lays the foundation the others stand on: the stack,
the folders, the first test. Name the stack in the card when you care which one it is.

## What is inside

| Persona | Skill | What it does |
|---|---|---|
| Sarah, Spec writer | `tc-prepare` | reads the code, writes the card's spec, asks what nothing answers |
| Anna, QA diagnoser | `tc-diagnose` | reproduces a bug and finds its cause |
| Benjamin, Developer | `tc-build` | writes the code and its tests, proves that it works, opens the pull request |
| Robert, Reviewer | `tc-review` | accepts the code or sends it back with what must be fixed |
| Maria, Merger | `tc-merge` | merges what was accepted |
| Daniel, Decomposer | `tc-feature-decomposition` | splits a feature into cards |

Every skill follows `taktcrew/protocol.md`: how to work with the board, with Git, with questions and with results. Beside it are the
engineering rules, the test rules and the rules of the four review lenses (`tc-review-defects`, `-data`, `-security`, `-performance`).

The specs of the cards land in `Docs/cards/`, the documents of features in `Docs/features/`.

## Make it yours

- **Your rules** go into `CLAUDE.md` or `AGENTS.md` at the root, and into `Docs/project.md`. They win over the pack's.
- **Change a skill** by editing its `SKILL.md`. **Add a step or a role** — a tester, a designer, a release — by writing a skill, then adding
  its persona and its column or card type on the board. How to write one, which results it returns and how they move the card:
  [Skills](https://taktcrew.dev/docs/skills).
- Used with both providers, a change goes into both copies: `.claude/` and `.agents/`.
- Agents cannot change these folders. A person does, on the default branch.
- Keep the `generation:` line of `protocol.md`: the Workplace compares it with what it supports.

## Codex

A persona runs on Codex once its **Provider** is Codex. The template's permission groups give Codex the sandbox mode `danger-full-access`: no
sandbox, as Claude's personas have none. Run them on a computer, or under an account, that you are willing to give to agents. In
`workspace-write` on Windows, Git hooks and Docker do not work inside Codex's sandbox.
