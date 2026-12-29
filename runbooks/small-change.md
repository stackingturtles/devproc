# Small-change lane

Use for a bug fix or minor enhancement that meets the
[eligibility and gates](../process.md#small-change-lane). The parent runs
these steps in order. Give each leaf assignment this runbook, that process
section, the [review loop](../process.md#review-loop) and the accepted change
brief verbatim. Leave out what the project [skips](../process.md#skipped-stages).

## 1. Agree the change brief (parent)

1. Check every eligibility condition and the target's Setup readiness: a
   current `AGENTS.md`, the standard Make targets and a project verification
   skill. A miss sends the work to the full stages.
2. Draft the change brief from the request, any ticket and observable facts.
   Send RESEARCHER a bounded question when the cause or current behaviour is
   unknown.

   ```text
   <Title> · revision <n>
   What / Why / How: at most 150 words in total, with significant exclusions.
   Acceptance criteria: numbered, one observable outcome each, assertable by
     an automated test. For a defect, state the failing and the corrected
     behaviour.
   Assumptions: up to three, highest impact first, each with its consequence.
   ```
3. Present the brief, propose this lane and offer **Accept and continue** or
   **Request revisions**. Revise and re-present with a new revision number on
   feedback.

Done when the user has explicitly accepted a named revision. Silence,
acknowledgments and answers to questions are not acceptance.

## 2. Code (one coder)

The coder reads the target `AGENTS.md` and the change brief, then:

1. For a defect, writes the requirements-based failing test first and keeps
   the red result.
2. Implements the change with a meaningful automated test for every criterion.
3. Runs the focused tests, applies [code-simplifier](../skills/code-simplifier/SKILL.md)
   to the changed code and reruns them.
4. Applies `make format` and passes `make lint`, `make static-analysis` and
   `make format-check` before every commit and before handoff.
5. Updates the verification skill's feature map only where a mapped journey
   or entry point changed.

Done when the coder returns the exact changes, a criterion-to-test mapping,
the focused and static-gate results, and whether a dependency manifest,
lockfile, skill or feature map changed. A coder who finds the work outgrowing
the lane stops and returns that finding instead.

## 3. Verify (one owner, frozen candidate)

Run the [before-review checks](shared-verification.md#before-review) once,
bounded as follows:

- Lint, static analysis, format check and build.
- The complete suite once with coverage. Enforce strict unrounded CRAP `<30`
  on every eligible function the diff adds or modifies; report other scores
  without gating on them.
- The real journeys mapped to the changed behaviour.
- `make dependency-audit` only when a dependency manifest or lockfile changed.

Done when each check has a recorded command, exit and result for the frozen
candidate, or is recorded `not-required` with its reason.

## 4. Review (one fresh read-only reviewer)

One assignment applies [pr-code-review](../skills/pr-code-review/SKILL.md)
and [ac-review](../skills/ac-review/SKILL.md) in a single pass over the
candidate diff, the change brief's criteria and the owner's evidence. Add
skill relevance only when the skill or feature map changed.

Done when the reviewer returns one decision per assigned check and every
finding in the same reply, classed blocking or minor.

## 5. Close (parent)

Run the [review loop](../process.md#review-loop) on any findings: one batch
to the same coder, one evidence refresh, closure by the same reviewer, and a
user decision after two fix rounds.

Done when every required check is current and green for the same final
candidate. Report each as `passed`, `failed`, `blocked` or `not-required`,
then stop: completion implies no commit, push or deployment.
