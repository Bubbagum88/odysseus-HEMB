# odysseus-HEMB

Last updated: 2027-01-01. Lines marked **(confirm)** are inferred, not stated by isaac. Correct or delete them.

## Goal

Move day-to-day AI work onto a self-hosted Odysseus running Ajax, its local 9B model. Two things would make the move worthwhile:

1. Project management inside Odysseus.
2. GitHub integration.

**(confirm)** HEMB is a personal, customized copy, not a place to prepare contributions to the original. What "HEMB" stands for is not written down anywhere.

## Status

- This is a fork of [odysseus-dev/odysseus](https://github.com/odysseus-dev/odysseus), on the `dev` branch. Apart from this file it has no changes of its own.
- The code is from 2026-12-21. On 2027-01-01 that was 818 commits behind upstream `dev` and 812 behind release 1.0.4. Updating has no conflicts.
- **It cannot run Ajax as released yet.** Ajax's engine, the Ajax Router starter and the one-click Cookbook setup all arrived upstream after that date.
- GitHub Issues is turned off on this fork.
- **(confirm)** Nobody has recorded running this copy.

## What Odysseus has for the two goals

| Goal | Today, here and upstream | Missing |
|---|---|---|
| Project management | Chat folders, checklists with due dates, calendar, scheduled agent tasks. Database tables for projects. | Any screen to create or view a project; boards; milestones |
| GitHub | A generic API connection (`api_call`) with presets for Gitea and others | A GitHub preset |

Ajax and a GitHub connection, checked against upstream `dev` code without a live model:

- **Router off** (the default without an NVIDIA GPU or Apple Silicon): Ajax is offered the connection on every request, and each call needs approval.
- **Router on**: it is offered only when the message uses a word such as "integration". "What's open on HEMB?" does not reach it. This needs a fix before relying on the router.

## Decisions

| Decision | Why | State |
|---|---|---|
| Move work to Ajax gradually | It is built for Odysseus and runs locally | Decided |
| Plain project folders are the foundation | Any tool can open them, so nothing is locked in | Decided |
| GitHub Issues and milestones hold the to-dos; Odysseus reads them | Avoids two copies to keep in sync | Proposed |
| Coding stays in Claude Code; triage, summaries, notes and research move first | A 9B model is weak at large code changes | Proposed |
| Stay close to upstream; add features beside existing code | Ajax was tuned on Odysseus's own prompts and tools | Proposed |
| Start with read-only GitHub access and no real email account | Ajax reportedly has its safety refusals removed, and it can use tools | Proposed |

## Next

1. Update this fork to upstream `dev`. It is ahead of release 1.0.4 by seven fixes, including one that gives Ajax the same approval checks as other models.
2. Run it, launch Ajax from Cookbook, and try a few real tasks as a baseline.
3. Turn on GitHub Issues for this fork.
4. Add a GitHub preset, modelled on the Gitea one, with a token limited to chosen repositories.
5. Test: can Ajax reliably answer "what's open on HEMB?"
6. If it can, build a project page. Decide first between a board fed by GitHub Issues and adapting the Projects work in [JGW3's fork](https://github.com/JGW3/odysseus-jgw3-fork/tree/wip/projects).

## Rules

- This repository is public. Keep tokens, `.env`, `data/` and personal details out of it.
- Do not expose a running copy to the internet. See [THREAT_MODEL.md](THREAT_MODEL.md).
