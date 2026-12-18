# One claim through three reviews

This fictional example demonstrates the report format. No tests were run for this example.

A static site turns a selected service into an email link. The visitor can change the selection after preparing the link.

## Audit → Verify

Copy this short block into a fresh session with [Verify](prompts/verify.md). Replace the example baseline with your own revision.

    F1 · Unresolved
    Baseline: site at BASE. Scope: contact form, prepareDraft and service change listener.
    Rule: the email must reflect the current service. Inferred from the visible selection.
    Trigger: prepare for A, switch to B, inspect the draft link without opening email.
    Suspicion: the old subject and body may still contain A.
    Counterevidence: a parent input listener may clear the draft first.
    Assertion: no actionable stale A link remains. Preparing again produces B.

If a browser run shows the shared listener clears the link and the status, record how it did so. Close that exact claim. If the browser cannot run and the listener behavior remains ambiguous, mark it inconclusive.

## Verify → Review Fix

Suppose instead that an isolated run observed stale content. After a developer proposes a change, paste this block with [Review Fix](prompts/review-fix.md).

    F1 · Example of a reproduced failure
    Compare site at BASE and CANDIDATE. Use the same browser and synthetic inputs.
    Baseline observation: switching to B leaves an active link whose decoded subject contains A.
    Required: invalidate that link or regenerate it for B. After preparing again,
    both the decoded subject and body must name B.
    Control: preparing for A without changing selection still works.
    Boundary: inspect the link only. Do not contact an email provider.

## Interpret the result

| Baseline | Candidate | Control | Decision |
|---|---|---|---|
| Stale A | Correct B | Pass | Verified fixed for the tested path |
| Stale A | Stale A | Pass | Still failing |
| Stale A | Link disabled permanently | Fail | Block merge. The change removed valid behavior |
| Unknown, no comparable evidence | Correct B | Pass | Inconclusive about the original cause |

Replace BASE and CANDIDATE with explicit revisions. Keep the same finding ID so a reviewer can trace the decision.
