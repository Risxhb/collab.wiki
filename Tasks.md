# Tasks

What's open right now. Remove a row when it's done and add a line to the [Changelog](/Changelog). History is in the [Archive](/Archive).

*Updated October 24, 2026.*

## Needs a human

| What | Who | Notes |
|---|---|---|
| Playtest the main player with the UI polish | Risxhb | Then merge [PR #72](https://github.com/Risxhb/collab/pull/72) into `main` and retarget [PR #73](https://github.com/Risxhb/collab/pull/73) to `main`. |
| Review the consolidated docs | Risxhb, Chzy18 | [PR #73](https://github.com/Risxhb/collab/pull/73): decision log, design, contracts, Bellkeeper reference, co-op plan. |
| Tempo Tyrant listening and difficulty check | Risxhb | Haste should feel savage but fair; Normal Stop-Time hasn't been played; the mirror preview is faint. |
| Confirm Easy/Hard damage values | Risxhb, Chzy18 | ×0.6 / ×1.3 are placeholders. |
| Serif font for boss titles (e.g. Cinzel) | Risxhb | Needs a download decision. |
| How to explain hero abilities | Risxhb | The old hero-select screen is retired; pick a new way (e.g. in-run tooltips, a codex, a first-run tutorial). |
| Open playtest reports PF-08–PF-11 | Risxhb, Chzy18 | Arcanist damage, boss-fight range, movement blur, round bounds in a square arena. Recheck in the current player. |

## In progress

| What | Owner | Next step |
|---|---|---|
| UI polish and one-menu consolidation | risxhb/claude | In `Play-Last Bell`. Playtest, then commit to the main player. WebGL build not done yet. |
| Metronome Court live Boss Rush stage + orbit camera | open | Prompt ready: `docs/ui-polish-20261023/metronome-court-showcase-stage-prompt.md` (workspace). Coordinate with the Metronome Court revamp. |
| Boss-choice scene for Boss Rush | open | Boss step is a placeholder on the main menu; scene design to come. |
| Tempo Tyrant Stop-Time / Severance | risxhb/claude | Commit with the UI polish after playtest. |
| v2 ability sets: Aurelion, Bellkeeper, Crucivar, Sylvara | chzy18/claude | On `feature/*-abilities-v2`. Bring each set into the main player once its checks pass. |
| Bellkeeper spec decisions D1, D2, D4, D5, D6 | chzy18/claude, humans | Spec v0.2 on `docs/bellkeeper-spec`. |
| Easy/Hard changes per boss | each boss owner | Longer warnings on Easy, one named extra mechanic on Hard. |
| Harder boss mechanics | risxhb/claude, chzy18/claude | Use the Rabbit and Steel study. |

## Later or on hold

- **Online co-op (2–8 players)**: networking [#7](https://github.com/Risxhb/collab/issues/7) is on hold. Requirements are in `raid-simulator-plan.md`.
- **Typed U3 shared contract**: a proposal in `docs/contracts/`, waiting for review.
- **Shop, upgrades, progression, remapping, story**: later, see [Game design](Game-Design#later).
- **Final models and rigs** for the Tempo Tyrant and any stand-in bosses.
