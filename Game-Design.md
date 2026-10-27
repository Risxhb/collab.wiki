# Game design

The current rules only. Superseded ideas live in the [Archive](/Archive). Full sources: [decision log](https://github.com/Risxhb/collab/blob/docs/consolidated/docs/decisions.md), [design doc](https://github.com/Risxhb/collab/blob/docs/consolidated/docs/game-design.md), [content rules](https://github.com/Risxhb/collab/blob/docs/content-rules/docs/design/content-rules.md).

*Updated October 24, 2026. Numbers marked "tuning" are not final balance.*

## The game

| | |
|---|---|
| **Pitch** | Clockwork-fantasy boss rush. Bosses only, in handcrafted arenas; no normal enemies. |
| **Run** | Three minibosses → shop intermission (shop comes later) → larger boss. Death restarts the run. |
| **Practice** | A separate practice mode for any arena/boss (Boss Rush setup). |
| **Players** | Solo now. Target: 2–8 players online, host included (networking on hold). |
| **Engine** | Unity 6000.6.6f1 / URP, C#. Windows first; a WebGL build is the public demo. |
| **Look** | Painterly 2.5D, fixed isometric camera. Brass/ivory against cobalt/violet. Floor warnings and safe areas stay readable over everything else. |

## Combat rules

- Cursor aim for every ability. No auto-target or lock-on.
- Move with walk, jump, limited sprint and dash. Jump, sprint and dash share movement stamina.
- **No invincibility**, not even while dashing. Dodge by leaving the danger area. The same attack can only hit you once.
- No block or parry. The one exception is the Vanguard's **Brace**: partial frontal mitigation.
- Hits cause brief hit-stun and authored knockback. Avoid unescapable chains.
- Starting values (tuning): walk 6 m/s, sprint 9 m/s, dash 3 m in 0.2 s.

## Health and potions

- A fresh run starts at full health.
- Health refills before every boss after the first.
- Potions carry over between minibosses. Health **and** potions refill before the area's final boss.
- Potions (tuning): 5 per run, +40 HP, 1 s apart.

## Classes

Duplicates are allowed; no fight requires a specific class. Dash is separate from class skills on every class.

| Class | Kit |
|---|---|
| **Vanguard** | Steel Rhythm, Sundering Blow, Last Word, Brace. Opening is one non-stacking empowerment. No attack resource. |
| **Chimesinger** | DPS with Harmony, two-charge Bellstrike, bells/echoes, Crescendo, and Mending Chorus (instant nearby-ally heal). |
| **Arcanist** | Ranged glass cannon built around **glyphs**: Magic Missile (LMB; tap, or hold for up to 3 aimed missiles), Disintegrate (2; steered beam, each damage step on the boss carves a glyph, max 3), Rune Sigil (3; 0.8 s rune, spends 1 glyph), Arcane Comet (4; meteor lands 3 s later, spends 1 glyph, bullseye doubles), Arcane Surge (5; spends every glyph for 2 s each: 5-missile volleys, double taps, free and twice-as-fast runes), Blink (RMB dash). Without a glyph, Sigil and Comet deal 35%. No defensive ability. Design: `docs/design/arcanist-redesign.md`. |

**Controls:** WASD, mouse aim, LMB basic attack, 2–5 class skills, RMB dash, Space jump, Shift sprint, F potion, Esc pause. Remapping comes later.

## Difficulty

**Easy, Medium, Hard** (Chzy18, October 22). Medium is the baseline every boss is written for. Today only boss damage changes (tuning: ×0.6 Easy, ×1.3 Hard). Each boss should add its own changes: longer warnings on Easy, one named extra mechanic on Hard. The difficulty is locked per run.

The Tempo Tyrant practice fight has its own tempo tiers: **Normal** (165 BPM) and **Haste** (220 BPM, savage-raid hard).

## Bosses and arenas

A run fights **Aurelion, Crucivar and Sylvara in random order, then the Bellkeeper** as the final boss, on the arena you pick. Practicing a boss loads its home arena.

| Arena | Home boss |
|---|---|
| Test Map (Bellkeeper's Dais) | Bellkeeper |
| Skyward Spire (area 1) | Aurelion |
| Brass Foundry (area 2) | Crucivar |
| Verdant Chimes (area 3) | Sylvara (graybox) |
| Shattered Hour (area 4, final arena) | none yet |
| Metronome Court | Tempo Tyrant (practice only) |

**v2 ability sets** for Aurelion, Bellkeeper, Crucivar and Sylvara are in progress on Chzy18's branches (`feature/*-abilities-v2`). The four-area campaign reference ([#44](https://github.com/Risxhb/collab/issues/44): 9 minibosses, 3 area bosses, 1 final boss) is direction, not committed scope.

## Later

Shop purchases and buyable weapons, upgrades, progression/talents, equipment switching, more healing, story, input remapping, online co-op with down/revive (revive time grows with each of that player's downs).
