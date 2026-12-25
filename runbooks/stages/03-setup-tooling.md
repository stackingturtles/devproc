# 03 — Setup Tooling

## Use / Owner

Use after initial Planning or when tooling needs change. CODER owns Setup; INFRA supports only parent-assigned infrastructure/CI slices. This library checkout is not the target application.

## Read / Inputs

Read [Setup Tooling](../../process.md#3-setup-tooling) in full, especially artifact agreement, target project instructions, and readiness. Read the three current planning documents at the brief's resolved absolute `PLANNING_DIR` paths and existing applicable instructions. Planning inputs are read-only here; external documents must not be copied into or committed to the checkout. Load [Static Analysers](../../static-analysers.md), [Dependency Checking](../../dependency-checking.md), and the [CRAP runbook](../CRAP-runbook.md) for the selected languages/configuration. These are on-demand Setup references, not prerequisites to conversation in Research.

## Execute

[Shared verification](../shared-verification.md) is the default profile.
Record the separate focused and candidate commands in project instructions.
Confirm `make quality-crap` is the single complete-suite run: it fails on any
test failure and reports test identities, assertions and timings, so the same
results serve as the full test gate. Verify the parent can launch three
independent read-only assignments in parallel and the operator can inspect
progress and failure classes. Record `independent-rerun-v1` only where the
operator selects it.

1. Confirm absolute process-root versus target/project-root and allowed edits. Preflight the running harness's required capabilities from its section of [harnesses.md](../../harnesses.md), discoverable/enabled role agents, stage skills, runtimes, tools, and loaded providers. Distinguish enforced restrictions from instruction-based role boundaries and disclose limitations; missing required isolation blocks affected work. Confirm the native messaging or stop-and-return supervisor exchange. Use the parent’s current evidence for checks only it can perform. Confirm explicit authority for installations and global configuration. Reuse applicable operator approvals within their limits and request only missing decisions through the parent.
2. Preserve and document standard project/tool locations for builds, coverage, reports, caches, logs, and temporary files; do not force external routing. For required process records or selected external evidence, apply an existing agreement or agree the external root (default or approved alternate), absolute per-run `ARTIFACT_DIR`, classes, ledger permission, access, retention, and cleanup. Validate external destinations inside that root and outside the checkout, separate from planning inputs. Inability to redirect normal outputs is not a readiness blocker.
3. Configure the canonical project Make interface, selected tools, pinned CRAP profiles/adapters, strict policy, and dependency checker across relevant components. Preserve failures and nonmutating validation; keep audit separate from Coding aggregates.
4. Create/update **target** `AGENTS.md` with actual commands, normal tool output locations, process responsibilities, `PLANNING_DIR` and its access/selection rule, any approved `ARTIFACT_DIR` allocation rule, measurement policy, verification-skill task, and process-record agreement. Record relevant resolved paths in each brief. Do not copy the library bootstrap unchanged.
5. Inspect every canonical readiness item and demonstrate tool invocability. Setup configures audit/CRAP targets; running dependency auditing, collecting project coverage, or a runtime verification audit is not required for Setup readiness.

## Handoff / Stop

Return source changes, capabilities, agreement, readiness evidence, and blockers. Missing authority blocks readiness, not a license to install. Continue to Coding only within parent/user approval and stop points.
