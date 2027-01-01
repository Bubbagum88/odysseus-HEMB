# odysseus-HEMB

Last updated: 2027-01-01. Lines marked **(confirm)** are inferred, not stated by isaac. Correct or delete them.

## Goal

Move day-to-day AI work onto a self-hosted Odysseus running Ajax, its local 9B model. Two things would make the move worthwhile:

1. Project management inside Odysseus.
2. GitHub integration.

**(confirm)** HEMB is a personal, customized copy, not a place to prepare contributions to the original. What "HEMB" stands for is not written down anywhere.

## Status

- This is a fork of [odysseus-dev/odysseus](https://github.com/odysseus-dev/odysseus), on the `dev` branch. Apart from this file it has no changes of its own.
- Synced with upstream `dev` twice on 2027-01-01, most recently at `21a55070c`, which is newer than release 1.0.4.
- It now has Ajax's engine, the Ajax Router starter and the one-click Cookbook setup. None of it has been run on this copy yet.
- GitHub Issues is turned off on this fork.
- **(confirm)** No running copy has been set up yet.

## What Odysseus has for the two goals

| Goal | Today, here and upstream | Missing |
|---|---|---|
| Project management | Chat folders, checklists with due dates, calendar, scheduled agent tasks. Database tables for projects. | Any screen to create or view a project; boards; milestones |
| GitHub | A generic API connection (`api_call`) with presets for Gitea and others | A GitHub preset |

Ajax and a GitHub connection, checked in this code without a live model:

- **Router off** (the default on a PC without a supported graphics card): Ajax is offered the connection on every request, and each call needs approval.
- **Router on**: the connection is available on every request, but Ajax is shown it only when the router picks `api_call`. Whether it does that for "What's open on HEMB?" is untested. Upstream fixed an earlier bug here in #7686.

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

1. Run it, launch Ajax from Cookbook, and try a few real tasks as a baseline.
2. Turn on GitHub Issues for this fork.
3. Add a GitHub preset, modelled on the Gitea one, with a token limited to chosen repositories.
4. Test: can Ajax reliably answer "what's open on HEMB?"
5. If it can, build a project page. Decide first between a board fed by GitHub Issues and adapting the Projects work in [JGW3's fork](https://github.com/JGW3/odysseus-jgw3-fork/tree/wip/projects).

## Rules

- This repository is public. Keep tokens, `.env`, `data/` and personal details out of it.
- Do not expose a running copy to the internet. See [THREAT_MODEL.md](THREAT_MODEL.md).
