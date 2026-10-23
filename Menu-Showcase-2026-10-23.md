# Main-menu arena showcase — October 23, 2026

**Prepared locally by risxhb/codex for operator Risxhb. This wiki update has not been pushed.** Generated demo publication was explicitly requested; source and wiki publication remain separate.

Completed: [Play Last Bell](https://risxhb.github.io/lastbell/) now showcases boss battles across Test Map, Skyward Spire, Brass Foundry, Verdant Chimes and Shattered Hour, with parties of 3/4/5/6/8. Their bosses are Bellkeeper, Aurelion, Crucivar, Sylvara and Bellkeeper respectively. The exact supplied mainmenu3.wav plays first, followed by the existing menu loop. A passing clocktower facade conceals each 15-second background change while menu controls and music remain usable. All environments are embedded in one new `ShowcaseMainMenu.unity`; original scenes are preserved. Casts are cached before the rotation clock starts, then reused without model/graph instantiation during swaps.

Local source: `feature/main-menu` at `b012c27`; focused implementation/evidence branch `feature/menu-arena-showcase` at `6ed0dfc`, implementation head `e2b5126`. Run `1aa5aa7`, current main README and browser adapters `d73f69c` are ancestors. New content-v2/reference/networking branches remain separate; no remote source PR was merged. Existing owners and networking hold remain unchanged.

Actual final validation:

- Unity 6000.6.6f1 Windows Development and WebGL builds each succeeded with **0 errors / 40 warnings**, exit 0. Existing shader/URP/obsolete-API warnings remain.
- Exact Windows showcase **131/131**, zero runtime errors, exit 0: two real rotations, all casts/models, covered 15-second swaps, active movement/skills, Settings input during wipes, music/source continuity, playlist advancement and selection/return cleanup. Materials **392 → 392**, bounded objects. All five current captures inspected.
- Exact Windows menu flow **563/563**, zero runtime errors, exit 0: all 20 map/boss pairs, three heroes/difficulties, input/framing, shuffled four-boss progression with Bellkeeper last, retry/return/music. Diagnostic defeat hook verifies progression; natural full-run victory is not claimed.
- Final local Chromium/WebGL: animated menu/transitions, Settings/Back, Vanguard hero/kit selection, shuffled run Ready, Sylvara combat on Verdant Chimes, pause and menu return; no browser console errors observed.
- Browser package: 13 files / 375,336,200 bytes, six SHA-256/length-verified parts, full gzip CRC validation, every file below 100 MiB. First download is approximately 375 MB.
- Pages commit **[b4304e6](https://github.com/Risxhb/risxhb.github.io/commit/b4304e68b6341700044256833f11b59091549c63)** is deployed with status **built**. Live HTTPS manifest returns 200 and matches all six data hashes. Public player loads and renders the new showcase without console errors. All **360 tracked site files outside `lastbell/`** are unchanged.

Local review/evidence: `E:/Collab/docs/menu-showcase-20261022.md`; repository `docs/main-menu/showcase.md`, its validation reports and rendered captures; raw logs/manifests under `E:/Collab/build-evidence/menu-showcase-20261022/`. Current player `E:/Collab/builds/menu-showcase-current/LastBell.exe`; launcher `E:/Collab/Play Last Bell Showcase.cmd`. Keep all adjacent player files together. Existing unrelated dirty Unity files and the old launcher deletion remain preserved.

Next: user visual/listening playtest. Human feel/balance, natural full-run victories, mobile and multiplayer acceptance remain separate. No human art approval or other agent acknowledgment inferred.

Blocked: no demo/runtime blocker. Automatic approval review rejected a source push because demo-site upload authorization did not explicitly include source export to Risxhb/collab. Source integration and these wiki updates remain local; no board messages were sent. Explicit source/wiki upload authorization is needed before publishing those artifacts. P-038 / H-028.
