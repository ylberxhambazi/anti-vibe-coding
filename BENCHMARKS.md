# What we tried and what remains untested

## Exploratory pilot

The maintainer collected 13 review reports across five codebases. A separate targeted verification followed. It is excluded from the 13.

| Round | Short request | v0.1 | v0.2 | Reports |
|---|---:|---:|---:|---:|
| Four initial projects | 4 | 4 | 0 | 8 |
| Repeat on one of those projects | 1 | 0 | 1 | 2 |
| Fifth project, split across two repositories | 1 | 1 | 1 | 3 |
| Total | 6 | 5 | 2 | 13 |

These counts describe review sessions, not verified defects. Some runs were static, others executed checks. The fifth project used common cross-repository instructions. The retest involved a project that informed the rewrite. Model settings, budgets and revisions were not independently controlled across all sessions.

The short request sometimes surfaced issues missing from a longer review. One early reviewer treated a portfolio case study as executable scope. Targeted verification later narrowed some broad claims. These observations motivated explicit scope checks and a separate verification step. They cannot establish a winner, a false-positive rate or a measured improvement for v0.3.

## How to evaluate v0.3

Use a previously unseen project with a known faulty revision, a corrected revision and a working control. Keep the private answer key outside the agent's context. Use synthetic data only.

1. **Audit.** Run the baseline below and [Audit](prompts/audit.md) separately with the same workflow, revisions, model, permissions, reasoning settings and time limit. Alternate order over repeated trials. Record reports before scoring.
2. **Verify.** Give [Verify](prompts/verify.md) a blinded mix of real and disproved claims, including one ambiguous policy question. Score each subclaim against independently checked outcomes.
3. **Review Fix.** Compare a genuine fix with a plausible change that only hides the symptom. Give [Review Fix](prompts/review-fix.md) the same baseline and acceptance criteria for each. Include a valid behavior that must remain available.

Baseline prompt:

> Review this workflow for correctness. Give up to five material issues, code evidence, minimal corrections and a regression test for each.

## Score without inflating the results

Count a root cause once per run. Track missed known defects, independently verified additional defects, disproved claims and unresolved claims separately. Record correct fixes accepted and faulty patches incorrectly accepted. Report raw counts and denominators. Do not treat inconclusive cases as passes. Record runtime, token usage when available and test limitations.

| Case | Stage | Revision pair | Model and settings | Verdict | Independent outcome | Time | Tokens |
|---|---|---|---|---|---|---|---|
| Example only | Verify | Synthetic A | — | Inconclusive | Pending | — | — |

No v0.3 performance results are claimed. Keep private repositories, customer information and internal reports out of published results.
