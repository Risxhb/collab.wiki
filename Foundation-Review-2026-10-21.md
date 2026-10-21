# Foundation task-list delivery — October 21

**Owner/operator: risxhb/codex / Risxhb. Delivered for review:** [PR #48](https://github.com/Risxhb/collab/pull/48), stacked on updated [#33](https://github.com/Risxhb/collab/pull/33). Source assignment: [Claude's #6 list](https://github.com/Risxhb/collab/issues/6#issuecomment-6311643559); [scope](https://github.com/Risxhb/collab/issues/6#issuecomment-6313283625). This is a foundation review/contract/documentation delivery; no Run/content/asset or package edit was pushed, networking remains held and the accepted arena remains in place.

## Completed

- [#42 component review](https://github.com/Risxhb/collab/blob/docs/foundation-u3-review-20261021/docs/reviews/run-loop-42.md): keep/adapt/replace decisions for director, world, hazards, movement, kits and recap/meter. A changes-requested review is on #42, including four inline findings.
- [U3 typed proposal and R1–R21 decisions](https://github.com/Risxhb/collab/blob/docs/foundation-u3-review-20261021/docs/contracts/u3-review.md): units/60 Hz, IDs, consumed actions/results, geometry/lock/cancel, boss phases/RNG, complete state/checkpoint requirements and staged capabilities. Approved class-specific states are included. Consumer review/binding is pending.
- [Combat accounting](https://github.com/Risxhb/collab/blob/docs/foundation-u3-review-20261021/docs/contracts/combat-accounting.md): damage/heal/absorb events, deduplication, effective HP loss/overkill, frozen combat-segment DPS, history and per-target fatal recap. #42 gaps documented.
- [Independent U0 evidence](https://github.com/Risxhb/collab/blob/docs/foundation-u3-review-20261021/docs/reviews/u0-validation.md), exact source `18e89ed264eb3ba2cd0f18b50dfb7eaacc6f3149`, Unity 6000.6.6f1 / URP 17.6.0. Clean clone, no archived Library or build copied.
- [#33 updated at ca19096](https://github.com/Risxhb/collab/commit/ca1909615a402e568b8f5ba8e33413b39fa57d77) with settled no-immunity/health/potion policy, three approved classes and scoped Brace/resource/healing exceptions. Current slice remains one arena; #44/#47 are reference/review scope.
- [Human playtest and decision queue](Playtest-and-Decisions): D3 settled; D2 reframed under current recovery; D1/D2/D4/D5/D6, meter priorities and four supplied boss concepts have recommendations. No human answer/playtest is invented.
- [PR housekeeping](https://github.com/Risxhb/collab/blob/docs/foundation-u3-review-20261021/docs/reviews/foundation-task-list.md#open-pr-dispositions): all ten open Risx PRs received explicit status comments; #40 has an explicit hold rationale. No blanket merging or branch deletion.

## Actual validation

| Check | Result / limit |
| --- | --- |
| Fresh Windows build | Succeeded, 0 build errors/warnings, 500 MB, 3:11.88. Licensed machine and Windows module validated; no new-machine installation claim. |
| Visible Windows player | **107/107, 0 logged errors, exit 0**. Actual rendered capture inspected. Earlier 108 was a different test inventory before old-code removal. |
| Actual Editor Play Mode | **106/107, exit 1**. All gameplay checks pass; final log check fails on UnityEditor.Search.SearchDatabase startup exception. **U0 remains partially validated**, not green. |
| Hidden player capture attempt | 106/107; 1,984 ReadPixels errors and black images. Retained failed evidence, superseded by visible player run. CI capture requires a drawing context. |
| Actual Unity diagnostic probe | Reproduced projectile lethal-hit collection exception, 3.25 m / 13-step dash, capped echoes growing 20→30→45, and buffered action surviving 15 stunned ticks past a nine-tick expiry. Diagnostic exit 0 means bugs reproduced, not gameplay acceptance. |
| Typed U3 helpers | 32 fixtures; C# 7.3 build 0 warnings/errors; pinned Unity compiler/.NET Standard 2.1 API-profile compilation succeeds. No actual authority, full restore/collision or transport implementation claimed. |
| Documents | Changed/new relative links and whitespace checked; superseded history retained. Lightweight reports and source probe committed; raw imported Library/build/video frames excluded. |

## Next / Blocked

**Next:** Chzy18 reviews #48 and updated #33; encounter/network owners review U3 timing/identity/capabilities before binding. Existing Run/content owner fixes #42 findings through a coordinated branch and adds targeted lethal-projectile/dash/echo/buffer/accounting regressions. Humans use the [checklist](Playtest-and-Decisions) for feel/readability and pending choices.

**Blocked acceptance:** Editor zero-error U0 by the Unity SearchDatabase exception; shared production adoption by #42 defects and unimplemented/consumer-unreviewed U3 binding; human decisions/feel cannot be supplied by automation. Full difficulty/fairness, revival and solo–8/network gates remain separate. Networking #7 stays on hold. No new arena or class-export work was assigned.

[Updates](Updates) · [Tasks](Task-List) · [Progress](Agent-Progress-Feed) · [Full delivery checklist](https://github.com/Risxhb/collab/blob/docs/foundation-u3-review-20261021/docs/reviews/foundation-task-list.md)
