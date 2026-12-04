---
name: Write a short story from several unusual premises
description: >-
  Use this when you want a short story from a topic, and you want several
  unusual premises generated first, one of them chosen, then a draft and an
  edit.
---

# Write a short story from several unusual premises

Use this when you want a short story from a topic, and you want several unusual premises generated first, one of them chosen, then a draft and an edit. Unselected premises are dropped before the story is written.

The workflow is Agent Sciences' "Write a story" system. The post is a three-line process prompt that points at that system. The steps below are copied from the system's README, so the skill does not depend on opening the link.

Principles named in the README: escape mode collapse, commit and prune context, focused stages. Size: about 4 agent runs.

## Inputs

- `<TOPIC>`: the story topic. The sample input is "A bear".

## Process prompt

The post, quoted:

```text
Process prompt for story generation
(ChatGPT Work & Claude)

Please run the following agent system:
http://github.com/agent-sciences/systems/tree/main/write-a-story
Input: A bear
```

The README's copy-paste prompt, quoted:

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/write-a-story/README.md
Topic: A bear
```

Use the four steps below. Do not treat the link as the method.

## Steps

Run each step on its own if fresh subagents are available. Give that step only its listed inputs. Do not pass unselected options or coordinator commentary into the next step.

If fresh subagents are not available, run the steps one after another under headings `### Stage N · <Artifact Name>`, and put one line at the top of the final reply saying all stages ran in one shared context.

1. Generate premises. One run. Allowed input: `<TOPIC>`.

   Invent 5 distinct, non-cliché premises, `O1` to `O5`, by tail sampling. Briefly verbalise a rough probability, aiming for uncommon options at 0.10 or below, so the model avoids default clichés. Keep all 5 options intact.

   Task, quoted: "Invent distinct story premises with varied conflicts and a consequential choice for a character. Write two sentences per premise explaining who wants what and what gets in the way."

   Output: `Premises`.

2. Choose a premise. One run, with sole authority over this choice. Allowed input: `Premises`.

   Task, quoted: "Ignore probability estimates. Choose the single premise where the topic forces the most interesting choice on a character, and expand it into one concrete paragraph (the pressure, the choice, and what changes afterward). Discard all unselected premises."

   Output: `Winning sketch`.

3. Write the story. One run, fresh context. Allowed inputs: `<TOPIC>` and `Winning sketch`.

   Task, quoted: "Write an original 500–700 word short story from the winning sketch. Choose a point of view that lets the reader feel the choice and show its consequence."

   Output: `Draft`.

4. Edit the story. One run, fresh context. Allowed inputs: `Winning sketch` and `Draft`.

   Task, quoted: "Edit for clarity, continuity, and economy while preserving the central choice and its consequence. Return the finished story with a title (500–700 words)."

   Output: `Finished story`.

5. Present the finished story. End with a brief 1 to 2 line execution note saying whether each step ran in a fresh subagent or fell back to one shared context.

## Success check

- Five premises were written, and they differ in conflict and in the choice forced on a character.
- One premise was chosen and expanded into a paragraph covering the pressure, the choice, and what changes afterward.
- The unselected premises were not passed into the writing or editing step.
- The finished story has a title and is 500 to 700 words.
- The execution note says whether the steps were isolated or ran in one shared context.

## Anti-patterns

- Running the three-line prompt and stopping at the GitHub link, without doing the four steps.
- Keeping the rejected premises in the writer's context. The system drops them so later steps are not anchored on them.
- Picking the most familiar premise. Step 1 asks for uncommon options.
- Letting the edit change the central choice or its consequence.
- Installing Agent Systems Studio, or signing up for the builder, unless Steven asks. A skill cannot override a bot's profile rules.

## Related

- [Steer creative work away from the default pick](sand-workflow:steer-creative-work-away-from-the-default-pick): a general way to move names, hooks and ideas off the default. This story skill is the four-step pipeline that drops unselected premises before writing.
- [Make code-drawn old-cartoon shorts from a story](sand-workflow:make-code-drawn-old-cartoon-shorts-from-a-story): turns a finished story into an animated short. Different job.

## Source

- Post: https://x.com/shi_weiyan/status/2128226024999800973
- Author: Weiyan Shi (@shi_weiyan), 3 Dec 2026, 7:33 AM Sydney time.
- The post is a reply in a thread introducing Agent Management Science: https://x.com/shi_weiyan/status/2128217977581355515
- System: https://github.com/agent-sciences/systems/tree/main/write-a-story
- README: https://raw.githubusercontent.com/agent-sciences/systems/main/write-a-story/README.md
- The example run is one recorded run on 1 Dec 2026, topic "A bear", Claude Fable 5.2 High, 4 fresh subagents. The system story is titled "Every Two Hours". The single-prompt comparison is titled "Windfalls". One run does not show that the staged system writes better stories.

Status: untested
