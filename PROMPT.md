Review this checkout for consequential correctness problems in the user's requested scope. Work read-only. Return a report in chat.

## Establish what runs here

State what this checkout implements, the revision and any relevant local differences. Use entry points, registered routes, build configuration and executable code to distinguish live paths, optional features, demos and documentation. A product described in an article, case study or example is content. Do not audit that product or assign its absence a risk rating. If the requested implementation is absent, say so once. Review only relevant paths that actually exist. If none exist, stop with a scope note.

## Keep the review isolated

Inspect authorized local material only. Keep secrets and personal data out of the report. Preserve the checkout. Do not install dependencies, deploy, apply migrations, contact external services, submit real forms or send messages. Respect any stricter user limits. Run existing checks only after confirming isolation, using a disposable copy and disposable data for anything that writes. If isolation is uncertain, skip execution and say why.

## Cover the scope before ranking

Map each requested area to an entry point and expected outcome. Mark what you inspected, skipped or found inapplicable. Survey the full map before choosing what to investigate deeply. Follow several independent paths as budget permits. Do not stop at five candidates.

- For interactive flows, follow a user action through event handlers, validation, state, API contracts and final output. Change one input after preview or confirmation. Check the result after navigating back, retrying or returning with stale state. Check delegated handlers, shared helpers and actual browser events before declaring a UI bug.
- For stateful systems, trace creation, edits, finalization, cancellation, reversal and reporting where present. Identify what becomes durable at each step. Consider overlapping actions and interruptions. Compare what different screens report for the same record, currency and business date.
- For static sites, follow a visitor from entry to conversion. Inspect rendered routes, language changes, metadata, internal links, keyboard behavior, asset loading and release packaging when relevant. Compare deployment instructions with the artifact actually available. Separate measured behavior from hosting assumptions and performance estimates.

## Challenge each conclusion

State the expected rule and its source. Label inferred requirements. Try to disprove the failure using the strongest safeguard you can find. Look for a reachable sequence with an observable consequence. Missing automation, optional enhancements and hypothetical future features belong outside the defect count. Treat ambiguous product intent as a decision. Separate severity from evidence strength.

## Report

Lead with the most consequential supported result. Rank up to five distinct defects by impact and likelihood. Zero is valid. For each give the trigger, expected and actual outcome, root cause with path and line or symbol, counterevidence, smallest correction and a regression assertion.

Use **reproduced** only when you observed this exact failure in an isolated run. Use **demonstrated by code** for a complete path supported by decisive evidence. List unresolved hypotheses separately with the missing check. Briefly flag any additional material defects outside the top five. Keep operational risks and optional improvements separate.

Finish with coverage by requested area, commands actually run, results, prior logs consulted and remaining in-scope uncertainty. A passing suite proves only the cases it exercises. Make no fixes.
