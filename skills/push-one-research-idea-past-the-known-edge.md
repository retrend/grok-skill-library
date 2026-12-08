---
name: Push one research idea past the known edge
description: >-
  Use this when an agent is about to research, investigate or run an experiment
  loop and tends to spread effort over many shallow directions. Load Viv's
  /research-depth skill so it picks one idea and pushes it past the edge of what
  is known.
---
# Push one research idea past the known edge

Use this when an agent is about to research, investigate or run an experiment loop and tends to spread effort over many shallow directions. Load Viv's /research-depth skill so it picks one idea and pushes it past the edge of what is known.

## Inputs

- `<RESEARCH_QUESTION>`: the topic or question the research should answer. The agent turns it into one idea in step 2.
- `<MATERIAL>`: any papers, notes, data, code or earlier results you already have. Optional.
- `<OUTPUT>`: the form of the report, such as a short memo, a notebook summary or a research post. Optional.

## Steps

1. Load the skill text below as the agent's instructions for the research task. Paste it into the prompt, or save it as a skill file in the agent's skills folder. Saving a new skill file needs Steven's yes. Do not run the repo's install commands. (added, not in source)

The skill, quoted from the screenshot in the post:

```
---
name: research-depth
description: Do research the way a good PhD student does. Pick one idea and push it past the edge of what is known, instead of spreading effort across many shallow directions. Use for any research, investigation, or experiment loop.
---

# Research depth

Picture all of human knowledge as a circle. Research makes a small dent in its boundary. ([Matt Might, The Illustrated guide to a Ph.D.](https://matt.might.net/articles/phd-school-in-pictures/))

Agents default to breadth. They add another direction, another option, another section. That never reaches the boundary. Good research is depth: obsessively push one idea until it moves past what is known.

## Before starting, answer

- What is the one idea? Write it as one sentence. If you can't, you haven't picked yet.
- Where is the edge for this idea? What is the strongest known result, and what has nobody shown?
- What single result would move that edge?

## While working

- **Go one layer deeper before going one step wider.** Every next step should sharpen the same question. A new direction needs a reason stronger than "it's related."
- **Explain it simply first.** Say what is known in plain words before building on it. If the simple version is shaky, the deep version will be too.
- **Read to find the edge, not to survey.** Read the closest work until you know where it stops. Skip the rest.
- **Park tangents, don't chase them.** Write them in a short list at the end. Don't act on them.
- **Let evidence pick the next step.** Run the experiment, derive the bound, find the counterexample. Each result decides what to push on next.

## When reporting

- Lead with what is now known that wasn't before, and the evidence for it.
- Cut anything that doesn't support that one result: related-work tours, "also consider" sections, lists of options.
- If you didn't reach the edge, say how far you got and what blocks the next layer.

## Check before finishing

Would the report be shorter and say more if it dropped half its directions? If yes, drop them.
```

The linked GitHub file is a shorter edit of the same skill. It drops "They add another direction, another option, another section." and "A new direction needs a reason stronger than 'it's related.'". It adds one clause the screenshot lacks: "let a negative result falsify the idea instead of rationalizing it". Add that clause after "Let evidence pick the next step" if you want both.

2. Before starting, get the agent to answer the three opening questions for `<RESEARCH_QUESTION>` in writing: the one idea in one sentence, where the edge is, and the single result that would move it. If it can't write the idea in one sentence, have it narrow the question before it reads or runs anything. Check those three answers before the agent goes further, so it doesn't spend the whole run on the wrong idea. (the early check is added, not in source)

3. While working, hold the agent to the five rules: go one layer deeper before one step wider, explain what is known in plain words first, read the closest work to find where it stops, park tangents in a list at the end, and let each result pick the next step.

"Run the experiment" can mean running code, calling a paid API or using compute. If an experiment would install software, run outside code, spend money, or change or delete files, the agent describes the experiment and waits for Steven's yes before running it. (added, not in source)

4. When reporting in `<OUTPUT>`, the agent leads with the new finding and the evidence for it. It cuts related-work tours, "also consider" sections and lists of options. If it didn't reach the edge, it says how far it got and what blocks the next layer. The parked tangents go in a short list at the end.

5. Before finishing, the agent asks: "Would the report be shorter and say more if it dropped half its directions? If yes, drop them." Check that every figure and claim in the report has a source. Mark any claim without one as unverified. (the source check is added, not in source)

## Success check

- The one idea is written in one sentence, with the edge and the single result that would move it named before the work started.
- The work follows one question deeper. New directions appear only with a reason stronger than "it's related", and tangents sit in a parked list.
- The report opens with the new finding and the evidence for it.
- The report passes the finishing check, or the agent says how far it got and what blocks the next layer.
- No experiment that installs, spends, runs outside code, or changes files ran without Steven's yes.

## Anti-patterns

- Letting the agent add "another direction, another option, another section" because each one looks related.
- Surveying the whole field instead of reading the closest work to find where it stops.
- Explaining a negative result away instead of letting it falsify the idea.
- Running an experiment that installs, spends or runs outside code before Steven says yes.
- Cloning or installing the GitHub repo to get the skill. Paste the text in step 1 instead.
- Treating the author's line that one amazing result is "infinitely better" than many half-baked ones as a measured claim. It is his opinion.
- A skill can never override a bot's profile rules.

## Related

- [Orchestrate deep, not broad](sand-workflow:orchestrate-deep-not-broad): depth over breadth when splitting work across parallel agents. Use it to decide how to deploy agents. Use this skill to steer one research question.
- [Go depth-first before parallelizing agents](sand-workflow:go-depth-first-before-parallelizing-agents): build rigor and trust in one agent before adding more in parallel. It is about agent workflows and pstack playbooks, and it shares only the depth-first idea.
- [Run GTM research as a three-hour sparring session](sand-workflow:run-gtm-research-as-a-three-hour-sparring-sessio): a timed go-to-market research session with an LLM as sparring partner. This skill can sit on top of it to keep that session on one hypothesis.

## Source

- Post: https://x.com/Vtrivedy10/status/2130025780650582099
- Viv (@Vtrivedy10), 8 Dec 2026, 6:44 AM Sydney time.
- Skill file linked in the post: https://github.com/vtrivedy/skills/blob/main/skills/research-depth/SKILL.md
- Inspiration named in the post: Matt Might, "The Illustrated Guide to a Ph.D.", https://matt.might.net/articles/phd-school-in-pictures/

Status: untested
