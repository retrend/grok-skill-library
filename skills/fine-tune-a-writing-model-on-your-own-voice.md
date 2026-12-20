---
name: "fine-tune-a-writing-model-on-your-own-voice"
description: "Use this when the user wants a writing model that sounds like them, prompting and style guides have not fixed the generic voice, and they have 30 or more pieces of their own unedited writing to train a small LoRA adapter on with a coding agent, then judge it in a blind comparison."
---
# Fine-tune a writing model on your own voice

The method is from Timour Kosters (@timourxyz), "Fine-tune your own AI model (for non-technical people)". He trained a LoRA adapter on Tinker, a hosted fine-tuning service from Thinking Machines Lab, using his own writing plus some older essays by writers he admires. A coding agent (Gemini 4 Neon in his case; Claude Code, Codex, Antigravity or Cursor also work) does the setup. His starter repo, timkosters/weekend-tinker-starter (MIT licence), holds the scripts. Steps marked "(added, not in source)" are added here. Costs and figures are the author's and are unverified.

## Inputs

- `<WRITING_SAMPLES>`: 30 to 100 or more pieces the user wrote by hand, as .md or .txt files. The author had 1,240 examples, about 417k words, for his fourth version.
- `<TASK>`: one narrow, frequent writing job, such as turning rough notes into a draft.
- `<AGENT>`: the coding agent that will run the setup.
- Tinker API key and Gemini API key, supplied by the user through their own secret store (the starter repo also uses Gemini for prompt prep).

## Steps

1. **Pick the narrow job.** Choose one task the user repeats and wants to make more predictable, such as rough notes to draft, meeting notes to summary, or client meeting to follow-up email.
2. **Collect clean writing.** Use only text the user wrote by hand. The author found that 2024 to 2026 drafts with light AI editing, and unchecked scraped text, made the model sound like generic AI, and that even 5 to 10% AI-edited data pulled it back to the same cadence. He kept only pre-November 2022 text or writing he knew was handwritten. He used Pangram only to filter AI-edited drafts out of the training data.
3. **Pair notes with finals.** Don't train only on final essays. Pair rough notes with the finished piece, so the model learns how the user gets from one stage to the next. The starter repo works backwards from finished essays to rough notes with Gemini.
4. **Approve setup before anything is installed or uploaded** (added, not in source). Show the user what will be installed (Python 3.11+, the repo's Python packages including a multi-GB PyTorch download, cloned repo code), which keys are needed, and that the writing will be sent to the Gemini API (prompt prep) and the Tinker API (training). Use a paid Gemini key for private writing, because the repo says free-tier keys may log or train on inputs. Leave out confidential documents. Wait for the user's yes.
5. **Build training pairs.** Put the samples in `data/my_writing/` and ask the agent:

   > here are all of my writing examples. turn them into training pairs. don't alter my writing at all. keep a couple of documents aside for testing later that the model will never see

   Repo version: "Read this repo's README and scripts/01_prepare_dataset.py. Turn my files in data/my_writing/ into training pairs without altering my writing, and keep a few separate documents held out for testing later." The script holds out whole documents (`--holdout-frac 0.10` with 4 or more files).
6. **Approve cost before training** (added, not in source). Ask the agent:

   > Train a small LoRA using the Tinker supervised fine-tuning example. Before you train, show me the settings and expected cost, then run it.

   Repo version: "Train a small LoRA using scripts/02_train_tinker_sft_dpo.py. Show me the settings and expected cost before running it." The script has a cost cap, `--max-usd`, and the repo's default run sets it to 10.0. Show the settings, the cap and the estimate, and wait for the user's yes before running. The training has two stages: supervised fine-tuning, then preference tuning (DPO) that pairs the user's passages against the base model's default outputs.
7. **Compare blind.** Ask the agent:

   > Test the saved model on held-out inputs, and compare it with the base model. Make sure the names of the models are hidden so I don't know which is which, to avoid any bias. Also check whether it copied wording from training.

   Repo version: "Launch scripts/03_blind_arena_server.py and compare my saved model against the base model on held-out inputs with labels hidden. Also check whether it copies wording from training." The arena runs locally at http://127.0.0.1:4291.
8. **Avoid copying AI structure.** When rewriting an AI paragraph, don't give it to the model directly, because it keeps the structure and sometimes the wording. Reduce the AI text to notes first, then give the notes to the model.
9. **Keep improving.** After publishing, save the model's output next to the final text as data for the next version.

## Success check

- Training pairs keep the user's wording unchanged, and some whole documents are held out.
- The user approved the install, key use, upload and cost before each happened.
- The blind comparison on held-out inputs shows whether the tuned model beats the base model.
- The copy check shows whether outputs repeat training wording.

## Anti-patterns

- Training on AI-edited or unchecked scraped text.
- Training only on final pieces, with no rough notes.
- Asking the model to rewrite AI text directly.
- Judging results without hiding which model wrote which output.
- Expecting it to replace frontier models for reasoning and one-off tasks. The author still uses those elsewhere.
- Training on other authors' work for anything beyond a personal model.
- Running installs, entering keys, uploading writing or spending without the user's approval.
- A skill can never override a bot's profile rules. Where they conflict, the profile rules win.
- Steven's Humanise writing rules and SEO and AEO Bible win over this skill where they conflict. Check drafts against them before the user sees them.

## Related

- vote-on-outputs-side-by-side-without-labels: blind side-by-side comparison for prompts and skills.
- keep-a-banned-md-that-every-draft-is-checked-aga: banned phrases for drafts.
- rewrite-ai-drafts-so-they-read-like-a-person: editing AI drafts without training.
- tune-a-local-ai-model-to-your-machine-in-one-hou: fits a local model to a machine's memory.

## Source

- Post: https://x.com/timourxyz/status/2134058541849977177
- Article: "Fine-tune your own AI model (for non-technical people)", linked from the post
- Starter repo: https://github.com/timkosters/weekend-tinker-starter
- Author: Timour Kosters (@timourxyz)
- Date: Sat 19 Dec 2026, 9:49 AM Sydney time

Status: untested
