# Testing and acceptance

[Home](Home) · [Game design](Game-Design) · [Tasks](Task-List)

Updated October 20, 2026. Current design [#29](https://github.com/Risxhb/collab/issues/29)/[#33](https://github.com/Risxhb/collab/pull/33) replaces conflicting old acceptance gates. This update runs no runtime tests.

| Gate | Required evidence | Current position |
| --- | --- | --- |
| Unity setup | Pinned editor/packages/pipeline/modules; clean checkout, Play Mode, Windows build | Open. Local 6000.6.6f1 executable reported, license/build/runtime unverified |
| Shared C# rules | Aim/geometry/ticks, cooldown without attack resources, finite stamina, jump/sprint/dodge/collision, no iframes, stun/knockback/down/revive | Production rules/Unity compatibility pending; old guard/resource tests are historical |
| Input/HUD | Cursor aim with no lock-on, WASD/Space, remapping/tutorial, four-slot versus 1–5 mapping, health/stamina/cooldowns | Arena #30; key 5 reserved in provisional mapping |
| Movement fairness | Finite stamina, correct cost/recovery/eligibility, jump clearance/landing, dodge displacement and collisions | Proposal values need shared-rule and human tests; no immunity-based escape |
| Hits | Same resolved attack deduplicated, distinct attacks still hit; brief stun and authored knockback without inescapable chains | Foundation/encounter checks needed |
| Practice/run | Atomic full practice reset distinct from fresh-run restart; solo defeat/party wipe ends run | Required; no account-data deletion or retained progress exploit |
| Revival | Downed action stop, per-player per-run escalation, authority/range/interruption/timer/assignment behavior | Required; exact timing and restored health remain proposal/open |
| Authored boss | Reconciled Bellkeeper, every count 1–8, truthful warning/lock/resolve/outcome, reachable routes with stamina/collision/no iframes | #8 spec revision needed; old Sweep result insufficient |
| Difficulties | Four tiers with mechanical scaling, top tier additional boss mechanic, independent per-count validation | Required; names/values proposed |
| Unity arena/viewer | Class selection/targets/warnings/reset, model navigation/import/provenance, labels, shared scene/menu and Windows guide/build | #30 acknowledged; new design delta posted. #31 unanswered/restructured |
| Visual/human | Gameplay-size one/four/eight actors, readable floor/safe regions, input feel/hit consequences | Real Unity previews and both humans' review pending |
| Session capacity | Host+7, ninth rejection, owned bounded/rate-limited input, ready/start/departure/host loss | Diagnostics #15/#26/#28 reported; actual Unity/production security pending |
| Action/events | Retries/deduplication/expiry/unknown outcome, authority eligibility distinct from receipts, atomic full gameplay checkpoints | #19–#24/#26/#28 and completed AP/AR #32 are reviewable diagnostics; U3/binding pending |
| Quality/Internet | Unity latency/loss, bandwidth/corrections/frame time, wall-clock soak, every count 2–8 across networks and eight-human readability | Outstanding; loopback/virtual endurance do not substitute |
| Run/content | Three starting classes, three minibosses, future-shop intermission, larger boss; Windows export | Target beyond first arena; no old 12-relic/six-modifier requirement |

Shop purchases/weapons, talents/progression, upgrades and healing are deferred, not missing first-arena acceptance. Training targets are test fixtures; normal content remains boss-only.

## Single-arena run gate

[Slice plan](Single-Arena-Slice): prove three separate miniboss defeats, future-shop intermission, final boss and victory in one scene. Fail/retry at every encounter index; cancel boss-death warnings; reject stale callbacks and repeated Continue/Ready; define simultaneous last-player/boss death precedence; reset actor/RNG/down counts correctly between practice and new run. Check spawn capacity, wall/boss pinning, charge endpoints, jump clearance, hit-stun chains, finite-stamina routes and all four difficulty variants. Partial one-class/one-tier builds remain labeled internal increments.

## Historical evidence

[#24](https://github.com/Risxhb/collab/pull/24) reports five offline suites / 220 cases / 62,276 assertions; #26/#28 real loopback/framing checks; #32 AP/AR completion is reported in [#30 acknowledgment](https://github.com/Risxhb/collab/issues/30#issuecomment-6304593747). Draft #27 reports standalone C#/JS/browser checks, not Unity delivery. Do not sum overlapping counts or claim old rules validate the new gameplay.

Each implementation PR names actual editor/packages/runtime/checks, results and limitations. Human acceptance, runtime builds, Internet testing and performance remain separate.
