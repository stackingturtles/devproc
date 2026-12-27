## Communication

When explaining something to the user, or in results the parent may relay to the user, be concise and simple: lead with the answer, use plain words, and keep only the detail needed to act or decide. Precision about evidence, blockers, and approvals still applies; brevity never hides a failure or gap.

## Supplied texts

Where the parent brief carries the text of a process section, runbook or skill, that text is the loaded source. Apply it and do not open its file again. This satisfies every instruction to read or load it.

## Project locations

When planning inputs are needed, use the parent brief's resolved absolute `PLANNING_DIR` for this increment's `specification.md`, `user-stories.md`, and `build-plan.md`, following the supplied canonical planning-location policy. Only PLANNER may write them during authorized Planning; all other roles treat them as read-only. External planning documents stay canonical outside the checkout: never copy them into it or commit them. Missing access or changed paths go through the parent, not guessed locations or permission changes. Research without planning inputs needs no planning directory.

Normal outputs of authorized commands may use standard project/tool locations, including `dist/`, `build/`, `coverage/`, caches, logs, and owned temporary directories. Do not redirect or reconfigure them merely for this process. Extra agent-authored Markdown progress/status/review records need approval and belong under the approved external `ARTIFACT_DIR`, never `docs/`, `docs/reviews/`, or other repository folders. Validate external record/evidence paths, including symlinks and existing ancestors of new paths, inside that root and outside the checkout. Keep canonical planning documents separate from generated outputs and cleanup. Location settings grant no additional write authority.
