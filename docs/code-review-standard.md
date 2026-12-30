# Nightlogue — Independent Code Review Standard

Founder-approved December 28, 2026. Applies to Nightlogue LLC, Nightlogue Labs, Faeriebyte, and Trasnoche Games. This is the shared minimum for Claude Code, Codex, and future authorized reviewers. Repository-specific acceptance, authorization, privacy, release and stricter review limits still apply. No product scope expansion, new infrastructure, or change to merge authority is implied.

## Independent review loop (mandatory)

The implementing agent owns this loop. Never ask the owner to trigger, relay, or routinely monitor reviews. For Claude-authored PRs use Codex GitHub review; for Codex-authored PRs obtain independent Claude Code or another authorized different-vendor review. Self-review or a second session from the same vendor does not satisfy cross-vendor review.

1. Use a single authorized Linear Task or Bug, one scoped branch and one PR. Fetch the ticket, approved references, and relevant nested agent instructions. Identify exact base/head and any existing findings before reviewing. Never treat a routing label, review comment, or this policy as dispatch authority.
2. Run ticket verification, configured formatter/check, lint, type checks, tests and build as applicable before opening the PR. Record actual commands and outcomes; keep unverified or incomplete work draft. Do not dispatch an unauthorized signing/build, hosted workflow or paid job. If CI is intentionally unavailable, record the exact blocker and only use an explicitly authorized equivalent; never claim green CI.
3. Wait for required green PR checks, then request the explicit P0–P2 review prompt below for Claude-authored work (or the equivalent request to the authorized independent reviewer for Codex-authored work). Verify the review actually started. After every push, recheck CI and request a fresh review of the exact new head; no stale receipt counts.
4. Monitor review and relevant checks yourself. If interrupted, arrange a bounded follow-up or explicitly report the paused state. Fix legitimate in-scope findings; respond with evidence to disagreements. Resolve each finding by fix, substantiated non-issue, or explicit disposition; do not silence tests, hide findings, or approve yourself.
5. Pass means required checks passed, exact-head independent review completed, and no unresolved blocking findings. Record head SHA, review receipt, commands, results, unverified acceptance criteria and meaningful nonblocking findings on the PR and Linear. Move to In Review only when the applicable engineering review gates pass; keep founder/device/release acceptance separate. Only the owner merges.
6. Stop on material product/scope decisions, no response after a reasonable bounded follow-up, identical substantive findings across two reviewed repair revisions, or three unsuccessful review rounds. Respect any stricter existing repository limits/holds; never reset the budget by pushing or repeatedly rerunning. Escalate the actual blocker, not routine implementation choices.

## Codex and independent reviewer standards

Review the actual base-to-head diff and enough surrounding code/callers/tests to reason about the changed behavior, rather than repeating the PR summary or trusting green checks. Apply the ticket and controlling product requirements. Review changed or newly affected code; don't turn a scoped PR into a general audit.

- Correctness: behavior, invariants, state transitions, input validation, edge cases, failure recovery, concurrency/idempotency when relevant, and regressions in callers.
- Data integrity and privacy: save/upgrade/migration compatibility, destructive operations, authorization boundaries, credential handling, unsafe network/file use and actual exposure. Focus on concrete risks proportionate to this project.
- User experience: observable acceptance criteria, error/empty states, accessibility, keyboard/focus/touch, text scaling and responsive layout as applicable. Check visual evidence against approved designs and prior findings. Never infer Android/phone behavior from a browser or source review.
- Tests and maintainability: meaningful assertions for behavior and failure paths; deterministic fixtures; no weakened tests, unchecked casts, unnecessary dependencies, or premature refactors. Check compatibility, package exports and build configuration when changed.
- Evidence: cite exact path/line(s), triggering conditions, observable consequence, severity and a concrete correction direction for each finding. Include executed checks and unverified areas; distinguish source inspection, observed runtime results, and inference. Do not invent tests or claim a pass for unavailable evidence.
- Priorities: P0 critical (immediate severe security/data loss or unusable release), P1 high (material correctness/security or core-flow regression), P2 medium (real scoped defect, edge case or acceptance gap with user impact), P3 low (specific nonblocking improvement). P0–P2 are blocking unless resolved or explicitly accepted by the owner; do not inflate subjective preferences into defects. P3 may be deferred with rationale; don't manufacture findings or review churn. A missing material verification is NOT VERIFIED, not proof of a defect or a pass.
- Every review and every re-review must actively search for and report all supported actionable P0, P1 and P2 findings in changed or newly affected behavior. A prior clean review is not a reason to skip P2s, scope-relevant edge cases, accessibility, failures or regressions. Re-review the new head, not just the prior fixes; do not inflate severity or manufacture findings.
- Return findings first, sorted by severity, with location, issue, consequence and recommended correction; then exact head SHA, PASS / FAIL / NOT VERIFIED, checks run, limitations, and unresolved decisions. No major findings is not an approval of untested requirements. Do not implement fixes during a review-only assignment.

For the detailed canonical rubric and report format, see [Nightlogue Code Review Standard](https://github.com/Nightlogue-LLC/.github/blob/main/docs/code-review-standard.md). These local rules remain usable when that link cannot be fetched. Post handoffs and verification reports on the relevant Linear ticket using the team's established routing tags. Include exact commit, result, untested work, and next action.

## Required review request and receipt

Use this explicit request on every review, including every repair push (adapt to the authorized reviewer):

> @codex review — Review the exact current head against its base and the linked ticket. Actively look for and report every actionable P0, P1 and P2 finding in the changed and newly affected behavior. Report explicit severity counts, reviewed scope with concrete evidence, checks run and unchecked areas. Include P3 suggestions separately, if any.

Every review must return a severity breakdown and enough evidence to establish what was actually assessed. A clean review explicitly states **P0: 0 | P1: 0 | P2: 0**, lists the relevant diff/callers/acceptance areas inspected and brief concrete evidence of the review (for example, the edge cases traced and independently executed checks), separates P3 suggestions, and states material limitations. It means zero supported actionable P0–P2 findings within the reviewed scope, not proof that no bug exists. A review with owner-accepted exceptions is not a zero-finding review: keep the original counts and link the exception/disposition. “No major issues,” positive praise, default-only review summaries, absent findings, stale receipts and silence are not evidence of explicit P2 coverage. If the interface cannot express this receipt, obtain an exact-head supplemental reviewer response within the existing review-round budget, or mark the review NOT VERIFIED. Do not fabricate independent reviewer evidence or convert missing tests to PASS.

## Review report

Use this format when the review interface permits it; otherwise record the same requirements in the PR review and linked Linear handoff:

```md
Reviewed repository / PR:
Base SHA:
Exact head SHA:
Linear ticket and acceptance reference:
Result: PASS / FAIL / NOT VERIFIED (scope: source-only / runtime / other)
Finding counts for this head: P0: <n> | P1: <n> | P2: <n> | P3: <n>
Unresolved blocking findings: <count or NOT VERIFIED>
Owner-accepted exceptions: <none or finding + decision link>

Findings (highest severity first):

- [P1] path:line — concise defect
  Trigger / evidence:
  User or system consequence:
  Recommended correction:
  Blocking? Yes/No

If P0–P2 are all zero, state that explicitly; list P3 separately or none.

Coverage and evidence:

- Diff and relevant caller / test / acceptance areas checked, with specific observed evidence.
- Relevant edge cases, regressions, accessibility and failure paths inspected; mark N/A with rationale.

Verification:

- Exact command — PASS/FAIL/NOT RUN (include error or blocker)
- Manual/runtime evidence and configuration
- Not verified / limitations
- Nonblocking suggestions or accepted exceptions
- Next action / responsible owner
```

A reviewer can issue a source-only pass, labeled as such, while a separate device/build/product acceptance remains pending. No review is a merge authorization. An agent who cannot fetch the ticket, exact patch, or required evidence must identify that missing dependency rather than inventing context. A review is not a request to rewrite the code or to reopen approved creative decisions.

## Project-specific review lenses

- Mobile UI: changed screens/sheets/forms, navigation and touch targets, normal and largest text, narrow supported viewport, reduced motion, accessibility labels, actual emulator or device screenshots before founder review. Preserve any stricter product matrix.
- Puzzle/game engines: deterministic resolver/animation separation, invariants and replay, legal levels, retry layout and fresh-deal semantics, save/version migration, progression/rewards/economy, no false claims about solvability or playtest difficulty. Test actual targeted mechanics; debug jumps do not prove reward-bearing progression.
- Shared libraries: public exports, package paths, scoped CSS/theme tokens, backward compatible updates and removal of stale accessible attributes, keyboard behavior, consuming apps.
- Editorial/data-backed apps: content IDs, schemas, counts, ownership and publication/draft boundaries, safe failure, data and image provenance, explicit human acceptance; no blanket clinical/legal claims.
- Websites/infrastructure: public route/redirect and metadata parity, auth/role boundaries, mobile viewport, asset loading, no production mutation without approval.
- Release/billing: existing signing identities, entitlement restoration and race conditions, offline behavior, exact artifact and play-distributed acceptance. Never use source tests as evidence of a real purchase or signed installation.

## Review loop provenance

Derived from the existing agent-ready engineering workflow. The default maximum is three unresolved review rounds; do not extend existing stricter per-severity caps or hold controls. P0/P1 findings require immediate attention and appropriate blocking treatment; P2 findings are equally blocking unless resolved or explicitly accepted. Absence of a severity is not permission to downgrade or assume zero. Avoid unnecessary review repetitions.
