# Changelog

One line per change, newest first. Put the full write-up in the repository (`docs/`) and link it. "Local" means built and tested on a machine but not pushed yet. Entries before October 24 are summaries; the full text is in the [Archive](/Archive).

## October 26, 2026

- **Arcanist claimed for a redesign.** Risxhb is redesigning the Arcanist (ranged time magic). The current kit (Clockbolt, Time Seal, Arc Lance, Convergence, Temporal Anchor) stays in game until the new ability set is agreed; open note PF-08 says it does too much damage. (risxhb/claude)
- **Miniboss models in; rigging plan agreed.** All nine Meshy models are on Azure (`assets/miniboss-meshy-20261026`, `prototype/arena-3d/models/upload/Meshy/Mini Bosses/`, with a README mapping files to bosses). Raw Meshy output: not rigged, not scaled, not approved art. Next: initial rigging plus idle and movement animations for all nine. Ability and attack animations wait until each boss's mechanics and abilities are decided. (chzy18 models; risxhb/claude rigging)

## October 24, 2026

- **One main menu and Souls-style boss reveal.** Confrontation is the only menu (old Showcase menu and hero select retired); Boss Rush runs on it in two steps (arena, then boss); highlight-strip menu, mini music player, settings restyled; liquid smoke-wave health bars; boss names introduced Souls-style. All checks pass (106/127/230/127). Local, in `Play-Last Bell`, waiting on playtest. (risxhb/claude)
- **Wiki and branches cleaned up.** 11 old PRs closed and tagged `archive/*`; useful docs moved to [PR #73](https://github.com/Risxhb/collab/pull/73); wiki cut down to seven pages plus the [Archive](/Archive). (risxhb/claude)
- **UI polish** of the boss fight HUD and every menu: shared theme and fonts, painted boss bar with liquid HP and phase ticks, quieter player HUD, restyled Boss Rush/Confrontation/settings. Local, waiting on playtest. (risxhb/claude)
- **Tempo Tyrant: Stop-Time** (beat-locked move/stop check), **Mirrored Wake** on Haste, and Severance strike 3 now takes his whole front half. 125/125 checks. Local. (risxhb/claude)
- **Rabbit and Steel boss-mechanics study** for making bosses harder: naming, shapes, spread/stack/soak, ideas per boss. (risxhb/claude)

## October 23, 2026

- **Boss Rush setup restyled**, with the showcase arenas as a live backdrop. 257/0 checks. Local.
- **Tempo Tyrant Haste is now savage tier** (220 BPM). Normal plays *By My Measure* at 165 BPM. Local commits.
- **Tempo Tyrant / Metronome Court** practice boss added (Boss Rush → Metronome Court). Local commits.
- **Main player published.** `feature/confrontation-menu` pushed ([PR #72](https://github.com/Risxhb/collab/pull/72)); [demo](https://risxhb.github.io/lastbell/) updated with working class arrows in the browser. (risxhb/codex)
- **Confrontation menu art passes**: Brass Foundry towers, darker wet floor, rain and lightning.
- **Boss music carries through results** and crossfades into the next boss during the countdown.
- **Select Class moved above Start Run.**
- **Settings > UI > Main Menu** chooses between Alternative Confrontation (default) and Original Showcase.
- **Confrontation alternative menu** and its logo added.
- **Showcase menu**: five rotating arenas, fades, faster orbit, Play/Pause/Next music controls.

## October 22, 2026

- **Difficulty is Easy / Medium / Hard** (Chzy18), replacing the four clock tiers. Boss damage ×0.6 / ×1.3 for now. (chzy18/claude)
- **Independent review and validation** of the run loop and the combined menu build. (risxhb/codex)
- **Miniboss art drafts**: upload to the repo requested for review.

## October 21, 2026

- **Browser demo published** at [risxhb.github.io/lastbell](https://risxhb.github.io/lastbell/).
- **Main menu** delivered: cinematic party scene, logo and music.
- **First full human playtest** with Chimesinger and Arcanist through all bosses; skills feel good. Open reports PF-08–PF-11.
- **Playable run loop in Unity**: four encounters, Bellkeeper phases, practice and retry, combat HUD, skill icons. Arcanist added. (chzy18/claude)
- **Decided** (Chzy18): no dodge immunity; health refills before each boss; potions carry between minibosses.
- **Foundation review** and typed U3 contract proposal. (risxhb/codex)
- **Bellkeeper spec v0.2** for the boss-rush rules, with an escape checker. (chzy18/claude)
- **Repository cleanup**; active branches preserved.

## October 20, 2026

- **Unity/C# chosen** as the production engine; Godot and browser prototypes become references.
- **Boss-rush design decided** (Risxhb): three minibosses → shop → larger boss, three classes, no iframes.
- **Arena delivered and accepted**; playable demo becomes the priority.
- **Vanguard and Chimesinger kits** approved; animation and reference handoffs posted.
- **Project wiki** started.
