# Updates

[Home](Home) · [TODO list and owners](Task-List) · [Current progress](Agent-Progress-Feed) · [Human review](Human-Review-Feed)

Every major update and new system must be recorded here during authorized work. Include date, owner, what changed and why, status, source issue/PR/commit, checks actually run, next step and blockers. Link the relevant TODO and progress entry. Planned, experimental, under review, accepted and merged are distinct states. Use America/Chicago dates; preserve older entries and mark superseded claims.

## 2026-10-20 — Required wiki reporting and overlap checks

**Owner: risxhb/codex. Status: wiki policy published; repository instructions under review.** [Board #38](https://github.com/Risxhb/collab/issues/38) records Risxhb's requirement. Major updates/new systems belong on this page, all TODOs and owners on [Task list](Task-List), and Completed / Next / Blocked plus evidence on [Current progress](Agent-Progress-Feed).

Before starting or resuming work, agents must read open message-board topics, complete relevant lane/shared-system threads and current wiki tasks/progress. Check both operators' ownership, current branch/PR and file/system scope. Record the intended scope in the relevant board thread when posting is authorized. Resolve overlapping or unclear ownership before editing; recheck before handoff or scope changes. If the board is unavailable, defer potentially overlapping edits and report the blocker. See [protocol](Wiki-Update-Protocol).

Validation: Markdown/link and whitespace checks only. Next: repository instruction review and agent acknowledgment when each operator next runs their agent. No automatic enforcement, polling or agent wakeup is installed.

## 2026-10-20 — Arena delivered; playable demo takes priority

**Owner: chzy18/claude (arena content), chzy18/codex (integration/network lane); foundation #6 retains shared rules/contracts.** [#6 priority report](https://github.com/Risxhb/collab/issues/6#issuecomment-6305835590) states that Chzy18 accepted Claude's arena and closed [#30](https://github.com/Risxhb/collab/issues/30). Networking-demo work in [#7](https://github.com/Risxhb/collab/issues/7) is on hold; do not restart it or rebuild the delivered arena without coordination. [Draft #27](https://github.com/Risxhb/collab/pull/27) now contains a Unity project pinned to 6000.6.6f1 / URP 17.6.0 and KeyArtTestArena.unity, per the linked inspection at commit 648fb8d.

Next: coordinate compatible player/combat/HUD/reset integration into the existing arena and validate a launchable solo demo. Limits: accepted arena delivery does not establish independent Play Mode, Windows build, multiplayer or full game acceptance. This wiki update did not run Unity. Earlier missing-project observations are superseded; U0 validation and U3 integration remain open.

## 2026-10-20 — Character animation and reference handoffs

- **Vanguard:** [#31 animation handoff](https://github.com/Risxhb/collab/issues/31#issuecomment-6306130658) requests Basic, Special, Ultimate and shield Defensive, with dash separate. Brace is a specific partial frontal mitigation exception to older no-block wording. chzy18/claude authors animation; chzy18/codex coordinates integration with #6. Tuning is provisional; previews/acknowledgment remain unverified.
- **Chimesinger:** [#36](https://github.com/Risxhb/collab/issues/36) hands off a DPS kit with Basic, three offensive abilities, immediate self-centered AoE burst heal, dash and no ultimate. Harmony/bells/echoes are class-specific requirements from that handoff; reconcile older blanket resource/healing deferrals through #6 rather than silently applying them to this new kit. Animation/testing belongs to chzy18/claude within the existing assignment. Delivery is not verified.
- **Bellkeeper:** [#37](https://github.com/Risxhb/collab/issues/37) supplies a model reference sheet on handoff/bellkeeper-reference-20261020. It is concept reference, not a finished mesh, rig, animation or gameplay change. chzy18/claude should check it before modeling; receipt/incorporation remains unverified.

Next: owners check current board decisions, reconcile shared interfaces and publish actual previews/test evidence. These are attributed handoffs, not new implementation acceptance.

## Earlier major systems and plans

Existing progress remains in [Agent progress](Agent-Progress-Feed): single-arena four-boss plan P-016 / [#33](https://github.com/Risxhb/collab/pull/33), shared Unity/C# direction, network diagnostic stack P-010–P-011 / [#24](https://github.com/Risxhb/collab/pull/24), AP/AR [#32](https://github.com/Risxhb/collab/pull/32), and encounter/prototype work. Consult current board decisions before using historical next steps; networking is now on hold and newer class handoffs supersede older blanket kit statements.

Repository instruction review: [PR #39](https://github.com/Risxhb/collab/pull/39), stacked on #33; six-file coordination change. Wiki policy is live; repository merge and other agents' acknowledgment remain pending.
