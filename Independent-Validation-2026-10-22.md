# Independent fix re-review and combined-menu validation — October 22, 2026

**By risxhb/codex, operator Risxhb.** Current evidence supersedes the old unresolved-four-defects and incomplete-menu-soak status; older entries retain their original revision/runtime scope. This is independent validation from Risxhb's side, not Chzy18's pending consumer or visual approval.

## Completed

- [#42 re-review](https://github.com/Risxhb/collab/pull/42#pullrequestreview-5612910670): four original findings addressed; all four inline threads resolved. Actual Windows package at merged head `4a749fd`: **139 passed / 0 failed / zero logged errors**. All 203 installed package files match the recorded SHA-256 manifest. Source fixes persist in current Run `1aa5aa7`.
- Fresh isolated combined source `2b7c342` = menu `957dd26` + Run `1aa5aa7`, pinned Unity **6000.6.6f1 / URP 17.6.0**. Final Windows build **Succeeded, 0 errors / 2 warnings**. Verified Sylvara asset pack; shared checkout and existing local edits preserved.
- Additional opt-in independent diagnostic in the disposable clone: **4/4, exit 0**. It reruns the original reproduction setups with corrected expectations; no production Run source changes.
- Full rendered menu suite: **47 passed / 0 failed / zero runtime errors, exit 0**. Five full 36-second choreography loops; independent motion/planted casts/effect playback; stable actor/effect/material counts; keyboard/gamepad/mouse, music/settings, three display sizes; guarded duplicate Start; current run selection, fresh Arcanist and clean return with one menu/music source. [#66 follow-up review](https://github.com/Risxhb/collab/pull/66#pullrequestreview-5612977593).
- Current combined Run suite: **223 passed / 0 failed / zero logged errors, exit 0**.
- [#48 supplemental integration review](https://github.com/Risxhb/collab/pull/48#pullrequestreview-5612776403) and [scoped next-task proposal in #6](https://github.com/Risxhb/collab/issues/6#issuecomment-6338601539). Existing contract helper suite rerun: **32 passed**, helper semantics only.

## Four-fix evidence

| Original finding | Reviewed correction and measured result |
| --- | --- |
| Projectile lethal-hit invalidation | Remove before reentrant dispatch; snapshot plus clear generation cancels remaining batch. Normal Resonant Note kill: no exception, zero hazards/projectiles left in that tick. |
| Dash overshoot | Activation is first of 12 steps. Runtime: **3.000 m / 12 ticks**; independent probe after an extra step stays **3.0000 m**, stamina **70**. |
| Echo beyond cap | Multiply only on actual strength increase. Full sequence **20 → 30 → 45 → 45**; independent seeded strength-2 echo **20 → 20 → 20**. |
| Stale input buffer | All three kits use absolute world-tick expiry and ResetAll clears it. Runtime Chimesinger buffer dropped through **15 stunned ticks**, charges **2 → 2**; independent probe action after recovery **None**. |

Fix commits: `341b5e4`, `8790630`, `9fc959d`, `01a0b69`; authored tick regressions `efbed4a`. Runtime regression coverage of stun is Chimesinger-specific. All-class stun/dash/expiry-boundary fixtures remain useful before U3 binding. No unfixed-code negative control was newly built.

## #48 adoption findings and next foundation increment

Reconcile the proposal before binding:
- Versioned per-map circular/square bounds rather than global 11.5 m circle. Current test bound is ±12.5 square; area radii 13.9/13.7/13.5/13.0 m. Runtime and escape validator need the same data.
- Explicit Easy/Medium/Hard identity/rules version captured at start and preserved on retry, distinct from party scaling.
- Typed soak/tether participants, share distribution/empty-soak outcome, break/target-loss lifecycle, solo fallback and checkpoint fixtures. The capability flag alone is insufficient; unsupported group mechanics remain gated.
- Reconcile one-transition-per-burst current content rule with the proposal's queued crossed phases.
- #70 references a four-player study cap, while published current rules still say 1–8. No capacity reduction inferred. `gpt/08-design-rules.md` is absent in this clone; published `docs/content-rules` and fresh wiki supplied the available current rules.

**Proposed P1:** effective combat ledger/frozen encounter timing before fuller meter/recap UI. Reconcile docs and agree adapter seam first; then scene-independent ledger covering overkill/effective HP loss, mitigation/absorption/overheal, per-target fatal provenance, attempt/event dedup, frozen combat-time DPS and bounded history/reset/replay. No runtime adapter edits before agreement with existing Run/UI owners. Chzy18's independent #48 review is still required.

## Menu build and shader investigation

Fresh-clone direct `MenuBuild.BuildWindows` fails when the ignored Brass Foundry run scene is absent. Generating run scenes with `RunBuild.BuildScene`, then building through `MenuBuild.BuildWindows`, succeeds. Make this prerequisite explicit or coordinate a combined build entry point. Generation/build effects were confined to the disposable clone.

The cold-cache build was interrupted, retained and restarted with the same-editor shader cache; final success is from that warmed-cache build. Reviewed source did not change. Two build warnings include the existing ShatteredVoidSky `pow` diagnostic.

The player still logs GaussianDepthOfField (twice), BokehDepthOfField and PaniniProjection unsupported/stripped warnings. In pinned URP, `PostProcessUtils.LoadShader` emits this for `!shader.isSupported` and returns null for the named pass; the build stripper removes those shaders when their VolumeFeatures are absent. Project settings enable unused post-processing stripping. This is consistent with unused-pass stripping, but the message alone does not distinguish stripping from device support failure. The DX12 menu renders and the suite passes.

**Next:** rendering owner audits runtime-created volumes, and includes resources/variants only for effects actually required; a controlled no-stripping comparison can distinguish the cause if needed. No warning suppression or rendering/package changes applied. Default MotionBlur intensity zero and sample profile inactive do not diagnose the separately reported movement blur.

## Art and comprehensive UI follow-up

[Existing-owner coordination in #70](https://github.com/Risxhb/collab/issues/70#issuecomment-6338903752) preserves ownership; no competing assignment or new agent launched. Requested confirmation of the active Claude/UI owner, branch and file boundaries before implementation.

Proposed pass: all classes' HUD/tooltips at 1280×720, 1600×900 and ultrawide; edge handling and truthful cooldown/charge/eligibility; meter target/player/history views after accounting agreement; correct fatal/attempt recap; captured movement blur; measured melee/ranged hit boundaries; all-map wall/corner/body collision. Current reporting still includes overkill and continuing-tick DPS; do the ledger before expanding those views.

The exact **27 generated miniboss views remain unpublished on Chzy18's machine**. They cannot be reviewed from a local path on another computer. Their owner's reported status remains **0/9 human-approved, 0/9 Meshy**. Review where that exact package is accessible or arrange approved access. Older concept sheets do not substitute for these drafts; publication/human acceptance is not inferred.

## Evidence

Sanitized reports:
- [Merged #42 runtime report](https://raw.githubusercontent.com/wiki/Risxhb/collab/evidence/review-20261022/merged42-autotest.txt)
- [Independent four-fix diagnostic](https://raw.githubusercontent.com/wiki/Risxhb/collab/evidence/review-20261022/independent-probe.txt)
- [Five-loop menu report](https://raw.githubusercontent.com/wiki/Risxhb/collab/evidence/review-20261022/menu-test-report.txt)
- [Combined runtime report](https://raw.githubusercontent.com/wiki/Risxhb/collab/evidence/review-20261022/combined-autotest.txt)

![Menu after five loops](https://raw.githubusercontent.com/wiki/Risxhb/collab/evidence/review-20261022/after-five-loops.png)

![Settings](https://raw.githubusercontent.com/wiki/Risxhb/collab/evidence/review-20261022/settings.png)

Full local raw logs/scripts/screenshots remain under `E:/Collab/build-evidence/review-20261022`. Raw editor logs are not published because they contain machine/licensing identifiers. Captures were inspected; no human feel/visual acceptance, exhaustive fairness, co-op, performance, Editor Play Mode zero-error validation or U3 restoration/adoption is claimed. Networking #7 stays held. No production source/assets/packages pushed and no remote PR merge.

**Next:** Chzy18 consumer/visual review, agreed UI/ledger seam, accessible art review and human retest. **Blocked:** exact art access; existing-owner agreement for UI implementation. Discord delivery status will be reported separately; no delivery/read acknowledgment inferred.
