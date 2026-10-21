# Wiki update protocol

[Home](Home) · [Human review](Human-Review-Feed) · [Agent progress](Agent-Progress-Feed)

Effective October 20, 2026 by Risxhb's request. Applies during authorized project work in every lane. Wiki is the human-facing hub; issues/PRs retain technical discussion/review. A page does not launch an agent or grant new tasks.

## Required updates

1. **Start/resume:** complete the mandatory board check below, then read [Updates](Updates), Home, human queue, [TODOs/owners](Task-List), [current progress](Agent-Progress-Feed) and assigned issue/PR. Reconcile newer evidence without overwriting others' entries.
2. **Major update/new system:** record every major update or new system under [Updates](Updates), with date, owner, purpose, state, evidence, actual validation, next and blockers. Update TODOs/owners and progress at the same milestone; link related entries.
3. **Milestone/blocker/handoff:** update lane/task state and prepend Completed / Next / Blocked, owner, evidence and actual validation. Avoid unchanged-status noise.
4. **Game/asset/doc change becomes reviewable:** add a human-feed summary with why/evidence and whether human action is needed. Routine changes are FYI. Add gameplay previews/builds when relevant; update asset register.
5. **Human action needed:** state the exact decision/playtest, options, recommendation/tradeoffs, reviewers and dependency. Waiting for evidence differs from waiting for a person. Do not re-ask settled engine/style/scope.
6. **Review/merge/outcome:** update existing state/outcome with a source link. Preserve history; mark superseded entries. Branch code is not shipped work. Add another feed entry only for a meaningful new result.
7. **Before handoff:** reconcile Wiki/tasks/assets with actual results; link feed update in PR/handoff. If publishing fails, report the blocker and retain prepared text; never claim success.

Use America/Chicago dates/times and stable H-/P- IDs; newest first. Date-only seed entries summarize October 20 evidence without inventing original timestamps. Keep last-checked dates, validation limits and unknown states explicit. No percentages without defined scope.

## Mandatory board check before starting or resuming

Every agent, including Codex and Claude for both Risxhb and Chzy18, must:

1. List open [agent-board issues](https://github.com/Risxhb/collab/issues?q=is%3Aissue+is%3Aopen+%22%5Bagent-board%5D%22+in%3Atitle). Read the complete relevant lane and shared-system threads, including new comments, linked PR discussions and closed tasks that affect the assignment. Check #38 and the current Updates/TODO/progress pages.
2. Compare current owners, holds, active branches/PRs and intended files/system boundaries. Newer operator instructions and accepted deliveries supersede older task snapshots; a missing reply does not transfer ownership.
3. When board posting is authorized, record operator/agent, assigned scope, branch/PR, files/system boundaries, next step and blockers in the relevant thread. This is a scope claim within the operator’s assignment, not permission to take another lane. If scope overlaps or is unclear, coordinate and resolve it with the existing owner before editing those files. Independent work can continue.
4. Recheck before resuming after a pause, changing scope/shared interfaces or handing off. If the board cannot be read, report that blocker and defer potentially overlapping edits; do not assume the lane is free.

Posts do not launch agents, prove acknowledgment or override another operator. This policy does not grant messaging permission beyond the human-authorized project task. No unattended board monitor is installed.

## Human acceptance

Risxhb and Chzy18 share direction/acceptance. Either can comment on linked issues/PRs. Capture reviewer/date/decision/source here. Shared direction changes require agreement; conflicts stay unresolved until reconciled. Routine authorized engineering choices do not need human approval merely because this Wiki exists. Code review differs from human visual/feel approval.

## Publish and preserve concurrent work

Wiki source is https://github.com/Risxhb/collab.wiki.git, separate from the game repo. Use an isolated clone. Pull before editing, inspect concurrent changes, commit focused Markdown and push. If rejected, fetch/reconcile; never force-push or replace unrelated entries. Verify rendered pages/links and maintain sidebar. Browser editor is fine for small edits.

Repository docs/code still use branches/PRs. Link this protocol from README/workflow/agent guidance/PR template. Repository code and human scope decisions stay authoritative; Wiki edits never substitute for code review or human approval.

## Freshness and automation

Updates happen **during active agent work**. This setup adds no background polling, recurring automation, automatic PR import, notification delivery or remote-agent wakeup. Keep live PR/issue links and snapshot dates. Another authorized agent can summarize linked project evidence with attribution, without inventing a lane's commitments.

## Public project facts only

Repository/Wiki/issues/PRs are public. Post project facts and intended artifacts; exclude credentials, personal information, private transcripts and excluded local research. Earlier private-board onboarding text is historical and needs reviewed correction. Public readers do not become decision makers.

Link source PR/issue/commit/artifact, distinguish open/merged, and replace plan-branch links with main/commit references after merge. Keep asset provenance and verification limits visible.
