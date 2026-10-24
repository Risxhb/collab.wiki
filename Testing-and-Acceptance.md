# Testing

*Updated October 24, 2026.*

## How the game is checked

Automated suites run inside a built Windows player (or the Unity Editor). Each reports passed/failed checks and fails on any runtime error.

| Suite | Covers |
|---|---|
| Run autotest | Full run: classes, the four bosses, retry, practice, results |
| Menu flow | Main menu → class select → Boss Rush setup → run → return |
| Confrontation menu | The default main menu at several resolutions, navigation, music |
| Tempo Tyrant | Practice fight, tempo tiers, walking/sprinting route checks |
| Music | Boss music through results and countdown crossfades |

Run suites **one at a time**: two test players running together pause each other.

## Latest results

| Build | Result |
|---|---|
| Published main player (`bcc6260`) | Windows and WebGL builds 0 errors; menu 106/106; music 83/83; three-class / four-boss flow 122/122 |
| Local main player with UI polish (Oct 24) | Run 230/0, Boss Rush flow 257/0, Tempo Tyrant 123/0, Confrontation 106/0, no runtime errors |
| Tempo Tyrant Severance build (Oct 24) | 125/125 |

## Still needs people

Automated checks prove the game runs and the rules hold. They don't prove it's fun or fair. Open human checks: feel and balance, listening, boss difficulty per tier, readability with many players, and online co-op (on hold). See [Tasks](Tasks#needs-a-human).

## What a boss must pass

Every boss must be survivable at baseline speed with finite stamina and no invincibility. Warnings must match the real hit area. Each tier needs a reachable safe route. A route checker for each boss proves this.
