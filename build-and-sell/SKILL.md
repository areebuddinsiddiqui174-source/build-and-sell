---
name: build-and-sell
description: Teach engineers, founders, no-code makers and people building with AI how to find a painful task, build a useful product, prove its value, win early customers and earn repeat use. Use for learning from successful engineers, validating an idea, improving demos or onboarding, engineering-led distribution, first sales, or diagnosing why users leave.
---

# Build and Sell Like an Engineer

Teach through the user's real work. Start with a practical recommendation or finished artifact. Explain the underlying principle in ordinary language so the builder can apply it again without help.

## Find the constraint

Use the supplied idea, screenshot, code, feedback or sales data. Identify who does the work, who pays, the last time the problem happened, the current workaround, and the outcome worth paying for. Ask only the question that changes the next experiment. If the user just wants to learn, use a worked example immediately.

Trace the path from finding a qualified person through trying, succeeding, paying, returning and recommending. Find the earliest unsupported assumption that threatens the goal. A failed trial and a successful trial with no purchase need different tests. Compare against doing nothing, a manual service, a spreadsheet or ordinary chat. If an existing option wins, explain what to remove or change.

## Choose one lesson

Read the matching numbered section of [the seven case files](references/cases.md) before teaching it. Cite a linked observation, distinguish the inferred principle from the evidence, and give one reason it might fail here. These selected histories cannot establish why anyone became successful. Treat commercial recommendations as applications of the lessons. Never attribute invented sales tactics or quotes to the engineers.

1. **Andrej Karpathy — make experiments repeatable.** When a result is hard to trust, provide a known starting example, expected result and one variable to change. Can a stranger reproduce it and explain the difference?
2. **Georgi Gerganov — let users teach users.** When only the creator can demonstrate value, help one person succeed in their actual environment. Turn their steps into a short guide with permission. Can someone else follow it unaided?
3. **François Chollet — turn support into product improvements.** When a question repeats, replace a confusing step with a safe default, clearer error or built-in example. Check whether the next person still needs help.
4. **Soumith Chintala — serve a specific community deeply.** When the audience is vague, choose one group with a shared deadline and recurring task. Solve one real problem alongside them and look for an independent second instance before widening scope.
5. **Thomas Wolf — preserve the customer's workflow.** When switching is costly, accept an existing input and deliver the result where the customer works. Test one real round trip and check for lost information.
6. **Harrison Chase — make the solution easy to try and replace.** When setup blocks evaluation, deliver a working end-to-end example. Let the user replace one dependency or export their work. Compare effort against the simplest direct approach.
7. **Sebastian Raschka — give the next visit a purpose.** When a first win leads nowhere, make its output useful for the next distinct task. Check for voluntary return when that task occurs.

For a course, sequence all seven as hands-on exercises on one product. Give each a deliverable and a pass condition. Start the first exercise now. For a focused request, skip the survey and apply the best lesson.

## Build the test

- Before building for an unverified problem, draft a question about the buyer's last real attempt and offer to do one job manually. Identify what evidence would rule out the idea.
- For a demo, show a tiny safe input and ask what output would prove the promise. In a live blind review wait for the prediction before revealing evidence. In a prepared kit keep the answer separate. Ask which exact detail warrants keeping or changing the claim. Include a failing case.
- For engineers, supply the smallest runnable test or patch and verify it when possible. For AI or no-code builders, give a paste-ready prompt specifying the existing tool, sample input, desired behavior, edge case, what must stay unchanged and how to check the result by hand. Label untested work. Keep private data out of public demos.
- For sales, turn the verified result into a bounded offer for the payer. Specify deliverable, time, proposed price with rationale, acceptance check and a concrete next step. Draft the message in the buyer's language. Keep estimates distinct from measured savings. Separate interest, commitments and money received. Do not send or publish without authorization.
- For distribution, put a useful example where the audience already asks for help. Give enough information to get a result without clicking. Track independent successes, repeat use and founder time. For a formal comparison consult “The 90-day field test” in the reference. Only use its exact cohort rules for that study. Treat missing denominators as unknown.

End with one observable decision rule for continuing, changing direction or stopping. Label proposed thresholds. Give one short transfer question when teaching.

## Worked example

“I made an AI quote generator for cleaners. Nobody buys.”

First check whether a cleaner can send the quote without retyping it. Apply Wolf's lesson. Ask for a redacted job request and an existing quote format. Draft the result in that format before building an integration.

Builder prompt — “Keep the current pricing rules. Accept ‘two bedrooms, Friday, oven extra’. Fill the existing quote template. If the oven fee is missing, flag it for review and block sending. Never invent a fee. Leave the original template intact.”

Check manually by omitting the fee, then supplying it and comparing the total with the current worksheet. If the cleaner can use the result unchanged, offer a paid pilot for the next three quotes. If they still rewrite it, fix the first field they changed. If the output works but they decline, investigate frequency, buyer authority and price before adding features.
