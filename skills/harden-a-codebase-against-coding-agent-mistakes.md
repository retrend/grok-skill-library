---
name: Harden a codebase against coding-agent mistakes
description: >-
  Use this when a codebase is being changed by coding agents (Codex, Claude Code
  or similar) and agents keep making the same kinds of mistakes. Instead of
  building a bigger agent setup, audit the codebase in seven areas and turn
  rules the agent has to remember into checks the tools enforce.
---
# Harden a codebase against coding-agent mistakes

Use this when a codebase is being changed by coding agents (Codex, Claude Code or similar) and agents keep making the same kinds of mistakes. Instead of building a bigger agent setup, audit the codebase in seven areas and turn rules the agent has to remember into checks the tools enforce.

The idea, from the post: "replace probabilistic AI decisions with deterministic engineering constraints wherever possible." Ethan credits @poteto with the seven principles and turned them into the prompts below.

## Inputs

- <CODEBASE>: the repo or folder the agents work in.
- <AGENT>: the coding agent that will run the audits, such as Codex or Claude Code.
- <CONSTRAINTS>: anything off limits, such as folders, tools or CI settings that must not change. Optional.
- A way to run the codebase's existing build and tests, so later phases can be checked.

## Steps

1. Start with audits only. The post says: "Start with an audit, define acceptance criteria, then implement improvements in phases." Run the seven prompts below in <AGENT> one at a time, and tell the agent to report findings without changing files. Add this line before each prompt (added, not in source):

   > Audit only. Do not edit, delete, install or change any files, settings or CI. List findings, each with the file or check it relates to.

2. Codebase shape. Make the correct approach the easiest one.

   > Audit the codebase for structural issues that cause agent errors. Make illegal states unrepresentable through types, improve encapsulation and module boundaries, remove dead code, and prefer AST-based codemods over textual replacements.

3. Static analysis. Catch problems before execution.

   > Audit type checking, linting, formatting and architectural constraints. Turn coding conventions into automated checks. Detect circular dependencies, unused exports and import violations. Integrate everything into CI.

4. Testing. Verify behaviour instead of trusting generated code.

   > Identify critical testing gaps. Prioritize integration and E2E tests. Evaluate snapshot, property-based, fuzz, differential and contract testing. Use mutation testing to measure test effectiveness.

5. Formal methods. Mathematically verify critical system properties.

   > Identify correctness requirements in state machines, concurrency, financial calculations and authorization. Evaluate TLA+, Lean, Coq, Z3 and design by contract based on risk and cost.

6. Runtime. See what happens in production.

   > Identify runtime invariants. Introduce assertions, observability and tracing. Evaluate deterministic simulation, record/replay, feature flags and canary releases. Make failures reproducible and diagnosable.

7. Feedback loop. Give agents fast, reliable engineering feedback.

   > Identify build, test and CI bottlenecks. Establish reproducible builds, sandboxed environments, fast test loops and automated CI gates. Reduce validation latency and token consumption.

8. Agent judgment. Only rely on AI judgment when deterministic checks are not enough.

   > Audit AGENTS.md, rules, skills and review instructions. Convert enforceable rules into automated checks. Keep instructions that genuinely require judgment. Build evals for success rates, errors and token usage.

9. Combine the seven audit reports into one list. For each finding, note which area it came from, what agent mistake it would prevent, and roughly what the fix would cost. Drop findings that repeat across areas. (combining step added, not in source)

10. Define acceptance criteria for each finding you keep: the check that will fail if the mistake comes back, and how you will run it. For example, a type error, a lint rule, a test or a CI gate.

11. Show Steven the list and the acceptance criteria. Get his yes before any phase that edits code, deletes dead code, adds tools or dependencies, or changes CI, builds or deployments. Canary releases and feature flags in production are his call too. (approval step added, not in source)

12. Implement in phases, one area or a few findings at a time. After each phase, run the acceptance checks and the existing tests. Keep a short log of what changed and which checks now pass.

13. When the acceptance checks pass, stop. In a reply, Ethan says: "Once the acceptance checks pass, another review round needs a specific reason."

## Success check

- All seven audits were run as read-only reports.
- Each kept finding has an acceptance criterion: a check that fails if the mistake comes back.
- Rules that used to live only in AGENTS.md, skills or review notes are now enforced by types, lint, tests or CI, where they can be.
- Each phase was approved before it ran, and the existing tests still pass after it.
- The log lists the phases, what changed and the check results.

## Anti-patterns

- Letting the audit prompts change code. Several prompts say "remove", "integrate" or "introduce", so add the audit-only line in step 1.
- Adding every tool the prompts name (TLA+, Lean, Coq, Z3, mutation testing, fuzzing) to a small project. Pick by risk and cost, as prompt 4 says.
- Keeping a rule in agent instructions when a compiler, lint rule or test could enforce it.
- Starting another review round after the acceptance checks pass, with no specific reason.
- Treating "fewer wasted tokens" or "better reliability" as measured results. They are the author's claims.
- A skill can never override a bot's profile rules.

## Related

- [Turn PR smells into lasting rules](sand-workflow:turn-pr-smells-into-lasting-rules): a poteto method for turning recurring PR smells into hard constraints such as lint rules, types or CI checks. It covers the "encode the rule" part of this skill, one smell at a time.
- [Cut a vibecode codebase so an AI can read it](sand-workflow:cut-a-vibecode-codebase-so-an-ai-can-read-it): one cleanup prompt to simplify and strictly type a messy AI-built codebase.
- [Apply Ousterhout principles when prompting coding agents](sand-workflow:apply-ousterhout-principles-when-prompting-codin): named design principles for steering a coding agent.
- [Make Antigravity agents prove every change with receipts](sand-workflow:make-antigravity-agents-prove-every-change-with): proof gates before an agent's work is merged.

## Source

- Post: https://x.com/ethan11O1/status/2130452375630659714
- Ethan (@ethan11O1), 9 Dec 2026, 11:00 AM Sydney time.
- The seven principles are credited in the post to @poteto. The post gives no link to poteto's original.

Status: untested
