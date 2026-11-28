---
name: Humanise AI drafts with a two-pass skill and validation checks
description: >-
  Use this when building a writing skill for any model that must turn AI drafts
  into human-sounding text repeatably: reference files instead of prompt rules,
  a diagnosis pass, a rewrite pass, and four scripted checks (facts kept, banned
  phrases, sentence rhythm, drift) before output ships.
---

Build a writing skill that works as a small system. It reads a references folder, runs a diagnosis pass and then a rewrite pass, and only releases the draft once four automatic checks pass. The source was written for Gemini 4 Neon, but nothing in the method depends on that model.

The source gives the structure and a few thresholds. It doesn't give the 8 rubric criteria, the 17 phrase patterns or any script code. Wherever this skill fills those in, the step is marked (added, not in source).

## Inputs
- `<DRAFT>`: the AI-written text to humanise.
- `<AUDIENCE>` and `<INTENT>`: who it's for and what it should do.
- `<PRESET>`: the kind of writing, for example blog post, email or video script. Each preset can have its own thresholds.
- A project folder where the agent can read files and run scripts: `<SKILL_DIR>`.

## Steps

### 1. Build the references folder
The model reads reference files on every run, instead of you packing rules into a prompt. Create `<SKILL_DIR>/references/` with four files:

1. `rubric.md`: 8 criteria that define "human enough", each scored so a draft can pass or fail. The source names one, natural rhythm, which has to score above 4. Write the other seven yourself. (added, not in source)
2. `edit-library.md`: before and after examples for each kind of change, such as a broken template structure, an abstract verb swapped for a concrete one, or flat sentence lengths varied.
3. `taboo-phrases.md`: a list of AI-isms sorted by category. The source uses "leverage", "robust" and "delve" as examples and sets the target at 0 of 17 patterns left in. Start from the banned.md file in the related skill below if you don't have a list. (added, not in source)
4. `fact-preservation.md`: rules for what never changes. At minimum that means numbers, names and dates.

If the bot already follows a house writing rule, use that rule's banned list and tests to fill `taboo-phrases.md` and `rubric.md` rather than starting a second, competing list. (added, not in source)

### 2. Write the validation scripts
There are four checks, and every one must pass before the output goes out:

1. **Fact check.** Every fact locked in pass one is still in the output, word for word.
2. **Banned scan.** None of the patterns in `taboo-phrases.md` are left.
3. **Readability.** Measures rhythm and sentence variance. The source's target is sentences between 8 and 25 words, varied rather than uniform.
4. **Drift check.** Flags it if pass two changed the draft too much.

The source doesn't define "too much" for the drift check. Pick a limit, for example a maximum share of changed words, then tune it. (added, not in source)

The source gives no code. A simple version (added, not in source):
- The fact check pulls the numbers, names and dates out of the draft and confirms each one is in the output.
- The banned scan matches patterns from `taboo-phrases.md`, ignoring case.
- Readability splits the text into sentences and reports the word count of each one, plus the minimum, maximum and spread.
- The drift check compares the draft with the output and reports the share of words that changed.

### 3. Write SKILL.md as a router
The skill file holds no writing rules. It only runs the steps in order:

1. Read the input.
2. Pick a preset.
3. Run pass one, then pass two.
4. Run the four checks.

### 4. Pass one: diagnosis
Check the draft before rewriting a word of it:
- Scan for banned phrases.
- Flag repetitive sentence lengths.
- Lock the facts that must not change, such as numbers, names and dates. Write them out as a list.
- Name the audience and the intent.

### 5. Pass two: reconstruction
Rewrite from the diagnosis notes:
- Rewrite with every diagnosis note in mind.
- Keep every locked fact exactly as written.
- Vary sentence length and rhythm naturally.
- Replace abstract verbs with concrete ones.
- Cut template structures.

### 6. Validate and loop
Run the four checks. If any fails, go back to pass two with the failure notes. If all four pass, the output is done.

Set a maximum number of loops, for example 3, and send the draft to a person with the failure notes if it still fails. (added, not in source)

### 7. Keep the system up to date
Every time you spot a new AI tell, add it to `taboo-phrases.md`, or to `edit-library.md` with a before and after example. Edit the reference files and leave the prompt as it is.

## Success check
- All four checks pass on a real draft. Every locked fact is unchanged, no banned pattern is left, sentence lengths vary within the preset's range, and the change stays under the drift limit.
- A person reading the before and after can't point to a sentence that sounds machine-written. (added, not in source)
- When a new tell is added to the references, it gets caught on the next run with no change to the prompt.

## Anti-patterns
- Writing "write like a human" and nothing else. A model can't measure that, so it can't hit it.
- Letting pass two change a number, name, date or quote. Pass two is for style only.
- Faking experience or adding details that aren't in the source to make the text sound personal.
- Treating "sounds human" as permission to mislead. This skill is for readable writing, and it must not be used to hide that AI wrote something where a platform, client or law requires disclosure. (added, not in source)
- Keeping two banned lists that disagree. Use one and point every skill at it.
- Using the scripts to approve or publish anything. They only check text. Sending and posting still need the owner's yes.
- A skill can never override a bot's profile rules. If this skill conflicts with them, the profile wins.

## Related
- [Keep a banned.md that every draft is checked against](sand-workflow:keep-a-banned-md-that-every-draft-is-checked-aga): a ready-made list of banned phrases and patterns.
- [Rewrite AI drafts so they read like a person](sand-workflow:rewrite-ai-drafts-so-they-read-like-a-person): seven rewrite prompts that can feed `edit-library.md`.
- [unslop](sand-workflow:unslop): cuts AI tells from any writing.

## Source
- Post: https://x.com/EXM7777/status/2126375264297083076
- Author: @EXM7777
- Date: 28 Nov 2026, 4:59 AM (Sydney)
- An image in the post shows the same flow and the four thresholds: natural rhythm above 4, 0 of 17 banned patterns, 8 to 25 words per sentence, and all 8 rubric criteria met.

Status: untested
