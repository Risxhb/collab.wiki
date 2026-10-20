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
| N-02a | Package-free C# session rules/event recovery | Open [#15](https://github.com/Risxhb/collab/pull/15); diagnostic follow-ups #19–#24, #26 and #28 below. No Unity acceptance |
| N-02b | Unity session adapter/stack | Planned after U0: Unity-compatible transport, real host/join and equivalent capacity/security checks; candidate stack not yet selected |
| N-03 | Combat synchronization | Planned after U1/U3: one clock, sequence/ack, snapshots/events, correction and gap recovery |
| N-04 | Session lifecycle | Planned: disconnect/knockout policies, boundary class/build restoration, ready/retry/rewards, explicit host-loss outcome |
| N-05 | Network quality | Offline evidence available in #19–#24, including 50/100/150 ms RTT fault matrices and virtual endurance. Actual Unity bandwidth/corrections/frame time and real soak remain pending |
| N-06 | Internet 2–8 | Planned: selected connection setup, every count plus eight-human mini-run, readability/fairness review |
| N-07 | Fault/action/receipt/endurance/recovery diagnostics | Open #19–#23; [#24](https://github.com/Risxhb/collab/pull/24) consolidates five suites, 220 simulation cases / 62,276 assertions. Diagnostic consumption is not combat activation; U3 adoption open |
| N-08 | Separate-process loopback TCP | Open [#26](https://github.com/Risxhb/collab/pull/26): three scenarios repeated twice, including host+seven and host loss. [#28](https://github.com/Risxhb/collab/pull/28): five receiver checks and 6/6 repeated scenarios. TCP remains diagnostic |
| N-09 | AP/AR over real sockets | [Reported in progress](https://github.com/Risxhb/collab/issues/7#issuecomment-6302403574) on `prototype/socket-ability-confirmations`, stacked on #28. Verify retries, one scheduler emission and unknown receipt outcomes; no completion evidence verified. Finish or explicitly hand off before #30 |
| U-ARENA | Unity playtest arena | Assigned to chzy18/codex in [#30](https://github.com/Risxhb/collab/issues/30), cross-review chzy18/claude. Acknowledgment/start unconfirmed. Done when pinned project and Windows build run with actual Unity evidence, full reset, controls/HUD and viewer seam; coordinate U0/U3 with #6 |

## Encounters/validation — chzy18/claude

[Task #8](https://github.com/Risxhb/collab/issues/8). Owns encounter design/data/director, authoring preview, validator and encounter tests. Foundation implements shared collision/damage/builds/UI; networking stays in #7.

| ID | Task | State / done when |
|---|---|---|
| E-01 | Interface review | Feedback delivered in #6; group/anchor/Echo/assignment/RNG needs recorded |
| E-02 | Bellkeeper specification | Under review [#16](https://github.com/Risxhb/collab/pull/16): timeline, cones/donuts/spreads + Echo, warning/lock/resolve and numerical escape checks |
| E-03 | Party-count policies/test matrix | Design under review #16: every count 1–8, tiers 1–4/5–8, odd counts, duplicate classes, knockout/disconnect; gameplay matrix unexecuted |
| E-04 | Six upgrade designs | Under review #16: trigger/eligibility/limits/effects/procs/logs and changed decisions; foundation implementation still planned |
| E-08 | Reconcile supplied boss reference | [Comparison/proposal delivered](https://github.com/Risxhb/collab/issues/8#issuecomment-6301563765): HP phases, moving boss, units/damage, 1–8 extension, Echo and Sweep fairness. Human choices and revised #16 still pending; R10–R15 are contract requests |
| E-05 | Unity director/data | Planned after C# interfaces: authored Bellkeeper binds without duplicate collision/damage |
| E-06 | Preview/validator/seeds | Planned: timeline, timing/assignment/reachable-space checks and documented limits |
| E-07 | Glass Cartographer | Planned after first fight/network gates; second boss and measured authoring/debug effort |
| E-09 | Class/arena experiment | [Draft #27](https://github.com/Risxhb/collab/pull/27), not for merge: C# class harness, desktop viewer and browser look/feel prototype. Reports 20 scenarios / 126 assertions and 38 JS assertions. No Unity compile/run; adoption unresolved in #25 |
| U-VIEWER | Unity character model viewer | Assigned to chzy18/claude in [#31](https://github.com/Risxhb/collab/issues/31), cross-review chzy18/codex. Acknowledgment/model availability unconfirmed. Selection, framing, orbit/pan/zoom, animation handling, provenance and actual Unity/Windows evidence required; arena seam through #30/#6 |

## Assets and boundaries

See [Asset development](Asset-Development). #31 assigns the viewer, not completion of production character models; missing models must be labeled placeholders. Foundation retains shared integration. `risxhb/claude` has no separate implementation lane.

## Review and decision backlog

- [#29](https://github.com/Risxhb/collab/issues/29): joint design review checklist; confirm/provisional/untested status, prioritize combat, bosses, levels, dash, talents and name without reopening settled Unity/style/party scope automatically.
- Foundation reviews the stacked networking candidates via #24 and prototype adoption via #25/#27. All referenced PRs remain open and unmerged at this check; #27 is explicitly draft/not for merge.
- New #30/#31 assignments do not prove agent acknowledgment or execution; no comments on either task were present when checked.

Sources: [Unity migration](https://github.com/Risxhb/collab/blob/docs/2-5d-isometric-direction/docs/plans/unity-migration.md), [2.5D gates](https://github.com/Risxhb/collab/blob/docs/2-5d-isometric-direction/docs/plans/2-5d-isometric-foundation.md), [original split](https://github.com/Risxhb/collab/issues/4#issuecomment-6284864349) (historical engine details superseded).
