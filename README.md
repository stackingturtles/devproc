# Development process library

Reusable instructions for parent-led development with specialist agents. This is **not an application**: the walkthrough below creates nothing until you authorize work in a separate target project.

[Process and gates](process.md) · [Parent router](skills/development-process/SKILL.md) · [Agent harnesses](harnesses.md) · [Checkout instructions](AGENTS.md)

## Setup

Clone the library once. Its absolute path is the **process-root**. Keep its layout intact, and keep it separate from your **target/project-root** (for example `/work/my-product`).

```bash
git clone https://github.com/stackingturtles/devproc.git ~/code/devproc
```

### Claude Code

Add this checkout as a plugin marketplace, then install the `devproc` plugin:

```bash
claude plugin marketplace add ~/code/devproc
```

```bash
claude plugin install devproc@devproc
```

Restart Claude Code, then check:
- `/agents` lists `devproc:coder`, `devproc:infra`, `devproc:planner`, `devproc:researcher`, and `devproc:reviewer`.
- The skills appear as `devproc:<name>`.

Start a workflow from your target project with `/devproc:development-process`, giving the project-root, feature, and stage.

The installed plugin is a copy. After pulling library changes, refresh it and restart:

```bash
claude plugin marketplace update devproc
```

```bash
claude plugin update devproc@devproc
```

Remove any older standalone copies of these skills from `~/.claude/skills/` (for example `pr-code-review`) so the plugin's versions run. See [harnesses.md](harnesses.md#claude-code) for delegation, interviews, and target-project settings.

### Pi

Install the required extensions:

```bash
pi install npm:pi-web-access
```

```bash
pi install npm:pi-subagents
```

```bash
pi install npm:@juicesharp/rpiv-ask-user-question
```

```bash
pi install npm:@narumitw/pi-lsp
```

```bash
pi install npm:pi-hashline-edit-pro
```

Install the five role agents:

```bash
mkdir -p ~/.pi/agent/agents && cp ~/code/devproc/harness/pi/agents/*.md ~/.pi/agent/agents/
```

Reload Pi and check that the `coder`, `infra`, `planner`, `researcher`, and `reviewer` agents are discoverable and enabled. Repeat the copy after pulling library changes.

Pi does not discover the library's `skills/` folder automatically, so load the router explicitly:

> Read `~/code/devproc/skills/development-process/SKILL.md` and follow it as the parent router. Target project: `/work/my-product`. Confirm the stage and scope before acting.

See [harnesses.md](harnesses.md#pi) for provider and delegation details.

### OpenAI Codex

Install and sign in using the [official Codex CLI setup](https://learn.chatgpt.com/docs/codex/cli). Use a current local client with standalone custom-agent TOML support. For the desktop app or IDE extension, check that the same custom agents and delegation tools are available; these instructions do not configure hosted cloud tasks.

Copy the five generated role agents (review any overwrite prompts):

```bash
mkdir -p ~/.codex/agents
cp -i ~/code/devproc/harness/codex/agents/*.toml ~/.codex/agents/
```

These paths assume the default `CODEX_HOME` (`~/.codex`); use your configured directory if different. Repeat the copy after pulling library changes, updating only the files installed from this library. Start a new session and confirm the exact custom names: `devproc_coder`, `devproc_infra`, `devproc_planner`, `devproc_researcher`, and `devproc_reviewer`. Check for project-local overrides in the target's `.codex/agents/`.

Codex does not automatically discover this checkout's `skills/` directory. You can load the router directly:

> Read `~/code/devproc/skills/development-process/SKILL.md` and follow it as the parent router. Target project: `/work/my-product`. Use the Codex role agents for the approved stage. Confirm the stage and scope before acting.

For skill discovery, optionally link the bundled skill directories into `~/.agents/skills/`. This keeps their relative references in the library intact. Existing destinations, including broken symlinks, are skipped for manual review:

```bash
mkdir -p ~/.agents/skills
for skill in "$HOME/code/devproc/skills/"*; do
  [ -f "$skill/SKILL.md" ] || continue
  dest="$HOME/.agents/skills/${skill##*/}"
  if [ -e "$dest" ] || [ -L "$dest" ]; then
    printf 'Review existing skill: %s\n' "$dest"
  else
    ln -s "$skill" "$dest"
  fi
done
```

Start a new session and check `/skills`; select `$development-process` and give the target, feature, and stage. Resolve symlinks to the source checkout before resolving process paths. Skill links follow library updates; copied agent TOML files still need refreshing. Resolve duplicate skill names explicitly or supply the library's absolute source paths in the brief.

The parent conducts interviews and relays child questions. Native child-to-parent messaging is used when available; otherwise the child stops and returns questions for the parent to answer and resume. Codex role boundaries are instruction-based, without strict per-role tool allowlists or separate child sandboxes. Tasks requiring enforced isolation remain blocked if unavailable. See [harnesses.md](harnesses.md#openai-codex) for the full capability contract and preflight.

### Before delegated work

Check the exact discoverable/enabled agents, required skills, tools, and loaded providers. Research's web tools must be usable in the child; installed packages alone are insufficient. Missing capabilities block affected work, not permission to switch delegation mechanisms.

## Layout

| Path | Contents |
| --- | --- |
| [process.md](process.md), [runbooks/](runbooks/), [skills/](skills/) | Harness-neutral process, stage runbooks, and skills |
| [roles/](roles/) | Harness-neutral role instructions (source of the role agents) |
| [harness/](harness/), [harnesses.md](harnesses.md) | Per-harness frontmatter, notes, and documentation |
| [agents/](agents/) · [harness/pi/agents/](harness/pi/agents/) · [harness/codex/agents/](harness/codex/agents/) | Generated role agents for Claude Code · Pi · Codex (run `scripts/build-agents.sh`; do not edit) |
| [.claude-plugin/](.claude-plugin/) | Claude Code plugin and marketplace manifests |
| [scripts/](scripts/) | Agent generator and consistency check (Bash; Python 3.11+ for TOML validation) |

Research/conversation does not require deployment tooling or automatic installers. Setup later preflights the full canonical project environment; installations/global configuration always need explicit authorization.

## Verification and review

[Shared verification](runbooks/shared-verification.md) is the default. The
coder runs focused tests while editing, one owner runs the complete suite once
per candidate with coverage, and three independent reviewers read the same
checked results in parallel. Findings return to the coder as one batch, the
reviewer who raised a finding closes it, and after two fix rounds the
remaining findings come to you. See the [review loop](process.md#review-loop).

Select `independent-rerun-v1` in the operator's project policy and the parent
brief only where reviewers must execute the gates themselves. See
[verification profiles](process.md#verification-profiles) for scope.

## Skipped stages

A project can leave out stages with a `.devproc.yaml`. See [skipped stages](process.md#skipped-stages).

## Small changes

A bug fix or minor enhancement can take the [small-change lane](process.md#small-change-lane):
one accepted change brief with inline acceptance criteria in place of the
three planning documents, the existing tooling, one coder and one reviewer.

> Fix the duplicate welcome email as a small change. Show me the change brief before any coding.

Another small increment goes through the full stages with a
[short plan](process.md#short-plan): one document with the specification, the
acceptance criteria and the build order.

## Project locations

The parent brief or target project's `AGENTS.md` can select locations without changing the library:

| Parameter | Default | Override |
| --- | --- | --- |
| `PLANNING_DIR` | `<project-root>/docs/<feature-name>/` | Absolute directory for one increment's `specification.md`, `user-stories.md`, and `build-plan.md` |
| `ARTIFACT_DIR` | `~/.local/state/agent-workflows/<project-key>/<run-id>/` | Approved external root for extra process records and optionally retained evidence; not required for normal build/tool outputs |

For example, a brief may supply `PLANNING_DIR=/approved/planning/account-registration` and `ARTIFACT_DIR=/approved/evidence/product-checkout/run-001`. These are example locations, not permission to create or access them. The parent records canonical absolute paths, including symlink resolution, and authorized access. A brief's planning selection takes precedence over the project setting for location only. It grants no additional access or authority; conflicts with project access or authority rules block affected work until the parent resolves them.

Only PLANNER writes planning documents during authorized Planning; other roles read them. External planning documents stay canonical outside the checkout and must not be copied into or committed to it. Normal builds, tests, coverage, tool reports, caches, logs, and temporary files may use standard project/tool locations, including `dist/`, `build/`, `coverage/`, and temp folders, without a separate artifact agreement. Do not reconfigure tools just to move their outputs. Keep generated outputs and cleanup separate from planning inputs.

Report progress and findings in conversation. Do not create extra agent-authored Markdown progress logs, status reports, review reports, or ledgers in `docs/`, `docs/reviews/`, or elsewhere in the checkout. Approved process records use the external `ARTIFACT_DIR`; machine evidence may use it when external storage is selected. See the [planning-location policy](process.md#planning-directory-planning_dir), [record agreement](process.md#external-artifacts-and-review-records), and [harness access notes](harnesses.md#project-location-access).

## Walkthrough: account registration

Use these prompts one at a time, reviewing results before continuing. Scope examples are **illustrative, not product decisions**: email/password registration might be included; billing and social login might be excluded. Decide the actual requirements in Planning.

**1. Research (optional)**
> Explore account-registration approaches and tradeoffs. Return sourced options in conversation. Do not implement or create extra process documents without approval; normal outputs of authorized tools are allowed.

**2. Planning**
> Define a bounded account-registration increment with me. Have PLANNER draft the specification and show me the short review. Once I accept, derive and rate the stories and build the ordered plan. Stop before Setup or Coding.

The [lightweight specification review](process.md#lightweight-specification-review) lets you check the agent's understanding in one message. You can open the full specification at any point.

> **Account registration · revision 1**
>
> **What** — Visitors can create an account with email and password and sign back in. Billing and social login are out of scope.
>
> **Why** — New customers can get started without waiting for staff to create an account.
>
> **How** — A sign-up form uses our existing sign-in service. We'll check that a new user can return and that a second sign-up with the same email leaves the original account intact.
>
> **Assumptions, highest impact first**
> 1. We assume one email address per person, which would limit a family sharing an address to one account.
> 2. We expect visitors to be comfortable creating a password, or they may abandon sign-up.
> 3. If visitors don't look for registration under “Sign in” as we expect, we'll need a more visible link.
>
> Does this match what you want?
>
> **Accept and continue** · **Request revisions** · **View full specification**

You can reply “Accept and continue” or correct a specific assumption, such as “Families share an email address, so each person needs their own username.” A correction leads to a revised specification and a fresh review. Only explicit acceptance of the current revision allows the agreed story work to proceed.

With the default `PLANNING_DIR` for this example, the three target-project documents are `docs/account-registration/specification.md`, `docs/account-registration/user-stories.md`, and `docs/account-registration/build-plan.md`. If the brief supplies another planning directory, use its three canonical files instead.

Changes to the agreed scope also go through this review.

> Add email verification to the specification through Planning. Show me the revised explanation and assumptions. Once I accept, update and review the stories and build plan, then stop before implementation.

**3. Setup Tooling**
> Use CODER to prepare the approved target project, create/update its AGENTS.md and tooling, and agree external artifact permissions. Ask before installations or global changes. Report readiness/blockers; stop before Coding.

**4. Coding**
> Implement only the approved account-registration plan with CODER. Prove acceptance criteria with focused tests, simplify, and create/maintain the project verification skill. Stop for verification and independent review.

**5. Reviewing**
> Have one owner run the candidate checks once, then use three fresh REVIEWERs in parallel for code, acceptance and skill relevance on the exact candidate. Send findings to CODER as one batch and refresh only invalidated evidence. Report results; do not deploy.

**6. Deployment**
> After green review, request my explicit authorization for `<target>`, `<exact reviewed artifact/digest>`, applicable migrations, smoke checks, and recovery. Do not deploy until granted.

## Working model

The parent retains decisions and stop points, uses fresh children at responsibility changes, and loads only the assigned stage/runbook and needed skills. [Canonical policy](process.md#progressive-loading-and-routing) governs gates and transitions; handoffs stay conversational with preapproved external evidence, not unsolicited reports.

## License

Copyright (c) 2026 Stacking Turtles. Released under the [MIT License](LICENSE).

[create-verification-skill](skills/create-verification-skill/LICENSE) and [maintain-verification-skill](skills/maintain-verification-skill/LICENSE) are adapted from upstream work and keep their own MIT licenses.

The [CRAP runbook](runbooks/CRAP-runbook.md) originated in the Xygote TypeScript project. Its historical implementation map is retained as a reference.
