# Playtest feedback — October 21, 2026

[Updates](Updates) · [Tasks](Task-List) · [Progress](Agent-Progress-Feed)

## Latest human playtest — Risxhb, October 21

**Human report, recorded by risxhb/codex at Risxhb's request.** [Board source](https://github.com/Risxhb/collab/issues/6#issuecomment-6315900682). Risxhb reports playing through **all bosses with Chimesinger and Arcanist**. Exact build/commit, difficulty, fight times and damage measurements were not supplied. This records actual human play, not a new automated reproduction or acceptance of all classes/difficulties/multiplayer.

**Positive feedback / PF-05:** skill usage feels good for the two tested classes. This is partial human feedback on ability feel; Vanguard, all input/cancel edge cases and final balance remain unverified by this report.

| ID | Human observation | Existing lane / next check |
| --- | --- | --- |
| PF-08 | Arcanist does a lot of damage and may need tuning. | Codex combat integration + #6, class owner input. Measure effective per-ability damage/DPS and fight duration against the intended boss HP, check accounting and rotation correctness, then propose tuning. No damage values changed or imbalance magnitude measured here. |
| PF-09 | Range is an issue when fighting the bosses. | Codex combat integration + Claude encounter/class input. Capture class, ability, target boss, position/distance, aim and expected/actual hit; compare reach, hurtbox/body collision and readable feedback. Exact range failure/cause remains unspecified. |
| PF-10 | Running animation and movement look blurry at times. | Claude animation/presentation + Codex rendering integration. Reproduce at the gameplay camera while running/turning; inspect animation/camera/rendering settings and compare captures. Cause is unconfirmed; do not assume motion blur, antialiasing or a rig problem. |
| PF-11 | Movement is locked to a circle although the visible arena is square; reported boundary mismatch needs investigation. | Codex collision/#6 + Claude arena owner. Confirm intended playable ground versus decorative floor, compare visible edges with the circular movement constraint, and align bounds/cues with that decision. Recheck boss collision, edge escape and knockback after any bounds change; do not silently adopt a square collision region solely from this report. |

**Done when:** existing owners provide concrete reproduction/measurements, coordinated changes where needed, actual Unity checks and a human retest. These are reported issues, not confirmed causes or delivered fixes. No new file ownership or networking restart is implied.

**Pending human design reconciliation:** [Risxhb's Bellkeeper D1–D6 answers](https://github.com/Risxhb/collab/issues/8#issuecomment-6315713641) request 8 m at the same warning, doubled attack damage, D3 “leave as is”, no extra downed recovery, propose wider/more frequent AoE chains, and accept the stated party HP scaling. His preceding responses request a brief correctly timed dodge grace, carry-over health for testing and no shortened test boss HP. Chzy18's approval and D3/D5 clarification remain pending. Earlier “settled no-immunity/refill” statements below describe the prior decision/build; they do not resolve this newer human discussion. [Decision queue](Playtest-and-Decisions).

**Completed:** feedback documented; combined completion/Bellkeeper/playtest message sent to Chz in Discord at Risxhb's explicit request. Delivery does not establish that Chzy18 has read or approved it. **Next:** owner triage and human response/retest. **Validation:** report attribution and documentation checks only; no gameplay code or runtime test was changed/run for this feedback entry.

Recorded by **risxhb/codex**, at Risxhb's explicit request to post these changes on the wiki. Source: human playtest feedback supplied October 21, 2026 (America/Chicago). **Original report status (superseded): reported issues and requested improvements. Current October 21 status:** PF-01 settled; PF-02–PF-06 implemented for review in draft #42; PF-07 first pass. This documentation task does not claim independent reproduction or human acceptance. Exact tested build, boss attack and reproduction timings were not supplied.

Existing ownership remains: chzy18/codex integrates playable combat/UI; chzy18/claude owns class animation and encounter presentation; risxhb/codex (#6) owns shared rules/contracts. Routing below follows those lanes and does not claim implementation has started.

## Current implementation and review status

[Short playtest and decision queue](Playtest-and-Decisions) supplies the human checklist. #42 at `18e89ed` reports build 15 at **107/107** after old test-code removal; the earlier 108/108 task snapshot is historical. Approved health/potion recovery and Chimesinger Mending Chorus supersede the earlier healing deferral. Each reported fix below still needs human review.

| Feedback | Reported #42 behavior | Remaining acceptance |
| --- | --- | --- |
| PF-02 | Key 4 holds Brace up to 1.5 s; release/interrupt/death/reset exits | Human checks control recovery and slow movement. |
| PF-03/04 | Skill bar, 18 icons, timers/charges and tooltips | Human verifies all three kits and layout/wording. |
| PF-05 | 0.15 s buffer; ability cancels after Basic contact; shortened Last Word recovery; dash cancels unreleased windups | Human responsiveness/commitment review. |
| PF-06 | Last six hits with killing blow | Event consistency, simultaneous-hit ordering and attempt isolation. |
| PF-07 | Encounter/run per-ability damage/share/hits/largest/DPS | Full scope remains incomplete: history, charts and damage-taken/player/target drill-down gaps. |

The original reports and requested acceptance criteria follow; their earlier pending-implementation language is superseded by this status table.

## PF-01 — Dodge does not negate boss-ability damage

**Resolved — decision (Chzy18, October 21, 2026, in the run-loop session; implemented in [PR #42](https://github.com/Risxhb/collab/pull/42) at `359f5b3`):** dodging does not make you immune. No rule change: a dash avoids a hit only by leaving the shape before it resolves.

**Reported:** "Dodging doesn't negate the damage if used in a boss ability."

Investigate damage when dodging a boss ability. Capture the attack, input/resolve timing, player position and resolved hit area. A dodge that reaches safety before resolution must avoid the hit; check telegraph/collision agreement and duplicate damage.

**Design clarification:** Current rules explicitly specify no dodge invincibility frames. The original report raised immunity while dodging inside an active attack. Chzy18 settled that question on October 21: no immunity; investigate spatial/timing failures under that rule. Preserve the report in full. The existing Bell Sweep escape/fairness issue in [PR #16](https://github.com/Risxhb/collab/pull/16) and H-020 may be relevant but is not an established cause.

**Routing / done when:** Codex integration + #6, Claude encounter input (#8). Reproduce and classify the failure, verify outside/inside/boundary and repeated-hit cases in Unity, and record the intended dodge behavior and playtest result.

## PF-02 — Vanguard ability 4 freezes the character

**Reported:** Vanguard's 4 ability just freezes the character in place.

Verify which action key 4 actually triggers in the tested build; the current four-slot kit includes Brace, with dash separate. Investigate animation/state exit, movement restrictions and recovery. The character must regain control reliably; any intentional stance restriction must be clear and limited to its intended duration.

**Routing / done when:** Codex integration + Claude Vanguard animation (#31); #6 for shared state. Key 4 works repeatedly in Unity, exits correctly, and cannot leave the player stuck after interruption, death or reset.

## PF-03 — Visible skills and cooldown timers

Create a skill bar showing available abilities and their current bindings. When a skill is successfully used, show its remaining cooldown and clear ready/unavailable feedback. Display charges where the approved kit uses them; include the separate dodge action appropriately.

**Routing / done when:** Codex UI/integration with #6 state. Each displayed skill matches the active kit; timers follow actual activation and authoritative cooldowns, reach ready at the correct time, and reset correctly.

## PF-04 — Hover tooltips for skills

Hovering over a skill should show a tooltip explaining the ability. Proposed contents: name, binding, effect, cooldown, charges and relevant class conditions. Keep descriptions synchronized with implemented gameplay and readable near screen edges.

**Routing / done when:** Codex UI/integration, Claude for class wording/presentation. Every skill has an accurate tooltip that appears on hover, dismisses correctly and does not obstruct skill use.

## PF-05 — Abilities feel stiff and take control away

**Reported:** Pressing 3 feels like the ability takes the character hostage. Skills should be fast paced and match the rhythm of chaining abilities.

Review startup, impact timing, recovery, movement locks, buffering and animation transitions across the kit. Remove unnecessary time without player control; retain readable attacks and clearly intentional commitments. Exact timings and cancellation rules require tuning, not invented final values.

**Routing / done when:** Claude animation + Codex gameplay integration, #6 for shared timing. Record before/after input-to-action and recovery timing, test ability chaining and dodging, and obtain human playtest acceptance of responsiveness.

## PF-06 — Death recap showing damage sources

On death, show which abilities hit the player and which delivered the killing blow. Include named enemy/source, ability, damage and a chronological lead-up to death; distinguish the fatal hit from earlier damage.

**Routing / done when:** Codex UI + #6 combat events, Claude encounter ability names (#8). Recap matches actual resolved damage, including simultaneous hits, and does not mix events from prior attempts. Proposed recap duration is still to be chosen.

## PF-07 — Detailed damage meter inspired by WoW's Details!

**Requested:** A damage meter with a level of detail very similar to the WoW addon Details!.

Proposed scope to make this request actionable, subject to implementation review:

- Live damage totals, DPS and player contribution rankings.
- Drill-down by player, ability and target, with damage totals and percentage contribution.
- Cast/hit counts, normal/critical hit breakdowns, average and largest hits where the game supports those outcomes.
- Damage taken broken down by enemy and ability, connected to the death recap.
- Current encounter, overall run and retained encounter segments; a clear reset/history control.
- Damage over time charts and filtering to inspect when damage happened.
- Healing, overhealing, mitigation and uptime views where supported by the approved class mechanics.

Exact feature parity, layout, DPS time basis, history limits and unsupported metrics need specification; this request does not claim a full copy of every Details! feature. The feature list above is a proposed interpretation, not independently verified addon documentation.

**Routing / done when:** Codex UI/integration + #6 event/accounting contract. Totals reconcile with authoritative combat events, repeated events are not counted twice, segments remain distinct across death/retry, metric definitions are visible, and humans review the depth and usability against the requested reference.

## Completed / Next / Blocked

**Completed:** preserved all seven original reports and acceptance criteria; reconciled their status with #42 and the settled no-immunity/health/potion decisions. **Next:** humans run [the checklist](Playtest-and-Decisions); integration owners address any reproduced failures and implement the agreed accounting/meter scope. **Blocked / open:** exact original reproduction details remain unknown; human feel/UI acceptance and deeper PF-07 scope remain outstanding. **Validation:** documentation/source consistency only. Reported #42 runtime results remain attributed to their author/commit; independent foundation evidence is separate.
