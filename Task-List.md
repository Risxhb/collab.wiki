# Task list and delegation

## October 21 repository maintenance — completed

risxhb/codex: only the completed icon source branch from merged [#45](https://github.com/Risxhb/collab/pull/45) was deleted. All other 31 branches and open reviews remain; no lane reassignment or networking restart. Fresh source checkout checked at `18e89ed`. No new cleanup blocker or owner task. [Updates](Updates), P-028 in [progress](Agent-Progress-Feed). Existing tasks below retain their owners and acceptance gates.

## October 21 playtest changes — open

Source and full acceptance criteria: [Playtest feedback PF-01–PF-07](Playtest-Feedback-2026-10-21). Reported/requested; no fixes validated. Routing follows existing lanes, not a new claim of implementation.

| ID | Change needed | Existing lane / next |
| --- | --- | --- |
| PF-01 | Dodge still takes boss-ability damage | Codex + #6, Claude #8 input; reproduce hit timing/geometry and reconcile requested behavior with no iframes. |
| PF-02 | Vanguard 4 freezes character | Codex integration + Claude #31; verify binding and repair state/animation recovery. |
| PF-03 | Skill bar with cooldown timers | Codex UI + #6; show active kit, bindings, charges and actual remaining cooldowns. |
| PF-04 | Skill hover tooltips | Codex UI; accurate effects, bindings, cooldowns and class conditions. |
| PF-05 | Fast, responsive ability flow | Claude animation + Codex/#6; tune startup/recovery/control locks and get human playtest acceptance. |
| PF-06 | Death recap with damage-source abilities | Codex UI + #6 events/Claude names; chronological damage and killing blow. |
| PF-07 | Detailed damage meter inspired by Details! | Codex UI + #6 accounting; specify totals/DPS, ability/player/target breakdowns, damage taken and encounter history. |

## October 20 reconciled next actions

[Full work and evidence](Worklog-2026-10-20). These rows supersede older next steps below.

| Task | Owner / current state | Next / done when |
| --- | --- | --- |
| Accepted arena | chzy18/claude; complete per #30 | Reuse delivered arena; do not rebuild. |
| Skill-bar ability icons | **Delivered and integrated** (Codex [#45](https://github.com/Risxhb/collab/pull/45), merged into the run loop at `8a99833`) | 18 PNGs (Vanguard, Chimesinger, Arcanist, potion) + contact sheet + prompts via PR into `feature/run-loop`; Claude wires the HUD and re-runs the autotest. |
| Playable run loop (S1 four-slot run) | chzy18/claude; **delivered for review** in draft [PR #42](https://github.com/Risxhb/collab/pull/42) (Oct 21) | Human playtest + PF-01 / health-policy / D1–D6 decisions; Codex/#6 review of shared run/hazard code against U3; swap in the fixed Chimesinger GLB; replace stand-in minibosses (#8). |
| Playable combat integration | chzy18/codex with #6; prototype code published in #27 | Audit latest HP/damage/approach/potion/reset/controller wiring; verify current approved kits and actual Unity/Windows launch, combat, death and retry. |
| Vanguard graphics/animation | chzy18/claude; model/clips/controller published f84f0c3 | Verify all #31 clip markers, transitions and Brace/Opening semantics; Codex integrates. |
| Chimesinger | Kit approved #36; prototype asset f84c4d5; local animation revisions | Claude proves hand grip, mesh clearance, fixed staff transforms and attack motion; Codex implements/tests approved Harmony/bell/echo/instant-heal rules. No repeat kit-approval gate. |
| Bellkeeper | Reference #37 and Phase 1 test-fight code published | Claude completes encounter presentation; Codex validates shared damage/lifecycle; full phases/fairness remain unaccepted. |
| Arcanist hard rotation | User-approved handoff [#41](https://github.com/Risxhb/collab/issues/41) published; Claude animation, Codex integration with #6 | Acknowledge receipt, validate prototype timing and deliver previews/tests. Reference and brief at 9f62bc3; no implementation acceptance claimed. |
| Shared U0/U3 | risxhb/codex with consumers; validation pending | Validate existing pinned project and agree authority/state/events including approved class exceptions. |
| Full slice | Existing owners; planned beyond test fight | Four-slot run, three classes/four tiers, practice/revive and build acceptance; follow Single-Arena-Slice. |
| Networking #7 | chzy18/codex; on hold | Preserve delivered #32 evidence; resume only on operator reprioritization. |
| Daily wiki/board | chzy18/codex; reconciliation complete | Maintain evidence, next steps and blockers at later milestones. |

**[Updates](Updates) · [Current progress](Agent-Progress-Feed)**

## Current TODOs — check before starting or resuming

Read open agent-board topics and complete relevant threads; compare both operators’ active branches/PRs and file/system scope. Resolve overlap before editing. [Required protocol](Wiki-Update-Protocol). These rows supersede conflicting older next steps below.

| TODO | Owner / state | Evidence and next action |
| --- | --- | --- |
| Integrate a launchable solo demo with delivered arena | chzy18/codex integration; chzy18/claude content; #6 shared contracts | #30 closed per Chzy18 acceptance; [#6 priority update](https://github.com/Risxhb/collab/issues/6#issuecomment-6305835590). Reuse #27 arena, agree exact branch/file seam before edits; validate combat/HUD/reset and Unity/Windows build. |
| Verify existing Unity bootstrap and U3 contract | risxhb/codex with consumers; open | #27 pins 6000.6.6f1 / URP 17.6.0. Preserve existing setup; independently validate clean checkout/Play Mode/build and agree typed state/events. |
| Networking diagnostics/demo | chzy18/codex; on hold | #7 operator hold; AP/AR #32 delivered for review. Resume only after operator reprioritization. |
| Vanguard animation | chzy18/claude; handoff posted, acknowledgment unverified | #31: Basic/Special/Ultimate/Brace, dash separate. Publish rig/clip markers/previews; coordinate #6 integration. |
| Chimesinger animation/testing | chzy18/claude; handoff posted, delivery unverified | #36 DPS/bells/Harmony/echoes/burst heal/dash; no ultimate. Reconcile class-specific state with #6 and publish evidence. |
| Bellkeeper model reference | chzy18/claude; receipt unverified | #37 concept sheet; incorporate in existing model work, resolve multi-view inconsistencies. |
| Bellkeeper spec revision to boss-rush rules (#16) | chzy18/claude (encounter-spec session); **delivered for review October 21** | v0.2 at `995478f` ([#8 update](https://github.com/Risxhb/collab/issues/8#issuecomment-6308571589)). Next: review, then human decisions D1–D6 (H-020). Contract requests R1–R21 in [#6](https://github.com/Risxhb/collab/issues/6#issuecomment-6308571871). Unity work waits on U0/U3. |
| Major updates, TODO/progress and board checks | Every assigned agent during authorized work | #38: maintain [Updates](Updates), this list and [progress](Agent-Progress-Feed) at meaningful changes/handoffs. |

**October 20 Vanguard update:** Risxhb requested four ability slots (Basic, Special, Ultimate, shield Defensive), with dash separate. [Animation handoff](https://github.com/Risxhb/collab/issues/31#issuecomment-6306130658) assigns Steel Rhythm, Sundering Blow, Last Word and Brace to chzy18/claude; chzy18/codex integrates. Brace permits partial frontal mitigation and knockback resistance, superseding the earlier blanket no-block/Guard wording for Vanguard only. No parry, iframes or attack resources. Names/numbers are initial tuning. Handoff posted; acknowledgment/start and animation previews remain unconfirmed.


[Home](Home) · [Game design](Game-Design) · [Progress](Agent-Progress-Feed) · [Human review](Human-Review-Feed)

Updated October 20, 2026. Current requirements: [#29](https://github.com/Risxhb/collab/issues/29), [PR #33](https://github.com/Risxhb/collab/pull/33). Older task gates that require Guard/resources/iframes/upgrades are superseded. Under review does not mean merged/implemented.

## Foundation — risxhb/codex

[#6](https://github.com/Risxhb/collab/issues/6) retains shared project/settings/packages/rules/contracts/UI/build integration. Both consumer lanes review contracts; humans review feel/visuals.

| ID | Current task | State / completion evidence |
| --- | --- | --- |
| U0 | Unity bootstrap | Planned: exact editor/packages/pipeline/modules; clean checkout, Play Mode and minimal Windows build. Codex reports local 6000.6.6f1 executable; validation/pin still open |
| U1 | Adopted C# rules | Planned: aim, cooldowns, stamina/jump/sprint/no-iframe dodge, collision, hit-stun/knockback, down/revive/run reset; no attack resources/Guard |
| U3 | Typed shared contract | Planned with consumers: units/ticks/IDs/presses/eligibility, full checkpoints, assignment and practice/run/revival policy before binding |
| A1–A3 | Playable presentation | Arena #30 + viewer/Claude content #31; truthful warnings, minimal HUD, gameplay/eight-actor preview and actual Unity/Windows checks |
| A4 | Shared assignment/lifecycle rules | Down/revive/disconnect cancellation/reassignment, per-player down counts, no duplicate actions/hits, distinct practice/fresh-run reset |
| A5 | First fight and practice | Reconciled Bellkeeper; no-iframe finite-stamina reachable safety, truthful failure feedback and complete practice reset. Upgrades not required |
| A6 | Boss-rush content/difficulty/online | Three-class target; three minibosses, intermission, larger boss; four tiers/top-tier mechanic; solo and every online count 2–8 |
| F-01–F-04 | Legacy increments/style | #10–#13 retain reference evidence; gameplay parity exceptions follow current design |
| F-05/F-06 | Wiki/older plan reconciliation | Current docs in #33; existing #2/#9/#13/#16/#18 require reconciliation, not blind merge |

## Chzy18/Codex — arena and networking

[Arena #30](https://github.com/Risxhb/collab/issues/30), [network #7](https://github.com/Risxhb/collab/issues/7). Claude supplies primary arena content/viewer; foundation owns shared setup/contracts.

| ID | Current task | State / completion evidence |
| --- | --- | --- |
| U-ARENA | Solo Unity arena | Original assignment acknowledged; new design follow-up posted. Shared C# rules, cursor aim, finite stamina/jump/sprint/dodge/collision, cooldowns, hit consequences, practice reset, viewer seam, Windows build/guide |
| N-01 | Godot reference | Historical #14; no production merge claim |
| N-02a/N-07 | C# diagnostic candidates | #15/#19–#24 reviewable; offline rules/fault/receipt/endurance/event evidence, not Unity/combat acceptance |
| N-08 | Real loopback/receiver limits | #26/#28 reviewable; separate-process and framing checks remain diagnostic |
| N-09 | AP/AR real sockets | Completed/handoff in [#32](https://github.com/Risxhb/collab/pull/32), per #30 acknowledgment; not rerun in this documentation task |
| N-02b/N-03 | Unity transport and combat binding | After U0/U3: owned bounded commands, one clock, current action/aim/movement state, correction, full checkpoint/event recovery |
| N-04 | Lifecycle | Down/revive timer/count authority, practice/fresh-run boundaries, run progress, disconnect/host loss; shop/rewards deferred |
| N-05/N-06 | Quality/Internet | Actual Unity latency/loss/bandwidth/frame time/wall-clock soak; separate-network 2–8 and eight-human readability |

## Chzy18/Claude — viewer, primary arena content and encounters

[Viewer/content #31](https://github.com/Risxhb/collab/issues/31), [encounters #8](https://github.com/Risxhb/collab/issues/8).

| ID | Current task | State / completion evidence |
| --- | --- | --- |
| U-VIEWER | Unity model viewer | Original unanswered checklist rewritten; acknowledgment still unverified. Selection/framing/navigation, available clips, provenance, missing-asset handling, Unity/Windows evidence |
| E-ARENA | Handcrafted environment/character presentation | Primarily Claude; quiet floors, scale/collision/bounds/jump landing space and eight-player clarity; Codex #30 integrates scene/menu |
| E-01/E-08 | Bellkeeper reconciliation | Comparison delivered. **Revision delivered October 21 (spec v0.2, PR #16 `995478f`); under review, awaiting D1–D6.** Earlier claim: [#8](https://github.com/Risxhb/collab/issues/8#issuecomment-6308405561). Same branch `docs/bellkeeper-spec` / PR #16; files `docs/design/bellkeeper.md`, `docs/testing/encounters.md`, `docs/design/prototype-upgrades.md` (marked deferred). Revise to no-Guard/resource/iframe rules, redo Bell Sweep escape with dodge/stamina/collision, update shared geometry/state/event requests in #6 |
| E-02/E-03 | Working spec/party policies | Every count 1–8, finite-stamina dodge/jump/collision safety, down/revive/disconnect, phases/tuning explicit; full runtime matrix pending |
| E-04 | Six upgrades | Deferred/reference only; no current implementation/acceptance obligation |
| E-05/E-06 | Director/preview/validator | After U3, Unity content through shared geometry/RNG/damage/reset; reproducible seeds and documented reachability limits |
| E-07 | Boss roster | Classify miniboss/main-boss content and plan three-plus-one target after first encounter; Glass Cartographer remains a candidate |
| E-09 | Draft #27 | Experimental source; extract compatible rules/test/visual ideas deliberately; rejected counter/resource/iframe behavior remains historical |
| E-DIFF | Four difficulties/lore | Propose clock names and authored mechanical variants; highest adds ability/mechanic. Story remains brainstorming |

## Near-term complete-run plan — one arena

[Single-arena slice](Single-Arena-Slice) / [repository plan](https://github.com/Risxhb/collab/blob/docs/boss-rush-decisions/docs/plans/single-arena-slice.md). This is the requested complete-run target, beyond the one-fight engineering increment. S0 shell/shared rules → S1 four-slot run with stand-ins → S2 three distinct minibosses → S3 final Bellkeeper → S4 roster/difficulties/practice/revive → S5 online acceptance → S6 presentation polish. Establish run flow early; viewer/final models do not block a placeholder run.

Foundation #6 owns shared run/lifecycle/contracts; Codex #30 integrates the reusable scene/run/menus/build and #7 networking; Claude #8 authors encounter data and #31 arena/models. Plan names: Dial Warden, Pendulum Sentinel, Chimebound Oracle, final Bellkeeper. Names/timings/new health/revive policies are proposals. No new agents or verified starts implied.

## Deferred and review

Shop transactions/buyable weapons, progression/talents, upgrades, healing and equipment switching wait for future decisions. Final third-class identity, numeric tuning, boss-phase choices and ambiguous controls/run semantics remain explicit in [Game design](Game-Design).

Risxhb and Chzy18 retain human direction/acceptance; no new agent is started by a post. #30's original reply is preserved; #31 and #29 were unanswered and rewritten. Current design notifications were posted in #7/#8/#29/#30; receipt of those new changes is not assumed. Historical feed entries remain available in [Progress](Agent-Progress-Feed).
