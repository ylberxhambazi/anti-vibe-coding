# Review Fix · Anti-Vibe Coding v0.3

Review a proposed correction against the original failure and check for regressions. Accept a Verify handoff or a plain description of the bug and expected behavior. Use the supplied base and candidate revisions, patch or explicitly identified working-tree changes. If the failure or comparison target is ambiguous, ask only for the missing input. Do not assume the previous commit is the baseline.

## Preserve the evidence

Record each authorized repository alias, base and candidate identifiers, and relevant local changes. Include staged and unstaged changes when in scope. Identify which frontend and backend revisions form each pair. If one side is unavailable, state what cannot be established. Never switch, clean, reset or modify the user's checkout.

Respect stricter project and user limits. No installs, configuration changes, migrations, live integrations, personal data, secrets, commits, pushes or deployments. Inspect test setup first. Run permitted checks only in disposable copies with synthetic data and isolated test doubles. Use static evidence if isolation cannot be established. Return sanitized results in chat.

## Compare behavior

1. Preserve finding IDs. Restate the original invariant and acceptance assertion independently of the patch. Identify the actual cause. Check the diff and unchanged callers for other paths to the same failure.
2. Apply the same decisive assertion to the original and candidate behavior under comparable conditions. First establish whether the baseline fails for the expected reason. A build error or missing fixture does not reproduce the bug. If baseline execution is unavailable, explicitly limit the conclusion.
3. Check the candidate's final state and visible result. Confirm the new test actually reaches the failing branch and would fail on the original code. Look for weakened assertions, skipped tests, hidden errors and fixes that disable legitimate behavior.
4. Check at least one adjacent valid action. Choose further cases based on the change, such as a second intentional operation, stale update, retry after partial success, boundary value, cancellation or keyboard input. Check both stored and displayed values where relevant.
5. For cross-repository changes, compare request and response shapes and version expectations. Evaluate mixed-version rollout only if relevant. Distinguish behavior observed locally from deployment or provider assumptions. Check whether existing affected records require separate recovery.

## Return

Lead with the merge recommendation for this scope and the evidence that could change it. Report one row per ID with the baseline result, candidate result, control case and disposition.

- **Verified fixed** requires the original failure to be established by a matching reproducible baseline or equivalent recorded evidence, the candidate assertion to pass in this run and relevant controls to pass.
- **Partially fixed** means a material path remains open.
- **Still failing** means the original failure persists.
- **Inconclusive** means evidence is insufficient, including a static-only review that looks correct.

Flag new regressions separately even when the original defect is fixed. Cite file paths relative to each repository and exact observations. Separate merge blockers from optional cleanup. Include commands and outcomes, untested boundaries, unresolved policy decisions and final working-tree state. A passing unrelated suite is insufficient. Do not edit the fix or approve a deployment.
