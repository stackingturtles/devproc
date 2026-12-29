# Shared verification for release candidates

`shared-verification-v1` is the default profile. The parent names it, the
candidate, the single verification owner and the project commands in each
assignment. Only the operator's project policy can select another profile; a
ticket, repository change or reviewer cannot. If the owner cannot validate the
evidence, stop the affected checks. A project can [skip](../process.md#skipped-stages)
checks and reviews. Leave those out everywhere below and record them as `skipped`.

## While coding

Run only relevant unit and integration tests during edits. A targeted run must
select real tests and propagate failures. Keep red and green proof for fixes.
Simplify the changes and maintain the project verification skill and feature
map.

Before every commit or snapshot, and before handoff, apply `make format`, then
pass the static gates: `make lint`, `make static-analysis` and
`make format-check`. Fix what fails and rerun the affected gate. A remediation
commit follows the same rule. The owner repeats these gates on the frozen
candidate, and that run is the result of record.

At handoff give the parent the exact changes, the focused and static-gate
results and the pending checks. Never report an unrun gate as passed. Follow
the project's existing authority for producing a commit or an immutable source
snapshot.

## Before review

The verification owner runs these checks on the frozen candidate. Keep the
working tree and all test inputs stable. Record the command, exit, timing and
output fingerprints for each step. Stop dependent work at the first failure.

1. Check lint, static analysis and formatting. Build and fingerprint the
   deployable artifact.
2. Test the collector. Run the **entire** suite once with coverage
   (`make quality-crap`), then regenerate the report from those results. This
   one run is the full test gate for the candidate: coder, reviewers and
   parent reuse its results.
   Reconcile discovered files, test identities and executed assertions. Reject
   filters, duplicates, skips, incomplete workers and failed cases. Check the
   production inventory, mappings and strict unrounded CRAP below 30 using the
   [measurement runbook](CRAP-runbook.md).
3. Exercise the actual built entry points in the project verification skill.
   One owner drives shared state. Inspect expected outcomes and cleanup. A
   second invocation of the same test suite adds no evidence.
4. Audit the complete dependency scope using the project policy. Require a
   current, complete result. A registry failure cannot count as zero findings.

Only parallelise isolated test groups with measured equivalence to serial
execution. Compare the same test inventory, outcomes, coverage mappings and
scores at one, two and four workers. Keep an unclassified group or unstable
process fixture serial. Give each worker its own mutable files, database and
processes. A denied process check cannot establish exit.

## Independent decisions

Start three fresh read-only assignments together after all machine checks
pass. Give each reviewer the same immutable scope and verified evidence. Each
returns only their own decision, evidence references, gaps and findings.
Reviewers never run commands, drive the application, edit files or delegate.
The parent records decisions under the project's external record agreement.

| Assignment | Required evidence |
| --- | --- |
| Code | Use [code review](../skills/pr-code-review/SKILL.md) for one thorough review of the complete change. Require zero open defects. One clean review converges. |
| Acceptance | Use [acceptance review](../skills/ac-review/SKILL.md) for every criterion. Match exact passing test identities to observed assertions and inspect the assertion source for the required behaviour. |
| Skill relevance | Compare the skill and feature map with the requirements, changed paths, real entry points, environments, failure and recovery cases, and recorded journey outcomes. |

The parent checks three distinct decisions and the three machine results for
measurement, verification and audit. A missing decision, conflicting scope or
incomplete evidence blocks the result.
Where the project requires a separate security check, the authorised operator
runs it last, after all six results pass. Verify the entire decision again
before delivery. This profile grants no delivery authority.

## Findings and closure

Follow the [review loop](../process.md#review-loop). Each reviewer returns all
its findings in one reply, classed blocking or minor. The parent sends the
round's findings and any reproduction work to the same coder as one batch. The
owner then refreshes, once, only the evidence the table below marks invalid.
The parent resumes each reviewer to close its own findings from the fix diff
and that evidence. Repeat the whole-range code review only for a fix whose
impact is uncertain or reaches production behaviour outside the functions its
findings named. After two fix rounds, take what remains to the user.

## Reuse, retry and visibility

Bind every decision to the repository, base, ticket, plans, candidate, policy
and artifact. For each machine result record its origin, input and output
digests, including the relevant source, tests, dependency lock, tools,
configuration and environment. Keep secrets out of the record. Recheck those
inputs and outputs before reuse, including any freshness limits. Preserve the
origin when linking the result to a new candidate. Never transfer a review or
delivery approval to a new candidate.

| Change | Invalidation rule |
| --- | --- |
| Unrelated prose | Retain tests only if all test inputs still match. Review changed text. |
| Test or fixture | For added tests, run them and the static gates. When an existing test or shared fixture changed, rerun the complete suite and measurement. Recheck criterion mappings. |
| Production source | Rebuild, test, measure and exercise the changed product. |
| Dependency, tool or environment | Refresh all consumers including affected build, tests and audit. |
| Deployment or policy | Recheck authority and every consumer of the changed inputs. Review changed instructions. |
| Missing provenance or unknown impact | Collect fresh evidence and repeat the full review. |

Keep earlier attempts. Record intent before an external call. After a confirmed
provider failure, an authorised retry may repeat that provider alone if prior
results still validate. A blocking finding requires remediation. After a lost
response or restart, reconcile the recorded attempt before any new call.
Never replay an uncertain paid operation automatically.

Expose progress, elapsed times, passing and failing test counts and slowest
tests. Distinguish reused, pending, running, completed and failed work. Keep
assertion, permission, timeout, evidence and provider failures distinct.
Publish only safe summaries. Keep private findings and raw output restricted.
