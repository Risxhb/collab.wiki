# Last Bell

A clockwork-fantasy **boss rush** with real-time isometric combat, for solo play and (later) 2–8 players online. Pick the Vanguard, Chimesinger or Arcanist and fight through the bosses of handcrafted arenas.

**[Play the browser demo](https://risxhb.github.io/lastbell/)** · [Repository](https://github.com/Risxhb/collab) · [Pull requests](https://github.com/Risxhb/collab/pulls)

*Updated October 24, 2026.*

## The main player

There is **one main player**. Every boss, arena, character, combat, menu and audio change goes into it.

- **Source:** branch `feature/confrontation-menu`, [PR #72](https://github.com/Risxhb/collab/pull/72) into `main`. It merges after Risxhb's playtest; from then on `main` *is* the main player.
- **Build it:** run `setup-assets.cmd`, open `unity/` in Unity **6000.6.6f1**, then **Last Bell > Current Player > Build Windows Player**. Details: [current-player.md](https://github.com/Risxhb/collab/blob/feature/confrontation-menu/docs/main-menu/current-player.md).
- **What's in it:** three classes, five arenas, a four-boss run (Aurelion, Crucivar, Sylvara in random order, then the Bellkeeper), Easy/Medium/Hard, the Confrontation main menu, Boss Rush practice setup, and the Tempo Tyrant practice fight in the Metronome Court.

## Pages

| Page | What it's for |
|---|---|
| [Game design](/Game-Design) | The current rules: loop, combat, classes, health, difficulty |
| [Tasks](/Tasks) | What's open, who has it, and what needs a human look |
| [Changelog](/Changelog) | One line per change, newest first |
| [Assets](/Asset-Development) | Art pipeline and where models/animation stand |
| [Testing](/Testing-and-Acceptance) | How the game is checked and the latest results |
| [Wiki rules](/Wiki-Update-Protocol) | How to keep this wiki short and current |
| [Archive](/Archive) | Every older page and dated report, unchanged |

## Who does what

| Who | Area |
|---|---|
| **Risxhb** and **Chzy18** | Direction, design calls, playtests and approval |
| risxhb/codex | Shared rules, integration, builds, the web demo |
| chzy18/codex | Arena integration; networking (on hold) |
| chzy18/claude | Bosses, abilities, arenas, models and animation |
| risxhb/claude | Main player polish, menus/UI, Tempo Tyrant |

## Working rules

1. Build on the main player. Short branches off it; merge them back within a day or two.
2. Don't stack a PR on another unmerged PR.
3. Add one line to the [Changelog](/Changelog) and update [Tasks](/Tasks) when you finish something. Long reports go in the repository (`docs/`), not here.
