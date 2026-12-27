# 05 — Reviewing

## Use / Owner

Use for explicitly bounded checks or full Stage 5. The verification owner runs the machine checks; independent REVIEWERs decide; CODER owns all source/PoC/test/fix mutations. A bounded result is not whole-stage signoff.

## Read / Inputs

Read [Reviewing](../../process.md#5-reviewing) in full, [shared verification](../shared-verification.md), target instructions and planning documents, exact candidate/base/range plus included working-tree changes, artifact/ledger permission, and required gates. Load references at their check: [pr-code-review](../../skills/pr-code-review/SKILL.md), [ac-review](../../skills/ac-review/SKILL.md), [CRAP runbook](../CRAP-runbook.md), and the supplied target verification skill/feature map. Load [dependency guidance](../../dependency-checking.md) when interpreting the configured audit.

## Execute

Leave out every check that the brief names as [skipped](../../process.md#skipped-stages).

1. **Owner: machine checks.** The assigned verification owner runs the [before-review checks](../shared-verification.md#before-review) once on the frozen candidate: static gates and build; the single complete suite with coverage, which is the full test gate and the strict unrounded CRAP `<30` measurement (exactly 30 blocks; no debt ratchet or silent exclusions); the real journeys in the serial live-driver slot; and `make dependency-audit`. Stop dependent work at the first failure and route it to CODER. Missing prerequisites block completion. Audit exceptions require user approval.
2. **Reviewers: three parallel read-only decisions.** After the machine checks pass, start three fresh assignments together. Each inspects only its scope and the owner's evidence: bounded `pr-code-review` with proven causality; `ac-review` with the brief's resolved absolute `PLANNING_DIR/user-stories.md` (for a [short plan](../../process.md#short-plan) without that file, the criteria in `specification.md`) for every in-scope criterion, including pre-existing behavior; or verification-skill relevance against requirements and intended environments. Planning inputs remain read-only; never copy external documents into or commit them to the checkout. Each reviewer returns every finding in one reply, classed blocking or minor.
3. **Parent: review loop.** Run the [review loop](../../process.md#review-loop): one batch to the same CODER, one evidence refresh by the owner, closure by the reviewer who raised each finding, and a user decision after two fix rounds. Route requirement amendments through the parent to PLANNER. Use the approved external ledger.

For a small change, follow the [small-change runbook](../small-change.md): one reviewer, one pass. When the assignment names `independent-rerun-v1`, the [independent rerun runbook](../independent-rerun.md) replaces steps 1 and 2.

## Handoff / Stop

Report actual per-step passed/failed/blocked results, commands, findings with their class, closure, and limitations. Mark unassigned checks not-run/out-of-scope. Report skipped checks as `skipped`. Full completion requires all six, except skipped ones, current and green for one final candidate; never infer deployment authority.
