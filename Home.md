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

**Unity with C# is the selected production engine.** Adopted gameplay belongs in shared scene-independent C#, consumed by Unity and standalone tests. Unity owns scenes, controls, presentation and network integration. Browser prototypes remain optional experiments; Godot remains a historical behavior/test reference. [PR #13](https://github.com/Risxhb/collab/pull/13) records engine/style direction and remains open. U0 editor/package pinning, reviewed U3 contracts and actual Unity/Windows-build evidence remain outstanding.

## Latest progress — October 20

- **Networking:** [#15](https://github.com/Risxhb/collab/pull/15), [#19–#24 handoff](https://github.com/Risxhb/collab/pull/24), [#26](https://github.com/Risxhb/collab/pull/26) and [#28](https://github.com/Risxhb/collab/pull/28) are open, unmerged candidates. Reported evidence now includes five offline suites / 62,276 assertions, separate-process loopback TCP and receiver-limit checks. AP/AR socket work is [reported in progress](https://github.com/Risxhb/collab/issues/7#issuecomment-6302403574); no completion result verified.
- **Experimental classes/arena:** [draft #27](https://github.com/Risxhb/collab/pull/27) publishes C# class tests, a desktop viewer and browser Bellkeeper/Vanguard experiments. Standalone and browser checks are reported; Unity has not been compiled or run. Kit/boss values remain proposals.
- **New deliverables:** Chzy18/Codex owns the [Unity playtest arena #30](https://github.com/Risxhb/collab/issues/30); Chzy18/Claude owns the paired [Unity character model viewer #31](https://github.com/Risxhb/collab/issues/31). Foundation retains shared project/packages/contracts. No acknowledgment or delivery evidence on either task at this check.
- **Human design review:** [#29](https://github.com/Risxhb/collab/issues/29) gathers the decision checklist. Claude's [Bellkeeper comparison](https://github.com/Risxhb/collab/issues/8#issuecomment-6301563765) is delivered; reconciliation, Echo and Bell Sweep fairness decisions remain open. See [human queue](Human-Review-Feed).

All results above are attributed reports, not tests rerun for this Wiki update. No Unity, Internet or human acceptance is established.

Style: painterly forms, strong silhouettes, ceremonial bells/gears, brass/ivory against cobalt/violet. Accurate floor warnings and safe-region clarity take priority over ornament. Windblown and Hades are broad creative references, not asset sources.

## Delegation

| Owner | Responsibility | Position |
|---|---|---|
| **Risxhb + Chzy18** | Joint direction and acceptance: style, movement/combat/readability, design choices, connection choice and tester coordination | Both share these responsibilities |
| **risxhb/codex** | Combat/core, Unity setup/shared APIs, presentation/UI, builds/rewards, rehearsal, integration and exports | U0/U3 and networking/adoption review remain next; shared wiring stays here |
| **chzy18/codex** | Sessions/networking/diagnostics plus assigned solo Unity arena | #15/#19–#24/#26/#28 open; AP/AR socket experiment reported active, then arena #30; Unity adapter pending |
| **chzy18/claude** | Encounters/content/experimental visuals plus assigned Unity model viewer | Comparison delivered in #8; draft #27 experimental; viewer #31 assigned, acknowledgment unconfirmed |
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
