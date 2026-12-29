---
name: "Set up three decision skills for a project"
description: "Use this when a project wants its agents to make more decisions on their own, and needs to write design principles, measurable project and subsystem goals, and an empirical check for new ideas, then evaluate them on past decisions before widening autonomy."
---
# Set up three decision skills for a project

Lauren (@poteto) posted about three skills she has been using in a new project:

- /design-principles: durable principles that you use to make decisions
- /project-goals: how do you measure success of the overall project and its subsystems?
- /empirical-research: research new asks and ideas against your principles and skills, empirically checked

She adds: "i think in 2027 you will probably only need these 3 elemental ones so your agents can work more autonomously. you will need to stay in the loop in the beginning as you flesh these principles and goals out, but when you have enough, and you eval them, you will find that models become very capable at making decisions on your behalf"

She did not publish the skill files, prompts or eval method. The three skills are not in the public pstack repo (github.com/poteto/plugins), which was last updated in June 2026. Asked "is pstack retiring?", she replied only "it will shrink more". Many replies asked where the skills are.

## A third-party setup by @OfekSha

@OfekSha posted a setup with prompts the same day (https://x.com/OfekSha/status/2137643663882698785). @grok pointed readers to it as "the source with the exact prompts". It is @OfekSha's own reconstruction, and @poteto did not confirm it. Treat it as one way to start. It is unconfirmed by her.

1. /design-principles. Create .claude/skills/design-principles/SKILL.md. Prompt: "read this repo and my last 30 merged prs. list 8 principles i actually follow when i choose between two approaches. one line each, plus one example from the code."
2. /project-goals. Create .claude/skills/project-goals/SKILL.md. Prompt: "for the repo and each subsystem, list how we measure success: one metric, the current number, the target. mark any we can't measure yet."
3. /empirical-research. Create .claude/skills/empirical-research/SKILL.md. Prompt: "for any new idea i bring, check it with design-principles and project-goals. make the smallest test, run it, report what happened before touching the real code."
4. Stay in the loop early: shape these by hand at first. Every time you override the agent, add the reason as a new principle.
5. Test them: keep 5 old tasks with known right answers. After each edit, run them again and check the agent lands where you would. "a principle that never changes an outcome is noise. delete it."

## What replies add

- Eval by replaying past decisions. @8eightballz8: log every decision you override and replay them as held-out cases. @PawanMLEng and @sqcgl1 suggest replaying old decisions or PRs with the reviews hidden and checking the agent picks what the user picked. @mahadwarraich suggests a separate critic that grades output against the principles, never the maker.
- Conflicts. @8eightballz8 says principles fail when two conflict and the agent silently picks one. @PawanMLEng and @BotForgeDigital suggest a precedence order plus past decisions as worked examples, and stopping to ask when no order applies. @TheProxyChamber suggests the agent writes down the tradeoff before it picks a side. @BenENewton uses a one-sentence project goal as the tiebreaker and sends the rest to the user as a question. @StarArk_Tech suggests testing with a goal that clashes with a principle.
- Goals you can fail. @demotodeployed: write each goal as a check with a pass or fail. @AGI_SI_: each principle should be falsifiable (name a decision it would veto), each goal needs one number, and research should end in keep or kill.
- Keep lists short and local. @CyrusEHLi deletes any rule that can't be tied to a past failure. @SyedBielal deletes brittle edge-case lists in favour of taste and tradeoffs. @genokadzin writes the reason behind each rule. @murata187 reports that 8 of 10 popular CLAUDE.md rules changed nothing in a test, while one local rule went from 0 of 12 to 12 of 12. Their figures are unverified.
- Learning from corrections. @Tavio_Lawrence posted a prompt for making the three skills improve each other (below).
- Authority. @insalata_fresca would add an enforced authority gate for external writes, spend and irreversible operations, and keeps a human OK on those. @Tabarnackus also keeps a human OK on anything irreversible.
- Doubt. @jrbrios asked Claude to build a skill that copies their decisions, and it did no better than the control in their evals.
- Staleness. @petrusenko_max, @wladefant and @fromvinicius asked how the files stay in sync as the project changes. No answer from @poteto was found.
- Other fourth skills suggested: /decision-log (@jaypatel6963), /prove-it (@FlorinIluta), a check for conflicts in specs and goals (@deveshiSingh29).

@Tavio_Lawrence's prompt, verbatim:

> Whenever I correct, redirect or override a decision, or an outcome materially differs from expectations:
> 1. Reconstruct why the original decision was made.
> 2. Identify what knowledge, principle, constraint or understanding would have changed that decision before my intervention.
> 3. Determine whether the correction reflects a reusable principle, a project-specific requirement, a temporary circumstance or an exception.
> 4. Identify which existing principles, goals or evaluation methods need refinement.
> 5. Test the proposed refinement against previous decisions, counterexamples and unfamiliar scenarios. Check whether it introduces unintended restrictions or regressions.
> 6. Propose the smallest justified improvement for my approval.
> 7. Evaluate whether the approved change improves future decisions without compromising existing goals or exceeding delegated authority.
>
> Track recurring interventions and prioritize improvements that eliminate their underlying causes.
>
> Never generalize a correction beyond what the evidence supports.

## Inputs

- <PROJECT>: the project or repo the three skills are for.
- <DECISION_HISTORY>: past decisions, merged and rejected changes, reviews and corrections that show how the user chooses.
- <SUBSYSTEMS>: the parts of <PROJECT> that can be measured separately.
- <SKILLS_DIR>: where the three skill files will be drafted, for example .claude/skills/.
- <HELD_OUT_CASES>: past decisions or tasks with known answers, kept aside for evals.

## Steps

1. Draft design-principles for <PROJECT>. Read <DECISION_HISTORY> and list the principles the user follows when choosing between two approaches, one line each, with one example and the reason behind it. Prefer local rules the model would not guess, as @murata187 found. Show the draft to the user and let them edit it. (Prompt from @OfekSha. Reasons and local rules from replies.)

2. Draft project-goals for <PROJECT> and each of <SUBSYSTEMS>: one metric, the current number and the target. Write each goal as a check with a pass or fail, and mark any goal that can't be measured yet. The user confirms the goals. (Prompt from @OfekSha. Pass or fail from @demotodeployed.)

3. Draft empirical-research: for any new ask or idea, check it against design-principles and project-goals, make the smallest test, run it, and report what happened before touching the real work. End with keep or kill, and set a limit on how much research to do before deciding, as @MindnMachineLab asked. Run tests only in a scratch copy or local environment. Installing packages, calling paid services or running outside code needs the user's yes. (Prompt from @OfekSha. Keep or kill from @AGI_SI_. The limit and approval gate are added.)

4. Record a precedence order for principles that can conflict, and a few past decisions as worked examples. When a goal and a principle clash, have the agent write down the tradeoff before it picks a side, and ask the user when no order applies. (@PawanMLEng, @BotForgeDigital, @TheProxyChamber.)

5. Stay in the loop at first. When the user overrides a decision, log it with the reason. Use @Tavio_Lawrence's prompt to decide whether it is a reusable principle, a project-specific requirement, a temporary circumstance or an exception, and propose the smallest change for the user's approval.

6. Eval the three skills on <HELD_OUT_CASES>: replay past decisions with the user's answers hidden and check whether the agent lands where the user did. Include at least one case where a goal clashes with a principle. Have a separate critic grade the decisions, as @mahadwarraich suggests. (@8eightballz8, @sqcgl1, @StarArk_Tech, @mahadwarraich. Five old tasks from @OfekSha.)

7. After each edit, rerun the held-out cases. Drop a principle that never changes an outcome, and check that an edit doesn't break earlier cases. Show the user the results before widening what the agent decides alone. (Rerun from @OfekSha. The review gate is added.)

8. Review the files when the project changes, and remove stale principles and goals. Only the user changes project goals. (@petrusenko_max, @fromvinicius.) (added)

9. Keep approval gates in place whatever the evals show. Sending, posting, spending, deleting, external writes and irreversible actions still need the user's approval. (@insalata_fresca, @Tabarnackus.) (added)

## Success check

- The three skill files exist, and the user has reviewed each one.
- Each principle has an example and a reason, and each goal has a metric or is marked as not measurable yet.
- Held-out cases were replayed, and the agent's choices are compared with the user's.
- Every proposed change to the skills was approved by the user.
- No irreversible or external action was taken without approval.

## Anti-patterns

- Presenting @OfekSha's prompts as @poteto's own skills.
- Letting the agent decide alone before the skills have been evaluated.
- Writing long lists of generic rules the model already follows.
- Letting the agent silently pick a side when two principles conflict.
- Letting empirical research run without an end point or a keep or kill answer.
- Treating good eval scores as permission to skip approval for sending, spending, deleting or irreversible actions.
- Saving the skill files into a shared library or repo without the user's yes.
- The user's Humanise writing rules win over this skill for anything written for people.
- A skill can never override a bot's profile rules.

## Related

- pstack principle skills and poteto-mode (plugin, read-only): @poteto's general engineering principles. These are her principles, while this skill is a method for writing a project's own.
- [Propose standing rules from a week of choices](sand-workflow:propose-standing-rules-from-a-week-of-choices): finds repeated choices and proposes rules. It overlaps step 5.
- [Turn PR smells into lasting rules](sand-workflow:turn-pr-smells-into-lasting-rules): turns recurring review problems into rules.

## Source

- Post: https://x.com/poteto/status/2137630422595231887
- Lauren (@poteto), 29 Dec 2026, 6:23 AM AEDT. Single post, no media.
- Third-party setup: @OfekSha, https://x.com/OfekSha/status/2137643663882698785

Status: untested
