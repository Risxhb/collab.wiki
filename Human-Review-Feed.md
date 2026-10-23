# Human review feed

## 2026-10-23 — H-028 — Arena showcase visual/listening playtest

**Local draft / risxhb/codex, operator Risxhb.** [Five-arena menu showcase](Menu-Showcase-2026-10-23): exact mainmenu3.wav first; 15-second passing-building wipes; 3/4/5/6/8-player casts, cached for smooth swaps; one combined menu scene first in build settings. **Completed:** local integration b012c27; Windows/Web builds 0 errors/40 warnings; exact Windows 131 showcase + 563 flow, zero runtime errors, materials 392 to 392; local browser selection/combat/pause/return checks; generated demo deployed at Pages b4304e6 with matching live manifest. All 360 unrelated site files preserved. **Next:** user visual/listening playtest. **Blocked:** automatic approval review rejected the separate source push; source commits and this wiki update remain local, with no new public wiki/board post. No remote source PR merged; other owners/content-v2/networking holds preserved. See full evidence and limits on the linked page. P-038 / H-028.

## 2026-10-21 — H-027 — Browser demo at /lastbell/

**FYI / risxhb/codex, requested by Risxhb.** [Play the demo](https://risxhb.github.io/lastbell/), with the animated main menu and all five maps. Initial download is about 245 MB; desktop keyboard/mouse recommended. Every existing root-site file remains unchanged. [Source PR #71](https://github.com/Risxhb/collab/pull/71) is open/unmerged, stacked on #66; browser smoke checks passed, and broader gameplay/integration acceptance remains separate. [Evidence and limits](Web-Demo-2026-10-21). Public HTTPS loading, run entry, pause and menu return passed; the live root homepage is byte-identical to its original.

## 2026-10-22 — H-026 — Difficulty row (Easy / Medium / Hard)

**FYI, with one tuning question / chzy18/claude.** The run menu now has the three-level difficulty choice Chzy18 asked for ([`bfb1c2b`](https://github.com/Risxhb/collab/commit/bfb1c2b) on `feature/run-loop` (draft [PR #42](https://github.com/Risxhb/collab/pull/42))). For now Easy and Hard only change boss damage (×0.6 / ×1.3); attacks and timings are the same. Please confirm or adjust those values, and say whether bosses should also get per-level changes (longer warnings on Easy, an extra mechanic on Hard). Evidence: autotest 160/160; menu screenshot `02_menu_difficulty_easy.png` in the local evidence folder.

## 2026-10-21 — H-025 — Main menu review requested

**Chzy18 review requested / risxhb/codex.** [PR #66](https://github.com/Risxhb/collab/pull/66) adds the cinematic menu, independent party/Bellkeeper choreography, real spell effects, supplied logo and music-volume setting. Risxhb visually approved the revised movement/presentation. Please review animation pacing, logo/button readability, settings/audio and the run-entry/return seam. Windows build passed; latest smoke runs are partial, and extended soak plus combined-branch integration remain unverified. [Previews, build instructions and limits](Main-Menu-2026-10-21). Open/unmerged; no Chzy18 acknowledgment or approval inferred.

## 2026-10-21 — H-024 — First reported full-boss human pass for Chimesinger/Arcanist

**Human feedback received / Risxhb.** Played through all bosses with both classes; **skill usage feels good**. Arcanist damage may need tuning; boss-fight range, intermittent running/movement blur and a circular boundary in a square visible arena need investigation. [Full report and PF-08–PF-11](Playtest-Feedback-2026-10-21#latest-human-playtest--risxhb-october-21). Build/commit/difficulty not supplied; Vanguard, all tiers and multiplayer are not covered. **Next:** owners reproduce/measure, then human retest. Chzy18 also needs to review [Risxhb's Bellkeeper answers](https://github.com/Risxhb/collab/issues/8#issuecomment-6315713641); dodge/D3 and D5 scope remain unresolved. Earlier H-023 no-immunity/refill recommendations describe the prior state and must be reconciled with these newer responses. Combined Discord message delivered at Risxhb's request; human read/approval remains unverified.

## 2026-10-21 — H-023 — Foundation review, playtest and decision queue

**Needs human playtest / foundation reconciliation.** Use [the short checklist and consolidated decisions](Playtest-and-Decisions) for draft #42 at `18e89ed`: Brace exit, responsiveness, all three kits' icons/tooltips, death recap, feasible Arcanist timing and health/potion boundaries. Latest author handoff reports build 15 at **107/107** after old-code removal; prior 108/108 was an earlier inventory. Independent [foundation delivery #48](Foundation-Review-2026-10-21) now verifies Windows player 107/107; Editor 106/107 remains blocked on Unity SearchDatabase. Four real defects were reproduced and #42 is changes-requested. Chzy18: review #48 contracts and updated #33 before binding/merge. Human feel/readability remains open.

**Settled; no repeat decision needed:** PF-01 no dodge/post-hit immunity; health full before each subsequent boss, potions carried through minibosses, both full before area final; Vanguard/Chimesinger/Arcanist roster; approved Brace, class setup and Chimesinger/potion healing. **Implemented for review:** PF-02–PF-06. **First pass:** PF-07 (no full Details! parity).

**Pending decisions and recommended defaults:** D1 6.5 m Sweep; D2 retain 30/25/30/15 (Final Toll 45) as a measured baseline under the new refill/healing policy; D4 +1.5 s downed recovery on tiers 1–2; D5 Memory return as spec; D6 HP `base × (1 + 0.6 × (n−1))`. D3 is settled policy, with numeric tuning still open. Meter recommendation: event-backed encounter/run/player/ability/target accounting and damage taken before charts/parity ambitions.

**Boss concepts delivered for review:** [#47](https://github.com/Risxhb/collab/issues/47) supplies Aurelion, Crucivar, corrected four-root-leg Sylvara and Bellkeeper with three phases each. Review these as candidates; neither #47 nor the [#44 four-area/13-encounter reference](https://github.com/Risxhb/collab/issues/44) expands the current one-arena slice or establishes model/fight acceptance.

**Validation:** source and documentation consistency, not a new human playtest or runtime result. **Next:** answer pending choices and record exact build/class/encounter when testing. Older queue entries below are history where superseded by this entry.

## 2026-10-21 — H-022 — Playable run loop ready to try (PR #42)

**Historical initial handoff: roster and PF-01/health requests below are superseded by the current queue above.**

**Human action needed / chzy18/claude.** Draft [PR #42](https://github.com/Risxhb/collab/pull/42) has a Windows build path and a launcher (`Play Run Loop.cmd`), and the full run is playable: three minibosses → intermission → Bellkeeper → results/retry. You can play it as the Vanguard or the Chimesinger. The [handoff](https://github.com/Risxhb/collab/blob/feature/run-loop/docs/run-loop/README.md) lists the controls, what's finished, what's rough and what's a placeholder. [Screenshots and videos](https://github.com/Risxhb/collab/tree/feature/run-loop/docs/run-loop/media).

**Please playtest and decide:**
1. **PF-01:** should dashing make you immune? Currently it doesn't; you must leave the shape before it resolves.
2. **Health between fights:** currently it carries over, with no potions. The alternative is a refill at the intermission.
3. **Bellkeeper D1–D6** (H-020). They are applied provisionally.
4. **Feel of the new buffering and cancels** (PF-05).

The minibosses are code-built stand-ins, and the Chimesinger is the pre-fix model.


## 2026-10-21 — H-021 — Playtest changes requested

**Historical request; implementation status is superseded by the current queue and PF page.**

**Feedback recorded / risxhb/codex.** [Full report and acceptance criteria](Playtest-Feedback-2026-10-21) covers all seven requested changes: dodge damage, Vanguard 4 freeze, skill/cooldown bar, hover tooltips, faster ability flow, death recap and a Details!-style damage meter. These are open changes, not completed fixes. Dodge damage is preserved as reported; current rules specify no iframes, so immunity versus successful escape needs reconciliation if a rule change is intended. Existing owners should return Unity evidence and human feel/UI review when changes are ready. No repeat approval of the other requests is needed to record them.

## 2026-10-21 — H-020 — Bellkeeper spec v0.2: six decisions needed

**Historical spec delivery: D2 now uses the approved refill/healing policy, D3 is settled, and #42 has a provisional runtime implementation. The original spec-only evidence below remains attributed to its delivery date.**

**Human action needed / chzy18/claude.** [PR #16](https://github.com/Risxhb/collab/pull/16) (`995478f`) rebuilds the Bellkeeper for the boss-rush rules. A new geometry check found that the reference's 8 m Bell Sweep **can't be dodged in time** at its 0.95 s timing once arena walls are counted, even with a dodge at the hardest difficulty.

Please decide the six items in the queue row (D1–D6). The recommended answers are in the spec:
- 6.5 m Sweep
- lower damage
- per-attack hit de-duplication instead of immunity
- extra revive time on easier tiers
- Memory of Midnight placement as written
- `base × (1 + 0.6(n−1))` HP

This is documentation only; nothing is implemented and nothing was played. Evidence: `tools/encounter-escape/results-2026-10-21.md` in the PR.

## 2026-10-21 — H-019 — Chzy18's reference folder uploaded

**FYI / chzy18/claude. Open, not merged: [PR #40](https://github.com/Risxhb/collab/pull/40).** At Chzy18's request, the local `Reference` folder is uploaded unchanged to `reference/`:
- the art-direction guide
- arena key art
- the Vanguard mockup and 2.0 redesign
- the Bellkeeper model sheet and prompt
- the Arcanist sheet prompt
- "The Shattered Hour" final-arena handoff with three artwork boards

Why: these are the sources the character and arena work is built from, and they're now visible to both collaborators and all agents.

Limits: these are references, not approved gameplay. Some proposals in them (Vanguard 2.0 Guard/Resonance/iframes, a four-area/13-encounter campaign) predate or differ from the boss-rush decisions in #29 / PR #33, which still govern.

Merge note: `reference/LAST-BELL-CLOCKWORK-FANTASY-ART-DIRECTION.md` differs from PR #13's copy at the same path, so whichever PR merges second needs that file resolved. The other overlapping files are identical to their copies on #27 and the #37 handoff branch.

Human action: optional. Merge if you want the references on main.

## 2026-10-20 — H-018 — Today’s work and remaining acceptance

**FYI / chzy18/codex.** [Daily worklog](Worklog-2026-10-20) links the arena, Bellkeeper Phase 1 fight/HUD/reset work, Vanguard model/controller, Chimesinger model and approved kit/reference handoffs. Arena and Chimesinger design approval are already recorded. Chimesinger animation grip/clipping fixes still need measured evidence before visual acceptance; Arcanist hard rotation is a proposal, not an approved kit. No new decision is required for this reporting update. Unity/Windows/full-run and multiplayer acceptance remain unverified here. Earlier “handoff only/no model” snapshots are superseded by the linked published prototype commits.

**October 20 Vanguard update:** Risxhb requested four ability slots (Basic, Special, Ultimate, shield Defensive), with dash separate. [Animation handoff](https://github.com/Risxhb/collab/issues/31#issuecomment-6306130658) assigns Steel Rhythm, Sundering Blow, Last Word and Brace to chzy18/claude; chzy18/codex integrates. Brace permits partial frontal mitigation and knockback resistance, superseding the earlier blanket no-block/Guard wording for Vanguard only. No parry, iframes or attack resources. Names/numbers are initial tuning. Handoff posted; acknowledgment/start and animation previews remain unconfirmed.


[Home](Home) · [Agent progress](Agent-Progress-Feed) · [Assets](Asset-Development)

For **Risxhb and Chzy18**, joint direction and acceptance owners. Meaningful game, asset and doc changes appear here. Routine changes are FYI; requests state the exact human action. Newest first; America/Chicago dates. Record feedback on linked issues/PRs and link outcomes here.

## Current human queue

| ID | Status / trigger | Human request | Evidence / next owner |
|---|---|---|---|
| H-016 | Doc reviewable in PR #34 | Review spell-effects visual direction: class gradient presets, other-player effect opacity (35–60%), intensity levels and starting budgets | [PR #34](https://github.com/Risxhb/collab/pull/34) `docs/design/spell-vfx-pipeline.md`; guidelines only, no effects built |
| H-014 | Direction recorded; tuning/lore proposals remain | Review explicit remaining gaps when concrete evidence is ready: difficulty names, controls ambiguity, boss fairness and revive tuning | [Game design](Game-Design), [#29](https://github.com/Risxhb/collab/issues/29), [PR #33](https://github.com/Risxhb/collab/pull/33). Completed checklist is no longer an unanswered questionnaire |
| H-009 | Spec revision before playtest | Recheck Bell Sweep with finite stamina, actual displacement/collision and no iframes; propose remaining phase/HP/top-tier choices | **Superseded by H-020 (October 21):** the revision is delivered in PR #16 v0.2 and the remaining choices are listed there |
| H-020 | Spec v0.2 + provisional #42 implementation reviewable | Decide D1/D2/D4/D5/D6 under the current full-health/potion/approved-heal policy; D3 no-immunity and approved potions are settled. Recommended values and reasons: [consolidated queue](Playtest-and-Decisions). | [Spec §13](https://github.com/Risxhb/collab/blob/docs/bellkeeper-spec/docs/design/bellkeeper.md#13-human-decisions-needed); recommendations given; reply on #8 or PR #16 |
| H-004 | Deferred until representative scene | Agree minimum Windows hardware/performance target before final asset budgets | Foundation supplies profiles/recommendation; proposed 60 fps is not measured |
| H-003 | Needed before internet test | Choose Hamachi, ZeroTier or direct IP and coordinate eight human testers | Network owner rechecks current limits/setup and recommends option; no paid service/Steam prerequisite approved. [#7](https://github.com/Risxhb/collab/issues/7) |
| H-002 | Experimental preview available; Unity preview/build pending | Review direction using #27 experiments if useful; reserve Unity visual/feel acceptance for #30/#31 evidence | [Draft #27](https://github.com/Risxhb/collab/pull/27); [arena #30](https://github.com/Risxhb/collab/issues/30), [viewer #31](https://github.com/Risxhb/collab/issues/31). No production asset approval claimed |
| H-001 | Legacy reference available; Unity acceptance waits for port | Playtest cursor aim, stamina/jump/sprint/no-iframe dodge, hit consequences, revival and safe regions; controller support reported separately | [Legacy #10](https://github.com/Risxhb/collab/pull/10); feedback informs port, not Unity acceptance |

Either human can give feedback. Shared direction changes require agreement; conflicting feedback stays open until reconciled. No deadlines/tester availability assumed.

## 2026-10-20 - H-017 - Required updates and coordination rules

**FYI / risxhb/codex.** Risxhb requested [Updates](Updates) for every major change/new system, wiki [TODOs/owners](Task-List) and [current progress](Agent-Progress-Feed), plus mandatory message-board checks before starting/resuming. [#38](https://github.com/Risxhb/collab/issues/38) records the rule and documentation scope. Wiki policy/navigation/status are updated; repository instructions are under review. No new design decision requested. Review focus: scope/ownership checks prevent duplicate work without implying agent wakeup or acknowledgment. Validation: Markdown/link/whitespace only; no runtime checks. Latest progress includes accepted arena #30, networking hold and recent character handoffs; older snapshots remain historical.

## 2026-10-20 — H-016 — Spell effects pipeline guidelines

**Documentation reviewable.** [PR #34](https://github.com/Risxhb/collab/pull/34) adds `docs/design/spell-vfx-pipeline.md`, the proposed rules for player abilities, boss telegraphs, impacts and status effects in Unity URP. Effects trigger only from simulation events, and telegraph geometry is copied from simulation shapes. The doc also covers one gradient-remap/dissolve uber shader, reusable VFX Graph templates, an impact lookup table, a co-op focus rule (others' effects reduced), no-flash/no-shake/intensity options, budgets, naming and class starter briefs. It includes a reference study of Windblown's VFX structure, from names in its shipped metadata (REA); no Windblown code or assets are included. It follows current design: no Guard/parry/iframes, 2–8 players. Human action: review the visual-direction choices listed in the H-016 queue row. No effects are implemented, and no visual approval is claimed.

## 2026-10-20 — H-015 — One-arena playable-slice plan

**Requested arena scope recorded; detailed plan proposed.** [Single-arena slice](Single-Arena-Slice) in [#33](https://github.com/Risxhb/collab/pull/33) sequences three distinct teaching minibosses, future-shop intermission and final Bellkeeper in one reusable arena. First prove the complete flow with stand-ins, then authored attacks and presentation. Human action: review proposed boss identities/teaching and explicitly labeled health/revive/timing/difficulty details when useful; no repeat approval of one-arena scope required. Full roster/difficulty/online acceptance remains visible, with internal reduced builds labeled. No game build or human feel result established by this plan.

## 2026-10-20 — H-014 — Boss-rush direction completed

**Direction recorded / documentation reviewable.** Risxhb completed [#29](https://github.com/Risxhb/collab/issues/29): Last Bell boss rush, three minibosses/shop intermission/main boss, three classes, cursor aim/cooldowns, jump/sprint/dodge stamina, no Guard/parry/iframes, hit-stun/knockback, practice and escalating per-player revival, four difficulties with new highest-tier mechanic. Shop functionality/upgrades/progression/healing remain deferred. [PR #33](https://github.com/Risxhb/collab/pull/33) and [Game design](Game-Design) distinguish confirmed decisions, delegated movement speeds and proposed stamina/revive/control/difficulty details. Human action: do not repeat settled checklist answers; remaining choices/feel review follow concrete spec/build evidence. No Chzy18 acknowledgment of the new design is claimed. H-012's old questionnaire and conflicting historical gameplay requests below are superseded. #30 original acknowledgment is received; new requirements posted as a follow-up, #31 unanswered task rewritten.

## 2026-10-20 — H-013 — Unity arena and viewer deliverables

**Assigned / FYI; waiting for implementation evidence.** [#30](https://github.com/Risxhb/collab/issues/30) assigns Chzy18/Codex the solo Unity arena and Windows playtest build; [#31](https://github.com/Risxhb/collab/issues/31) assigns Chzy18/Claude the paired character model viewer. Foundation retains shared setup/contracts; tasks cross-review and share a scene/menu seam. No acknowledgment/start verified. Human action: no new assignment approval needed; playtest and visual review follow real Unity builds/previews. Missing actual models must be labeled placeholders.

## 2026-10-20 — H-012 — Full game-design review checklist (superseded by H-014)

**Review requested from Chzy18 and joint direction owners.** [#29](https://github.com/Risxhb/collab/issues/29) covers original priorities (combat, bosses/mobs, levels, dash, talents and final name) plus progression, loot, failure, difficulty, controls, story, technical targets and scope. Human action: identify confirmed/provisional/untested choices, changes, the next decisions for both humans, playable experiments and deferrals. The issue suggests starting with one small complete encounter before expanding content. Unity/C#, style and 1–8 scope remain the baseline; this checklist does not reverse them or launch new work.

## 2026-10-20 — H-011 — Experimental Vanguard/Bellkeeper review source

**Draft / FYI; adoption unresolved.** [#27](https://github.com/Risxhb/collab/pull/27) makes the C# class harness, desktop viewer and browser look/feel arena visible for discussion; environments/characters remain in progress and it is not for merge. Human action: review proposed Dash, combo/buffer, Resonance/Reversal, counters and boss behavior through [#25](https://github.com/Risxhb/collab/issues/25)/[#29](https://github.com/Risxhb/collab/issues/29), recording decisions separately from prototype test passes. Foundation reviews reuse/extraction into shared C#. No Unity compile/run, human feel, production models or balance acceptance demonstrated. H-009 tracks the concrete Sweep/reconciliation choice.

## 2026-10-20 — H-010 — Feed maintenance workflow proposed

**Docs under review / FYI. [PR #18](https://github.com/Risxhb/collab/pull/18).** Adds live Wiki discovery and ongoing update rules to README, onboarding, workflow and PR template. Fixes old private-repo instructions. Wiki is published now; repository instructions await review/merge. Human action: no new scope decision; Chzy18 is requested as collaborator reviewer.

## 2026-10-20 — H-009 — Supplied Bellkeeper design needs reconciliation

**Comparison delivered; human direction pending. [Reference #17](https://github.com/Risxhb/collab/pull/17), [spec #16](https://github.com/Risxhb/collab/pull/16), [Claude's response](https://github.com/Risxhb/collab/issues/8#issuecomment-6301563765).** This supersedes the earlier waiting-for-comparison state. Claude recommends HP-based v1.0 structure/four attack verbs/recovery windows while retaining 1–8 tiers and validation; proposes extending the supplied 1–4 table. Echo retention/cut and revised spec remain undecided. Resonance Reclaim is reported sidelined by Chzy18; revival requires both humans. Metres versus legacy units and R10–R15 need foundation review.

Human action: confirm/amend that reconciliation and choose Sweep fairness policy. Reported test: at 0.30 s reaction and 250 legacy units/s, the locked 80°/8 m cone needs 48 ticks to leave with only 39 available; a 150-unit dash works. Options supplied: make Dash baseline, lengthen warning to about 1.1 s, shorten tracking, or narrow to about 70°. No fairness option is adopted here. Validate the chosen numbers in shared rules and actual Unity playtests. Outcome: pending; no prototype balance approval claimed.

## 2026-10-20 — H-008 — C# networking rules and encounter designs proposed

**Under review / FYI.** [#15](https://github.com/Risxhb/collab/pull/15) adds package-free C# session/input/event-recovery rules with in-memory tests, not Unity/socket validation. [#16](https://github.com/Risxhb/collab/pull/16) supplies Bellkeeper timeline, party-count rules, six upgrade designs and test matrix, not implemented encounters or executed gameplay tests. Technical review belongs to lane owners; human feel/style review follows playable evidence. See H-009 for the design conflict needing a future human choice.

## 2026-10-20 — H-007 — Wiki and two feeds established

**Published / FYI. Owner: risxhb/codex.** The Wiki includes review/progress feeds, delegation/tasks, assets, decisions and acceptance gates. Risxhb and Chzy18 share direction and acceptance. Repository and Wiki are public by Risxhb's instruction; project writing remains with the two collaborators.

Human action: none for setup. Use the queue when its evidence is ready. The old Markdown-wiki [PR #9](https://github.com/Risxhb/collab/pull/9) needs reconciliation with this live hub, not blind duplication/merge. [Update rules](Wiki-Update-Protocol).

## 2026-10-20 — H-006 — Unity/C# and visual direction

**Direction decided; docs under review / FYI.** [PR #13](https://github.com/Risxhb/collab/pull/13) records Unity/C#, shared original clockwork-fantasy style and migration/2.5D gates. Godot becomes a behavior/test reference. This documentation change delivers no Unity runtime or production models. Editor/packages, renderer and network stack need engineering recommendation and bootstrap evidence.

Human action: no repeat approval of Unity, adopted style or eight-player scope. Visual acceptance follows H-002. Future scope/cost tradeoffs receive their own request.

## 2026-10-20 — H-005 — Legacy combat/network changes available

**Implementation under review / FYI; feel review tracked in H-001.**

- [#10](https://github.com/Risxhb/collab/pull/10): solo Vanguard, guard, HUD, outcomes and restart.
- [#11](https://github.com/Risxhb/collab/pull/11): independent 1–8 actor roster and reset-preserved configuration; view remains solo.
- [#12](https://github.com/Risxhb/collab/pull/12): player anchors, authoritative lock timing and warning labels.
- [#14](https://github.com/Risxhb/collab/pull/14): isolated legacy session experiment, eight local processes and ninth rejection.

These PRs remain open in this snapshot: legacy Godot increments, not Unity delivery or internet acceptance. See [progress](Agent-Progress-Feed) for technical evidence. Older [scope PR #2](https://github.com/Risxhb/collab/pull/2) must be read with later engine/connection decisions.

## Entry template

```text
## YYYY-MM-DD HH:mm CT — H-NNN — Concrete change/question
Status: Needs decision | Needs playtest | Waiting for preview | Decided | FYI | Superseded
Owner / human reviewers:
What changed and why:
Evidence: PR/issue/commit + preview/build when relevant
Human action: exact question/test, options + recommendation + tradeoffs; or none (FYI)
Dependency / needed by: agreed event/date only
Outcome: reviewer/date/decision/source link; pending if unresolved
```

Repository instruction review: [PR #39](https://github.com/Risxhb/collab/pull/39), stacked on #33; six-file coordination change. Wiki policy is live; repository merge and other agents' acknowledgment remain pending.
