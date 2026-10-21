# Asset development

## October 21 — Main menu media and presentation

[PR #66](https://github.com/Risxhb/collab/pull/66) integrates Risxhb-supplied logo/music unchanged, reusing existing party/Bellkeeper models and spell effects. No new character export; Chimesinger remains the current pre-grip-fix stand-in. Risxhb visually approved revised menu presentation; Chzy18 review pending. Producer of supplied media beyond Risxhb's supply/licensing was not independently verified. [Previews and validation limits](Main-Menu-2026-10-21), P-033/H-025.

## October 20 latest asset evidence

[Daily worklog](Worklog-2026-10-20) supersedes older planned/unassigned rows below: **chzy18/claude owns graphics and animation; chzy18/codex integrates through #6.** Arena delivered and accepted (#30); Vanguard model/animations/test controller published at f84f0c3; Bellkeeper model look and Phase 1 animation/effects at 2936399/7182c3c; Chimesinger model/scripts/reference cuts at f84c4d5. These are prototype deliveries in draft #27, not production approval. Chimesinger local grip/staff-clipping/motion revisions remain uncommitted and acceptance unverified. Full viewer, clip-quality, provenance/import and eight-player readability gates remain open.

**October 20 Vanguard update:** Risxhb requested four ability slots (Basic, Special, Ultimate, shield Defensive), with dash separate. [Animation handoff](https://github.com/Risxhb/collab/issues/31#issuecomment-6306130658) assigns Steel Rhythm, Sundering Blow, Last Word and Brace to chzy18/claude; chzy18/codex integrates. Brace permits partial frontal mitigation and knockback resistance, superseding the earlier blanket no-block/Guard wording for Vanguard only. No parry, iframes or attack resources. Names/numbers are initial tuning. Handoff posted; acknowledgment/start and animation previews remain unconfirmed.


[Home](Home) · [Human review](Human-Review-Feed) · [Tasks](Task-List)

Updated October 20, 2026. **No production asset completion is confirmed by the reviewed PRs.** Legacy demo shapes/text are placeholders. Missing evidence and unassigned producers are explicit.

| ID | Asset | Stage | Producer / integration | Next evidence |
|---|---|---|---|---|
| ART-01 | Clockwork-fantasy guide | Style adopted; docs under review #13 | Foundation maintains | [Guide](https://github.com/Risxhb/collab/blob/docs/2-5d-isometric-direction/reference/LAST-BELL-CLOCKWORK-FANTASY-ART-DIRECTION.md); humans review deviations |
| ART-02 | Vanguard model/material/rig | Planned | Producer unassigned; foundation integrates | Silhouette/concept, gameplay blockout and validated Unity import |
| ART-03 | Vanguard animation | Handoff posted; acknowledgment pending | chzy18/claude #31; chzy18/codex #30 integrates | Three-hit Basic, normal/empowered Special, Ultimate, Brace raise/hold/hit/lower and slow locomotion; separate dash; gameplay-camera preview and event markers |
| ART-04 | Bellkeeper model/material/animation | Model planned; encounter specs/reference #16/#17 under review | Producer unassigned; foundation+encounter coordinate | Reconciled design, boss silhouette/core, idle/windup/resolve/recovery/defeat; design docs are not model evidence |
| ART-05 | Arena/environment | Planned | Primary content chzy18/claude #31; chzy18/codex #30 integrates | Quiet floor, original bell motif, visible corners/occlusion checks |
| ART-06 | Hazard meshes/lock cues | Legacy placeholders; Unity port planned | Foundation | Exact cone/donut, real safe hole, tracking/lock and overlap fixtures |
| ART-07 | VFX/player identity/outcomes | Planned | Producer unassigned; foundation integrates | Hit/stun/knockback/avoided/down/revive beyond color; no immunity gameplay, reduced effects, eight-player clip |
| ART-08 | HUD/icons/rewards/failure card | Legacy text HUD; styling planned | Foundation; art producer unassigned | Gameplay-size health/stamina/cooldowns/actions and historical explanation |
| ART-09 | Arcanist | Later backlog | Producer unassigned; foundation integrates | Class brief after first fight/network gates |
| ART-10 | Glass Cartographer | Later backlog | Producer unassigned; encounter briefs, foundation integrates | Second boss brief after early gates |
| ART-11 | Experimental class/arena visual references | Review source in [draft #27](https://github.com/Risxhb/collab/pull/27), not production approval | chzy18/claude; foundation reviews adoption | Browser mockups/captures, reference-sheet cut-outs and procedural environment remain experimental. Check source/provenance and gameplay-camera readability before importing |
| ART-13 | Source reference library (Chzy18's `Reference` folder) | Uploaded unchanged; open in [PR #40](https://github.com/Risxhb/collab/pull/40) | Supplied by Chzy18; uploaded by chzy18/claude | Reference only. Key art, Vanguard sheet/redesign, Bellkeeper sheet/prompt, Arcanist prompt, Shattered Hour arena boards. The art-direction guide copy differs from #13's; resolve when merging |
| ART-12 | Unity character model viewer | Assigned, delivery/start unconfirmed in [#31](https://github.com/Risxhb/collab/issues/31) | chzy18/claude; chzy18/codex cross-review and arena seam; foundation shared setup | Actual model inventory, labeled placeholders, one real import when available, framing/navigation/animation checks and Unity/Windows evidence |

## Current design impact

[Game design](Game-Design) / [#33](https://github.com/Risxhb/collab/pull/33) supersede old gameplay labels in reference assets. Boss-only handcrafted arenas, three starting classes and movement/hit/down/revive cues are required; no normal mobs, Guard/parry/counter or iframe cues. Claude primarily authors arena/character/environment presentation in #31 and Codex integrates #30. Viewer assignment does not establish completed models; Healer placeholder does not settle healing. Older rows refer to production stages, not approval of prototype balance.

## Latest visual work and delivery boundary

[Draft #27](https://github.com/Risxhb/collab/pull/27) now publishes browser look/feel work and class/arena references; environments and characters are still changing. Earlier Planned rows above describe production assets: this experimental source does not establish finished models, rigs, clips or validated Unity imports. H-002 can use it for preliminary direction feedback while actual Unity review waits for builds/previews.

[#31](https://github.com/Risxhb/collab/issues/31) assigns the model viewer, not an assertion that production models exist. It requires Vanguard/Arcanist/Healer labels, orbit/pan/zoom/reset/turntable and gameplay-camera comparison, lighting/grid/scale presets, bounds framing, static/skinned model support and accurate missing-model/animation handling. Record real asset availability and provenance; use explicit placeholders until supplied. Coordinate the scene/menu seam with [arena #30](https://github.com/Risxhb/collab/issues/30) and shared packages through #6. No viewer acknowledgment or real-model import evidence was present at this check. #31 now also covers primary handcrafted arena/character/environment content; current gameplay labels follow [Game design](Game-Design), not historical guard/resource/iframe kits.

## Stages and evidence

**Planned → Concept → Blockout → In production → Technical validation → Human review → Approved → Integrated.** A merged code change does not automatically approve art. Revision requests return work to the relevant stage.

For each update record: ID, producer, stage, source/commit, export/prefab path, source/license provenance, gameplay-camera still/clip, Unity/import settings when relevant, next action and reviewer. Approval needs reviewer/date/outcome link. Do not invent previews or percentages.

Risxhb and Chzy18 share human acceptance. Use original painterly clockwork silhouettes and brass/ivory/cobalt/violet. Review at gameplay size, with one/four/eight actors where applicable. Keep floor warnings/safe regions visible through scenery, lighting and effects. Validate scale, feet pivot, facing/rig and one import before scaling production. Measure performance on agreed hardware before budgets.

Post reviewable changes in [Human review](Human-Review-Feed), milestones/blockers in [Agent progress](Agent-Progress-Feed). No tool/import format, asset budget, paid production or renderer is approved by this register.
