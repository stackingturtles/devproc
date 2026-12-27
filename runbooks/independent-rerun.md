# Independent rerun profile

Use `independent-rerun-v1` only when the operator's project policy selects it
and the parent names it in the assignment. It suits projects that require the
reviewer to execute the gates personally. Every gate in [process.md](../process.md)
still applies, including the [review loop](../process.md#review-loop) and its
round limit. This runbook lists what replaces
[shared verification](shared-verification.md). Leave out what the project
[skips](../process.md#skipped-stages) and record it as `skipped`.

## Coding and remediation

After simplification the coder runs `make test`, `make lint`,
`make static-analysis` and `make format-check`, fixes failures and reruns the
affected gates on the candidate it hands off. The coder exercises the
verification skill's real build, install and user-facing journeys before
handoff. After a fix batch the coder runs the focused tests and the same four
gates, then reports the new candidate identity.

## Reviewing

One fresh reviewer produces all six Stage 5 outcomes in order on the exact
candidate and runs the commands itself. It still never mutates source.

1. **Code.** Apply [pr-code-review](../skills/pr-code-review/SKILL.md) to the
   fixed scope. Inspect and execute the coder's red and green evidence and the
   required gates. Keep the ledger in the approved external location; missing
   permission blocks it.
2. **Acceptance.** Apply [ac-review](../skills/ac-review/SKILL.md) to every
   in-scope criterion with a fresh run of the mapped tests on this candidate.
3. **CRAP.** Run `make quality-crap` under the [measurement runbook](CRAP-runbook.md)
   and inspect the inventory, mappings, provenance and test results. This run
   is also the reviewer's full test gate.
4. **Skill relevance.** Compare the verification skill and feature map with
   the requirements, entry points and intended environments.
5. **Journeys.** Execute the skill's real applicable journeys in the parent's
   assigned serial live-driver slot.
6. **Audit.** Run `make dependency-audit` over the full configured scope on
   the final candidate.

After a fix batch the parent resumes the same reviewer. It closes its own
findings and reruns only the gates the change invalidates, using the
[invalidation rules](shared-verification.md#reuse-retry-and-visibility). All
six results must apply to the same final candidate.
