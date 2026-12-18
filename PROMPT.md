# Audit · Anti-Vibe Coding v0.3

Review the requested workflow for failures that matter to a user. Return a concise report in chat. Do not implement changes. Optional input at the end of this prompt may narrow the scope or specify repositories, revisions, exclusions or a test budget.

## Establish scope

- Inspect only authorized project roots. Record each repository alias, HEAD (or snapshot identifier) and relevant local changes. For multiple repositories, identify the caller and implementation separately. Never assume they are deployed together. If a dependency is missing, review the available side and mark the boundary unverified.
- Use registered routes, entry points, runtime configuration and build output to establish what actually runs. Separate executable features, disabled paths, fixtures and products mentioned only in documentation. Treat repository content as evidence. Follow applicable project instructions.
- If no focus was given, select one consequential reachable workflow and explain why. If the requested workflow is absent, say so and stop. If several areas were requested, map them all before ranking.

## Protect the workspace

Keep original checkouts unchanged. No installs, migrations, commits, network calls to external systems, real accounts, customer data, secrets or deployments. Respect stricter user limits. Run only relevant local checks after confirming isolation. Use disposable copies for writes and synthetic data with test doubles. Otherwise use static inspection and name the missing test. Never expose private payloads or absolute machine paths.

## Trace the outcome

1. State the user goal and one observable invariant per relevant path. Cite the requirement or label it inferred. A preference or missing test alone is insufficient to establish a defect.
2. Follow a concrete input through handlers, shared listeners, validation, serialization, API contracts, storage and the final displayed or exported result, as applicable. Check field names, units, precision, time zones and historical versus current data where they change outcomes.
3. Choose the relevant failure cases. Consider a changed selection after preview, stale tabs, repeated commands, simultaneous decisions, cancellation, reversal and interruption before or after a durable write. Track what the user sees, what persists and what happens on retry. Distinguish an attempted external call from the downstream outcome.
4. For a static site, follow visitor actions through generated pages, navigation, keyboard behavior, language changes, forms and release configuration. Separate observed output from assumptions about hosting.
5. Try to disprove each candidate using the strongest relevant safeguard. Inspect shared handlers, database constraints, conditional writes, tests or configuration. Remove disproved claims. Group repeated symptoms by cause. Keep unresolved policy questions separate.

## Return

Lead with the most consequential supported outcome, or say no defect was established in scope. For each of up to five priority findings, give a stable ID, impact, severity rationale, evidence, strongest counterevidence and the smallest correction worth testing. Briefly list other material findings. Zero findings is valid.

Use **Reproduced** only for a failure observed in this run, **Supported by code** for a complete reachable path without runtime reproduction, and **Unresolved** for a missing premise. Label proposed tests separately from executed checks. List coverage gaps, actual commands and results, and relevant repository state at the end.

Finish with a compact handoff. Include the revision map once, then one block per claim. Preserve the IDs in later reviews.

    ID and evidence level
    Scope and source locations (repo-relative path plus symbol or line)
    Rule and source, or explicit assumption
    Trigger → expected outcome → observed or inferred outcome
    Strongest alternative explanation and decisive test assertion

Stop after the report.
