# Nightlogue LLC organization repository

Read [Agent Operating Standard](docs/agent-operating-standard.md) and [Work Item Conventions](docs/work-item-conventions.md) before creating issues, PRs, or changing organization standards.

This repository owns the canonical cross-repository workflow. Do not introduce conflicting copies of naming conventions or field dictionaries. Update the shared documents first, then update individual repository AGENTS.md references where necessary. Preserve product-specific instructions in those repositories.

When an agent cannot apply project fields, issue types, labels, or native parent-child links, place the uncompleted **Manual GitHub setup** checklist at the top of the affected issue. Do not claim a relationship or metadata assignment succeeded without verification.

## Independent review loop

The implementing agent owns review; the owner must not trigger, relay or routinely monitor it.

1. Open one scoped PR for the authorized Linear Task/Bug after running the ticket checks, configured formatter, lint, types, tests and build as applicable. Record exact outcomes; open as draft until applicable verification and review gates pass. No unauthorized builds, workflows, spend or signing.
2. Wait for required checks as applicable. For enrolled repositories (check [Nightlogue independent review enrollment](https://app.box.com/file/2689071621537)), request a distinct fresh Claude review using the `claude-review-requested` label on the authorized draft PR. The label only authorizes review. Never supply implementation-session context or earlier reviewer findings before independent findings are formed. Until enrollment is verified retain interim cross-vendor routing: Claude-authored changes request `@codex review` with the full P0–P2 rubric; Codex-authored changes obtain an authorized different-vendor reviewer. Verify the separate review starts; never self-review. A fresh Claude session is independent even when Claude authored the PR. Current main and the founder-approved enrollment record supersede obsolete vendor instructions on long-lived feature branches.
3. Monitor checks and review yourself; schedule a bounded follow-up if interrupted, or explicitly report the paused loop. After every push, recheck CI and request review of the exact new head; remove/reapply the label only after the previous run ends (if absent, apply once). Confirm the RUNNING acknowledgment or native review status and terminal exact-head receipt. A complete same-head receipt must not be duplicated. Allow one supplemental request after an incomplete, timed-out or NOT VERIFIED run, within the existing review budget. Fix legitimate in-scope findings and respond with evidence to disagreements. Do not enable extra usage/fast mode or any paid reviewer.
4. PASS requires required checks and completed exact-head independent review, with every blocking finding resolved or explicitly accepted by the owner. Record the SHA, receipt, actual checks, unverified scope and next action on PR and Linear; move to In Review only once applicable engineering gates pass. Source review does not equal device, product or release acceptance. Only the owner merges.
5. Stop on material scope/product decisions, missing review response after bounded follow-up, identical substantive findings across two reviewed repair revisions, or three unsuccessful review rounds. Respect stricter repository limits and holds; don't reset the budget on push. No silent downgrades, weakened tests, unnecessary retries or auto-merge.

## Major changes and budget

Classify saved data/migrations, billing/economy/entitlements, authentication/permissions/database rules, secrets/external destinations, substantial multi-system changes or roughly 1,000+ changed lines as major. If uncertain classify major. Require a second independent review at the same head; selected Greptile may only run after explicit budget, data controls and configuration authorization. If unavailable, hold or obtain PR-specific founder disposition. No automatic reviews on unlabeled PRs, extra usage, auto-fix, new paid services or approval/merge. Keep held projects held.

## Code review standards

Review the actual base-to-head diff, relevant callers/tests, ticket and controlling product requirements, not only the PR summary or green CI. Limit findings to changed or newly affected behavior.

- Correctness and regressions: invariants, inputs, boundaries, state, failure paths, races/idempotency and observable acceptance.
- Data integrity and practical security: save/upgrade compatibility, privacy, authorization, credentials, data loss and unsafe network/file behavior where applicable.
- UX/accessibility: actual changed flows, empty/error states, touch/keyboard/focus, labels, narrow screen and largest text; compare required visual evidence with approved design and prior founder/device QA findings; compare earlier reviewer findings only after independently forming findings. Browser/source inspection is not Android acceptance.
- Test quality and maintainability: meaningful positive/negative assertions, deterministic fixtures, compatibility, no weakened tests, needless dependencies or unrelated refactors.
- Findings: exact file/line, concrete trigger/evidence, consequence, severity and correction direction. P0 critical, P1 high, P2 real scoped defect with user impact; all block unless resolved or explicitly accepted. P3 specific nonblocking improvement; defer with rationale. Never inflate taste or speculative concerns. Missing verification is NOT VERIFIED, not proof of a defect or a pass.
- Report severity-ranked findings first, then exact head, PASS/FAIL/NOT VERIFIED, commands run, results, limitations and next action. A review-only assignment never edits code.

See the [Nightlogue Code Review Standard](https://github.com/Nightlogue-LLC/.github/blob/main/docs/code-review-standard.md) for detail. Apply these local rules even if the link is inaccessible. Post verification/handoffs on the relevant Linear issue with the team's established routing tags, exact commit, outcome, unchecked items and next step.
