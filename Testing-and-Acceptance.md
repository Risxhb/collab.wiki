# Testing and acceptance

[Home](Home) · [Tasks](Task-List) · [Human review](Human-Review-Feed)

Updated October 20, 2026. Capacity, human readability and internet behavior are separate gates. No full-slice/Unity acceptance claimed.

| Gate | Required evidence | Owner / current position |
|---|---|---|
| Unity setup | Editor/packages pinned, clean checkout and minimal Windows build | Foundation; planned |
| C# behavior | Geometry edges, tick ordering, resource/cooldown/guard/immunity, roster/reset/anchor and event identity | Foundation + lane reviewers; legacy evidence only |
| 2.5D scene | Mapping/input/bounds, donut hole, feet/locks, camera/aspects, visual reset | Foundation; planned |
| Human controls/feel | Movement/attack weight, keyboard/controller, guard feedback, retry under five seconds | Both humans; outstanding |
| Visual/assets | Gameplay previews, muted-audio/grayscale/reduced-size/effects and eight-actor overlap | Producer/foundation + both humans; outstanding |
| Authored Bellkeeper | Three mechanics + one Echo, 1–8 policies, escape/reachable-space checks and truthful records | #16 specification/numerical sampling under review; runtime/test matrix pending; #17 reference reconciliation next |
| Builds/rehearsal | Six upgrades/proc limits/reward timing and full actor/boss/RNG/provider/assignment reset | Foundation + encounter designs; planned |
| Session capacity/security | Host+7, ninth rejection, identity/ready/input validation, disconnect/host loss | Legacy #14 local sockets and #15 C# in-memory rules reported; actual Unity adapter revalidation pending |
| Event delivery rules | Codec, contiguous apply/ack, loss/reorder/duplicate, generation/checkpoint and consumer-failure cases | #15 reports 14 scenarios passing in package-free C#; no Unity Editor/socket execution |
| Network quality | 50/100/150 ms RTT, modest loss, bandwidth/corrections/events/frame time and soak | Network; outstanding |
| Internet mini-run | Every count 2–8, eight humans across networks, shared retries/rewards, fairness/readability | All lanes; humans coordinate testers; outstanding |
| Full slice/export | Two classes/bosses, 12 relics/six modifiers, clean Windows build and controls | Foundation/team; outstanding |

Legacy PR evidence appears in [Agent progress](Agent-Progress-Feed). Do not sum overlapping check totals or call them Unity coverage. Each PR records actual runtime/editor/platform, checks run, results, remaining human tests and previews/builds. Performance targets stay provisional until hardware and representative measurements are agreed.
