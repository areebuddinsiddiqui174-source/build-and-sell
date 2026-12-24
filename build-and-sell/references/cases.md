Source: Areeb Goes First, Engineering-led distribution, 24 December 2026. Historical research and proposed field test. External assets mentioned are separate.

# Engineering-led distribution · Areeb Goes First

24 December 2026  /  Independent research and private release candidate

Decision. Start with a pull request that needs a reviewer, not a founder who needs an audience. Ask a stranger to predict one observable output before they see the demo. Give them a way to prove the documentation wrong without installing the project. Make the correction part of the next developer’s first run.

The strongest rival is ordinary chat. If a message produces equally specific decisions sooner, publish the question for free and retire the interface for that use case. Keep the software where it measurably reduces facilitation or protects a blind comparison.

[Live creator demo](https://areebuddinsiddiqui174-source.github.io/cold-open/index.html) · [Repository](https://github.com/areebuddinsiddiqui174-source/cold-open) · [Published video and question](https://x.com/areebgoesfirst/status/2135814549756641380) · [Public profile](https://github.com/areebuddinsiddiqui174-source)

## What the evidence can actually answer

A distribution event can end at a view, a successful run, a second task, a patch, or another person’s independent run. These are different outcomes. A public reply confirming a fix is better evidence of use than a thousand stars. A collaborator who contributes every day is still one person. A post can show value before a click while producing no measurable click.

For the clearest sequence, follow Simon Willison below. For the strongest counterexample to activity as a proxy for outside adoption, follow Harrison Chase. For a direct challenge to “just let the code speak”, read Soumith Chintala.

### Method

I queried the public GitHub API for four windows per repository. The oldest 100 combined issues and PRs ordered by creation, the default recent 100 combined records, 100 closed PRs under the endpoint’s default ordering, and 100 commits from the default branch. Deduplication by HTML URL yields 2,576 distinct records across seven repositories. They include 700 commits, 1,316 pull requests and 560 issues. A commit and its PR can describe the same underlying work. I examined selected threads in depth, including 57 comments from seven targeted conversations. I did not manually read every diff. Records are a snapshot of API responses, with possible caching, omissions, repository transfers and deleted history.

The first 700 records contain 359 PRs, 271 merged and 88 closed without merge. Twenty-one issues had zero public comments at retrieval. These are potential missed interactions. No evidence here establishes that a maintainer ignored someone, that a release went unused or that a silent reader got no value.

### The first 100 records in each repository

Each line gives first and last date, merged PRs / submitted PRs, then authors other than the named engineer with at least two merges / at least one. Team members, coworkers, bots and existing collaborators may be included. Repeated authorship is a narrow contribution signal. It does not identify new users.

- nanoGPT · Dec 29 2022 – Jan 30 2023 · 14/44 · 1/12
- llama.cpp · Mar 10–13 2023 · 24/38 · 4/16
- Keras · Mar 28 – May 6 2015 · 32/48 · 6/16
- PyTorch · Aug 15 – Oct 5 2016 · 42/51 · 2/4
- Transformers · Nov 3 – Dec 7 2018 · 23/30 · 2/14
- LangChain · Oct 17 – Nov 9 2022 · 76/79 · 1/5
- LLMs-from-scratch · Sep 28 2023 – Apr 9 2024 · 60/69 · 4/12

Selection problem. Fast repositories reach the cutoff sooner. PyTorch’s sample predates the public launch. Development style, review policy and migration matter. These are not league tables. A second-stage study would align windows around documented public releases, identify pre-existing contributors from prior history, and examine accepted work after 30 days. For inference about X, randomise exposure or collect consented source receipts. Seven selected success stories alone cannot identify causality.

Social evidence. Direct X retrieval was incomplete. I used author-hosted retrospectives, accessible thread archives, dated independent reproductions, release posts, interviews and GitHub discussion. No complete timeline, silent impression denominator, private analytics or historical referral attribution was available. Later posts illustrate technique only. Links to X archives below are labelled. The named engineer is a lens on a team’s work.

## Seven reconstruction files

### 01 · Andrej Karpathy — make the experiment inherited

Observed. The first nanoGPT records include [a 2060 GPU failure](https://github.com/karpathy/nanoGPT/issues/8). Karpathy suggested changes. The user then hit another CUDA problem. [A fine-tuning question](https://github.com/karpathy/nanoGPT/issues/52) had zero comments in the snapshot. Even good teaching leaves hardware and support gaps.

The [build-nanogpt repository](https://github.com/karpathy/build-nanogpt) deliberately uses progressive commits and a [video](https://www.youtube.com/watch?v=l8pRSuU8LLQ). Separate downstream evidence comes from [Keller Jordan’s speedrun](https://github.com/KellerJordan/modded-nanogpt). Its maintainers trace the trainer through llm.c back to nanoGPT. They fix a validation target of 3.28 on FineWeb and specify eight H100s. This is a family tree of reusable code, not a claim that watching a video produced the fork.

In the [October 2025 nanochat thread archive](https://threadreaderapp.com/thread/1977755427569111362.html), the reader knows the hardware class, approximate time and visible end state. The [nanoGPT deprecation commit](https://github.com/karpathy/nanoGPT/commit/3adf61e154c3fe3fca428ad6bc3818b27a3b8291) points onward. A finished teaching artifact can outlive active maintenance.

Mechanism to test. A fixed criterion lets a second person improve the work in their own name. Reputation and expensive compute are rival explanations. Give an unknown developer a tiny CPU-only fixture with a named failing case. If they can reproduce it but nobody proposes a variant, the benchmark may lack stakes. Keep the lesson without running a contest.

### 02 · Georgi Gerganov — turn the first successful user into a guide

Observed. March 10, 2023 brought a bounded claim about running LLaMA on a MacBook. The [March 11 account](https://simonwillison.net/2023/Mar/11/llama/) also records earlier whisper.cpp experience. [Willison ran the 7B model](https://simonwillison.net/2023/Mar/11/running-llama-7b-on-a-64gb-m2-macbook-pro-with-llamacpp/), wrote [his own instructions](https://til.simonwillison.net/llms/llama-7b-m2) and linked them from his merged [dependency PR #6](https://github.com/ggml-org/llama.cpp/pull/6). The same account appears on the independent guide and the upstream fix. The initial discovery source remains unknown.

Where it broke. [Windows build trouble](https://github.com/ggml-org/llama.cpp/issues/2) appeared immediately. Model availability, quantisation, previous porting success and unusually intense demand provide rival explanations. No verified original X launch was needed to observe that chain.

Mechanism to test. Ask a first runner for the exact omitted prerequisite. Add it beside the first command, then check whether a fresh runner succeeds without you. If the next two fail on the same step, the fix is ineffective.

### 03 · François Chollet — make support disappear into the product

Observed. The [early loading problem](https://github.com/keras-team/keras/issues/7) received a [setup.py](http://setup.py) response from Chollet and an affirmative reply from the reporter. A prior [setup request](https://github.com/keras-team/keras/issues/4) shows the need was visible. The [TensorFlow backend announcement](https://blog.keras.io/keras-now-running-on-tensorflow.html) and [April 2016 rewrite](https://blog.keras.io/introducing-keras-10.html) show how the library adapted while preserving familiar use.

A later [2022 thread archive](https://threadreaderapp.com/thread/1571874757582389250.html) credits the implementer of a Stable Diffusion port, lists concrete capabilities and invites code inspection. It cannot explain adoption in 2015.

Mechanism to test. Make requested behaviour the default. Backend momentum and ecosystem demand could have mattered more. Retest the old report on a clean environment. Keep the change only if the original path succeeds and an existing workflow still works.

### 04 · Soumith Chintala — win a narrow community with support

Observed. [August 2016 build discussion](https://github.com/pytorch/pytorch/issues/7) documents an import error and Ubuntu build work. The thread continued attracting reports. In the [January 2017 launch discussion](https://news.ycombinator.com/item?id=13428098), a commenter described plans to move from Chainer. Intent is weaker than migration evidence. The [2019 paper](https://arxiv.org/abs/1912.01703) articulates the imperative programming model.

[Chintala’s 2022 author-hosted thread](https://soumith.ch/blog/2022-01-19-pytorch-retro.md.html) explicitly pairs an early researcher focus with support and energetic Twitter activity. The team’s hope of clearing every issue became unrealistic. Commercial and institutional resources were part of the environment.

Mechanism to test. Start with one class of maintainer, fix the same failure publicly once and watch for reduced repeated questions. A superior debugging experience or employer resources could explain growth. Compare identical docs with and without live assistance. If successful reuse requires you in the room, the service has value but the tool is not self-serve.

### 05 · Thomas Wolf — let users take their existing task with them

Observed. The [early package](https://pypi.org/project/pytorch-pretrained-bert/0.1.2/) ported Google’s BERT to PyTorch. [Multilingual tokenisation PR #2](https://github.com/huggingface/transformers/pull/2) was merged. [SQuAD discussion #3](https://github.com/huggingface/transformers/issues/3) records reproduction questions and differing setups. A common entry point did not ensure identical results.

Wolf’s [May 2019 thread archive](https://threadreaderapp.com/thread/1124263846674345985.html) teaches decoding tradeoffs via papers and code. His [Transformers 1.0 announcement](https://www.linkedin.com/posts/thom-wolf_huggingfacepytorch-transformers-activity-6556995054785835009-3DHq) describes six architectures, 27 weights and a shared API. This was a team effort.

Mechanism to test. Keep the reviewer’s familiar Markdown format and swap only the example. BERT popularity and model supply are rivals. Test whether reviewers reuse a second example with the same structure faster than a new UI. Abandon the format if it hides setup differences that matter.

### 06 · Harrison Chase — provide a runnable answer, then let people remove it

Observed. Of 76 early merged PRs, 63 were authored by hwchase17. In [Cohere PR #33](https://github.com/langchain-ai/langchain/pull/33), mkozakov replaced an unsupported default and another account reported that the change worked. The [conversation-agent thread archive](https://threadreaderapp.com/thread/1611401567156178947.html) moves from reported pain to a collaborator, an example and a notebook.

[Chase’s retrospective](https://www.langchain.com/blog/three-years-langchain) explicitly describes the change after ChatGPT appeared. [Octomind’s contrary account](https://octomind.dev/blog/why-we-no-longer-use-langchain-for-building-our-ai-agents/index.html) and [discussion](https://news.ycombinator.com/item?id=40739982) describe abstractions becoming harder to work through as requirements grew. One exit does not measure overall churn.

Mechanism to test. Publish the complete two-question method alongside the app. If developers retain only the questions, record method adoption separately. Do not claim software retention. Rapid category growth could overwhelm any distribution advantage. Test on an ordinary maintenance task without an AI novelty angle.

### 07 · Sebastian Raschka — make the next lesson a useful return

Observed. [Chapter 2 work](https://github.com/rasbt/LLMs-from-scratch/pull/1) preceded a [notebook failure](https://github.com/rasbt/LLMs-from-scratch/issues/8). The reader suspected an environment mismatch after Raschka replied. They had not isolated it. [A dependency contribution](https://github.com/rasbt/LLMs-from-scratch/pull/10) was merged. Proximity alone does not prove the issue caused that PR.

A [February 2024 chapter update](https://substack.com/%40rasbt/note/c-49337677) directs readers to the [repository](https://github.com/rasbt/LLMs-from-scratch). A [later thread on another book](https://threadreaderapp.com/thread/1961063435707331061.html) demonstrates staged access. A publisher, teaching reputation and a built-in curriculum are rivals to the repo format itself.

Mechanism to test. Close each case with a working exercise and one unanswered edge case for the next reader. If creators wait for Areeb’s next video instead of independently testing another draft, the series has retention while the tool may not.

## The missing control group

A little-known project can borrow an existing task. [Daniel Stenberg recalls](https://daniel.haxx.se/blog/2015/03/20/curl-17-years-old-today/) only a handful of users and contributors for curl in 1998. libcurl later made the capability embeddable. [Linus Torvalds’ early student request](https://www.iitk.ac.in/LDP/LDP/intro-linux/html/sect_01_01.html) addressed a technical community that already shared his problem. [Linux’s later hardware range](https://www.kernel.org/linux.html) is downstream evidence. Neither history establishes a zero-follower count. Both predate X.

Speed can speak, but someone has to answer. [Charlie Marsh](https://astral.sh/blog/announcing-astral-the-company-behind-ruff) describes Ruff as his first experience maintaining open source at scale, identifies adopting projects such as FastAPI and pandas, and credits intensive support. That is evidence of a newcomer to large-scale maintenance, not proof he lacked a network. Compare the public [pre-commit integration](https://github.com/astral-sh/ruff/pull/55). A tool embedded in the next commit gets another use without a campaign.

Reputation cannot force habit. [Google’s account of Wave](https://googleblog.blogspot.com/2010/08/update-on-google-wave.html) acknowledges insufficient adoption despite launch visibility. [Maps co-founder Lars Rasmussen’s contrary interpretation](https://www.theguardian.com/technology/pda/2010/nov/01/rasmussen-google-facebook) points to patience. Neither source identifies exactly why users left. Requiring groups to coordinate is a plausible competing hypothesis. Let one reviewer benefit alone before demanding a team migration.

The inconvenient quiet cases. I retrieved 467 additional release records, capped at 100 per repository. Of these, 223 lacked a reaction count and 41 returned exactly one. [Keras 3.11.3](https://github.com/keras-team/keras/releases/tag/v3.11.3) and [llama.cpp b13663](https://github.com/ggml-org/llama.cpp/releases/tag/b13663) were in that latter group. Release age, cadence and automated installs make these weak measures. nanoGPT and LLMs-from-scratch returned empty release lists despite visible collaboration. Ignored releases cannot be identified from these observations.

## How much credit should X get?

What survived the evidence check. X can identify a frustration, display the result, name a collaborator and distribute a runnable example in one place. In the seven cases there is no complete individual-level chain from a known X impression through repeat use. The strongest observed loop is an independent reproduction that fixes the next person’s path. X could still have initiated it.

What would reverse the decision. Hold the offer constant and vary where qualified reviewers receive it. Record their first source and their decisive source separately. If X-originating reviewers repeatedly deliver more independent reproductions per hour than people already reviewing a PR, put more effort into X. Organic comparisons remain subject to selection. Reposting an identical asset in two places is not random assignment.

Why the stranger moves. A familiar task earns a pause. A checkable output earns a trial. A counterexample earns trust. A shortcut inside the next task earns a return. A useful correction that benefits a colleague earns a referral. Each is a hypothesis about behaviour. Watch for the earliest missing action, then change one thing.

Do not bolt on AI. Let AI group permissioned failures by task, propose a minimal failing example, and propose the shortest docs diff. A human reproduces the failure first. Run the old and changed examples on the same data. Keep original quotes separate from interpretation. Discard suggestions with no reproducible input. This makes a single support answer useful to future strangers without pretending a generated reviewer is a person.

## One developer today

Imagine a maintainer about to merge a CSV utility. With unlimited resources I would put a fresh reviewer on their exact platform, independently reproduce the success case, supply a counterexample and deliver a tested patch before merge. The practical version is a three-line input, a prediction, a verified result and a reusable review question. Nobody needs an account to read it.

Post-sized demonstration. Claim — find duplicated IDs. Input — 42, 55, 42. A “scan complete” message cannot establish that. The working fixture returns ID 42 at records 2 and 4 including the header. Change the last ID to 43 and expect an empty object. Change the ID pair to 01 and 1 and decide if identity is textual or numeric. A ten-second example exposes a product specification question.

### Three mechanisms, one decision

1. Improve the demo. Relay.html opens with the prediction already visible. A clean remix retains the new public demo, never the previous reviewer’s answers. Downloaded source is inspectable. Use only public material. HTML attachments are a trust cost for strangers.
2. Remove the app. Paste the included Markdown into a PR the maintainer already needs reviewed. No new tool or account. A reviewer can peek early. Plain chat with the proof withheld is the strongest alternative when preserving a blind sequence matters.
3. Prevent the problem. Turn the missing proof into an executable fixture before drafting the README. This is the recommended engineering default for a checkable claim. It cannot replace human judgment about the promise itself. For subjective claims, keep the human review.

Actual test. The original and Relay both used the same synthetic CSV promise, output, prediction and reason. At 390 and 1280 CSS pixels the blank original took five button presses to reach the creator report and the prepared variant took two to reach a reviewer card. We counted navigation clicks only. The prepared case shifts author work earlier, the card omits multi-viewer aggregation and plain chat requires no app. A 60% reduction in these selected actions is not a measured time saving. No basis for claiming 100× adoption.

Known failures. An empty prediction was blocked. The intentionally vague output let a simulated reviewer record a mismatch. The automation did not infer that judgment. A literal closing script tag in a remix rendered as text. The prior response was absent from the downloaded file. No HTTP requests were observed in the local flow. The Python example passed five checks. The ledger rejected duplicates, same-day reuse, repeated drafts and missing proof. No direct proof of a real user returning has been received.

## The 90-day field test

Before recruiting. The following gates are prospective decisions, written after interface tests and before any human comparison. Do not change them mid-cohort. A qualified person maintains a developer-facing project, founder demo or technical tutorial, has a real revision due within 14 days, and is based in the US, UK, continental Europe or Australia by voluntary report. Audience geography is a recruitment goal. Do not infer it from handles. Keep existing friends and followers separate.

Days 1–7 · Dec 24–30. Start with the first willing maintainer. Offer a useful review, independent of publicity. Find a fresh target reader. Use a real, safe title and terminal output. First ask what would prove it. Only then show the output. Ask which exact line changed the reader’s mind. Allow an explicit keep decision. Record total author time, including setup, recruitment, troubleshooting and follow-up.

Days 8–21 · Dec 31 – Jan 13. Seek 24 qualified maintainers, six per regional stratum, three per arm in each. Use a pre-shuffled allocation within regions. Each maintainer gets one route only. Balance project type where feasible. A uses chat with the reveal withheld. B uses the prepared card with the same questions. For a separate matched usability check, use the same material and fresh readers across arms. Do not combine synthetic exercises with the adoption cohort. Keep one case per person for the first-use denominator. Wait 14 days after exposure for voluntary repeat use. No reminders to perform the action.

Days 22–45 · Jan 14 – Feb 6. A successful activation requires actual feedback from another reader plus a recorded keep/change decision referencing a concrete line. Have a blinded second reader inspect redacted decisions. Compare qualified activations per exposed maintainer and total founder minutes per activation. For repeat use count a later independent, distinct eligible task within the fixed follow-up. Separate method and tool reuse in the evidence notes. No eligible second task is censored, not proof of abandonment.

Gate. Prefer Relay for another cohort only if at least 8 of 12 exposed maintainers activate, at least 3 return unaided, and it yields at least two more activations than chat without increasing founder time per activation. If chat ties activation and takes less time, stop promoting the app for this task. If both miss six activations, inspect the last three failures and test the PR-native fixture instead. If fewer than 24 qualify, report the actual denominators and defer the comparative verdict. These are resource rules, not significance thresholds.

Days 46–70 · Feb 7 – Mar 3. Test the winning method against the PR template on new work. When two independent failures share a cause, publish a minimal reproducible case and one fix only with permission. Ask a different person to rerun the example. Track accepted changes and the first time an independent person uses a referred case. Credit contributors by opt-in only.

Days 71–90 · Mar 4–23. Stop new recruitment early enough for complete follow-up. Recheck the first maintainers. Publish failures and uncertainty alongside confirmed returns. Do not count a different reviewer repeating Areeb’s own demo as an independent return. Keep the separate season scorecard intact. Revenue and personal wealth cannot be inferred from engagement.

### Measurement contract

Use the included local ledger. Keep identities in a private mapping. Only log permissioned evidence. Count one unique, confirmed qualified exposure per person, no raw views. A contribution needs an accepted change or reproduced case with a unique artifact ID. A referral needs a different qualified person who actually activates and confirms the referral. Credit the originating arm. Track cash and time separately. If valuing time, declare an hourly rate in advance. Total cost per activation equals cash plus hours times that rate, divided by distinct activations. No denominator means unknown.

Ceiling. If 8 in 12 already activate, even perfect activation offers 1.5×. A hundredfold rate improvement is impossible from any baseline above 1%. The plausible gain is removing repeated live explanation. Measure the number of independent successful uses per founder hour, including maintenance. If the same question returns after the docs fix, it did not disappear.

Current observation. The public Cold Open repository returned zero open issues at the check. The X post and video were observed on the public page. Neither establishes qualified impressions, activation, repeat use, referrals or sales. No fresh public outreach or extra posts were sent for this study.

### What to do with the next reply

1. Ask for the smallest public input and what should have happened. Offer the answer in the same thread if authorised.
2. Record whether the failure is expectation, setup, output or trust. Preserve the strongest contrary explanation.
3. Draft one example with a failure and a successful check. Reproduce before publishing. Replace instructions with a default when possible.
4. Give the next person a clean copy. Confirm whether they could act without you. A useful shared fix, a linked test and a documented return become the next episode.

# Drafts only · choose one after the case is appropriate

## 1 / No click needed

Your CLI says “Scan complete.”

Test it with this three-row file:

id

42

55

42

Can I tell which ID repeats and where?

Try showing “42 → records 2 and 4” before the feature list. Count the header as 1.

What would make that output wrong for your data?

## 2 / A maintainer can steal this

Paste this into your next README review:

“Read only the first sentence. What output would make you trust it?”

Hide the screenshot until they answer.

If two people expect different things, check the promise before polishing the demo.

## 3 / Public falsification

I built a first-impression tool. The strongest competitor is a text message.

Same claim. Same output. Fresh reviewers.

If chat produces an equally useful edit faster, I’ll keep the question and drop the interface.

What would count as a useful edit on your team?

## 4 / Research artifact

I checked LangChain’s first 100 GitHub issues and PRs together. Of 76 merged PRs in that window, 63 came from Harrison Chase.

A busy repo can be one person building fast.

Which outside change made your project useful to someone new?

## 5 / Reproducible invitation

A CSV tool reports 42 twice. Now give it 01 and 1.

Should they match?

For an employee ID, probably no. For a number, maybe yes.

That one tiny fixture forces a product decision the word “duplicate” hides. Which input would break your README?

