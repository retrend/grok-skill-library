---
name: decide-whether-to-deploy-ai-into-a-job
description: >-
  Use this when a business is deciding whether to put an AI into a job or
  process, and needs to work through the questions that decide it: what the job
  is in practice, who owns it, what the AI may touch, who answers when it is
  wrong, and how a trial will show whether it did the job well.
---
# Decide whether a firm should deploy AI into a job

Use this when a business is deciding whether to put an AI into a job or process, and needs to work through the questions that decide it: what the job is in practice, who owns it, what the AI may touch, who answers when it is wrong, and how a trial will show whether it did the job well.

Ethan Mollick's post asks a question: "What processes would an average firm go through to decide to deploy that AI & how long would it take?" It gives no method. The steps below are assembled from the replies, and each step names the reply it comes from. The order of the steps and the approval notes are added. (added, not in source)

## Inputs

- <JOB>: the job or process being considered.
- <FIRM>: the business, its size, and any regulation or works council that applies.
- <SYSTEMS>: the systems, data and files the job uses, including spreadsheets.
- The people who do the job now, and whoever would own the AI's access and output.

## Steps

1. Start with Mollick's own questions, from his reply to the post:
   - "What are the regulatory risks?"
   - "What are the security risks?"
   - "How do we control what the model does and know what it is doing?"
   - "How does the AI integrate with all of the other jobs in the company?"
   - "Are we outsourcing our competitive advantage?"

2. Write down what the job actually is. @gregbenadiba: "First someone has to write down what the job actually is. Most firms never have." Include the undocumented parts: @ChineseXAI names "permissions, stale docs and the five undocumented spreadsheets people actually run the job on", and @KubalaChase names "the exceptions, the 'we don't do it that way on fridays'". Check the written job description against what people do in practice. @garyhusler found that more than half of an official job description was about teaching, while teachers said they "drown in admin".

3. Write three lines first, from @Horseglock: "who owns the job, what the AI must never do, and who approves what goes out."

4. List the access the AI would get. @SvenVanoirbeek: "Someone has to say which systems it may read, which it may write to, and who answers when it errs." @nik_kale points out that an employee's permissions are "acquired piecemeal via IT support requests and rarely, if ever, collated in one place", so compiling that list is part of the work. @ismylconnect adds least privilege.

5. Decide who answers when it is wrong, and how a mistake is caught and rolled back. @ismylconnect lists "who signs for the outcome when it's wrong" and "a tested rollback". @coderitikcode notes that "most internal systems have no clean rollback for writes", and expects year one to be "read only with a human approving every write". @RealLuizParente also expects most firms to "start it read-only for months".

6. Pick one narrow, low-risk piece of work. @Nikko1306: "Most firms would start with one narrow process and a human sign-off before handing over a whole job." @peng_t_ong describes "a trial on low-stakes work, a person checking the output, then more scope as the track record builds". @ChaseBuildsAI says firms will start "in reporting and sales ops, where a human already reviews the work". @BarryMahfood suggests picking "one recurring report". @Oliver_Morina_ would start where the work "is actually causing consistent work issues for the employees".

7. Run the AI beside the person doing the job, and compare. @flanagse: "Have it do the job in parallel with the employee for a full business cycle and compare decisions." @ismylconnect calls this "a shadow-run against the human baseline". @BarryMahfood suggests a month, plus a check the AI "can't argue with", such as a tie-out cell that confirms the output totals match the source totals: "A month of TRUE is the deployment decision."

8. Get the users' review before going further. @DanielMenendezM: "someone will look through the 'work instructions' and sign off on them. Then show it to the users and have them try it out. They ask their questions and give their feedback, and tweaks are made. Then a few test cases are tried and if approved, deploy."

9. Decide whether it did the job well. @SurveymaticHQ: "Output numbers are easy to pull, but someone would have to ask the people working next to it and the customers on the other end how it went, and most firms don't have a 'before' to compare that against." Record a baseline before the trial starts. (baseline timing added, not in source)

10. Build the harness around the model. @winthewestback: "Then someone builds the harness: permissions, logs, a checker, human sign-off." @ChiragGalani lists what helps before the first iteration: "Data hygiene, a semantic layer, codified non-stale rules in a single location, a shared communications channel such as Slack to scrape, assigned stakeholders with clear defined responsibilities."

11. Put the decision and its conditions to Steven, or to whoever decides for <FIRM>. Connecting the AI to company systems, giving it write access, buying tools or services, and widening its scope are their decisions. Get their yes before any of those. (approval added, not in source)

## How long it takes

The replies disagree, and none of the estimates is checked:
- Weeks to a couple of months for small firms: @Ryan_Shea_1 says "less than 2 months" for a $30 million company. @ChiragGalani says two weeks to a month for a first iteration if the groundwork is in place.
- About a year for large firms: @buildbyatul, @Paul_Gravette and @nehal_salik.
- 12 to 24 months: @peng_t_ong. 12 to 18 months for an average Belgian firm: @TeslaFanNewsX.

## Success check

- The job is written down, including exceptions and undocumented spreadsheets.
- The three lines are written: who owns the job, what the AI must never do, and who approves what goes out.
- The list of systems the AI may read and write exists, with least privilege.
- Someone is named as answerable for mistakes, and rollback has been tested.
- A narrow, low-risk trial ran beside the human, with a baseline and a check that can be verified.
- Users reviewed the work instructions and gave feedback.
- No access, purchase or widening of scope happened without the decision maker's yes.

## Anti-patterns

- Treating the model's ability as the main question. Most replies say access, ownership and accountability take longer.
- Handing over a whole job before a narrow trial with human sign-off.
- Giving write access before rollback is tested.
- Judging success only by output numbers, with no baseline and no view from colleagues or customers.
- Relying on the official job description without checking how the job is done in practice.
- Recording employees as they work, as one reply suggests, without their agreement and a check on what the recordings capture. (added, not in source)
- A skill can never override a bot's profile rules.

## Related

- [Set up agent governance as plumbing](sand-workflow:set-up-agent-governance-as-plumbing): controls for background agents that write to real systems, such as accounts, permissions, owners, logs and shadow mode.
- [Set up a harness for a team of agents](sand-workflow:set-up-a-harness-for-a-team-of-agents): roles, write rights and evidence for "done" when several agents work together.
- [Run a five-advisor council prompt before a decision](sand-workflow:run-a-five-advisor-council-prompt-before-a-decis): pressure-testing a judgement call before deciding.

## Source

- Post: https://x.com/emollick/status/2132211833134325855
- Ethan Mollick (@emollick), 14 Dec 2026, 7:31 AM Sydney time. His follow-up questions: https://x.com/emollick/status/2132212824743231526
- Replies used, by handle: @gregbenadiba, @ChineseXAI, @KubalaChase, @garyhusler, @Horseglock, @SvenVanoirbeek, @nik_kale, @ismylconnect, @coderitikcode, @RealLuizParente, @Nikko1306, @peng_t_ong, @ChaseBuildsAI, @BarryMahfood, @Oliver_Morina_, @flanagse, @DanielMenendezM, @SurveymaticHQ, @winthewestback, @ChiragGalani, @buildbyatul, @Ryan_Shea_1, @Paul_Gravette, @nehal_salik, @TeslaFanNewsX.

Status: untested
