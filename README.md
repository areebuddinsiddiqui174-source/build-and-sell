# Build and Sell Like an Engineer

Bring one product and the last thing a real user did. Get one experiment that could change what you build next.

[Try the interactive demo and download the ZIP](https://areebuddinsiddiqui174-source.github.io/build-and-sell/) · [Read the instructions](build-and-sell/SKILL.md) · [Explore seven case studies](build-and-sell/references/cases.md)

## Try it in a minute

Import the ZIP into a skill manager that accepts SKILL.md packages, or copy the unpacked build-and-sell folder into your project's .agents/skills/ directory for Codex. Start a new session and paste this example.

> Use $build-and-sell. I built a quote generator for cleaners. Three cleaners tried it. All three copied the result into a spreadsheet before sending. What should I test before building an integration?

**Expected direction** — Ask for a redacted worksheet. Fill one quote in the existing layout. Watch what the cleaner edits before sending. If the oven price is missing, flag it and hold the quote. A made-up fee fails the test.

**Change one fact** — All three sent the quote unchanged but declined the paid plan. Now ask how often they quote and who approves purchases. If the answer still recommends a spreadsheet integration, the skill missed the change.

## What the research supports

[Hugging Face Transformers](https://github.com/huggingface/transformers) is one of seven projects studied. The case files distinguish historical observations from hypotheses you can test. They do not establish what caused adoption.

## Report a result

Share the task, first step you changed, whether you completed it without help and whether you returned on the next job. Remove customer information. Track time spent helping separately.

For the optional field test, keep a private log with these columns. The original research notes refer to a local ledger. No customer records are included.

```csv
date,anonymous_id,cohort,task,first_success,unassisted,repeat_use,founder_minutes,artifact_id,referral_id,cash_received,currency
```
