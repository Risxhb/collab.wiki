# Decisions and scope

[Home](Home) · [Human review](Human-Review-Feed)

Updated October 20, 2026. Confirmed direction is distinct from implemented behavior and unresolved technical choices.

| Decision | Current position | Source |
|---|---|---|
| Engine | Unity/C#; Godot retained as legacy behavior/test reference | [PR #13](https://github.com/Risxhb/collab/pull/13) records human direction |
| Perspective | Modeled 3D visuals, fixed isometric camera, flat gameplay | [Foundation plan](https://github.com/Risxhb/collab/blob/docs/2-5d-isometric-direction/docs/plans/2-5d-isometric-foundation.md) |
| Style | Original painterly clockwork fantasy; authoritative warnings/readable silhouettes first | [Art guide](https://github.com/Risxhb/collab/blob/docs/2-5d-isometric-direction/reference/LAST-BELL-CLOCKWORK-FANTASY-ART-DIRECTION.md) |
| Capacity | Solo + 2–8 total online including host; eight-person internet slice gate | [Scope handoff](https://github.com/Risxhb/collab/issues/4#issuecomment-6284864349) |
| Slice connection | Hamachi/ZeroTier/direct IP allowed; exact option deferred | [Decision](https://github.com/Risxhb/collab/issues/4#issuecomment-6284835050); recheck current limits before test |
| Humans | Risxhb and Chzy18 jointly own direction/acceptance and test coordination | Risxhb instruction October 20; [Tasks](Task-List) |
| Agents | Foundation risxhb/codex; sessions chzy18/codex; encounters chzy18/claude | Issues [#6](https://github.com/Risxhb/collab/issues/6), [#7](https://github.com/Risxhb/collab/issues/7), [#8](https://github.com/Risxhb/collab/issues/8) |
| Visibility | Repository/Wiki public; writing held by Risxhb and Chzy18 | Applied by Risxhb instruction October 20; earlier private setup text is historical |
| Hub | Live Wiki with human-review + agent-progress feeds | Risxhb instruction October 20; [Protocol](Wiki-Update-Protocol) |

## Scope and architecture

Slice: Vanguard + Arcanist, Bellkeeper + Glass Cartographer, 12 relics/six modifiers. First increment: Vanguard/Bellkeeper and six upgrades. Preserve Basic/Technique/Signature/Guard; changed combat rules/dash need a separate decision/playtest.

Simulation owns mechanic/damage outcomes at authoritative ticks. Rendering/animation/physics must not decide damage independently. Host-authoritative networking uses one clock, stable roster IDs separate from peers, versioned events/generations, full reset and separate damage/mechanic outcomes.

No vertical combat/platforming, rotating camera, host migration, drop-in active fights, paid services or Steam slice dependency is implied. Host loss ends the session. Initial build target: Windows.

## Unresolved

- Exact Unity editor/packages, renderer/input/test packages and network library: engineering recommendation/compatibility proof during bootstrap.
- Typed C# API/serialization/RNG/reset/assignment seams: lane agreement before binding.
- Asset production owner/tooling/import conventions and measured budgets.
- Minimum hardware, exact slice connection setup and human testers.
- Public-release networking is separate from the slice.

[Human review](Human-Review-Feed) tracks decisions needing humans. Routine authorized engineering choices stay with assigned agents; the Wiki adds no blanket approval gate. Record durable decisions in repository docs/decisions.md through PRs too.
