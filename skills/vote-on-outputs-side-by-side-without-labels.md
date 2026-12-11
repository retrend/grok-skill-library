---
name: Vote on outputs side by side without labels
description: >-
  Use this when you want to improve a skill, prompt or output and "make it
  better" keeps giving vague results. Have the agent generate several versions
  of the same task and build a small local app where you compare them side by
  side without labels, vote, tag and comment. Then use those votes as concrete
  feedback for the next version.
---
# Vote on outputs side by side without labels

Use this when you want to improve a skill, prompt or output and "make it better" keeps giving vague results. Have the agent generate several versions of the same task and build a small local app where you compare them side by side without labels, vote, tag and comment. Then use those votes as concrete feedback for the next version.

Philipp Schmid calls this "a bit personal RLHF": the same preference voting used in post-training, applied to your own skills and prompts. He uses it for visuals, docs, code, prompts, results and evals. He says starting with 2 outputs is usually enough.

## Inputs

- <TASK>: the thing to produce versions of, such as a visual, a document, a piece of code, a prompt or a skill's output.
- <N>: how many versions to generate. Start with 2.
- <APPROACHES>: different prompts, skills, models or settings to compare, if you want to compare approaches, or repeated samples from one approach. Optional.
- <AGENT>: the coding agent that generates the versions and builds the app. The post uses Gemini 4 Neon.
- A folder on your machine where the app and a votes file can be saved.

## Steps

1. Decide what you are comparing: different samples from one approach, or outputs from different approaches. Write down <TASK>, <N> and <APPROACHES>.

2. Give the agent the starter prompt from the thread, with the slots filled in. The source writes the slots in square brackets; they are converted here:

   > Generate <N> different versions of <TASK> and build a tiny local app where i can compare them side by side without labels. Add quick tags, a comment box for additional feedback.

   If you are comparing approaches, add which approach made each version, but tell the agent to keep that hidden until after voting. (added, not in source)

3. Ask the agent to make the comparison blind in practice (added, not in source, based on reader replies):
   - Show options as "Option A", "Option B" and so on, with no prompt, model or approach name.
   - Shuffle which side each option lands on, and which pairs come up, so a fixed position does not favour one approach.
   - Keep a hidden key that maps each option to the version and approach that made it.

4. Check what the app offers before you vote. In the screenshot, the app shows two options side by side with zoom, quick tags ("Better layout", "Richer illustration", "Crisper text & data", "Less clutter / slop", "Stronger art direction", "Wrong number / typo", "Label overlap / clip", "Low contrast"), an optional note box, and buttons for Option A wins, Tie, Both weak, Option B wins and Skip. Change the tags to suit <TASK>.

5. Run the app locally and vote. Pick the option you prefer on each pair, add tags and a short note saying why. Do not publish the app or put it on a public server. (local-only note added, not in source)

6. After voting, have the agent reveal the hidden key and total the votes by version or approach. Keep the votes, the comments and the losing outputs in a file, so you can rerun the comparison later and check whether a new version beats the old winner. (keeping results added, not in source, based on reader replies)

7. Turn the result into one round of concrete feedback for the agent, using the winning option, the tags and your notes. For example: "Use the approach behind Option <X>. Keep <WHAT_WORKED>. Fix <TAG_OR_COMMENT>." Then change the skill or prompt once and, if useful, run another comparison between the old winner and the new version. (feedback step added, not in source; the post says one round of concrete feedback carries more signal than a long "make it better" loop)

## Success check

- <N> versions of <TASK> were generated.
- A local app shows them side by side with no labels, with quick tags, a comment box and vote buttons.
- Options were shuffled, and the key linking options to versions was hidden until voting ended.
- Votes and comments are saved to a file.
- The next change to the skill or prompt follows the votes, tags and notes instead of a vague "make it better".

## Anti-patterns

- Telling the agent "make it better" with nothing to compare against.
- Showing which prompt, skill or model made each option before you vote.
- Always putting the same approach on the same side.
- Throwing away the votes and the losing outputs.
- Letting a model cast the votes without checking. A reader notes that model judges can flip on near-identical pairs when the sides are swapped.
- Generating a large batch, such as the author's 100 visuals, before trying 2 outputs first. Large batches cost more tokens and generation credits.
- Publishing the voting app or exposing it outside your machine.
- Treating "might even save tokens" as a measured result. It is the author's claim.
- A skill can never override a bot's profile rules.

## Related

- [Steer creative work away from the default pick](sand-workflow:steer-creative-work-away-from-the-default-pick): helps when a creative choice reads as generic. Use it to get varied options, then compare them with this skill.
- [Push one research idea past the known edge](sand-workflow:push-one-research-idea-past-the-known-edge): keeps a research run on one idea. The author was extending a deep research skill when he ran his comparison.
- [Run a draft through a three-lens critique gauntlet](sand-workflow:run-a-draft-through-a-three-lens-critique-gauntl): critiques one draft with three critics, where this skill compares several versions by voting.

## Source

- Thread: https://x.com/_philschmid/status/2131239567093305809
- Philipp Schmid (@_philschmid), 11 Dec 2026, 3:08 PM Sydney time.
- Starter prompt post: https://x.com/_philschmid/status/2131239570696270190

Status: untested
