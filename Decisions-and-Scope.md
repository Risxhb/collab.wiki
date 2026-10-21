# Decisions and scope

[Home](Home) · [Game design](Game-Design) · [Human review](Human-Review-Feed)

Updated October 20, 2026 (America/Chicago). Risxhb completed [#29](https://github.com/Risxhb/collab/issues/29); [PR #33](https://github.com/Risxhb/collab/pull/33) records the current design and replaces conflicting older plans. Direction is distinct from implementation, Chzy18's response and human feel acceptance.

> **Making new bosses, arenas or abilities?** Read the [content rules](https://github.com/Risxhb/collab/blob/docs/content-rules/docs/design/content-rules.md) ([PR #59](https://github.com/Risxhb/collab/pull/59)) first. They collect Chzy18's settled gameplay decisions on one page: no dash or dodge invincibility, potions carry over between minibosses, no required class, plus the telegraph and phase rules. Settled rules win over older docs and new requests. Flag any conflict instead of changing a rule.

| Area | Current decision |
| --- | --- |
| Identity/name/loop | Last Bell, boss rush; three minibosses → shop intermission → larger boss; defeat bosses |
| Levels/enemies | Handcrafted arenas, bosses only; Claude primarily authors content, Codex integrates Unity arena |
| Combat | Real-time melee/ranged/magic, cursor aim and rotation-like combos; no auto-target/lock-on/block/parry |
| Movement/hits | Walk/jump/limited sprint/dodge/dash, shared movement stamina, enemy collision, no iframes; brief hit-stun and authored knockbacks. **Confirmed Oct 21 (Chzy18): dodging does not make you immune** (settles PF-01) |
| Health between bosses | **Decided Oct 21 (Chzy18):** health refills before every boss after the first; potions carry over between the minibosses; health **and** potions refill before the area's final boss. Potion values in the build: 5, +40 HP, 1 s apart (from the earlier test fight; tuning). Supersedes the single-arena plan's carry-health / no-potion proposal. |
| Classes/abilities | Three fixed starting classes; Basic, secondary, dodge, optional fourth slot; class weapons, cooldowns without attack-resource costs |
| Failure/practice | Separate practice; solo defeat/party wipe resets run; co-op down/revive with escalation tied to downed player's own per-run downs |
| Difficulty | Four clock-themed tiers, mechanics beyond HP, highest adds boss ability/mechanic; names/tuning proposed |
| Controls/UI | WASD, Space dodge, cursor aim, number keys 1–5 requested, minimal HUD, menus/tutorial/remapping; four slots/key 5 mismatch explicit |
| Later | Shop purchases/weapons, upgrades, progression/talents, equipment switching, healing, story detail |
| Engine/rules | Unity/C# only production; shared scene-independent C#; browser experimental, Godot historical |
| Presentation | Adopted modeled clockwork-fantasy 2.5D/fixed isometric; planar navigation plus explicit authoritative jump state |
| Structure | Windows first, solo + 2–8 total online including host; no host migration; host loss ends session |
| Ownership | Foundation #6 project/packages/rules/contracts; Chzy18/Codex arena #30/network #7; Chzy18/Claude viewer #31/primary arena content/encounters #8 |
| Connection | Hamachi/ZeroTier/direct IP allowed; exact option deferred; no paid service/Steam prerequisite |
| Visibility/hub | Public repository/Wiki; authorized project facts only; live feeds, no automatic wakeups |

Full requirements, explicit implementation interpretations and provisional numeric defaults are in [Game design](Game-Design). Delegated starting speeds: walk 6 m/s, sprint 9 m/s, dodge 3 m/0.20 s. Stamina/revive values are proposals. Four slots map provisionally to 1–4 with 5 reserved; jump/sprint/revive bindings are provisional. Three-class requirement does not settle healing or the final third-class identity.

## Follow-up: one-arena playable run

Risxhb requested the three-miniboss/final-boss sequence be planned entirely in one arena for now. [Single-arena slice](Single-Arena-Slice) defines proposed boss identities/teaching, a permanent arena scene, four encounter configurations and run transitions. The first complete-flow build uses stand-ins; the complete slice tracks the existing roster/difficulty/online requirements. Shop stays a nonfunctional intermission. Exact names, timing, health carryover and revive details are proposed, not newly approved balance.

## Superseded requirements

Automatic targeting, Guard/parry/counters, attack-resource generation/spending, dash/post-hit iframes, spectate-only knockout and mandatory six-upgrade/two-class/two-boss/12-relic/six-modifier gates are retired. Preserve legacy specs/evidence and supplied references, but revise working adoption specs/tests. Jumping is now required; it is not general immunity or open-world platforming.

## Still open

- Unity editor/packages/render pipeline/network stack and U3 units/serialization/commands/state/atomic resets.
- Codex reports Unity 6000.6.6f1 installed in [#30 acknowledgment](https://github.com/Risxhb/collab/issues/30#issuecomment-6304593747); not a shared pin, license or Play Mode/build result.
- Finite-stamina/no-iframe Bell Sweep feasibility, exact boss phases/HP/damage, highest-tier mechanic, optional Echo.
- Jump clearance/landing/collision, dodge direction, hit-stun/knockback chain prevention, revive timing/range/interruption/health.
- Difficulty names (suggestions: First Chime, Steady Ticking, Striking Hour, Midnight Toll), lore and deferred systems.
- Models/import/provenance, hardware targets, connection setup and human testers.

[Tasks](Task-List) and [testing gates](Testing-and-Acceptance) distinguish first-arena work from the full content target. No old effort estimate is retained for the revised scope.
