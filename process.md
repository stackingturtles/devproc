# Development Process

> **Status: Working draft.** All six stages are described below. Reviewing defines six checks on the final candidate; deployment requires separate user authorization.

## Overview

The development process has six stages:

1. **Research** — explore a problem, capture concepts, and form opinions.
2. **Planning** — define a bounded specification of work and derive agent-ready delivery documents.
3. **Setup Tooling** — prepare the agent and project environment for the chosen product and technology.
4. **Coding** — implement the planned work.
5. **Reviewing** — review the implementation.
6. **Deployment** — deliver the software product or update to a runtime environment.

The process moves from open-ended exploration toward a deployed software product. It is not a single pass through six fixed gates. Research may continue for as long as it is useful, and Planning, Coding, and Reviewing repeat across successive iterations. Setup Tooling normally happens once, after the first planning iteration, and is revisited when the product's needs or technology change. Deployment delivers the resulting product or update; later iterations can lead to further deployments.

A runtime environment may be a server, a website's hosting environment, a desktop, or a laptop. Deployment is not limited to web applications or server-based products.

`process.md` defines stage responsibilities and required gates. Skills, tooling guides, and runbooks explain how to execute them; they must not silently move a gate to another stage or weaken its policy.

Before entering a stage, confirm that its required skills are available under their exact names. Planning requires `grill-with-docs` and `rate-userstories`; Coding requires `code-simplifier` and `create-verification-skill` or `maintain-verification-skill`; Reviewing requires `pr-code-review`, `ac-review`, and the project's verification skill. A harness may namespace these names (for example a plugin prefix); [harnesses.md](harnesses.md) records the accepted form for each supported harness. Resolve missing capabilities before relying on them. Local skill source lives under `skills/<skill-name>/SKILL.md`; explicitly load it or configure the agent's supported discovery mechanism rather than assuming this folder is automatically registered.

The process is harness-neutral. Agent-harness specifics (installation, delegation, the supervisor channel, interviews, tool names) live only in [harnesses.md](harnesses.md) and the generated role agents; this document and the runbooks must not depend on any one harness.

## Verification profiles

[Shared verification](runbooks/shared-verification.md), `shared-verification-v1`,
is the default profile and needs no project configuration. That runbook governs
execution order, ownership, evidence reuse and closure in Stages 4 and 5,
including remediation and the stage skills.

During edits the coder runs focused unit and integration tests, and passes
lint, static analysis and the format check before every commit. The parent
assigns one owner to the candidate checks. The owner runs the complete suite
once per candidate, with coverage: that single run is both the full test gate
and the CRAP measurement. The static gates, build, real journeys and dependency
audit must also pass before three independent read-only reviews begin in
parallel. Reviewers decide from the owner's evidence. The
[review loop](#review-loop) governs findings, closure and the round limit. The
parent combines the six results and runs any separate project security check
last. An unverified candidate cannot advance to delivery.

Where project policy requires the reviewer to execute the gates personally,
the operator may select `independent-rerun-v1` in that policy and the parent
brief; the [independent rerun runbook](runbooks/independent-rerun.md) lists
what it replaces. A ticket, repository change or reviewer cannot select a
profile. All other gates, planning rules and authority boundaries apply to
both profiles.

## Skipped stages

A target project can have a file `.devproc.yaml` in its top folder. It says
which stages and checks the process leaves out for that project:

```yaml
stages:
  setup:
    skip: false
  code-quality:
    skip: true
```

| Name | What it covers |
| --- | --- |
| `research`, `planning` | Stages 1 and 2 |
| `setup` | Stage 3 and with it the package install |
| `coding` | Stage 4 and with it lint, static analysis, the format check and the build, also where Reviewing runs them |
| `code-review` | Stage 5, Step 1 |
| `acceptance-check` | Step 2 |
| `code-quality` | Step 3 and with it the complete test run, because that is the same run |
| `testguide-check` | Step 4, the relevance of the verification skill |
| `real-use-check` | Step 5, the journeys |
| `dependency-check` | Step 6 |
| `security-check` | The project's separate security check |

Rules:

- The parent reads the file from the project's main branch before the first
  stage and keeps those settings until the increment ends. It names the skipped
  stages in every brief. A worker follows its brief.
- `skip: true` removes the stage or check from what this process requires, in
  every profile and lane. Do not run it or ask for it.
  `skip: false`, a missing name or a missing file leaves the process unchanged.
  Setup with `skip: false` still runs only when it is needed.
- An unknown name or an unreadable file stops the work until the user corrects
  the file. Never guess what was meant.
- Only the user changes the file. No worker, ticket or review does.
- Report a skipped stage or check as `skipped`, never as `passed`.
- With `planning` skipped, the request and its acceptance criteria are the
  planning input, and no specification is presented for acceptance. With
  `coding` skipped, review what is already there and give findings to the user.
- Without the complete test run, the acceptance reviewer inspects the test
  source, and a check that needs a result runs only the test files that prove
  it. Without the journeys, the relevance reviewer inspects the skill alone.
- With `setup` skipped, a worker installs only the packages that its own work
  needs and finds missing. With `coding` skipped, nothing is built, so only an
  artifact that is already there can be delivered.
- Deployment is not in the file and still needs its own authority.

## Small-change lane

A bug fix or minor enhancement takes a shorter route through the same stages.
This section fixes its gates; the [small-change runbook](runbooks/small-change.md)
gives the steps.

The parent proposes the lane and the user confirms it by accepting the change
brief. The lane applies only while all of these hold:

- The change corrects a defect or adjusts existing behaviour inside existing modules.
- Setup readiness already holds for the project: a current target `AGENTS.md`, the standard Make targets and a project verification skill.
- It needs no new tool or language, data migration, destructive change, or change to an authentication, authorization or other security boundary.
- Its change brief needs at most five acceptance criteria, and one coder assignment can implement it.

When the work outgrows any condition, the worker stops and the parent returns it to the full stages.

| Stage | Small-change gate |
| --- | --- |
| Planning | A **change brief** replaces the three documents: What / Why / How in at most 150 words, significant exclusions, numbered acceptance criteria that a test can assert, and up to three ranked assumptions. The parent drafts it from the request and observable facts, and obtains explicit acceptance of a named revision under the [lightweight specification review](#lightweight-specification-review) rules. The accepted revision is the read-only planning input, carried verbatim in every brief; it needs no `PLANNING_DIR` files, `grill-with-docs` or `rate-userstories`. A change to it needs fresh acceptance. |
| Setup Tooling | Reuse the recorded tooling and approvals within their limits. |
| Coding | One coder. Every criterion has a meaningful automated test; a defect fix keeps red-before-green proof. Run focused tests, apply `code-simplifier`, and update the verification skill's feature map only where a mapped journey or entry point changes. |
| Machine checks | One owner, once per frozen candidate: static gates and build; the complete suite once with coverage; strict unrounded CRAP `<30` for every eligible function the diff adds or modifies; the real journeys mapped to the changed behaviour; `make dependency-audit` only when a dependency manifest or lockfile changed. |
| Review | One fresh read-only reviewer decides code and acceptance in a single pass over the owner's evidence, and skill relevance only when the skill or feature map changed. |
| Findings | The [review loop](#review-loop) applies unchanged. |
| Completion | Every required check is current and green for the same final candidate. Report an omitted check as `not-required` with its reason. |

The lane grants no commit, push or deployment authority.

## Process flow

```mermaid
flowchart TB
    research["1. Research"]
    planning["2. Planning"]
    setup["3. Setup Tooling"]
    coding["4. Coding"]
    reviewing["5. Reviewing"]
    deployment["6. Deployment"]

    research -->|Define a bounded increment| planning
    planning -->|First iteration or tooling changes| setup
    setup -->|Readiness confirmed| coding
    coding -->|Validated candidate| reviewing
    reviewing -->|Required checks green and deployment authorized| deployment

    research -->|Continue exploring| research
    planning -->|Open research questions| research
    planning -.->|Reuse ready tooling| coding
    coding -->|Requirements need revision| planning
    reviewing -->|Findings or failed checks| coding
    reviewing -->|Scope decision needed| planning
    deployment -->|Next increment or new requirements| planning
```

## Progressive loading and routing

Start with the parent-only [development-process router](skills/development-process/SKILL.md). Resolve the process root from that skill's directory (`../..`), separately from the target project root. For process-library maintenance, edit only the requested sources; do not execute application stages merely because these files describe them. See the checkout's [bootstrap](AGENTS.md) and [first-use walkthrough](README.md).

Load this Overview, the [shared contract](#shared-roles-and-parent-handoff-contract), and the [external artifact policy](#external-artifacts-and-review-records), then the assigned stage in full, including its subsections and transition/completion rules. Locate headings and read bounded ranges; links/anchors do not scope a file read automatically. Never substitute a remembered summary for missing required policy. Where the parent brief carries the text of a section, runbook or skill, that text is the loaded source: apply it and do not open its file again. Load only the assigned [Research](runbooks/stages/01-research.md), [Planning](runbooks/stages/02-planning.md), [Setup](runbooks/stages/03-setup-tooling.md), [Coding](runbooks/stages/04-coding.md), [Reviewing](runbooks/stages/05-reviewing.md), or [Deployment](runbooks/stages/06-deployment.md) runbook and references needed for that task. If the target project has a `.devproc.yaml`, load [skipped stages](#skipped-stages) first. For an accepted small change, load the [small-change lane](#small-change-lane) and its runbook in place of the Planning and Setup runbooks. Runbooks are execution aids; the gates and transitions here remain authoritative.

The parent confirms ambiguous stage/feature scope with the user, routes bounded tasks, and pauses at user-approved stop points; it does not autonomously march through all six stages. Research and initial Planning need neither existing planning documents nor a target `AGENTS.md`; Setup bootstraps those project instructions. Extra agent-authored process documentation needs approval and agreed external storage. Normal outputs of authorized commands need no separate artifact agreement; conversation and authorized source work may continue.

## Shared roles and parent handoff contract

For work creating or consuming planning documents, also load the [planning-location policy](#planning-directory-planning_dir). Research without planning inputs does not require a planning directory.

The parent owns routing, delegation, and relaying user interviews/approvals by default. Role ownership is explicit: PLANNER writes Planning documents; CODER owns Setup Tooling, Coding, and source remediation; RESEARCHER supplies evidence; REVIEWER independently checks candidates; INFRA supplies scoped infrastructure/CI support and separately authorized delivery. Infra is not the default Setup owner. These reusable leaf profiles do not delegate; remove spawning tools where the harness supports it, otherwise retain the leaf responsibility as a mandatory instruction and disclose that limitation.

Each parent brief must supply:

- Stage/mode and bounded scope, absolute process-root and target project-root paths, authoritative process sections/runbook, and stage-appropriate inputs. Supply target `AGENTS.md`, the resolved absolute `PLANNING_DIR` and its three document paths when relevant, following [planning-location policy](#planning-directory-planning_dir). Mark absent initial Research/Planning inputs as not-yet-created, not a completion gate. Setup creates/updates target `AGENTS.md`.
- Allowed edits and prohibited side effects; exact candidate/base/range and included working-tree changes where evidence must be candidate-scoped.
- Required skill file paths and actual tool/provider capabilities, not just extension/package names.
- Standard project/tool output locations; when extra process records or external evidence are required, the approved external root, absolute `ARTIFACT_DIR`, record classes, access/retention/cleanup policy, and any ledger permission.
- Result recipient, required evidence, completion criteria, and decisions/authorizations already obtained (with their boundaries).

Global role definitions use these supplied project/process paths; do not assume a relative `../process.md`. Explicitly read applicable `SKILL.md` files and their required references before executing them. An inherited or listed skill catalog exposes names, not executed instructions; a repository `skills/` directory is not automatically discovered. Missing required skills or tools block the affected work. Where a harness supplies per-role tool allowlists, they are strict: installed extensions do not override them. Where it does not, role/edit boundaries remain mandatory instructions, not enforced tool isolation or separate sandboxes. Preflight and disclose the distinction; work requiring enforced isolation is blocked if unavailable. A named tool requires a loaded provider. Harness-specific provider and acceptance settings are documented in [harnesses.md](harnesses.md); none of them grants sandboxing or permission.

Children use their harness's supervisor channel (see [harnesses.md](harnesses.md)) for parent decisions, structured interviews, and material remediation/handoff coordination; wait for decision/interview replies and never invent user approval. The parent conducts or relays interviews as the harness section specifies. A supervisor channel may be native messaging or a documented stop-and-return exchange: the child returns questions, the parent obtains answers, and the same child resumes the bounded task. Message delivery and elapsed time are not answers or approval. If neither mechanism is available, disclose the blocker. Routine completion returns to the brief's recipient in conversation, not an unsolicited report. Skill instructions cannot widen edit boundaries or grant leaf delegation; inspect facts directly or ask the parent to route additional work.

Assign one writer per checkout and one serial live-verification owner at a time; source readers remain read-only and do not drive shared application state. Use fresh child context at responsibility changes, especially independent review. Resume the same worker only for a bounded, coherent ongoing task, such as a coder fixing one review round's batch or a reviewer closing its own findings; fork is exceptional when history is genuinely needed, not a token-saving default. Use distinct candidate-scoped coder and reviewer sessions: coder owns source/PoC/test/fix mutations, reviewer independently inspects the candidate and its verified evidence. For a multi-step subagent workflow, the parent uses the delegation mechanism documented for its harness in [harnesses.md](harnesses.md) and preflights exact agents, skills, tools, and loaded providers. Failed delegation blocks the lane; do not silently switch to generic CLI or alternate delegation. The parent inspects actual outputs and completion gates, not merely runtime success. Handoffs stay conversational or use preapproved external evidence; no new mandatory handoff files or status reports. Refresh candidate identity and affected evidence after changes. No stage grants installation (especially system/global configuration), commits, pushes, or deployment authority implicitly; obtain explicit authorization for those actions.

## 1. Research

### Purpose

Research is a space for exploring a problem before committing to a defined piece of work. It is deliberately open-ended: the user can investigate ideas, capture high-level concepts, compare possibilities, and form opinions without needing to produce a specification or delivery plan.

Research is not Planning. Its purpose is to develop understanding, not to decide exactly what an agent should build.

### Activities

Research may include:

- Exploring the problem and the people affected by it.
- Gathering references, examples, and inspiration.
- Investigating existing products, technologies, or approaches.
- Recording questions, assumptions, concepts, and emerging opinions.
- Discussing possibilities with agents without committing to implementation.

### Outputs and transition

There are no required deliverables, fixed completion criteria, or prescribed duration for Research. Notes and other material may accumulate, but they are not mandatory outputs.

The user may remain in Research until they are ready to define a specific piece of work. Moving into Planning means choosing something concrete to specify; it does not require every research question to have been answered.

## 2. Planning

### Purpose and scope

Planning is performed by the user with PLANNER as the document writer; the parent relays interviews and user decisions. It turns an idea or problem into a **specification of work** and the supporting documents needed to implement it. PLANNER owns the assigned `PLANNING_DIR/specification.md`, `PLANNING_DIR/user-stories.md`, and `PLANNING_DIR/build-plan.md` only, not product, test, or configuration writes. Additional ADR/glossary source requires explicit approved scope; no skill implicitly grants it. An accepted [small change](#small-change-lane) uses a change brief in place of the three documents, and a small increment can use a [short plan](#short-plan).

Each planning iteration should cover a small, verifiable increment rather than the entire software product. A six-week project should not be handed to a coding agent as one undivided specification. Even at this initial stage, the work should be broken into smaller modules that can be implemented and verified independently where practical.

Planning must state both what is included and what is excluded. For example, an initial web application specification may explicitly exclude billing-system integration and defer it to a later iteration. An exclusion makes the boundary clear; it is not an implicit commitment to deliver that feature now.

### Required documents

A completed Planning iteration produces three documents. Draft the specification first and wait for [user acceptance](#lightweight-specification-review) before deriving the other two.

1. **Specification of work** — the human-readable definition of the feature or set of features.
2. **Epics and user stories** — an agent-oriented breakdown with verifiable acceptance criteria, using the [LinearStories format](https://linearstories.com/llms.txt).
3. **Build plan** — an ordered list describing the sequence in which the coding agent should implement the user stories.

A [short plan](#short-plan) puts the same three parts into one document.

#### Short plan

For a small increment PLANNER writes only `PLANNING_DIR/specification.md`, at most about one page. It is allowed while all of these hold:

- One coder assignment can implement the increment.
- At most eight acceptance criteria describe it completely. Keep the criteria of the request, and do not split them.
- It has no data migration, no destructive change and no change to an authentication, authorization or other security boundary.
- No product decision is open that needs an interview.

The document has these headings, after the title:

- `## Specification` — outcome, inclusions, exclusions, decisions, assumptions and how the result is verified.
- `## Acceptance Criteria` — one checkbox for each criterion, which an automated test can assert.
- `## Build order` — a numbered list of the steps.

PLANNER writes the whole document before the [lightweight specification review](#lightweight-specification-review), which stays as it is: explicit acceptance of the current revision comes before any later stage. No epics, separate stories or `rate-userstories` run are needed. The [skipped stages](#skipped-stages) and every gate of Coding and Reviewing apply unchanged.

Wherever this process, a runbook or a skill names `user-stories.md` or `build-plan.md`, use the criteria or the build order of this document. A parent may derive those two files from it for its own tools. When the increment outgrows a condition, PLANNER writes the three documents and sends a new revision for review.

### Recommended folder structure

#### Planning directory (`PLANNING_DIR`)

`PLANNING_DIR` is the absolute directory holding one increment's three canonical documents. Use the location supplied in the parent brief, otherwise the applicable target `AGENTS.md` setting, otherwise the default `<project-root>/docs/<feature-name>/`. Choose a descriptive feature name, such as `account-registration`. With no override, the default repository layout is unchanged:

```text
docs/<feature-name>/
├── specification.md
├── user-stories.md
└── build-plan.md
```

`specification.md` is the source of truth; derive `user-stories.md` and `build-plan.md` from it and keep them aligned.

The parent may instead supply an absolute directory outside the checkout. Record the resolved `PLANNING_DIR`, all three absolute file paths, and authorized access in every relevant brief; do not rediscover the current increment by scanning old documents. A brief's planning selection takes precedence over the project setting for location only. It grants no additional access or authority; conflicts with project access or authority rules block affected work until the parent resolves them.

Resolve the project root, planning directory, and document paths canonically, including symlinks. For a not-yet-created directory or file, resolve its nearest existing ancestor and revalidate after creation. Reject document paths that escape the selected planning directory through symlinks; stop if paths or access change during a task. PLANNER alone may create or amend these documents during authorized Planning. All other roles read them without mutation; requirement changes return through the parent to Planning. If required external reads or planner writes are unavailable, report the blocker rather than copying files into the checkout or broadening permissions implicitly.

Externally supplied planning documents remain canonical outside the checkout: never copy them into it or commit them to the target repository. They are source inputs, separate from `ARTIFACT_DIR`; runtime output and artifact cleanup must not write to or remove them. `PLANNING_DIR` is a brief/project-instruction parameter, not a new configuration-file format or an environment variable that tools automatically discover.

### 2.1 Specification of work

The full specification records the intended outcome, scope and boundaries of the current iteration. By default, the user reviews a short explanation of that specification and can read the full document at any time.

The agent generates the specification by taking the user through the **`grill-with-docs` skill**. The resulting document should capture:

- The problem being addressed and the intended outcome.
- The feature or set of features included in this iteration.
- The smaller, verifiable modules that make up the work.
- Explicit exclusions and work deferred to later iterations.
- Relevant decisions, actual user approvals and their scope, constraints, assumptions, and unresolved questions; never invent approval.
- Visual material needed to explain the concepts or intended experience.
- The intended build, installation, and runtime verification outcomes, including the target environment and required observable behavior.

Agree the CRAP production measurement scope and available language-specific coverage profile during Planning, then finalize the tooling in Setup. Identify known existing debt and unsupported measurement regions early. If the strict `<30` gate cannot be met within the proposed work, resolve the scope and necessary remediation with the user before Coding; do not silently exclude difficult functions or substitute a no-regressions policy.

Visual material may include diagrams, interface mockups, screenshots showing how the interface should look, and screenshots of other products. References to other products provide inspiration and context, not instructions to copy them.

#### Lightweight specification review

After the interview, PLANNER drafts the full `specification.md`. Before deriving stories, PLANNER sends the parent one plain-language message naming the increment and specification revision (for example, “Account registration · revision 2”). Give each revised proposal a distinct revision and answer three questions.

- **What** will the user be able to do or observe? Mention significant exclusions.
- **Why** does this matter to the user?
- **How** will it work, and how will we check the outcome?

Use **at most 150 words total** for these three answers. Then list the **top three assumptions**, starting with the one that would matter most if wrong. Weigh impact, uncertainty and the cost of changing course. In one sentence each, state the assumption and what would change if it proved false. If there are fewer than three, give only those that exist or say “None”. Keep the full set in the specification. Check observable facts and distinguish agreed decisions from assumptions. Raise unresolved choices, blockers and required permissions explicitly with the user before seeking acceptance.

The parent presents the message and offers three actions in the same conversation. The user can reply in their own words.

- **Accept and continue** — The user explicitly confirms the agent understands the request. The parent relays the reply and the revision it refers to. PLANNER records the reviewer, accepted revision and scope in the specification and includes the decision in the handoff. Continue only with the remaining authorized Planning work, respecting agreed stop points and separate approvals.
- **Request revisions** — Resolve the feedback, amend the full specification first, then send a fresh review highlighting what changed. Wait for acceptance of the new revision.
- **View full specification** — Provide the current document through an authorized link, path or conversation. Keep the decision open.

Reading the full document is optional. The user need not repeat the revision number if the context clearly identifies it. Silence, timeouts, acknowledgments, interview answers and acceptance of a superseded revision do not count. Clarify ambiguous replies and keep dependent work paused. The review lives in conversation and requires no fourth document.

### 2.2 Epics and user stories

The agent extracts epics and user stories from the specification. These are primarily written for agents and translate the human-readable intent into implementable, verifiable units of work.

The document must follow the [LinearStories agent reference](https://linearstories.com/llms.txt) and its [Markdown format](https://github.com/stackingturtles/linearstories/blob/main/docs/USER_STORY_FORMAT.md). In particular:

- Epics group related work and explain why it is needed.
- Epics use the exact `Epic` label and include a `### Why is this needed?` section; they do not contain acceptance criteria.
- User stories contain verifiable acceptance criteria under `### Acceptance Criteria`, expressed as Markdown checkboxes.
- Stories belonging to an epic reference it through `epic` metadata, using its exact local title or an existing Linear identifier.

After extraction, the agent runs the **`rate-userstories` skill** against the complete set of stories. The review evaluates acceptance-criteria quality and identifies tensions or contradictions within and across stories.

The agent then applies the review's recommendations to the user-stories document. Where a tension or contradiction requires a product or scope decision, the user resolves it and the specification is updated as needed. The derived stories must remain consistent with the specification rather than introducing unapproved requirements.

### 2.3 Build plan

The build plan is an ordered list of the user stories to implement. It is primarily written for the coding agent.

The order should account for dependencies and make clear which work must be completed before other work can begin. Entries should reference the corresponding stories so the coding agent can find their scope and acceptance criteria without treating the build plan as a separate requirements document.

The build plan is produced from the reviewed and revised stories, not from an earlier, unresolved version of them.

### Planning workflow

1. Define a bounded increment with the user through `grill-with-docs`.
2. Generate the specification of work, including its exclusions and supporting visuals.
3. Obtain explicit user acceptance through the [lightweight specification review](#lightweight-specification-review). Honor any agreed stop here.
4. Extract epics and user stories in LinearStories format.
5. Review the stories with `rate-userstories`.
6. Apply recommendations and resolve tensions or contradictions with the user. For material changes, update the specification and repeat step 3 before revising the stories.
7. Bring the stories into alignment with the revised specification and repeat the story review as needed.
8. Produce the ordered build plan from the reviewed stories.

### Changes to planned work

Amend the specification first. If the outcome, scope, constraints, approach, substantive assumptions or verification criteria change, pause affected work and repeat the [lightweight specification review](#lightweight-specification-review). This applies even when a change emerges during story review or a later stage. Wording or formatting corrections that preserve meaning need no new acceptance.

Once the revised intent is accepted, rederive the epics and user stories, run `rate-userstories` on the full set, apply the resulting recommendations and revise the build plan. Keep all three documents aligned before resuming affected implementation.

## 3. Setup Tooling

### Purpose and timing

CODER owns Setup Tooling; INFRA may support parent-assigned infrastructure/CI slices. Setup Tooling prepares the development environment for the product defined during Planning. It normally takes place after the first planning iteration, because that work establishes the product's shape: for example, a web application, desktop application, or command-line tool.

This stage is typically executed once per project. Later iterations reuse the environment unless new languages, technologies, or delivery requirements make additional setup necessary.

Setup covers both the agent's capabilities and the tools available in the project environment. Installing agent extensions alone is not sufficient. Preflight actual registered tools/providers and usable stage skills. Required installations or system/global configuration changes need explicit authorization through the parent; missing permission blocks readiness, not permission to install automatically.

The parent supplies any current operator approvals and evidence for capabilities
only the parent can check. Reuse an approval for the same project, action and
limits, including an agreed rule for allocating private run directories. Ask
only for missing authority or a change of scope. A ticket, a path or the
presence of a tool cannot grant permission.

The coding agent checks the local tools and identifies any missing or stale
evidence to the parent. Registration alone cannot establish that an external
provider works. The parent resolves technical checks directly and involves the
operator only for decisions or access the team cannot supply.

### Agent harness capabilities

The coding agent's harness must supply the capabilities listed for it in [harnesses.md](harnesses.md): delegation with fresh and resumable child context, a supervisor channel, structured user questions, web search/fetch for Research, and code editing and language-server support as applicable. A harness without a section there is unsupported until one is added.

### Role agents

The five role agents — `coder`, `infra`, `planner`, `researcher`, and `reviewer` — are generated from [roles/](roles/) for each supported harness and installed as that harness's section describes.

**Role agents must remain enabled whenever the coding agent is running.** Their availability is a baseline requirement of this process, not a feature enabled only for selected stages.

### Project tooling

Prepare the project environment with the tools appropriate to the selected languages and product type. These include:

- Language runtimes, compilers, and package or dependency managers, as applicable.
- Linters and formatters.
- Language servers and the corresponding Language Server Protocol (LSP) integration.
- Static analyzers.
- Build and test tools needed to implement and verify the planned work.
- Dependency vulnerability tools selected using `dependency-checking.md`.
- Pinned CRAP collectors, language adapters, and coverage providers required by Reviewing, configured using `runbooks/CRAP-runbook.md`.

### Common command interface (Makefile)

Define a project-root `Makefile` with standard targets: `make help`, `make build`, `make test`, `make lint`, `make static-analysis`, `make format`, `make format-check`, `make dependency-audit`, `make quality-crap-test`, `make quality-crap`, and `make quality-crap-report`. Delegate to the actual language and project tools rather than duplicating their behavior. Select static analysis tools using `static-analysers.md` and dependency vulnerability tools using `dependency-checking.md`. For polyglot projects, each target must cover all relevant components.

Declare command targets `.PHONY` and preserve underlying tool failures so failed checks produce a failing target. Validation commands must not modify source, requirements, or lockfiles; normal build outputs, coverage, caches, logs, machine reports, and temporary files are allowed in the project's or tool's usual locations. `make format` is an intentional source-editing command, distinct from `make format-check`. `make dependency-audit` must not automatically upgrade dependencies.

Preserve existing project/tool output conventions, including `dist/`, `build/`, `coverage/`, caches, and temporary directories. Do not retrofit tools or Make targets to redirect these outputs merely to comply with this process. If the project supports an `ARTIFACT_DIR` override and an authorized task needs external outputs, document and use that mapping; inability to redirect ordinary outputs is not a readiness blocker.

Implement the three `quality-crap` targets with the collection, adapter-testing, and report-regeneration contracts in `runbooks/CRAP-runbook.md`, including authorized artifact storage and input validation. Reviewing requires every eligible production function in the configured measurement scope to have an unrounded CRAP score strictly below 30; configure this explicit project policy rather than relying on the runbook's default hotspot or ratchet policy. `make quality-crap` is the candidate's single complete-suite run: make it fail on any test failure and report test identities, assertions and timings, so the same results serve as the full test gate and `make quality-crap-report` rescores them without a second run.

Setup configures the targets; Reviewing (Stage 5) executes CRAP measurement and dependency auditing. Do not include dependency auditing implicitly in Coding validation or an aggregate target used by Coding.

### External artifacts and review records

Normal tool outputs may use standard project or tool locations, including repository-local `dist/`, `build/`, `coverage/`, report/cache folders, and owned temporary directories such as those under the system temporary directory. Authorization to run a build, test, analysis, or verification command covers its normal generated outputs. Do not move those outputs, change tools, or demand a separate artifact agreement solely because they are inside the checkout. Follow existing project conventions for generated files; permission to produce them does not imply permission to commit them.

Keep progress and findings in conversation by default. Do not create extra agent-authored Markdown progress logs, status reports, review reports, or ledgers in `docs/`, `docs/reviews/`, or other repository folders. These process records require explicit user permission or a defined agreement approved during Setup. This restriction does not prohibit ordinary tool-generated reports or requested source documentation. Tool-generated reports may remain in their usual output directories even when they use Markdown.

`ARTIFACT_DIR` is the approved absolute external root for those process records and any evidence explicitly selected for external retention. It is not a mandatory destination for ordinary build outputs. Its default is `~/.local/state/agent-workflows/<project-key>/<run-id>/` (expand `~` to an absolute path). The agreement may approve a different absolute run root. Use the relevant subfolders from this layout; builds, coverage, logs, and scratch use it only when external storage is selected:

```text
ARTIFACT_DIR/
├── build/
├── coverage/
├── crap/
├── verification/
├── reviews/
├── logs/
└── scratch/
```

For external storage, use a project key that distinguishes checkouts, not just their display names, and a unique run ID for the default; an alternate root must provide equivalent checkout/run separation. Record the resolved absolute `ARTIFACT_DIR` in the brief. A location alone is not write permission. Resolve external record/evidence paths canonically and reject destinations outside this approved root or inside the checkout, including through symlinks. For new paths, validate the nearest existing ancestor and revalidate after creation; stop if the approved root or containment changes. Keep all generated outputs and cleanup separate from canonical planning documents, and remove only owned disposable files.

During Setup, record normal tool output conventions. If process records or externally retained evidence are needed, agree their classes, review-ledger path, access controls, retention, and cleanup policy once with the user. Approval then covers those defined records across authorized runs; it is not permission for unsolicited progress reports or arbitrary extra documents. Review ledgers belong in an approved external `reviews/` subfolder and may be retained across rounds; record their scope and keep earlier evidence rather than overwriting unrelated runs. Retain CI evidence according to the project's existing artifact policy; do not commit extra process reports.

The agreement may also approve access to a stable external parent directory containing multiple per-run `ARTIFACT_DIR`s, so harness settings need not change on every run. Record that parent's canonical absolute path and access scope separately from the current `ARTIFACT_DIR`. Parent-directory access does not authorize external records/evidence outside the assigned run directory or changes to other runs; per-run containment, ownership, and retention rules still apply. These external-storage rules do not relocate normal project/tool outputs.

Specifications, user stories, and build plans are source deliverables, not generated run artifacts. By default they remain in the repository; the approved external mode keeps them only in the supplied `PLANNING_DIR`, under the [planning-location policy](#planning-directory-planning_dir). Reusable skill files, maintained feature maps, and authorized test sources/fixtures remain project source in the repository. Feature maps belong beside the project verification skill at `skills/verify-<project>/features/`; they describe how to verify behavior, not the results of a particular run.

### Project instructions (AGENTS.md)

Create or update `AGENTS.md` at the project root to document this process and the project's actual languages and tooling. Document the Makefile targets and their underlying tools, including setup commands as applicable. Record the CRAP language/component profiles, pinned tools, production measurement scope, coverage basis, exclusions, and strict unrounded `<30` policy. Identify the project's verification skill path, normally `skills/verify-<project>/SKILL.md`, its maintained feature map, and the planned Coding-stage creation or maintenance task. Document the external artifact root, Make output variables, approved artifact classes, ledger location, and retention policy. Record stage responsibilities: Setup configures tooling; Coding implements, maintains the verification skill, and remediates with focused tests; one verification owner runs the test, lint, static-analysis, format-check, CRAP, journey and audit checks once per candidate; Reviewing independently assesses that skill and decides on the exact candidate through all six checks in Stage 5, with reviewers deciding and coding agents making fixes. Record the separate focused and candidate commands, and `independent-rerun-v1` only where the operator selects it. Record the feature-document structure above, specification-led changes and alignment of the three planning documents, and the requirement to keep the required harness capabilities available and role agents enabled. Add any harness-specific instruction entry point or project settings that [harnesses.md](harnesses.md) lists for the harness in use.

Record `PLANNING_DIR` or its per-increment selection rule, the fixed three filenames, canonical path validation, and read-only access outside authorized PLANNER work. Record normal tool output locations and any approved absolute `ARTIFACT_DIR` or allocation rule for external records/evidence; an alternate external root must be covered by that agreement. Distinguish external canonical planning inputs from generated artifacts and their cleanup. Carry relevant resolved paths in each brief rather than leaving placeholders for workers to guess.

Include this rule:

> Report progress and review findings in conversation by default. Do not create extra agent-authored Markdown progress logs, status reports, review reports, or ledgers in `docs/`, `docs/reviews/`, or elsewhere in the checkout. Such process records need explicit permission or the agreement approved during Setup and belong under the approved external `ARTIFACT_DIR`. Normal build outputs, coverage, caches, logs, tool-generated reports, and owned temporary files may use standard project/tool locations without a separate artifact agreement. Permission to implement or review is not blanket permission to create additional process documents.

The three required planning documents remain expected outputs of Planning; they are not prohibited extra reports. The project verification skill and its maintained feature map are required Coding outputs, not permission to create extra reports.

### Readiness check

Before Coding begins, confirm that:

- The harness capabilities required by [harnesses.md](harnesses.md) are installed and usable; instruction-based role boundaries are distinguished from enforced restrictions, and any required isolation is available.
- The five role agents are discoverable and enabled.
- The project-specific tools and stage-required skills are available under their documented names and usable from the project environment.
- Normal project/tool output conventions are documented; where external records/evidence are required, their root, review-ledger permission, and retention policy are agreed. Missing external storage blocks only affected record/evidence work, not ordinary builds or tests.
- The brief identifies the resolved absolute `PLANNING_DIR` and its aligned documents; required reads and Planning-only writes are available within the approved scope, including for an external location.
- Project-root `AGENTS.md` exists, is current, and documents the process rules and project-specific tooling and commands.
- The project-root `Makefile` exists with the standard targets configured for the project's relevant components and underlying tools, including `dependency-audit` and the three `quality-crap` targets; running the audit or collecting project CRAP coverage is not a Setup readiness requirement.
- The agent can invoke the relevant language, linting, analysis, build, and test tools.

This section defines the required setup, not an installation procedure or a claim that the current environment has already been verified.

## 4. Coding

### Purpose and inputs

Coding turns the reviewed planning documents into working, tested code. Before making changes, the coding agent reads the project's `AGENTS.md` and the current iteration's `PLANNING_DIR/build-plan.md`, `PLANNING_DIR/user-stories.md`, and `PLANNING_DIR/specification.md` at the resolved paths in the parent brief. These are read-only inputs to Coding, including when supplied outside the checkout. For a [small change](#small-change-lane), the accepted change brief in the parent brief replaces the three documents. For a [short plan](#short-plan), `specification.md` alone replaces the three documents, with its acceptance criteria and build order.

Use `AGENTS.md` for project conventions and tooling commands. The specification remains the source of truth for intent and scope; the stories define verifiable acceptance criteria, and the build plan defines implementation order and dependencies.

### Implementation and tests

Follow the build plan in order, satisfying dependencies before starting dependent work. Implement bounded user stories and respect the specification's exclusions. If the documents conflict, a requirement is unclear, or implementation reveals a necessary scope change, clarify it with the user rather than silently changing scope. Keep affected planning documents aligned through the Planning change process before continuing that work.

Each acceptance criterion must have at least one meaningful automated test asserting its required behavior. Choose unit, integration, or end-to-end tests as appropriate; merely executing code without asserting the criterion is not sufficient. Add or update tests alongside implementation, run them, and fix failures before treating the story as complete. Explain acceptance-criterion coverage in conversation; do not create a separate coverage report without explicit user permission.

### Simplification and candidate handoff

Run the **`code-simplifier` skill** on new or modified code to improve clarity, reduce duplication, and follow DRY (Don't Repeat Yourself). Preserve required behavior and avoid premature abstractions or unrelated cleanup.

During edits and after simplification, run the focused unit and integration tests for the changed behaviour, following the [coding handoff](runbooks/shared-verification.md#while-coding). A focused run must select real tests and propagate failures. Before every commit and before handoff, apply `make format` and pass `make lint`, `make static-analysis` and `make format-check`, so a candidate reaches the owner with these three already green. Hand the parent the exact changes, the focused and static-gate results and the checks still pending.

The verification owner then repeats `make lint`, `make static-analysis` and `make format-check`, and runs the build and the single complete suite on the frozen candidate, using the common interface documented in `AGENTS.md`. These targets must cover the relevant project test suite and **all configured, applicable static analyzers and linters**, and check formatting without changing files. A failure returns to the coder, and the owner refreshes the evidence the fix invalidates so the final results apply to the code being reviewed. Under `independent-rerun-v1` the coder runs `make test` and these three gates before handoff.

Dependency vulnerability auditing is a separate Reviewing check, not part of Coding.

Missing tools, unavailable dependencies, or blocked tests must be disclosed to the user. A check that could not run is not a passing check, and unresolved blockers must not be presented as successful completion.

### Create or maintain the project verification skill

Before completing Coding, the coding agent checks for `skills/verify-<project>/SKILL.md` and its `features/` map. If there are several candidates, resolve which one applies rather than choosing silently.

- **No project verification skill:** run [create-verification-skill](skills/create-verification-skill/SKILL.md) to create it and seed its maintained feature map.
- **An existing project verification skill:** run [maintain-verification-skill](skills/maintain-verification-skill/SKILL.md) to check its source descriptions, harness, and feature map against the current requirements and implementation. Do not skip maintenance merely because the skill file exists.

Ground expected outcomes in the specification and acceptance criteria established during Planning. Use the actual project build, installation, and user-facing runtime paths; do not generate a checklist that simply mirrors current implementation behavior. Give the verification owner an independently runnable journey for the frozen candidate, report its execution as pending, and record unverified environments or prerequisites honestly. Use normal project/tool locations for machine evidence, or approved external storage when selected; extra agent-authored process records follow the external-record policy. Skill creation/maintenance does not authorize production access, installation, purchases, commits, pushes, or PR creation.

Keep changes to the skill, feature map, and owned harness bounded. If maintenance exposes a product defect, return it to the normal tested Coding remediation process; do not rewrite expected behavior to hide the defect. The owner refreshes affected tests and project gates after any remediation. Reviewing independently judges the skill's relevance; the verification owner executes it on the review candidate.

### Completion and handoff

Before handing the work to Reviewing, confirm in conversation that:

- The planned code is implemented within scope.
- Every acceptance criterion has a meaningful automated test, and those tests pass.
- The simplifier has been applied.
- Post-simplification focused tests, lint, static analysis and the format check pass on the candidate handed off, and every check left to the verification owner is listed as pending.
- The project verification skill has been created or maintained, its feature map reflects required user-facing behavior, and its proven coverage and any blockers are stated.
- Required build and verification evidence is in the approved external run folders, not the repository.

Keep progress and results in conversation under the existing no-extra-reports rule.

## 5. Reviewing

### Purpose and responsibilities

Review the exact current candidate against the specification, user-story acceptance criteria, and project gates. Record the candidate revision and included working-tree changes so results cannot be attributed to different code.

The six steps below are required outcomes for one final candidate, not an execution order. Leave out those that the project [skips](#skipped-stages). [Shared verification](runbooks/shared-verification.md#before-review) assigns them. The verification owner runs the machine checks once on the frozen candidate: the static gates and build, the single complete suite with coverage (the full test gate and Step 3), the real journeys (Step 5) and the dependency audit (Step 6). Three independent read-only reviewers then decide Steps 1, 2 and 4 in parallel from that evidence. The coding agent writes tests and mutates implementation to address validated findings. The [review loop](#review-loop) governs how findings return and close.

Keep results in conversation by default. Coverage, CRAP outputs, verification evidence, caches, and temporary files may use normal project/tool locations. The persistent review ledger and extra agent-authored Markdown process records require approved external storage under `ARTIFACT_DIR`; do not write them to `docs/reviews/` or another repository path. Obtain approval for additional process documents or external retention. If required record/evidence permission is missing, disclose the affected blocked step rather than claiming completion; ordinary tool outputs do not need a separate artifact agreement.

The reviewing agent does not edit product code, tests, or the verification skill. Through the parent it asks the coding agent to author PoC tests and remediate findings, then independently inspects the resulting evidence. Under `independent-rerun-v1` the reviewer also executes the checks itself; there, read-only review means no source mutation, not a prohibition on authorized test execution and its normal generated outputs.

### Step 1 — Bounded code review and proven fixes

Apply **`pr-code-review`** to an exact, bounded diff with fixed requirements and the owner's gate evidence. Only reproduced, accurate findings are actionable; unproven hypotheses remain non-blocking. The reviewer establishes causality from changed code and checks validity before the coder fixes surviving findings.

For each validated issue, use this proof sequence:

1. Run a focused PoC demonstrating the defect. A bug-asserting PoC may pass by asserting the observed incorrect behavior; preserve that evidence.
2. Invert that PoC into a requirements-based regression test asserting correct behavior, and demonstrate that it **fails on the original candidate because of the defect**. If the PoC already asserts requirements and is red, retain the same assertions. Setup failures are not defect proof.
3. The coder makes the smallest fix. Show that the same requirements-based assertions now pass and retain the permanent regression test. The owner's refreshed run supplies every required gate for the resulting candidate. Never flip expected correct behavior merely to hide a failure.

One thorough CLEAN review of the whole range with zero OPEN findings converges. After remediation the [review loop](#review-loop) closes findings on the changed fix surface; preserve adjudicated findings and leave unchanged converged scope alone.

### Step 2 — Acceptance-criterion test evidence

Apply **[ac-review](skills/ac-review/SKILL.md)** to the exact current candidate with the resolved absolute `PLANNING_DIR/user-stories.md` as its input argument, or the accepted change brief for a small change, or `specification.md` for a [short plan](#short-plan) that has no `user-stories.md`. Planning inputs remain read-only. Verify that **each acceptance criterion of every in-scope user story has at least one meaningful automated test**, including criteria for pre-existing behavior. Identify each criterion verbatim and map its tests and behavioral assertions in conversation or an approved external review record. Match each to passing test identities in the owner's complete run and inspect the assertion source; filenames, test counts, or execution coverage alone are not evidence of the required behavior.

Report each criterion as COVERED-AND-PASSING, MISSING-TEST, INADEQUATELY-ASSERTED, FAILING, or BLOCKED-OR-AMBIGUOUS, with evidence and blockers. Only meaningful assertions and fresh passing execution against the candidate establish coverage; skipped or unexecuted tests do not pass. Resolve ambiguous requirements with the user rather than inventing them.

Hand gaps to the coder for bounded remediation authorized by this stage: write missing or inadequate tests, including negative and error paths required by the criteria, and fix demonstrated implementation gaps. Assertions must check required outcomes, side effects, or prohibited behavior. Require red-before-green evidence for actual implementation defects; missing tests for already-correct behavior may pass immediately. Closure follows the [review loop](#review-loop). Keep findings in conversation by default. Required evidence follows the artifact policy approved during Setup; additional reports or coverage ledgers require permission and must remain in the approved external run folders.

### Step 3 — CRAP measurement and remediation

The verification owner runs `make quality-crap` once per candidate according to `runbooks/CRAP-runbook.md`, using authorized artifacts, validated collectors, pinned language/component profiles, and fresh coverage of the final candidate. That run's test results are also the full test gate, so the suite runs once per candidate. Validate the complete function inventory, per-function mappings, provenance, and test results; inspect the report, not merely the command's exit status.

**Every eligible production function within the configured project measurement scope must have an unrounded CRAP score `<30`. Exactly 30 blocks completion.** This explicitly overrides the runbook's default `>30` hotspot threshold: a report-only success or a no-regressions ratchet allowing existing debt is insufficient. Missing, stale, invalid, unsupported, or incomplete required coverage cannot pass. The [small-change lane](#small-change-lane) applies this gate to the eligible functions its diff adds or modifies.

The coder adds meaningful behavioral protection before substantial refactoring, then makes bounded improvements; the owner recollects fresh measurements. Do not game scores through assertion-free tests, arbitrary splitting, weakened checks, exclusions, or baseline changes. Preserve intended behavior and run relevant gates. If existing debt needs work outside approved scope, escalate to the user for a scope decision; do not silently expand the work or declare the strict gate passed.

### Step 4 — Assess verification-skill relevance

Independently inspect the project verification skill and its feature map produced or maintained during Coding. Compare them with the specification, acceptance criteria, current user-facing entry points, and intended build/install/runtime environments. Check meaningful observable outcomes, negative cases where required, harness isolation, prerequisites, evidence capture, and cleanup. A file's existence or the coder's successful demonstration alone does not establish adequate verification.

If the skill is absent, stale, incomplete, or reflects a product defect as expected behavior, return it to the coding agent for `create-verification-skill` or `maintain-verification-skill` as appropriate. The reviewer does not silently author or weaken the skill it is assessing. The relevance reviewer reassesses the resulting changes, and the owner reruns the affected journeys. Missing tools or an unsupported required environment remain blockers.

### Step 5 — Execute project verification

The verification owner runs the project's verification skill and its real applicable checks on the current candidate, holding the single serial live-driver slot. Report actual commands and outcomes. Missing environmental prerequisites, unavailable tools, or checks that cannot execute leave verification incomplete, not successful. The coder addresses proven issues; the owner reruns affected checks and relevant gates. Reconfirm applicable build, install, and runtime behavior after changes.

### Step 6 — Dependency audit

The verification owner runs `make dependency-audit` on the final candidate across the full configured dependency scope and all relevant components. The coder fixes discovered vulnerabilities or asks the user to approve a documented exception. Do not suppress findings or weaken the gate without user approval. Tooling or network failures leave the audit incomplete, not clean.

Dependency fixes return to Coding. The owner then refreshes the build, tests and audit for the resulting candidate. Communicate results and approved exceptions in conversation; persist reports only with explicit permission.

### Review loop

Findings and failed machine checks return to Coding in rounds. A **round** is one batched fix assignment plus its closure.

**Classify.** Every finding is one of:

- **Blocking** — a proven P1 or P2 defect, an acceptance criterion whose required behaviour fails, or a failed machine check.
- **Minor** — a P3 defect, a missing or weak test for behaviour that is already correct, or wording in the verification skill, feature map, comments or documentation.

**Batch.** The parent collects the candidate's findings from every reviewer and check and sends them to the same coder as one assignment. The coder fixes the whole batch with focused tests, keeping the Step 1 proof sequence for defects.

**Refresh.** The verification owner refreshes, once for the batch, only the evidence its changes invalidate under the [invalidation rules](runbooks/shared-verification.md#reuse-retry-and-visibility).

**Close.** The parent resumes each reviewer to close its own findings from the fix diff and the refreshed evidence, scanning only the lines the fixes changed. A blocking finding closes when its regression test and the invalidated gates are green for the new candidate. A minor finding closes on the fix diff and its focused test result. The user may accept or defer a minor finding instead of having it fixed. Closure with nothing open completes the affected step; it needs no confirming round. Repeat the whole-range code review only when a fix changes production behaviour outside the functions its findings named, or when its impact is uncertain.

**Limit.** One increment's review gets at most two fix rounds. If anything is still open or newly found after the second closure, the parent stops and presents each remaining finding with its class and evidence. The user decides for each: accept it with a recorded rationale, defer it to a named follow-up, or authorize one further round. The limit pauses the loop for that decision. A failed check stays reported as failed, and only the user's explicit exception completes the stage with it.

### Completion

Distinguish an explicitly bounded review assignment from full Stage 5. Return a result for each assigned step as `passed`, `failed`, or `blocked`, and `skipped` for each step the project [skips](#skipped-stages), with candidate identity and actual evidence. For a bounded assignment label other steps `not-run`/`out-of-scope`; never describe that result as whole-stage signoff. Route source/PoC/fix work through the parent to CODER, not reviewer mutations.

All six steps, except [skipped](#skipped-stages) ones, must be current and green for the same final candidate, including independent approval of the verification skill's relevance in Step 4. A small change requires the checks its [lane](#small-change-lane) lists. After any later change, refresh the invalidated evidence and close through the [review loop](#review-loop), not a fresh unlimited scan. Disclose blockers, user-approved exceptions and deferred findings. Stale evidence or incomplete checks cannot establish completion.

## 6. Deployment

Deploy the software product, or an update to an existing product, to its intended runtime environment. That environment may be a server, a website's hosting environment, a desktop, or a laptop.

### Authorization and handoff

Passing review establishes technical readiness; it does **not** authorize deployment. Obtain explicit user approval for the target environment and deployment action. Identify the responsible deployment operator and recovery owner, normally using the infrastructure agent for authorized automation. Do not infer permission to commit, push, publish a release, access production, or run migrations from a green review.

Before deployment, identify the exact reviewed revision, build configuration, and release artifact or image digest. Deploy the verified artifact rather than silently rebuilding a different candidate. If a target-specific rebuild is necessary, verify its identity and applicable checks before delivery. Keep generated packages, build logs, and machine release evidence in the project's normal output locations or approved external storage; extra process documentation still needs approval.

### Delivery and recovery

1. Confirm the approved target, required credentials, configuration, and environment readiness without exposing secrets.
2. For applicable migrations or destructive changes, obtain specific approval and agree backups, compatibility/rollout precautions, and recovery steps. Mark genuinely irrelevant concerns as not applicable rather than imposing server procedures on a desktop or CLI product.
3. Execute only the authorized delivery or installation, using least-privilege access and the identified artifact.
4. Run agreed post-deployment smoke checks against the installed/running product, including basic availability and the critical user journey appropriate to that product. Report observed results, not merely successful upload or installation.
5. If checks fail, stop further rollout, inform the user, and follow the pre-approved rollback/recovery procedure. If recovery is not authorized or cannot run safely, escalate to the owner rather than improvising destructive commands.

Report the delivered version, environment, smoke-check outcome, and any remaining limitations in conversation. Persist additional deployment records only under the approved artifact policy. Subsequent work returns to the appropriate earlier stage; deployment is not the end of monitoring or vulnerability awareness.
