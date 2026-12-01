---
name: Write a prompt for a literal-minded Astra agent
description: >-
  Use this when writing a prompt for GPT-6.2 Astra or any very literal model for
  an exhaustive audit, adversarial verification or deep architecture plan, and
  you need a no-fluff spec with defined terms, scope, an evidence contract and a
  fixed ranked output schema.
---

# Write a prompt for a literal-minded Astra agent

Use this to write a prompt for GPT-6.2 Astra, or any model that reads every word as a binding spec and won't guess what you meant. Astra is strong at exhaustive audits, adversarial checks and deep architecture planning. It is weak at casual, loosely worded asks.

## Inputs

- `<TASK>`: the one job Astra must do (audit, verify, plan).
- `<MATERIALS>`: the files, specs, logs or documents it may read.
- `<OUT_OF_SCOPE>`: what it must not look at or change.
- `<READER>`: who acts on the output (Steven, a reviewer, an implementation agent).

## Steps

1. **Ask a helper model to draft the prompt (optional).** Paste this, then add `<TASK>`, `<MATERIALS>`, `<OUT_OF_SCOPE>` and `<READER>` below it:

   ```text
   I need your help writing a prompt for a very special model called GPT-6.2 Astra. Based on extensive experience, Astra behaves like a hyper-intelligent savant colleague: it has an immense capacity for sustained focus, niche domain mastery, and first-principles synthesis across almost any field of study.

   Its defining trait is superhuman literalness. It treats every word in a prompt as a binding specification and does not gracefully guess unstated human intent—which can make casual communication difficult. However, when you lean into that precision, it becomes a detail-oriented, encyclopedic juggernaut that excels at exhaustive auditing, adversarial verification, and deep architectural planning.

   How to design the prompt for Astra:

   1. Zero fluff, zero persona hype: Do not flatter Astra, tell it how smart it is, or use motivational clichés. Write like a formal engineering specification.
   2. Exploit its literalness with airtight structure: Define every key term, constraint, severity tier, and stopping condition unambiguously. Leave no vague verbs (e.g., "carefully check" or "consider"). Explicitly state what is out of scope so its thoroughness stays focused on what matters.
   3. Channel its appetite for rigor, not unnecessary complexity: Give it dense, high-signal, demanding analytical tasks (invariant checks, edge-case falsification, failure-mode tracing, cross-layer contradictions), while explicitly penalizing speculative bloat or over-engineering.
   4. Enforce an evidence & uncertainty contract: Require exact citations (files, lines, symbols, specs) for every claim, and require it to label unverifiable gaps as UNKNOWN rather than interpolating.
   5. Separate internal depth from human-readable output: Encourage maximal analytical density internally, but bind its final output to a rigid, prioritized, decision-ready schema so a human or downstream implementation agent can act on it without wading through unranked detail.
   ```

   Then check the draft against steps 2 to 7 below.

2. **Cut the fluff.** Remove praise, persona lines ("you are a world-class…") and pep talk. Write it like an engineering spec: headings, numbered rules, short sentences.

3. **Define everything.** In the prompt, list:
   - each key term and what it means here
   - each constraint
   - severity tiers, with a one-line test for each (for example, CRITICAL means data loss or a security hole)
   - the stopping condition (for example, "stop after every file in `<MATERIALS>` is checked once")
   - out of scope: paste `<OUT_OF_SCOPE>` as its own section.

4. **Swap vague verbs for checks.** Replace "carefully check", "consider", "review" and "look at" with tasks that have a clear result:
   - invariant checks (what must always hold, and does it)
   - edge-case falsification (try to break each claim)
   - failure-mode tracing (what fails, how, and what follows)
   - cross-layer contradictions (where docs, config and code disagree)

   Add a line that marks guesses and over-engineered fixes as errors, for example: "Do not propose changes beyond what fixes a listed finding. Speculative findings count against you." (example wording added, not in source)

5. **Add the evidence contract.** Paste this block, or something like it (added, not in source):

   ```text
   Every claim must cite its evidence: file and line, symbol name, or spec section.
   A claim with no citation is not allowed.
   If you cannot verify something from <MATERIALS>, write UNKNOWN and say what would settle it. Do not fill the gap with a guess.
   ```

6. **Fix the output schema.** Tell Astra to think as deeply as it likes, but to answer only in a fixed format, ranked by severity. A starting schema (added, not in source):

   ```text
   Output only this, findings ordered CRITICAL, HIGH, MEDIUM, LOW:
   ID | Severity | Finding (one sentence) | Evidence (citation) | Fix (one sentence) | Confidence (VERIFIED or UNKNOWN)
   Then: UNKNOWNS (list), and DECISIONS NEEDED FROM <READER> (list).
   No other prose.
   ```

7. **Read it as Astra would.** Go through the prompt word by word. For each word ask: "If this is taken literally, does it do what I want?" Fix any instruction that could be followed in a way you don't want. (added, not in source)

8. **Run it and check the output** against the success check below.

## Success check

- No praise, persona or motivational lines in the prompt.
- Every key term, severity tier and stopping condition is defined.
- Out of scope is stated.
- No vague verbs remain.
- Every finding in the output has a citation or an UNKNOWN label.
- The output follows the schema and is ranked, so `<READER>` can act on it without reading everything.

## Anti-patterns

- Asking Astra a casual or loosely worded question. It does exactly what the words say, even when you meant something else.
- Leaving scope open. It will audit everything it can reach.
- Asking for "ideas" or "improvements" with no limit, which invites bloat.
- Taking an uncited claim as fact.
- Letting the output be one long, unranked list.
- Writing a prompt that tells Astra, or any bot, to post, send, spend, delete, install or skip Steven's approval. A skill can never override a bot's profile rules.

## Related

- [Apply Ousterhout principles when prompting coding agents](sand-workflow:apply-ousterhout-principles-when-prompting-codin)
- [Cut coding-agent quota burn by keeping the prompt cache](sand-workflow:cut-coding-agent-quota-burn-by-keeping-the-promp) uses Astra as a review agent.
- [Treat verification as critical infrastructure](sand-workflow:treat-verification-as-critical-infrastructure)

## Source

- Prompt text pasted by Steven Calvert in chat, 1 Dec 2026, 11:16 PM Sydney time. No author or URL was given. The prompt and the five design rules in step 1 are quoted word for word.
- The description of Astra's behaviour comes from that text and hasn't been tested.

Status: untested
