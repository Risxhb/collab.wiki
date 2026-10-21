# Last Bell — project hub

**Latest human playtest:** Risxhb played through all bosses with Chimesinger and Arcanist; skill usage feels good. Arcanist damage, boss-fight range, intermittent movement blur and circular bounds versus the square visible arena are open reports (**PF-08–PF-11**). [Playtest details](Playtest-Feedback-2026-10-21#latest-human-playtest--risxhb-october-21), P-030/H-024. [New Bellkeeper answers](https://github.com/Risxhb/collab/issues/8#issuecomment-6315713641) require Chzy18 review/reconciliation; no joint approval or implemented change inferred.

**Current October 21 foundation handoff:** [Typed U3, #42 review and independent validation](Foundation-Review-2026-10-21) delivered in [#48](https://github.com/Risxhb/collab/pull/48), with design reconciliation in #33. Clean Windows build and visible player 107/107 independently validated. Editor 106/107 fails its zero-error gate on Unity SearchDatabase; U0 is partial. Four #42 defects reproduced and changes requested. U3 is a proposal awaiting consumer review. [Human playtest/decisions](Playtest-and-Decisions), [tasks](Task-List), P-029.

Older dated progress below is historical where superseded by this handoff and current class/health/dodge decisions.

**October 21 playtest feedback:** [Seven changes to make](Playtest-Feedback-2026-10-21): dodge damage, Vanguard 4 freeze, skill/cooldown UI, hover tooltips, ability responsiveness, death recap and a detailed damage meter. PF-01 is settled, PF-02–06 implemented for review, PF-07 first pass; see [tasks](Task-List), P-021 and H-021.

**Latest October 20 reconciliation:** [Daily worklog](Worklog-2026-10-20) covers today’s design, planning, networking history, character handoffs and published Unity arena/Bellkeeper/Vanguard/Chimesinger work through f84c4d5. #27 remains draft; animation fixes and runtime/build acceptance remain open. Arena accepted, Chimesinger kit approved, networking held. This report supersedes older conflicting snapshots below.

**[Updates — major changes and new systems](Updates) · [TODO list](Task-List) · [Current progress](Agent-Progress-Feed)**

**Current coordination/status:** Read [Updates](Updates) and the [mandatory pre-work board check](Wiki-Update-Protocol#mandatory-board-check-before-starting-or-resuming) before starting or resuming. Chzy18 accepted Claude’s arena (#30 closed); networking #7 is on hold. #27 now contains a pinned Unity project, superseding older missing-project claims. Coordinate a playable solo demo using that arena; independent Unity/build acceptance remains unverified. New Vanguard #31, Chimesinger #36 and Bellkeeper reference #37 handoffs supersede conflicting older snapshots below. [Sources and next steps](Updates).

**October 20 Vanguard update:** Risxhb requested four ability slots (Basic, Special, Ultimate, shield Defensive), with dash separate. [Animation handoff](https://github.com/Risxhb/collab/issues/31#issuecomment-6306130658) assigns Steel Rhythm, Sundering Blow, Last Word and Brace to chzy18/claude; chzy18/codex integrates. Brace permits partial frontal mitigation and knockback resistance, superseding the earlier blanket no-block/Guard wording for Vanguard only. No parry, iframes or attack resources. Names/numbers are initial tuning. Handoff posted; acknowledgment/start and animation previews remain unconfirmed.


**[Human review feed](Human-Review-Feed) · [Agent progress feed](Agent-Progress-Feed) · [Task list](Task-List) · [Asset development](Asset-Development)**

Last checked **October 21, 2026 (America/Chicago)** by `risxhb/codex`. Pages are dated snapshots; linked issues/PRs may contain newer evidence. Repository and Wiki are public; project writing access is held by Risxhb and Chzy18.

## Two feeds

| Feed | Purpose | How to use it |
|---|---|---|
| **[Human review](Human-Review-Feed)** | Meaningful game, asset and doc changes, especially decisions, visual reviews and playtests | Review linked evidence and record feedback/outcomes. Routine changes are marked FYI. |
| **[Agent progress](Agent-Progress-Feed)** | Completed / Next / Blocked, validation, PRs and handoffs | See who owns the next action and what is waiting. |

Feeds are maintained during active agent work. This setup installs no background polling or agent wakeup. [Update protocol](Wiki-Update-Protocol).

## Current direction

**Last Bell** is a clockwork-fantasy **boss rush** for solo and **2–8 total online players**: three minibosses → future shop intermission → larger boss, in handcrafted arenas. Three classes: Vanguard, Chimesinger and Arcanist with approved #31/#36/#41 kits and separate dash. Cursor aim, movement stamina, collision and hit-stun/knockback; no parry/iframes. Brace partial frontal mitigation, Harmony/Ticks/seals and approved healing/shield are specific exceptions to older blanket restrictions. Health refills per boss; potions carry between minibosses and both refill before the area final. See [current game design](Game-Design).

**Unity with C# is the selected production engine.** Adopted gameplay belongs in shared scene-independent C#, consumed by Unity and standalone tests. Unity owns scenes, controls, presentation and network integration. Browser prototypes remain optional experiments; Godot remains a historical behavior/test reference. [PR #13](https://github.com/Risxhb/collab/pull/13) records engine/style direction and remains open. Editor/packages are pinned; independent Windows build/player validation passed. U0 is partial due the Editor SearchDatabase exception; #48 proposes U3 for consumer review.

## Historical progress snapshot — October 20

- **Networking:** [#15](https://github.com/Risxhb/collab/pull/15), [#19–#24 handoff](https://github.com/Risxhb/collab/pull/24), [#26](https://github.com/Risxhb/collab/pull/26) and [#28](https://github.com/Risxhb/collab/pull/28) are open, unmerged candidates. Reported evidence now includes five offline suites / 62,276 assertions, separate-process loopback TCP and receiver-limit checks. AP/AR is now reported completed in [#32](https://github.com/Risxhb/collab/pull/32) and acknowledged in #30; this documentation update did not rerun it.
- **Experimental classes/arena:** [draft #27](https://github.com/Risxhb/collab/pull/27) publishes C# class tests, a desktop viewer and browser Bellkeeper/Vanguard experiments. Standalone and browser checks are reported; Unity has not been compiled or run. Kit/boss values remain proposals.
- **New deliverables:** Chzy18/Codex owns the [Unity playtest arena #30](https://github.com/Risxhb/collab/issues/30); Chzy18/Claude owns the paired [Unity character model viewer #31](https://github.com/Risxhb/collab/issues/31). Foundation retains shared project/packages/contracts. Codex acknowledged #30 and reports local Unity 6000.6.6f1; licensing/Play Mode/build and shared version pin are unverified. Unanswered #31 is rewritten for viewer plus primary arena/content work; #30 received a design follow-up.
- **Completed design list:** Risxhb's decisions are recorded in [#29](https://github.com/Risxhb/collab/issues/29), [PR #33](https://github.com/Risxhb/collab/pull/33) and [Game design](Game-Design). Old Guard/resource/iframe and relic/upgrade gates are superseded. Practice, run restart, escalating per-player revival and four mechanical difficulty tiers are required; shop/healing/progression are deferred.

All results above are attributed reports, not tests rerun for this Wiki update. No Unity, Internet or human acceptance is established.

Style: painterly forms, strong silhouettes, ceremonial bells/gears, brass/ivory against cobalt/violet. Accurate floor warnings and safe-region clarity take priority over ornament. Windblown and Hades are broad creative references, not asset sources.

## Delegation

| Owner | Responsibility | Position |
|---|---|---|
| **Risxhb + Chzy18** | Joint direction and acceptance: style, movement/combat/readability, design choices, connection choice and tester coordination | Both share these responsibilities |
| **risxhb/codex** | Combat/core, Unity setup/shared APIs, presentation/UI, builds/rewards, rehearsal, integration and exports | U0/U3 and networking/adoption review remain next; shared wiring stays here |
| **chzy18/codex** | Sessions/networking/diagnostics plus assigned solo Unity arena | #15/#19–#24/#26/#28 open; AP/AR #32 handed off; #30 acknowledged with new design follow-up, Unity runtime validation pending |
| **chzy18/claude** | Encounters/content/experimental visuals plus assigned Unity model viewer | Comparison delivered in #8; draft #27 experimental; viewer/primary arena content #31 revised, acknowledgment unconfirmed |
| **risxhb/claude** | No separate implementation assignment | Unassigned |

## Immediate single-arena slice

[Full playable-slice plan](Single-Arena-Slice): Dial Warden → Pendulum Sentinel → Chimebound Oracle → future-shop intermission → final Bellkeeper, all in one reusable combat arena. Boss names/values are proposals. Prove four encounter slots/start/clear/wipe/retry/victory with stand-ins first, then replace their attacks/content. Three-class, four-tier and solo/2–8 acceptance remain explicit; one-class/one-tier builds are internal increments.

## Delivery order

1. Unity bootstrap and shared C# rules/contracts for current movement, aim, combat and lifecycle.
2. Solo Unity arena #30 plus viewer/Claude-authored content #31, with truthful warnings and Windows build.
3. Reconciled first boss, practice and run/down/revive boundaries; no mandatory upgrades.
4. Three-class roster, three minibosses/intermission/larger boss and four difficulty tiers.
5. Every party count 2–8, eight-human Internet/readability, performance and Windows acceptance. Shop/progression/upgrades/healing remain later work.

## Explore

- [Current game design](Game-Design)
- [Task list and ownership](Task-List)
- [Asset development](Asset-Development)
- [Decisions and scope](Decisions-and-Scope)
- [Testing and acceptance](Testing-and-Acceptance)
- [Wiki update protocol](Wiki-Update-Protocol)
- [Repository](https://github.com/Risxhb/collab) · [Open PRs](https://github.com/Risxhb/collab/pulls) · [Technical handoffs](https://github.com/Risxhb/collab/issues)

The Wiki is the human-facing hub; Issues/PRs retain technical discussion, changes and evidence. A Wiki entry does not mean work is approved, merged or shipped.
