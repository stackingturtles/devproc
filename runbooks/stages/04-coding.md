# 04 — Coding

## Use / Owner

Use for bounded approved stories and source remediation. CODER owns implementation, tests, PoCs, fixes, and verification-skill source. The parent owns decisions and routes independent review.

## Read / Inputs

Read [Coding](../../process.md#4-coding) in full, target `AGENTS.md`, and current specification, stories, and build plan. Load [code-simplifier](../../skills/code-simplifier/SKILL.md); load [create-verification-skill](../../skills/create-verification-skill/SKILL.md) if none exists, otherwise [maintain-verification-skill](../../skills/maintain-verification-skill/SKILL.md), including required references before use. Confirm Setup readiness and normal project/tool output conventions; external evidence routing is needed only when selected.

## Execute

Follow [the shared handoff](../shared-verification.md#while-coding), the
default profile. The assigned owner runs full validation and the real journeys
once on the frozen candidate. When the assignment names `independent-rerun-v1`,
the [independent rerun runbook](../independent-rerun.md) replaces the gate
split in steps 3 and 4. For a small change, the accepted change brief replaces
the planning documents in step 1; follow the [small-change runbook](../small-change.md).
For a [short plan](../../process.md#short-plan), `specification.md` alone
replaces them.

1. Identify allowed stories, edits, candidate, and build order using the brief's resolved absolute `PLANNING_DIR` document paths as read-only inputs. Do not copy external planning documents into or commit them to the checkout. Preserve unrelated work. Conflicts or necessary scope changes return through the parent to specification-led Planning; wait for affected documents to align.
2. Implement each acceptance criterion with at least one meaningful automated test asserting its required behavior; run the focused tests and resolve failures. Execution without behavioral assertions does not count. For proven remediation defects preserve requirements-based red-before-green proof; do not fabricate red for missing tests of already-correct behavior.
3. Apply `code-simplifier` to changed code without unrelated cleanup, then rerun the focused unit and integration tests. Before every commit and before handoff, apply `make format` and pass `make lint`, `make static-analysis` and `make format-check` as the [coding handoff](../shared-verification.md#while-coding) requires. List the build, the complete suite and the owner's repeat of the static gates as pending for the verification owner. Dependency auditing is Reviewing's separate check.
4. Create or maintain the target project's verification skill, feature map, and owned harness from approved requirements, not merely existing behavior. Resolve multiple candidates through the parent. Give the owner an independently runnable journey for the real build/install/user-facing paths; record coverage limits honestly.
5. For remediation, fix the round's whole batch of findings in one assignment under the [review loop](../../process.md#review-loop). Report what each fix changed so the owner can refresh the invalidated evidence.

## Handoff / Stop

Return changed files, AC/test mapping, commands/results, candidate identity, skill coverage, and machine evidence paths in conversation. Missing prerequisites and blocked checks are not passes. Stop at the approved boundary; no deployment or extra reports are implied.
