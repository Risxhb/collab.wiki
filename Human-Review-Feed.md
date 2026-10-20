# Human review feed

[Home](Home) · [Agent progress](Agent-Progress-Feed) · [Assets](Asset-Development)

For **Risxhb and Chzy18**, joint direction and acceptance owners. Meaningful game, asset and doc changes appear here. Routine changes are FYI; requests state the exact human action. Newest first; America/Chicago dates. Record feedback on linked issues/PRs and link outcomes here.

## Current human queue

| ID | Status / trigger | Human request | Evidence / next owner |
|---|---|---|---|
| H-004 | Deferred until representative scene | Agree minimum Windows hardware/performance target before final asset budgets | Foundation supplies profiles/recommendation; proposed 60 fps is not measured |
| H-003 | Needed before internet test | Choose Hamachi, ZeroTier or direct IP and coordinate eight human testers | Network owner rechecks current limits/setup and recommends option; no paid service/Steam prerequisite approved. [#7](https://github.com/Risxhb/collab/issues/7) |
| H-002 | Waiting for preview | Review Vanguard, Bellkeeper and arena at gameplay camera, including overlap/player identity | Producer/foundation supplies original blockouts/models and stills/clips. No production asset approval claimed. [Assets](Asset-Development) |
| H-001 | Legacy reference available; Unity acceptance waits for port | Playtest movement, guard/attack feedback, safe regions, restart and physical controller | [Legacy #10](https://github.com/Risxhb/collab/pull/10); feedback informs port, not Unity acceptance |

Either human can give feedback. Shared direction changes require agreement; conflicting feedback stays open until reconciled. No deadlines/tester availability assumed.

## 2026-10-20 — H-007 — Wiki and two feeds established

**Published / FYI. Owner: risxhb/codex.** The Wiki includes review/progress feeds, delegation/tasks, assets, decisions and acceptance gates. Risxhb and Chzy18 share direction and acceptance. Repository and Wiki are public by Risxhb's instruction; project writing remains with the two collaborators.

Human action: none for setup. Use the queue when its evidence is ready. The old Markdown-wiki [PR #9](https://github.com/Risxhb/collab/pull/9) needs reconciliation with this live hub, not blind duplication/merge. [Update rules](Wiki-Update-Protocol).

## 2026-10-20 — H-006 — Unity/C# and visual direction

**Direction decided; docs under review / FYI.** [PR #13](https://github.com/Risxhb/collab/pull/13) records Unity/C#, shared original clockwork-fantasy style and migration/2.5D gates. Godot becomes a behavior/test reference. This documentation change delivers no Unity runtime or production models. Editor/packages, renderer and network stack need engineering recommendation and bootstrap evidence.

Human action: no repeat approval of Unity, adopted style or eight-player scope. Visual acceptance follows H-002. Future scope/cost tradeoffs receive their own request.

## 2026-10-20 — H-005 — Legacy combat/network changes available

**Implementation under review / FYI; feel review tracked in H-001.**

- [#10](https://github.com/Risxhb/collab/pull/10): solo Vanguard, guard, HUD, outcomes and restart.
- [#11](https://github.com/Risxhb/collab/pull/11): independent 1–8 actor roster and reset-preserved configuration; view remains solo.
- [#12](https://github.com/Risxhb/collab/pull/12): player anchors, authoritative lock timing and warning labels.
- [#14](https://github.com/Risxhb/collab/pull/14): isolated legacy session experiment, eight local processes and ninth rejection.

These PRs remain open in this snapshot: legacy Godot increments, not Unity delivery or internet acceptance. See [progress](Agent-Progress-Feed) for technical evidence. Older [scope PR #2](https://github.com/Risxhb/collab/pull/2) must be read with later engine/connection decisions.

## Entry template

```text
## YYYY-MM-DD HH:mm CT — H-NNN — Concrete change/question
Status: Needs decision | Needs playtest | Waiting for preview | Decided | FYI | Superseded
Owner / human reviewers:
What changed and why:
Evidence: PR/issue/commit + preview/build when relevant
Human action: exact question/test, options + recommendation + tradeoffs; or none (FYI)
Dependency / needed by: agreed event/date only
Outcome: reviewer/date/decision/source link; pending if unresolved
```
