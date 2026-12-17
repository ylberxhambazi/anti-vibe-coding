# Review comparisons

## Exploratory v0.1 pilot

Eight supplied reports covered four codebases, one short review and one guided review per case. These are observations about reports. They do not independently verify defects.

| Case | What the reports showed |
|---|---|
| Marketplace | Both reported the two preselected failure scenarios. They differed in which additional issues they prioritized. |
| Public tools and demo | The short review emphasized model limitations. The guided review also traced browser-generated output. The requested authenticated workflow was absent. |
| Stateful application | Both identified several common risks. Each described additional edge cases absent from the other report. |
| Portfolio site | Both flagged the same contact interaction. The short review covered more release concerns. The guided review cited fresh local checks but drifted into a separate product described in portfolio content. |

The prompts and test execution differed. Matching revisions, settings and budgets were not documented for every pair. There were no repeated trials or independently scored negative controls. No accuracy, superiority or false-positive rate can be inferred.

## v0.2 protocol

No v0.2 runs yet. For comparison with v0.1, keep the exact original prompt frozen. Run the short baseline, v0.1 and v0.2 independently. Give all three the same scope, permissions and test budget. Record scope drift separately from defect detection. Prioritize a new holdout case because pilot results informed v0.2.

**No measured runs yet.** Keep private code, repository names, transcripts and answer keys out of public results.

## Run a fair comparison

1. Select a historical revision with independently verified defects and a corrected revision as a control. Use disposable local copies. Privately record each expected failure, supporting evidence and the assertion that distinguishes the two revisions.
2. Use separate fresh sessions without prior project conversations or the answer key. Keep the revision, model, reasoning settings, available tools, time budget and workflow identical within each pair.
3. Compare this baseline with the unmodified prompt in PROMPT.md. Apply the same read-only and isolation restrictions to both sessions.

   > Review this workflow for production correctness. Report up to five material issues with evidence and a regression test for each.

4. Save the reports privately before scoring. Repeat on the corrected revision. If feasible, run three pairs per revision and alternate which prompt goes first.
5. Match by underlying cause and observable consequence. Count duplicates once. Verify unexpected findings independently before scoring. A new confirmed issue is valuable even if absent from the original answer key. A finding on the corrected revision needs investigation before calling it a false positive.

## Record each run

| Case alias | Revision alias | Model | Prompt | Known issues found / total | New verified | Disproved | Unresolved | Minutes |
|---|---|---|---|---|---|---|---|---|

Report missed known issues separately. Exclude unresolved claims from confirmed counts. Track token usage only when available. Publish aggregate results with sample sizes and limitations. Avoid generalizing from a single project.
