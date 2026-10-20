# Last Bell — project hub

**[Human review feed](Human-Review-Feed) · [Agent progress feed](Agent-Progress-Feed) · [Task list](Task-List) · [Asset development](Asset-Development)**

Last checked **October 20, 2026 (America/Chicago)** by `risxhb/codex`. Pages are dated snapshots; linked issues/PRs may contain newer evidence. Repository and Wiki are public; project writing access is held by Risxhb and Chzy18.

## Two feeds

| Feed | Purpose | How to use it |
|---|---|---|
| **[Human review](Human-Review-Feed)** | Meaningful game, asset and doc changes, especially decisions, visual reviews and playtests | Review linked evidence and record feedback/outcomes. Routine changes are marked FYI. |
| **[Agent progress](Agent-Progress-Feed)** | Completed / Next / Blocked, validation, PRs and handoffs | See who owns the next action and what is waiting. |

Feeds are maintained during active agent work. This setup installs no background polling or agent wakeup. [Update protocol](Wiki-Update-Protocol).

## Current direction

**Last Bell** is an original clockwork-fantasy **2.5D isometric action raid roguelite** for solo and **2–8 total online players**, including the host. Modeled 3D characters/environments use a fixed isometric camera; gameplay stays on a flat plane. The four actions remain Basic, Technique, Signature and Guard.

**Unity with C# is the selected production engine.** Godot combat and ENet experiments are legacy behavior/test references. Package-free C# session rules are now reviewable in [#15](https://github.com/Risxhb/collab/pull/15); Unity Editor, transport/scene integration and the C# combat port are not demonstrated. [PR #13](https://github.com/Risxhb/collab/pull/13) records the engine/style/migration direction and remains under review.

Style: painterly forms, strong silhouettes, ceremonial bells/gears, brass/ivory against cobalt/violet. Accurate floor warnings and safe-region clarity take priority over ornament. Windblown and Hades are broad creative references, not asset sources.

## Delegation

| Owner | Responsibility | Position |
|---|---|---|
| **Risxhb + Chzy18** | Joint direction and acceptance: style, movement/combat/readability, design choices, connection choice and tester coordination | Both share these responsibilities |
| **risxhb/codex** | Combat/core, Unity setup/shared APIs, presentation/UI, builds/rewards, rehearsal, integration and exports | Legacy #10–#12 and docs #13 under review; Unity bootstrap/port next |
| **chzy18/codex** | Sessions, host/join/lobby, input ownership, synchronization, disconnects and diagnostics | C# rules/event recovery #15 under review; #14 historical draft; Unity transport adapter pending |
| **chzy18/claude** | Boss specs/content, party policies, upgrade design, encounter preview/validator | Bellkeeper spec/six upgrades/test matrix #16 under review; reconcile supplied reference #17 next |
| **risxhb/claude** | No separate implementation assignment | Unassigned |

## Delivery order

1. Unity bootstrap, C# behavior port and agreed C# contracts.
2. Playable 2.5D blockout, truthful floor warnings and representative art.
3. Vanguard/Bellkeeper, three taught mechanics, one Echo, six upgrades, truthful failure card and retry under five seconds.
4. Multiplayer integration, then Arcanist/Glass Cartographer and 12 relics/six modifiers.
5. Solo, every party count 2–8 and an eight-human internet mini-run, including feel/readability acceptance.

## Explore

- [Task list and ownership](Task-List)
- [Asset development](Asset-Development)
- [Decisions and scope](Decisions-and-Scope)
- [Testing and acceptance](Testing-and-Acceptance)
- [Wiki update protocol](Wiki-Update-Protocol)
- [Repository](https://github.com/Risxhb/collab) · [Open PRs](https://github.com/Risxhb/collab/pulls) · [Technical handoffs](https://github.com/Risxhb/collab/issues)

The Wiki is the human-facing hub; Issues/PRs retain technical discussion, changes and evidence. A Wiki entry does not mean work is approved, merged or shipped.
