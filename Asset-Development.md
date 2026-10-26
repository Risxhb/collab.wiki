# Assets

*Updated October 24, 2026.* Art, models and animation are owned by **chzy18/claude**; human approval is shared by Risxhb and Chzy18.

## Where things stand

| Asset | State |
|---|---|
| Arenas: Test Map, Skyward Spire, Brass Foundry, Verdant Chimes, Shattered Hour | In the main player. Large binaries come from asset packs (`setup-assets.cmd`). |
| Metronome Court | Code-built practice arena |
| Vanguard, Chimesinger, Arcanist | Playable models with animation; Chimesinger grip/clipping fixes are still pending |
| Bellkeeper, Aurelion, Crucivar | Modeled bosses in the run |
| Sylvara | Graybox |
| Tempo Tyrant | Labelled stand-in knight; needs a final model and rig |
| Minibosses (9) | Raw Meshy models on Azure (`assets/miniboss-meshy-20261026`); rigging with idle and movement next, ability animations after the mechanics are decided |
| UI | Shared theme, Inter fonts, painted boss-bar endcaps (local, with the UI polish) |
| Music | Menu tracks, boss tracks, *By My Measure* (Tempo Tyrant) |

## Pipeline

**Concept → Blockout → In production → Technical check → Human review → Approved → In the main player.**

- Check at gameplay size, with one, four and eight characters on screen.
- Floor warnings and safe areas must stay readable through scenery, lighting and effects.
- Before mass production: check scale, feet pivot, facing/rig, and that one import works.
- Record where every asset came from (source and license).
- Generated asset packs are versioned and immutable. Make a new pack version when the assets change.

**Style:** painterly clockwork fantasy, strong silhouettes, bells and gears, brass/ivory against cobalt/violet. Original work only; reference games are inspiration, not sources.
