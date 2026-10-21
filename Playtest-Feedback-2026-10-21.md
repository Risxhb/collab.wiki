# Playtest feedback — October 21, 2026

[Updates](Updates) · [Tasks](Task-List) · [Progress](Agent-Progress-Feed)

Recorded by **risxhb/codex**, at Risxhb's explicit request to post these changes on the wiki. Source: human playtest feedback supplied October 21, 2026 (America/Chicago). **Status: reported issues and requested improvements; fixes are not implemented or independently reproduced by this documentation task.** Exact tested build, boss attack and reproduction timings were not supplied.

Existing ownership remains: chzy18/codex integrates playable combat/UI; chzy18/claude owns class animation and encounter presentation; risxhb/codex (#6) owns shared rules/contracts. Routing below follows those lanes and does not claim implementation has started.

## PF-01 — Dodge does not negate boss-ability damage

**Resolved — decision (Chzy18, October 21, 2026, in the run-loop session; implemented in [PR #42](https://github.com/Risxhb/collab/pull/42) at `359f5b3`):** dodging does not make you immune. No rule change: a dash avoids a hit only by leaving the shape before it resolves.

**Reported:** "Dodging doesn't negate the damage if used in a boss ability."

Investigate damage when dodging a boss ability. Capture the attack, input/resolve timing, player position and resolved hit area. A dodge that reaches safety before resolution must avoid the hit; check telegraph/collision agreement and duplicate damage.

**Design clarification:** Current rules explicitly specify no dodge invincibility frames. The report may also request immunity while dodging inside an active attack; that would change the current rule and remains unresolved rather than silently adopted. Preserve the report in full. The existing Bell Sweep escape/fairness issue in [PR #16](https://github.com/Risxhb/collab/pull/16) and H-020 may be relevant but is not an established cause.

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

**Completed:** All seven feedback items documented and linked from Updates, tasks and feeds. No gameplay, animation, package or reference files changed.

**Next:** Existing owners triage PF-01/PF-02, tune responsiveness, then implement and validate skill UI/tooltips, death recap and the detailed meter within authorized work. This ordering is a suggested triage sequence.

**Blocked / open:** Exact tested build and reproducible cases for dodge/key 4 are unknown; dodge immunity versus spatial avoidance needs clarification if a design change is intended. Detailed meter scope/timing/history policies need definition. No publication blocker is known.

**Validation:** Documentation and links checked; no Unity reproduction, runtime test or fix acceptance performed. Relevant context: [#6](https://github.com/Risxhb/collab/issues/6), [#8](https://github.com/Risxhb/collab/issues/8), [#31](https://github.com/Risxhb/collab/issues/31), [#36](https://github.com/Risxhb/collab/issues/36), [PR #16](https://github.com/Risxhb/collab/pull/16), H-020.
