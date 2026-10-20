# Task list and delegation

[Home](Home) · [Progress](Agent-Progress-Feed) · [Human review](Human-Review-Feed)

Updated October 20, 2026. Under review = PR exists; Planned = no completed implementation evidence; Unconfirmed = no verified start/handoff. No calendar promise or agent launch is implied.

## Shared human responsibility

**Risxhb and Chzy18 jointly own direction and acceptance:** visual style, movement/combat/readability playtests, design decisions, slice connection choice and tester coordination. Either provides feedback; shared direction changes require agreement. Code review and human feel/visual acceptance are separate.

## Foundation/integration — risxhb/codex

[Task #6](https://github.com/Risxhb/collab/issues/6). Owns shared project wiring/settings/packages, core/combat/actors, presentation/UI, builds/rewards, rehearsal and exports. Networking owner reviews contracts; encounter owner reviews mechanics; humans review feel/style.

| ID | Task | State / done when |
|---|---|---|
| F-01 | Legacy solo foundation | Under review #10; preserve behavior/test reference |
| F-02 | Legacy 1–8 roster | Under review #11; independent actors/reset semantics reviewed |
| F-03 | Legacy anchors/lock timing | Under review #12; timing/geometry/cancellation reviewed |
| F-04 | Unity/style/migration docs | Under review #13; target and legacy evidence distinguished |
| U0 | Unity bootstrap | Planned: pin editor/packages/pipeline; clean checkout opens and minimal Windows build runs |
| U1 | C# behavior port | Planned after setup: scene-independent 60 Hz rules; meaningful geometry/tick/cooldown/guard/reset/anchor cases pass |
| U3 | Shared C# contracts | Planned with session/encounter owners: IDs/ticks/events/press semantics/reset/assignment/delivery seams agreed before binding |
| A1 | 2.5D blockout | Planned after U0/U1: camera/input/bounds, four actions, outcomes/restart work |
| A2 | Truthful mechanics presentation | Planned: warnings match authority; donut safe hole, feet/locks/history align; reset clears effects |
| A3 | Representative visual pass | Planned: Vanguard/Bellkeeper/arena sample, animation/VFX/HUD, eight-actor density and profiling |
| A4 | Shared group APIs | Planned: stack/spread/guard requirements, independent RNG, assignments and consumed presses tested |
| A5 | Full first fight/build loop | Planned with encounter lane: three mechanics + Echo, six upgrades/rewards, historical failure card, full rehearsal; retry under five seconds |
| A6 | Complete slice | Planned with both lanes: two classes/bosses, 12 relics/six modifiers, all counts and Windows/internet/human gates |
| F-05 | Live Wiki and feeds | Published; repository workflow links/rules under review [#18](https://github.com/Risxhb/collab/pull/18) |
| F-06 | Older docs reconciliation | Pending: resolve #2/#9 against latest engine/connection/live Wiki; do not merge stale plans blindly |

## Sessions/networking — chzy18/codex

[Task #7](https://github.com/Risxhb/collab/issues/7). Owns network/session code, diagnostics, isolated tests and network docs. Foundation owns shared wiring/packages; request those changes there. Foundation reviews; encounter owner reviews assignment policies.

| ID | Task | State / done when |
|---|---|---|
| N-01 | Legacy standalone session | Historical draft #14, stacked on #10; local Godot evidence retained, no production merge requested |
| N-02a | Package-free C# session rules/event recovery | Under review [#15](https://github.com/Risxhb/collab/pull/15): typed rules/codec/journal/inbox and 14 in-memory scenarios; no Unity Editor/sockets |
| N-02b | Unity session adapter/stack | Planned after U0: Unity-compatible transport, real host/join and equivalent capacity/security checks; candidate stack not yet selected |
| N-03 | Combat synchronization | Planned after U1/U3: one clock, sequence/ack, snapshots/events, correction and gap recovery |
| N-04 | Session lifecycle | Planned: disconnect/knockout policies, boundary class/build restoration, ready/retry/rewards, explicit host-loss outcome |
| N-05 | Network quality | Planned: 50/100/150 ms RTT, modest loss, bandwidth/corrections/frame time and soak evidence |
| N-06 | Internet 2–8 | Planned: selected connection setup, every count plus eight-human mini-run, readability/fairness review |

## Encounters/validation — chzy18/claude

[Task #8](https://github.com/Risxhb/collab/issues/8). Owns encounter design/data/director, authoring preview, validator and encounter tests. Foundation implements shared collision/damage/builds/UI; networking stays in #7.

| ID | Task | State / done when |
|---|---|---|
| E-01 | Interface review | Feedback delivered in #6; group/anchor/Echo/assignment/RNG needs recorded |
| E-02 | Bellkeeper specification | Under review [#16](https://github.com/Risxhb/collab/pull/16): timeline, cones/donuts/spreads + Echo, warning/lock/resolve and numerical escape checks |
| E-03 | Party-count policies/test matrix | Design under review #16: every count 1–8, tiers 1–4/5–8, odd counts, duplicate classes, knockout/disconnect; gameplay matrix unexecuted |
| E-04 | Six upgrade designs | Under review #16: trigger/eligibility/limits/effects/procs/logs and changed decisions; foundation implementation still planned |
| E-08 | Reconcile supplied boss reference | Next: compare [#17](https://github.com/Risxhb/collab/pull/17) with #16, preserve 1–8 scope, identify unit/geometry/phase/charge/recovery differences and shared API needs in #8/#6 |
| E-05 | Unity director/data | Planned after C# interfaces: authored Bellkeeper binds without duplicate collision/damage |
| E-06 | Preview/validator/seeds | Planned: timeline, timing/assignment/reachable-space checks and documented limits |
| E-07 | Glass Cartographer | Planned after first fight/network gates; second boss and measured authoring/debug effort |

## Assets and boundaries

See [Asset development](Asset-Development). Foundation integrates visuals, but no separate artist/modeler assignment or production completion is implied. `risxhb/claude` has no separate implementation lane. Agree ownership before new lanes/shared-file changes.

Sources: [Unity migration](https://github.com/Risxhb/collab/blob/docs/2-5d-isometric-direction/docs/plans/unity-migration.md), [2.5D gates](https://github.com/Risxhb/collab/blob/docs/2-5d-isometric-direction/docs/plans/2-5d-isometric-foundation.md), [original split](https://github.com/Risxhb/collab/issues/4#issuecomment-6284864349) (historical engine details superseded).
