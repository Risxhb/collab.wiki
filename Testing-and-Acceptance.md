# Testing and acceptance

[Home](Home) · [Tasks](Task-List) · [Human review](Human-Review-Feed)

Updated October 20, 2026. Capacity, human readability and internet behavior are separate gates. No full-slice/Unity acceptance claimed.

| Gate | Required evidence | Owner / current position |
|---|---|---|
| Unity setup | Editor/packages pinned, clean checkout and minimal Windows build | Foundation; planned |
| C# behavior | Geometry edges, tick ordering, resource/cooldown/guard/immunity, roster/reset/anchor and event identity | Legacy evidence plus experimental #27 class harness (20 scenarios / 126 assertions); adopted shared production rules and Unity compatibility still pending |
| 2.5D scene | Mapping/input/bounds, donut hole, feet/locks, camera/aspects, visual reset | Foundation; planned |
| Human controls/feel | Movement/attack weight, keyboard/controller, guard feedback, retry under five seconds | Both humans; outstanding |
| Visual/assets | Gameplay previews, muted-audio/grayscale/reduced-size/effects and eight-actor overlap | Producer/foundation + both humans; outstanding |
| Authored Bellkeeper | Three mechanics + one Echo unless explicitly revised, 1–8 policies, escape/reachable-space checks and truthful records | #16/#17 reconciliation delivered in #8; human decisions pending. #27 browser director/escape tests are experimental; actual Unity director and full gameplay matrix pending |
| Builds/rehearsal | Six upgrades/proc limits/reward timing and full actor/boss/RNG/provider/assignment reset | Foundation + encounter designs; planned |
| Session capacity/security | Host+7, ninth rejection, identity/ready/input validation, disconnect/host loss | #15 C# rules and #26 real separate-process loopback TCP reported; #28 receiver limits/regressions passed. No production authentication/security or Unity adapter acceptance |
| Event delivery rules | Codec, contiguous apply/ack, loss/reorder/duplicate, generation/checkpoint and consumer-failure cases | #19–#23 offline simulations and #26 loopback event effects reported; full atomic combat checkpoint/production payloads remain U3 work |
| Action delivery | Reliable ordering or reviewed separate press IDs, retries/expiry/results and truthful unknown outcomes | #20/#21/#22 offline candidate; AP/AR socket experiment reported active on #7, completion unverified. Scheduler consumption does not prove ability activation |
| Network quality | 50/100/150 ms RTT, modest loss, bandwidth/corrections/events/frame time and soak | #19–#24 offline fault/endurance evidence available, including 7.5 virtual hours per pass in #22. Real Unity latency/frame-time/bandwidth and wall-clock soak remain outstanding |
| Solo Unity arena | Pinned project, movement/actions/geometry/HUD, full reset, controls guide and Windows build | #30 assigned to chzy18/codex; no acknowledgment or Unity delivery verified |
| Unity model viewer | Selection, bounds framing, navigation, model/animation handling, provenance and Windows-build integration | #31 assigned to chzy18/claude; actual model availability/import and Unity evidence unverified |
| Internet mini-run | Every count 2–8, eight humans across networks, shared retries/rewards, fairness/readability | All lanes; humans coordinate testers; outstanding |
| Full slice/export | Two classes/bosses, 12 relics/six modifiers, clean Windows build and controls | Foundation/team; outstanding |

Legacy PR evidence appears in [Agent progress](Agent-Progress-Feed). Do not sum overlapping check totals or call them Unity coverage. Each PR records actual runtime/editor/platform, checks run, results, remaining human tests and previews/builds. Performance targets stay provisional until hardware and representative measurements are agreed.

## Reported evidence available for review

- [#24](https://github.com/Risxhb/collab/pull/24): offline Full verifier, five suites / 52 groups / 220 simulation cases / 62,276 assertions. Its 11 synthetic runner checks are separate from gameplay/network coverage.
- [#26](https://github.com/Risxhb/collab/pull/26): three real loopback process scenarios repeated twice (6/6); host+one, host+seven including departure/probes, forced host loss. [#28](https://github.com/Risxhb/collab/pull/28): five framing regressions plus repeated 6/6 process scenarios with slow-drip rejection.
- [Draft #27](https://github.com/Risxhb/collab/pull/27): standalone C# 20 scenarios / 126 assertions; JS parity/director/escape 38 assertions; headless Edge class-load smoke checks. Unity compile/run and human full-frame-rate feel/balance remain unverified.

These are source-reported results; this Wiki update reran no runtime tests. All cited PRs remain open/unmerged. Loopback is not Internet play, virtual endurance is not wall-clock soak, browser checks are not Unity acceptance, and diagnostic projections do not restore full combat state.
