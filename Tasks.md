# Tasks

What's open right now. Remove a row when it's done and add a line to the [Changelog](/Changelog). History is in the [Archive](/Archive).

*Updated October 27, 2026 (Tutorial claimed, Tempo Tyrant as the ultimate fight, Pendulum Sentinel and Dial Warden, Arcanist glyphs, demo), October 26, October 25, from Chzy18's lane board (23:01) and Risxhb's handoffs. Every lane in detail: [lane board](https://proud-sky-0ea040010.6.azurestaticapps.net/).*

## Needs a human

| What | Who | Notes |
|---|---|---|
| Playtest the main player | Risxhb | `Play-Last Bell`, built from `feature/confrontation-menu` (`cbf2e3b`, on Azure): the refined main menu, the redesigned Arcanist and shared controls (LMB attack, RMB dash, 5 for the fifth slot), 120 fps rendering with VSync/FPS-cap settings, Boss Rush boss and miniboss rows, Tempo Tyrant, Metronome Court and the Chimebound Oracle. Boss mechanics may need a look after the frame-rate change (`docs/frame-pacing.md`). Last checks: Confrontation 110/0, menu flow 147/0, Oracle 68/0, Tempo Tyrant 134/0, run autotest 476/8 (the 8 were Aurelion v2 concept checks; that suite was removed on Oct 27). |
| Metronome Court flicker in motion | Risxhb | Measured flicker is down (floor 0.52% → 0.40%, during Oracle lanes 0.65% → 0.23%). Slab joints and the far parapet still alias faintly. |
| Tempo Tyrant Spiral Slices at Normal tempo | Risxhb | Not played yet. |
| Playtest Aurelion v4 | Chzy18 | Open: should Medium tighten too, and is Zenith Collapse at the centre too predictable? |
| Review Bellkeeper Ultimate phases 3–5 | Chzy18 | Plus two transitions. Practice-only until a human clear. Bellkeeper v2 was retired on October 25; parts of it live on in the Ultimate. |
| Approve Crucivar v3 and Sylvara v2 | Chzy18 | Both built and tested, on hold while the Bellkeeper and Aurelion are the focus. Crucivar has one timing-dependent test failure; Sylvara reads dark under the Verdant lighting. |
| Approve miniboss models (0 of 9) | Chzy18 | Meshy has run: all nine models are on Azure (`assets/miniboss-meshy-20261026`). Not approved art yet. |
| Decide miniboss mechanics and abilities | Chzy18, Risxhb | Needed before any ability or attack animation. Specs are v0.1. |
| Review Codex reports and art | Chzy18 | Ranged danger and the Aurelion solo check (Vanguard 0/180 solo), telegraph audit (6 fails), Ultimate guide check (37 findings), bot-video readability, repository cleanup plan, artwork QA (2 pass, 8 revise), 18 Ultimate job glyphs, phase-look, signature-moment and portrait sheets. Re-upload `gpt/04-bosses.md`. |
| Compare the Oct 21 Oracle stand-in with the shipped Oracle | Chzy18 | `feature/oracle-standin` (spec v0.1 phases, attacks and focused autotest) won't be merged: the current player already ships the finished Chimebound Oracle (design in `docs/bosses/chimebound-oracle.md`, test 68/68). Port over any ideas, attacks or tests worth keeping. The branch is kept in `F:\Chzy18 Clone Branches\chzy18-branches.bundle` and as `origin/feature/oracle-standin` in the local clones. |
| Push decisions for the icon sets | Chzy18 | Mechanic icons (28) and boss attack icons (20) are in the run loop and tested. |
| Link the design rules | Risxhb | Link `docs/design/content-rules.md` from AGENTS.md. Where a request conflicts with a settled rule, the rule stands. |
| Where to post the #6 shared-rules reply | Chzy18, Risxhb | Drafted; GitHub is retired. |
| Confirm Easy/Hard damage values | Risxhb, Chzy18 | ×0.6 / ×1.3 are placeholders. |
| Serif font for boss titles (e.g. Cinzel) | Risxhb | Needs a download decision. |
| How the Tempo Tyrant tutorial runs | Risxhb | Answers "how to explain hero abilities": the Tutorial teaches each class's rotation on the Tempo Tyrant. Decide between a guided, slowed fight with a prompt per lesson or separate short drills, and how the tutorial version differs from the ultimate version. |
| Name the top difficulty | Risxhb, Chzy18 | Beating the Bellkeeper on it unlocks the Tempo Tyrant ultimate fight. Working name: Ultimate (not final). Not in the game yet. |
| Playtest Pendulum Sentinel and Dial Warden | Risxhb | Practice launchers in the workspace. Mechanics are being made harder first. Open for Chzy18: do the Pendulum Sentinel's optional-catch weights count as a shared soak that must wipe when nobody takes it? |
| Open playtest reports PF-08–PF-11 | Risxhb, Chzy18 | Arcanist damage, boss-fight range, movement blur, round bounds in a square arena. Recheck in the current player. |

## In progress

| What | Owner | Next step |
|---|---|---|
| Push work to Azure | chzy18/claude | One PR per boss or feature into `feature/confrontation-menu`, only after a build and autotest. First up: the run-loop integration and the four area arenas (`integrate/arenas-dc808fc`). |
| Miniboss rigging: idle and movement (9) | risxhb/claude | Scale each model to its brief height, rig it, then make idle and movement clips. No ability animations until the mechanics are decided. Models: `assets/miniboss-meshy-20261026`. |
| Tutorial (Tempo Tyrant) | risxhb/claude | Claimed 27 Oct. Nine lessons: gameplay loop, moving and dodging, reading warnings, tempo, boss mechanics, phase changes, class rotations, difficulty, co-op (later). Outline on the [lane board](https://proud-sky-0ea040010.6.azurestaticapps.net/). Next: decide the format, then build lesson 1. |
| Harder Pendulum Sentinel and Dial Warden | risxhb/claude | Both are built as practice fights; their mechanics need to be harder. Pendulum Sentinel's harder pass (84/0) is uncommitted and not in `Play-Last Bell` yet. Dial Warden still needs music on his 120/150 BPM beat and glow on his stars. |
| Arcanist glyph revision | risxhb/claude | Pushed to Azure (`c71d50a`) and live on the [demo](https://risxhb.github.io/lastbell/) with the new skill icons; test player `builds/arcanist-20261026/r37`. Still to do: a human playtest, an Arcane Surge animation clip (the Astral Orb clip stands in) and rebuilding `Play-Last Bell`. |
| Chimebound Oracle follow-ups | risxhb/claude, chzy18 | Music on its 140/185 BPM grid; final model (Chzy18, Meshy). |
| Bring the consolidated docs to Azure | risxhb/claude | Decision log, design, contracts, Bellkeeper reference and co-op plan from old PR #73 (`docs/consolidated`). |
| Asset packs | chzy18/claude | Packs still download from GitHub Releases. Area 3, Area 4 and Sylvara packs pending. |
| Shattered Hour art passes | chzy18/claude | Critic 7/10, target 8. Asset pack to publish. |
| Chimesinger animation clips | chzy18/claude | Hit, Down and GetUp still to make. |
| Bellkeeper spec decisions D1, D2, D4, D5, D6 | chzy18/claude, humans | Spec v0.2 on `docs/bellkeeper-spec`. |
| Easy/Hard changes per boss | each boss owner | Longer warnings on Easy, one named extra mechanic on Hard. |
| Harder boss mechanics | risxhb/claude, chzy18/claude | Use the Rabbit and Steel study. |

## Later or on hold

- **Online co-op (2–8 players)**: networking is parked (loopback prototype on `prototype/socket-ability-confirmations`). Requirements are in `raid-simulator-plan.md`.
- **Verdant Chimes art**: parked at 7.5/10; its art files still need an asset pack.
- **Typed U3 shared contract**: a proposal in `docs/contracts/`, waiting for review.
- **Shop, upgrades, progression, remapping, story**: later, see [Game design](/Game-Design#later).
- **Tempo Tyrant ultimate fight**: the full fight as an incredibly hard superboss after the Bellkeeper is beaten on the top difficulty. Waits for that difficulty to exist.
- **Final models and rigs** for the Tempo Tyrant, the Chimebound Oracle and any stand-in bosses.
