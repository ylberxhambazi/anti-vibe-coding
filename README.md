# Anti-Vibe Coding

Three copy-and-paste prompts for reviewing code with an AI coding agent.

**Find a failure, challenge the claim, then check whether the fix actually works.** Use any step on its own. No installation required.

| What do you have? | Open and copy | What you get |
|---|---|---|
| A workflow you want reviewed | [Audit](prompts/audit.md) | Prioritized findings with evidence and testable claims |
| A bug report you want to challenge | [Verify](prompts/verify.md) | A verdict for each claim, including false positives and unknowns |
| A patch or candidate revision | [Review Fix](prompts/review-fix.md) | Before-and-after evidence, regression checks and a merge recommendation |

## Start in a minute

1. Open the relevant local project in a coding agent you trust. For a split application, make both authorized repositories available in the same session.
2. Copy one prompt from the table. Append a plain-language request like the ones below.
3. Read the evidence before acting. The prompts ask for a report and leave implementation to you.

### Audit a single workflow

> Review what happens when a visitor changes the selected service after preparing an email draft. Stay local. Do not send email.

### Verify a specific claim

> F1 claims the prepared email still contains service A after the visitor switches to B. Check whether a shared input listener already invalidates the link. Use a disposable browser test if available.

### Review a proposed change

> Compare the working tree with HEAD for F1. After switching to B, the old draft must be unavailable. Preparing again must produce B in both subject and body. Check that preparing a draft without changing service still works.

These examples illustrate the same scenario. They do not assert that a particular application has this bug. [See a worked example](EXAMPLE.md) including what to do if the claim is disproved.

## Keep the context small

For an independent review, start a fresh session. Paste the next prompt and only the relevant handoff block from the previous report, including repository revisions. An existing issue or pull request description works too. If Verify disproves the claim, close it or narrow it before spending time on a fix.

For two repositories, append the local paths and the workflow. For example, “The UI is in ../store-web and the API is in ../store-api. Trace checkout across both. Static inspection only.” The agent should identify each revision independently.

## What the labels mean

A failure reproduced with a fake provider establishes what happened at that boundary. It cannot establish what the real provider did. A code-supported finding still needs a runtime check when behavior depends on the environment. A claim that cannot be tested may remain inconclusive.

Use only approved tools and repositories. Remove production credentials and restrict execution permissions. Prompt instructions do not enforce isolation. Avoid sharing private code, logs or identifying details in public issues.

## Project status

v0.3 is experimental. Earlier comparisons informed the design. The complete three-step workflow has not been independently benchmarked. [Pilot notes](BENCHMARKS.md) · [Changes](CHANGELOG.md) · [MIT license](LICENSE)

The original [PROMPT.md](PROMPT.md) link remains a complete copy of Audit. Keep it identical to [prompts/audit.md](prompts/audit.md) when contributing. For feedback, share a minimal synthetic example, the expected result and the check that changed your conclusion.
