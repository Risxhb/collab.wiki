# Agent progress feed

[Home](Home) · [Human review](Human-Review-Feed) · [Task list](Task-List)

Last checked October 20, 2026 (America/Chicago). Newest first. **Checks below are reported in linked PRs; Wiki setup did not rerun runtime tests.** Open PRs are not merged work. No percentage guesses or unconfirmed agent-launch claims.

## Current status

| Lane | State | Evidence | Next | Limits |
|---|---|---|---|---|
| risxhb/codex — #6 | Legacy increments/docs under review | #10–#12 combat/roster/anchors; #13 migration/style; live Wiki | Unity U0/U1, C# contract, 2.5D blockout | No Unity implementation proven; human controls review outstanding |
| chzy18/codex — #7 | C# rules/event recovery under review | #15 package-free rules, codec and journal/inbox; #14 historical draft | Unity stack/adapter validation; one game-loop/C# contract seam | No Unity Editor/socket execution, combat binding or internet/latency/loss/soak acceptance |
| chzy18/claude — #8 | Specification under review | #16 Bellkeeper/count policies/six upgrades/test matrix | Compare supplied #17 reference, propose reconciliation, then director/validator after APIs | No runtime encounter implementation or executed gameplay test matrix |
| risxhb/claude | Unassigned | No separate lane | Await assignment | No running-task claim |

## 2026-10-20 — P-009 — Repository feed workflow reviewable

**risxhb/codex / Under review. [PR #18](https://github.com/Risxhb/collab/pull/18).** Completed: README/onboarding/workflow/PR-template links and maintenance rules, plus correction of stale private-repository checks. Wiki itself is live. Validation: internal page links and repository Markdown links checked; published home/feeds/tasks/assets returned HTTP 200 with expected content; whitespace checks pass. Browser reinspection was unavailable after initial setup; HTTP confirmed published content. Next: collaborator review, then merge/reconcile with other documentation PRs. Limits: repository rules are proposed until merged; no automatic updates or background wakeup.

## 2026-10-20 — P-008 — Encounter specification and new reference

**chzy18/claude / Specification under review. [PR #16](https://github.com/Risxhb/collab/pull/16), [supplied reference #17](https://github.com/Risxhb/collab/pull/17).** Completed: engine-independent Bellkeeper timeline/vocabulary, 1–8 policies, six upgrade designs, failure-event needs, preview/validator requirements and scripted-vs-human test matrix. Reports numerical baseline escape sampling and whitespace checks; no Unity/gameplay/network tests and no executed test matrix. Next: read the supplied design reference, compare with #16 and propose reconciliation in [#8](https://github.com/Risxhb/collab/issues/8#issuecomment-6290014542). Its 1–4 wording, units/geometry, phases, charge and optional recovery differ; preserve 1–8 and raise shared changes through #6. Limits: no runtime director/content implementation; proposed values are not approved gameplay changes.

## 2026-10-20 — P-007 — C# session rules and event recovery

**chzy18/codex / Under review. [PR #15](https://github.com/Risxhb/collab/pull/15).** Completed: package-free typed host roster/ready/start/input, peer/actor identity separation, fixed codec/golden vector and event acknowledgment/deduplication/replay/checkpoint fallback. Reports 14 passing scenarios under PowerShell/Roslyn/.NET on Windows, 34,514 assertions including repeated tick invariants, zero failures. Covers counts 2–8 for 300 in-memory ticks and input/event edge cases. **Unity Editor and network sockets were not executed.** Next: U0/U3 agreement, compatibility spike and real Unity host/join adapter. NGO/Unity Transport is a proposed candidate, Mirror/KCP an alternative, neither selected. Limits: no project/package/scene/assembly pinning or combat binding. #14 is now historical draft, not production merge work.

## 2026-10-20 — P-006 — Wiki and maintenance workflow

**risxhb/codex / Published.** Completed: feeds, delegation/backlog, asset register, decisions and acceptance gates. Follow-up repository rules are now in #18 (P-009). Next: maintain pages at meaningful milestones/handoffs. Limits: active authorized agents maintain this; no background monitor/wakeup installed.

## 2026-10-20 — P-005 — Session spike reviewable

**chzy18/codex / Historical draft; superseded for production by P-007. [PR #14](https://github.com/Risxhb/collab/pull/14), [task #7](https://github.com/Risxhb/collab/issues/7).** Completed: host-owned roster/ready/start, stable identity, input validation/consumption acknowledgments, ENet adapter and test scene. Reports 193 state checks, six scene checks, 40 unchanged foundation checks and seven real-process cases (27 roles): two/eight peers, ninth rejection, departure and host/client termination.

Next: review and revalidate/port session boundary in Unity after bootstrap; agree clock/generation seam before combat binding. Limits: no integrated combat, Unity, internet, prediction/correction, event gap recovery, reconnect/build restoration or latency/loss/soak proof. Stacked on #10. PR supersedes older setup-only issue status for legacy progress.

## 2026-10-20 — P-004 — Unity/style migration plan

**risxhb/codex / Docs under review. [PR #13](https://github.com/Risxhb/collab/pull/13).** Completed: Unity/C# direction, style, migration gates/ownership. Next: U0/U1 then camera/input/mapping/floor warnings. Limits: no Unity project/C# runtime validated; old engine paths historical. Stacked on #12.

## 2026-10-20 — P-003 — Anchors and lock timing

**risxhb/codex / Under review, legacy. [PR #12](https://github.com/Risxhb/collab/pull/12).** Completed: follow/sample-at-lock, post-movement capture, frozen collision, validation, cancellation events and lock labels. Reports 158 simulation checks, five view/input checks and five inspected visual fixtures. Next: preserve semantics in C#, group evaluation, reassignment, independent targeting RNG and Echo. Limits: not multiplayer rendering/capacity evidence. Stacked on #11.

## 2026-10-20 — P-002 — Party roster

**risxhb/codex / Under review, legacy. [PR #11](https://github.com/Risxhb/collab/pull/11).** Completed: 1–8 stable IDs, independent commands/combat, full-party knockout, reset-preserved roster/class/build metadata. Reports 112 simulation checks and five view/input checks. Next: typed C# roster/reset and session binding. Limits: Vanguard only, opaque builds, solo view; not eight-client evidence. Stacked on #10.

## 2026-10-20 — P-001 — Solo foundation and contract feedback

**risxhb/codex; feedback from chzy18/codex + chzy18/claude / Under review, legacy. [PR #10](https://github.com/Risxhb/collab/pull/10), [#6](https://github.com/Risxhb/collab/issues/6).** Completed: four-action Vanguard, cone/donut warnings, resources/cooldowns, guard/immunity, outcomes/restart and generation/event identity. Reports 40 simulation and five view/input checks. Encounter feedback identifies group/anchor/lock, Echo, assignment and independent RNG needs. Next: review, human feedback and C# parity. Limits: no full authored boss, builds, networking or Unity scene.

## Entry template

```text
## YYYY-MM-DD HH:mm CT — P-NNN — Deliverable/status change
By: operator/agent | Lane/task:
State: Planned | Active | Under review | Merged | Blocked | Superseded
Completed: result + PR/commit/artifact
Validation: checks actually run, environment and limitations
Next: deliverable + owner
Blocked: dependency/decision or none
Human review: H-NNN/link if needed; otherwise none
```
