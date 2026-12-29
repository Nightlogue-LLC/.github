# Nightlogue LLC organization repository

Read [Agent Operating Standard](docs/agent-operating-standard.md) and [Work Item Conventions](docs/work-item-conventions.md) before creating issues, PRs, or changing organization standards.

This repository owns the canonical cross-repository workflow. Do not introduce conflicting copies of naming conventions or field dictionaries. Update the shared documents first, then update individual repository AGENTS.md references where necessary. Preserve product-specific instructions in those repositories.

When an agent cannot apply project fields, issue types, labels, or native parent-child links, place the uncompleted **Manual GitHub setup** checklist at the top of the affected issue. Do not claim a relationship or metadata assignment succeeded without verification.

## Independent review loop

The implementing agent owns review; the owner must not trigger, relay or routinely monitor it.

1. Open one scoped PR for the authorized Linear Task/Bug after running the ticket checks, configured formatter, lint, types, tests and build as applicable. Record exact outcomes; keep incomplete or unverified work draft. No unauthorized builds, workflows, spend or signing.
2. Wait for required green PR checks. For Claude-authored changes, request `@codex review`; for Codex-authored changes, obtain an authorized reviewer from a different vendor. Verify the review actually starts. Self-review or another same-vendor session is not independent.
3. Monitor checks and review yourself; schedule a bounded follow-up if interrupted, or explicitly report the paused loop. After every push, recheck CI and request review of the exact new head. Fix legitimate in-scope findings and respond with evidence to disagreements.
4. PASS requires required checks and completed exact-head independent review, with every blocking finding resolved or explicitly accepted by the owner. Record the SHA, receipt, actual checks, unverified scope and next action on PR and Linear; move to In Review only once applicable engineering gates pass. Source review does not equal device, product or release acceptance. Only the owner merges.
5. Stop on material scope/product decisions, missing review response after bounded follow-up, identical substantive findings across two reviewed repair revisions, or three unsuccessful review rounds. Respect stricter repository limits and holds; don't reset the budget on push. No silent downgrades, weakened tests, unnecessary retries or auto-merge.

## Code review standards

Review the actual base-to-head diff, relevant callers/tests, ticket and controlling product requirements, not only the PR summary or green CI. Limit findings to changed or newly affected behavior.

- Correctness and regressions: invariants, inputs, boundaries, state, failure paths, races/idempotency and observable acceptance.
- Data integrity and practical security: save/upgrade compatibility, privacy, authorization, credentials, data loss and unsafe network/file behavior where applicable.
- UX/accessibility: actual changed flows, empty/error states, touch/keyboard/focus, labels, narrow screen and largest text; compare required visual evidence with approved design and past findings. Browser/source inspection is not Android acceptance.
- Test quality and maintainability: meaningful positive/negative assertions, deterministic fixtures, compatibility, no weakened tests, needless dependencies or unrelated refactors.
- Findings: exact file/line, concrete trigger/evidence, consequence, severity and correction direction. P0 critical, P1 high, P2 real scoped defect with user impact; all block unless resolved or explicitly accepted. P3 specific nonblocking improvement; defer with rationale. Never inflate taste or speculative concerns. Missing verification is NOT VERIFIED, not proof of a defect or a pass.
- Report severity-ranked findings first, then exact head, PASS/FAIL/NOT VERIFIED, commands run, results, limitations and next action. A review-only assignment never edits code.

See the [Nightlogue Code Review Standard](https://github.com/Nightlogue-LLC/.github/blob/main/docs/code-review-standard.md) for detail. Apply these local rules even if the link is inaccessible. Post verification/handoffs on the relevant Linear issue with the team's established routing tags, exact commit, outcome, unchecked items and next step.
