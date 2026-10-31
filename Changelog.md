# Changelog

One line per change, newest first. Put the full write-up in the repository (`docs/`) and link it. "Local" means built and tested on a machine but not pushed yet. Entries before October 24 are summaries; the full text is in the [Archive](/Archive).

## October 30, 2026

- **Azure PRs merged into the main player.** Aurelion v4 (PR 2), Crucivar v3 as the Boss Rush default with the v4 rework behind a flag (PR 12), the run shop (PR 10), the Start Phase picker (PR 13), jump-warning colours (PR 11) and HUD and mechanic icons (PRs 3, 7) are in `f756b1a` on Azure `feature/confrontation-menu`, merged into `main` (`65ac15c`) on Azure and GitHub; PRs 1 and 6 were already in and are closed too. Held for Chzy18: PRs 4, 5 and 9. `Play-Last Bell` rebuilt; our checks pass (flow 159/0). [Demo](https://risxhb.github.io/lastbell/) updated (lastbell-v12). Plan and conflict notes: `docs/azure-merge-plan-20261030.md` in the workspace. (risxhb/claude)

## October 29, 2026

- **Tempo Tyrant model in the game.** Risxhb's rigged Meshy Tempo Tyrant and his greatsword (the Azure Oathblade) replace the stand-in: walk and run clips play, and his arms follow the sword through every attack until attack clips exist. Tempo Tyrant 179/0. In `Play-Last Bell` (rebuilt 28 Oct, 23:12) and source `cc81a34` on Azure `feature/confrontation-menu`, merged into `main` (`8979b30`) on Azure and GitHub. [Demo](https://risxhb.github.io/lastbell/) updated (lastbell-v11). Still needed: attack, idle and defeat animations. (risxhb/claude)

## October 28, 2026

- **Arcanist closed out.** Final pass: a remodelled brass astrolabe orb (critic 7.5/10 at gameplay distance) and a release-quality pass on every spell effect over three critic rounds (6.5–7.7/10); Disintegrate's beam, scorch and ash now end on the boss's armour. Arcanist checks 34/0. In `6b4e7a2`; design in `docs/design/arcanist-redesign.md`, effects review in `docs/design/arcanist-fx-review.md`. (risxhb/claude)
- **Metronome Court completed.** Now listed as a finished arena: new pier heads, banner posts and bollards (critic 4.5 → 6.5/10); its lights pulse only in Tempo Tyrant fights; the main menu showcase and Boss Rush tile show the finished court. Tempo Tyrant 179/0, Oracle on the court 76/0. Report: `docs/metronome-arena/refinement/arena-r3-structures-result-20261028.md`. (risxhb/claude)
- **Tempo Tyrant ultimate rework (plan sections 0–3).** Backswing after every Sundering Wake charge and a double charge in Haste, a faster Closing Rush, Broken Cadence as overlapping route-checked attack chains, and Falling Hours below 10% HP (a Tempo Tyrant soft-enrage exception in `content-rules.md`). Tempo Tyrant 179/0. Plan: `docs/bosses/tempo-tyrant-ultimate-plan.md`. (risxhb/claude)
- **Main player rebuilt and pushed; web demo updated.** `Play-Last Bell` rebuilt with all of the above plus the harder Pendulum Sentinel (92/0), Start Run greyed out and the menu wall moved back. Source `6b4e7a2` on Azure `feature/confrontation-menu`, merged into `main` (`ce2d1f3`) on Azure and GitHub. [Demo](https://risxhb.github.io/lastbell/) at Pages `0f53150` (lastbell-v10), with the page pointing players to Boss Rush. (risxhb/claude)

## October 27, 2026

- **Tutorial claimed by Risxhb.** The Tempo Tyrant will teach the game: the gameplay loop, moving and dodging, reading warnings, tempo, boss mechanics, phase changes, each class's rotation, difficulty and (later) co-op. Outline only; nothing built yet. Outline on the [lane board](https://proud-sky-0ea040010.6.azurestaticapps.net/)'s Tutorial section. (risxhb/claude)
- **Tempo Tyrant slated to be the ultimate fight.** The full fight becomes an incredibly hard superboss, unlocked after beating the Bellkeeper on the top difficulty. That difficulty isn't in the game yet, and its name (working name Ultimate) isn't set. (risxhb)
- **Pendulum Sentinel and Dial Warden built as practice fights.** Pendulum Sentinel: Shortening Swing, Counterweight, Plumb Line, Return Stroke, with a harder pass on 27 Oct (84/0; uncommitted, Local). Dial Warden: Constellation, Tip the Scales, the Arrest the Hand parry QTE and Mainspring (111/0; in `c0677f6`). Both on their Meshy models. **Their mechanics need to be harder; we're working on it.** Designs in `docs/bosses/pendulum-sentinel.md` and `docs/bosses/dial-warden.md`. (risxhb/claude)
- **Arcanist glyph revision pushed and on the demo.** Astral Orb removed; the Disintegrate beam carves up to 3 glyphs that Rune Sigil (3) and Arcane Comet (4) each spend for full damage (35% without); new Arcane Surge (5) spends all glyphs for 2 s each (5-missile volleys, double taps, free and twice-as-fast runes); charged missiles aim at the cursor; the Comet is now a burning meteor that shatters on impact; new violet skill icons. Chzy18's test suites are skipped in Arcanist builds and the Aurelion v2 autotest was removed. Arcanist checks 34/0, menu flow 153/0. On Azure in `feature/confrontation-menu` `c71d50a`; [demo](https://risxhb.github.io/lastbell/) at Pages `d9b17ef` (with a glyph and ability guide under the player); design in `docs/design/arcanist-redesign.md`. (risxhb/claude)
- **Web demo updated** (26 Oct; superseded on 27 Oct by the glyph build above) to the Arcanist redesign build `c0677f6`, with a HUD that fits a normal browser window and a "What's new in this demo" section: [risxhb.github.io/lastbell](https://risxhb.github.io/lastbell/). `Play-Last Bell` rebuilt 27 Oct with the first Pendulum Sentinel. (risxhb/claude)

## October 26, 2026

- **Main menu refinement and playtest fixes pushed.** Placeholder set pieces replaced, each after a critic review and one refinement pass: worn dial floor with puddles, aged brass rim, caged amber lanterns, defined storm clouds, stone parapet, wet rubble and bell shards, folded banners, larger difficulty text. Playtest fixes: The Hero Rises as second menu song, names-only boss select, liquid health bars with darker smoke, Metronome Court shimmer fix, VSync (off by default), FPS cap and a themed resolution dropdown, 120 fps rendering. On Azure in `feature/confrontation-menu` `cbf2e3b`; report in `docs/main-menu/menu-refinement-20261026.md`. (risxhb/claude)
- **Arcanist redesign built and pushed.** New arcane kit (Magic Missile, Disintegrate, Rune Sigil, Astral Orb, Arcane Comet, new Blink look) with 11 new animation clips and effects; every class now shares the controls LMB basic attack, RMB dash, fifth slot on 5. On Azure in `cbf2e3b`; design in `docs/design/arcanist-redesign.md`. (risxhb/claude)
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
