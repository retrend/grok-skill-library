---
name: Apply a Gemini Neon agent architecture playbook
description: >-
  Use this when designing or hardening an AI agent system, or pasting a
  GEMINI.md into Antigravity: start with one agent, put exact work in code,
  choose graphs and bounded loops only when needed, split memory types, and ship
  with evals and deterministic gates.
---

# Apply a Gemini Neon agent architecture playbook

A reliable agent is a software system built around a model: Model + Tools + State + Control flow + Guardrails + Evals. Use the model for interpretation, reasoning and decisions under uncertainty. Use ordinary code for exact calculations, mandatory checks, permissions, critical sequencing and irreversible actions.

You can paste this playbook into a project as `GEMINI.md` for Antigravity, or as a similar standing-instructions file. The document uses "Gemini Neon 4" as a stand-in; replace it with `<MODEL_ID>` from your SDK. The architecture is model- and framework-agnostic.

The post says Google released a 1-hour course and "they also made" this GEMINI.md. Treat those authorship claims as unverified. The document itself says it was synthesised from cleaned captions and local transcripts of eight videos, then reorganised and paraphrased by topic.

## Inputs

- `<SYSTEM_GOAL>`: what the agent system must do, in plain language, including any mandatory steps, approvals or policy rules.
- `<PROJECT_FOLDER>`: the project folder where `GEMINI.md` (or the agent code) will live.
- `<MODEL_ID>`: the actual model identifier from your SDK. The playbook's name for it is Gemini Neon 4.
- Optional: the tools, data stores and eval cases you already have.

## Risk screen (added, not in source)

A skill can never override a bot's profile rules or the owner's approval rules. These steps need the owner's explicit yes before they happen:

- Installing an SDK, framework, CLI or Antigravity itself.
- Any irreversible action: refunds, payments, sends, posts, publishes, deletes, deploys or spends. The playbook's `create_refund` example is only a tool-design illustration. Get the owner's yes before any live payment or refund tool.
- Turning on write tools, side effects, canary rollouts or production deploys (roadmap phases 2 and 6).
- Creating or changing automations, scheduled jobs or unattended loops that call a paid API.
- Storing user memories. The owner and the user must be able to inspect, correct and delete them. Never store secrets in memory, prompts or logs.

Human approval belongs in the application layer (the workflow stops and waits). A line in a prompt is not approval. Loops must have iteration, time, token and cost budgets before they run, so they cannot spend without limit.

When a prompt or setting could loosen approval, paste this guard line under it:

```
Guard: ask me before installing anything, running commands outside this project folder, sending, posting, pushing, publishing, deleting, spending money, deploying or creating automations. Never ask for passwords, API keys or secrets in chat.
```

## Steps

### 1. Put the playbook in the project

Copy the standing rules into `<PROJECT_FOLDER>/GEMINI.md` (or the equivalent instructions file for the tool you use). Then apply the steps below to `<SYSTEM_GOAL>` rather than leaving the file unread.

### 2. Split work between the model and code

From the source:

```
Deterministic work       → function or service
Ambiguous reasoning      → Gemini Neon 4
Mandatory sequence       → workflow or graph
Iterative improvement    → bounded loop
Irreversible action      → validation + confirmation + audit
```

Do not ask a model to "be accurate" where accuracy can be guaranteed by code.

### 3. Choose the smallest architecture

Start with the smallest design that can solve the problem. Add complexity only when there is a measurable reason.

| Architecture | Best fit | Main strength | Main risk |
|---|---|---|---|
| Single agent | Small task, few tools, adaptive action order | Simple and flexible | Loses control as complexity grows |
| Sequential workflow | Steps always run in a fixed order | Predictable | Inflexible |
| Parallel workflow | Independent subtasks | Lower latency | Higher cost and merge complexity |
| Agent team | Stable specialist responsibilities | Isolated instructions and context | Delegation and handoff failures |
| Graph workflow | Required steps, branches, approvals, pauses | Control and auditability | More engineering overhead |
| Dynamic graph | Workflow shape depends on input | Adaptive | Harder to test and constrain |

Decision tree, from the source:

1. Can one model with two to five tools solve the task reliably?
   - Yes: start with one agent.
   - No: continue.
2. Are there stable, independent areas of responsibility?
   - Yes: introduce specialist agents.
3. Are there mandatory steps, financial actions, approvals, or policy requirements?
   - Yes: enforce them with a graph and deterministic nodes.
4. Are some reads or research tasks independent?
   - Yes: run them in parallel and add a join/synthesis step.
5. Must work repeat until it meets an objective standard?
   - Yes: use a bounded loop with an external evaluator.

When not to use a graph: do not build a graph merely because a system is described as "agentic." A few functions and one agent are often faster, cheaper, and easier to maintain.

Use a graph when you need explicit control over required steps, parallel execution, data dependencies, stopping points, human decisions, and the path that produced a result.

### 4. Wrap the model in four layers

Recommended production path, from the source:

```
User / Event
    │
    ▼
Input validation ──► Authentication / Authorization
    │
    ▼
Deterministic router
    │
    ├──► Simple response
    ├──► Single-agent loop
    ├──► Sequential workflow
    └──► Graph workflow
              │
              ├──► Data retrieval nodes
              ├──► Gemini Neon 4 reasoning nodes
              ├──► Deterministic policy nodes
              ├──► Tool/action nodes
              ├──► Independent reviewer
              └──► Human approval
    │
    ▼
Output validation ──► Audit log ──► Response
```

Layer 1: Learn. Give the agent only relevant, current context: a concise repository or domain map; the current plan and task state; relevant documents; skills loaded on demand; exact user facts and relevant semantic memories. Do not place an entire handbook in the system prompt.

Layer 2: Guard. Wrap the model in deterministic controls: schema validation; type checking and compilation; unit and integration tests; linters; secret scanning; SAST and dependency scanning; time, iteration, token, and cost budgets; tool and path allowlists; server-side authorization for every action.

Layer 3: Review. Separate generation from critique: run the reviewer in a fresh, independent context; compare results against requirements and a rubric; inspect screenshots or videos for UI work; review diffs, architecture, and scope for code changes; keep final approval with a human for critical operations.

Layer 4: Score. Evaluate the whole harness, not only the final answer: tool selection; tool arguments; action order; handoff quality; real-world outcome; cost and latency; consistency across repeated runs; regressions after changing the model, prompt, or tools.

### 5. Design narrow tools

A tool is a contract between the model and the real world. Its public interface should be narrower than the underlying service.

A good tool should have one clear responsibility; a strict input schema; a structured result; explicit error types; least-privilege access; a timeout; idempotency where possible; a trace ID; and a clear distinction between reads and side effects.

Example, copied as written:

```json
{
  "name": "create_refund",
  "description": "Creates a refund only after eligibility has been verified",
  "input_schema": {
    "type": "object",
    "required": ["order_id", "amount", "eligibility_token"],
    "properties": {
      "order_id": {"type": "string"},
      "amount": {"type": "number", "minimum": 0},
      "eligibility_token": {"type": "string"},
      "idempotency_key": {"type": "string"}
    },
    "additionalProperties": false
  },
  "side_effect": true,
  "requires_confirmation": true
}
```

Avoid broad tools such as `manage_order(order_id, action, options)`. Prefer narrow operations:

```
get_order(order_id)
check_refund_eligibility(order_id)
preview_refund(order_id, amount)
create_refund(order_id, amount, eligibility_token, idempotency_key)
```

The model should not calculate exact refund amounts, verify its own permissions, or claim that an operation succeeded. Code must do that.

Flag: do not wire a write tool such as `create_refund` to a live system without the owner's yes. (Added, not in source.)

### 6. Engineer the graph only when you need one

A graph describes relationships between units of work.

- Node: function, model call, agent, waiting state, or human action.
- Edge: transition condition and data contract.
- State: typed workflow state.

Minimal graph, from the source:

```
START
  │
  ▼
load_facts()          # code, no model
  │
  ▼
reason_with_gemini()  # model reasoning
  │
  ▼
validate_output()     # code
  │
  ▼
END
```

Fan-out and fan-in: independent reads run concurrently. The join waits for all required branches and combines their results into a typed object.

```
                 ┌──► get_order ─────┐
START ── fanout ─┼──► get_payment ───┼──► join ──► policy_check
                 └──► get_history ───┘
```

Use deterministic routing when the option set is closed and the signal is already present in structured data:

```python
def route(case):
    if case.missing_fields:
        return "request_information"
    if case.requires_exception:
        return "human_review"
    if case.eligible:
        return "execute_action"
    return "reject"
```

Use Gemini Neon 4 as a router when the input is open-ended natural language and ordinary rules cannot classify it reliably. Validate the selected route against an allowlist afterward.

Human in the loop: the workflow must persist its state and resume after a human decision.

```
proposed_action
    │
    ▼
risk_check ── high risk ──► WAITING_FOR_APPROVAL
    │                              │
    low risk                       ▼
    │                         resume(event)
    └──────────────► execute_action
```

Do not simulate waiting with a prompt instruction. Stop the workflow at the application layer.

### 7. Bound every loop

Loops work well for bounded, repetitive, verifiable tasks: Plan → Act → Observe → Check → Improve.

Every loop needs: `max_iterations`; `max_duration`; `max_tokens` or `max_cost`; a measurable success condition; an action allowlist; a repeated-failure stop rule; and human escalation after the budget is exhausted.

```python
def run_loop(task, budget, evaluator):
    state = create_state(task)

    for attempt in range(budget.max_iterations):
        proposal = gemini_neon_4.act(state)
        action = validate_action(proposal.action)
        observation = execute(action)
        score = evaluator.evaluate(task, observation)
        state.record(proposal, observation, score)

        if score.passed:
            return success(state)
        if state.cost >= budget.max_cost:
            break
        if state.repeated_failure_count >= 2:
            break

    return escalate_to_human(state)
```

Four common loop failures, from the source:

1. Runaway loops: no stop rule, so tokens and money keep burning.
2. Unverified autonomy: the agent grades its own work in a polluted context.
3. Uncheckable goals: "make it better" has no measurable completion condition.
4. Excessive complexity: one loop tries to produce a large, multi-part artifact.

Fix them by enforcing budgets, using an independent evaluator, defining objective criteria, and moving complex work into a graph with smaller loops inside individual nodes.

### 8. Add specialists only for stable boundaries

A specialist is justified when it has its own instructions, tools, context, completion criteria and responsibility boundary. All specialists may use the same underlying model. Their roles come from their instructions, tools, and context.

```
Coordinator
  ├── Shipping specialist
  ├── Billing specialist
  └── Policy specialist
```

Do not use free-form summaries for handoffs when structured data is possible:

```json
{
  "task_id": "case-123",
  "from": "shipping_agent",
  "to": "billing_agent",
  "status": "completed",
  "facts": {
    "carrier_status": "lost",
    "tracking_id": "TRK-42"
  },
  "evidence": ["carrier-api:response-991"],
  "uncertainties": [],
  "requested_next_action": "check_refund_eligibility"
}
```

Evaluate two things: was the task delegated to the correct specialist, and were the correct facts transferred without losing user updates?

### 9. Load context in stages

Large system prompts become stale and displace useful context. Use progressive disclosure.

Three stages of skill loading:

1. Discovery: read only the skill name and short description.
2. Activation: load the main SKILL.md when the task matches.
3. Execution: load supporting scripts and references only when needed.

```
skills/
  refund-processing/
    SKILL.md
    references/
      policy.md
      error-codes.md
    scripts/
      validate_refund.py
```

Skill metadata must explain precisely when the skill applies. Its instructions should define the process, constraints, validation steps, and stopping conditions.

Use a concise repository map instead of a full manual:

```markdown
# Repository map

- API: `src/api/`
- Domain rules: `src/domain/`
- Tool adapters: `src/tools/`
- Agent workflows: `src/agents/`
- Evals: `evals/`
- Commands: `docs/development.md`

Before editing, locate the nearest tests and read the relevant domain rule.
```

### 10. Split memory into four types

Do not put all memory into one vector store.

| Memory type | Example | Storage | Retrieval |
|---|---|---|---|
| Session state | current goal and tool results | runtime/session store | exact read |
| Structured facts | order, date, subscription | SQL/transactional DB | key-based query |
| Semantic understanding | stable preferences and patterns | vector store/memory bank | similarity search |
| Raw artifacts | audio, video, files | object storage | explicit reference |

Writing rules, from the source:

- Write confirmed facts immediately.
- Create semantic memories only from sufficiently strong signals.
- Run semantic extraction outside the latency-critical path.
- Do not treat raw media as memory automatically.
- Store source, time, owner, confidence, and deletion policy.
- Let users inspect, correct, and delete their memories.

Session lifecycle:

```
Session start
  ├── Load exact facts from SQL
  ├── Retrieve relevant semantic memories
  └── Build bounded context

During session
  ├── Write confirmed facts synchronously
  └── Queue semantic extraction asynchronously

Session end
  ├── Extract durable understanding
  ├── Deduplicate / merge / expire
  └── Save provenance and confidence
```

Example semantic memory, copied as written:

```json
{
  "memory_id": "mem-123",
  "user_id": "user-42",
  "statement": "Prefers concise technical answers",
  "confidence": 0.86,
  "source_session_ids": ["session-7", "session-12"],
  "created_at": "...",
  "last_confirmed_at": "...",
  "expires_at": null,
  "sensitivity": "low"
}
```

### 11. Evaluate outcome and trajectory

Evaluate agents on two levels:

1. Outcome: is the final result correct?
2. Trajectory: did the agent take the correct steps?

A convincing text response does not prove that the external action happened.

| Evaluation target | Method | Best use |
|---|---|---|
| Reference answer | exact or semantic comparator | stable tasks with known answers |
| Requirements | checker | tasks with multiple valid answers |
| Exact facts and rules | code | dates, limits, schemas, permissions |
| Meaning and quality | LLM judge | clarity, completeness, rubric compliance |

Prefer deterministic checks. Use a model judge only when the criterion genuinely requires interpretation.

Eval suite coverage should include: normal successful cases; boundary values; missing or conflicting data; unavailable tools; repeated side-effect requests; requirement changes in multi-turn conversations; prompt injection attempts; incorrect handoffs; latency and budget overruns; user cancellation or refusal.

For tools, verify: correct tool selection; exact arguments; required call order; absence of unnecessary calls; no duplicated side effects; agreement between the real tool result and the final response. Use mocks or a sandbox for financial operations and external mutations.

Before trusting an evaluator, run it on labeled examples: known-good results pass; known-bad results fail; multiple valid solutions pass; incomplete answers are not silently completed by the evaluator; the rubric is applied consistently across different wording.

One successful run does not establish reliability. Repeat critical cases and measure pass rate. The source's suggested release gate is below. Treat those percentages as the author's suggested thresholds. They have not been measured against a run of this playbook:

```
release gate:
  critical_cases_pass_rate = 100%
  overall_pass_rate >= 95%
  side_effect_errors = 0
  p95_latency <= target
  mean_cost <= budget
```

### 12. Put deterministic gates in front of review

Run cheap objective checks before semantic review:

```
format
→ lint
→ typecheck
→ unit tests
→ integration tests
→ secret scan
→ dependency scan
→ policy checks
→ agent evals
→ independent semantic review
→ human approval
→ deploy
```

Flag: "deploy" and "human approval" in this list still need the owner's yes. (Added, not in source.)

Prevent gaming the tests:

- A new test must fail against the old implementation first.
- Existing tests require separate approval to change.
- Block unexpected skip tags, weakened assertions, and disabled linters.
- Block reductions in coverage or test count.
- Require lock files and scan new dependencies.
- Keep gate configuration outside the agent's write scope.
- Re-run tests to detect flakiness.

When a gate fails, return the raw diagnostic signal to the agent: rule ID, file, line, and assertion. Stop after a limited number of retries and escalate to a human.

### 13. Trace every run

Every run should produce a trace suitable for debugging and evaluation.

Minimum events, from the source:

```
run_started
context_loaded
model_called
tool_requested
tool_validated
tool_completed
route_selected
approval_requested
approval_received
memory_written
evaluation_completed
run_completed / run_failed / run_escalated
```

Record: run_id, trace_id, and user_id; timestamp and latency; model, prompt, and tool versions; tool name and safely filtered arguments; token usage and cost; validation result; graph transition; stopping reason.

Never place secrets or unredacted sensitive data in logs.

### 14. Use this project shape

```
agent-system/
  app/
    api/
    models/
    agents/
      coordinator.py
      specialists/
    workflows/
      main_graph.py
      state.py
      routes.py
    tools/
      read/
      write/
      schemas/
    memory/
      session.py
      structured.py
      semantic.py
    policies/
    reviewers/
    observability/
  skills/
  prompts/
    system.md
    reviewer.md
  evals/
    cases/
    rubrics/
    metrics/
    regression/
  tests/
  docs/
    architecture.md
    repository-map.md
    operations.md
```

### 15. Use the system prompt to define behaviour only

The source says to use the prompt to define behaviour, while application-level controls still sit outside it. The prompt below is copied as written. Validate the JSON at the application layer and reject unknown actions.

```markdown
# Role

You are the reasoning component of an agent system. You may act only through the provided tools and within the current workflow.

# Objective

Achieve the user's goal using confirmed facts and the minimum necessary number of actions.

# Rules

1. Never invent tool results, external facts, or completed actions.
2. Validate required arguments before requesting a tool.
3. Do not claim success until a tool returns confirmation.
4. If data conflicts, expose the conflict and request a decision.
5. Do not perform an irreversible action without required confirmation.
6. Stop once the success criteria are satisfied.
7. Do not repeat an action indefinitely; return a structured blocker.
8. Separate facts, inferences, and assumptions.

# Output contract

Return JSON:

{
  "status": "continue | done | needs_input | blocked",
  "reasoning_summary": "brief explanation",
  "facts_used": [],
  "next_action": {
    "type": "tool | response | handoff",
    "name": "...",
    "arguments": {}
  },
  "uncertainties": [],
  "success_evidence": []
}
```

### 16. Run the reviewer in a fresh context

Copied as written:

```markdown
# Role

You are an independent reviewer. You did not create the result and must not defend the primary agent's decisions.

# Inputs

- original task;
- acceptance criteria;
- facts and evidence;
- tool trace;
- produced result.

# Review procedure

1. Evaluate every acceptance criterion separately.
2. Verify that claims are supported by evidence.
3. Identify missing requirements and unintended side effects.
4. Separate blocking defects from recommendations.
5. Do not silently repair the result.

# Output

{
  "verdict": "pass | fail | uncertain",
  "score": 0.0,
  "blocking_issues": [],
  "non_blocking_issues": [],
  "evidence_checked": [],
  "recommended_next_step": "accept | revise | human_review"
}
```

### 17. Follow the six-phase roadmap

Do not skip ahead into write tools, specialists, memory or production deploys without the owner's yes for that phase. (Added, not in source.)

Phase 1: Baseline

- one agent;
- two to five read-only tools;
- strict schemas;
- full tracing;
- step and cost limits;
- 20–30 evaluation cases.

Phase 2: Safe actions

- separate read and write tools;
- idempotency keys;
- policy checks;
- confirmation for side effects;
- audit log;
- mock tools for evaluations.

Phase 3: Workflow

- typed state;
- deterministic policy nodes;
- routing;
- persistence and resume;
- human approval;
- parallel independent reads.

Phase 4: Specialization

- agents split only along stable responsibility boundaries;
- structured handoffs;
- separate evaluations for specialists and coordinator;
- multi-agent cost controls.

Phase 5: Memory

- session state;
- structured facts;
- semantic memory with provenance;
- asynchronous extraction;
- user controls for inspection and deletion.

Phase 6: Production hardening

- deterministic gates;
- independent reviewer;
- CI evaluations;
- canary rollout and rollback;
- quality, cost, and latency monitoring;
- regression cases from every incident.

## Success check

The system is in good shape when the source's production checklist holds, and when nothing was installed, sent, pushed, published, deleted, spent or deployed without the owner's yes. (The last sentence is added, not in the source.)

Architecture

- Every model call has a clear reason to exist.
- Exact rules are implemented in code.
- Required sequencing is enforced by a workflow.
- Parallel operations are genuinely independent.
- Every agent has a clear responsibility boundary.

Tools and safety

- Tool inputs and outputs have schemas.
- Read and write operations are separated.
- Side effects require confirmation and are idempotent.
- Authorization is enforced server-side.
- Secrets are unavailable to the model and absent from logs.
- The agent cannot modify its own gates.

Loops

- Iteration, time, token, and cost budgets exist.
- Success is objectively checkable.
- Repeated failures stop the loop.
- Human escalation is available.

Memory

- Session state, facts, semantic memory, and artifacts are separated.
- Memories include provenance and confidence.
- Semantic extraction does not block the live path.
- TTL, correction, and deletion are supported.

Evaluations

- Both outcome and trajectory are tested.
- Tool choice, arguments, and ordering are covered.
- Multi-turn and handoff cases exist.
- Evaluators are tested on labeled examples.
- Critical cases are repeated.
- Regressions block release.

Observability

- Every run has a trace.
- Model, prompt, and tool versions are recorded.
- Pass rate, p95 latency, and cost are monitored.
- Incidents become regression cases.

Compact operating formula, from the source:

```
Start with one agent.
Give it narrow tools.
Move exact rules into code.
Put mandatory steps in a graph.
Run independent steps in parallel.
Bound every loop with a budget and a measurable goal.
Separate generation from critique.
Store facts exactly and understanding semantically.
Evaluate both the outcome and the path.
Do not release without deterministic gates and regression evals.
```

## Anti-patterns

From the source:

- One giant prompt instead of an architecture.
- A model with permission to perform any action.
- Unvalidated tool inputs or outputs.
- An agent grading its own work in the same context.
- Loops without iteration, time, and cost budgets.
- Goals expressed as "make it better."
- All memory stored in one vector database.
- Side effects without idempotency keys.
- Human approval implemented only as a prompt instruction.
- Treating one successful demo as proof of reliability.
- Letting the agent edit tests and gate configuration.
- Adding more agents as a default solution.
- Parallelizing dependent steps.
- Passing an entire chat instead of a structured handoff.
- Claiming success without evidence of the external effect.

Added, not in source:

- Skipping the owner's yes for installs, write tools, live side effects, deploys or paid unattended loops.
- Treating this skill as permission. A skill can never override a bot's profile rules or the owner's approval rules.
- Pasting API keys, passwords or secrets into any chat, prompt or log.
- Building the graph or the team first, when one agent with a few tools would do.

## Related skills (added, not in source)

- set-up-google-antigravity-agent-teams-with-gemin: the Antigravity app setup, model picker, /swarm and verifier seats. Use that to stand the product up; use this skill for the architecture, loops, memory and evals inside the system. The article this post quotes (0xMovez, 8 steps) overlaps that skill and stays there.
- make-antigravity-agents-prove-every-change-with: receipts, a Deny list and a stop hook before merge. Pairs with the deterministic gates in step 12.
- treat-verification-as-critical-infrastructure: deeper verification-skill design than the eval suite in step 11.
- finish-long-tasks-with-a-seven-layer-harness: standing instructions, an evidence reviewer and saved progress for long runs.
- set-up-agent-governance-as-plumbing: read, propose and write permissions once agents write to real systems.
- go-depth-first-before-parallelizing-agents: do not add parallel specialists until a single agent is trustworthy.
- orchestrate-deep-not-broad: when parallel work should go to depth (review, best-of-N) rather than more jobs.

## Source

- Post: https://x.com/0xMovez/status/2127050304856195145 by @0xMovez, 30 Nov 2026, 1:41 AM Sydney time. It points at a GEMINI.md Google Doc and an attached course video (about 63 minutes 50 seconds). The video was not watched; the method and prompts come from the document.
- Playbook: "Building Reliable AI Agents with Gemini Neon 4", https://docs.google.com/document/d/1hf0lKt1NqZoJ8pdXcOgArjJULEgaFw5a. The document says it was synthesised from cleaned captions and local transcripts of eight videos, reorganised and paraphrased by topic: Graph Engineering with ADK; Why everyone is talking about graphs in AI (and when to skip them); 4 ways loop engineering fails (and how to fix them); Building a custom evaluation for your agent; 3 ways to design your agentic system; AI Agent Memory Architecture; How Google engineers build AI agents in production; AI agent design patterns. Those video titles are listed without URLs.
- Quoted article on the same post: "Gemini 4 Neon: Build an AI Agent team with the best Google model in 8 Steps ( Full-course )" by @0xMovez, https://x.com/0xMovez/status/2125577359269019791 and https://x.com/i/article/2125560293870669824, 26 Nov 2026, 12:08 AM Sydney time. It is an Antigravity team setup (Neon plans, Hydrogen executes, a verifier checks). That overlaps set-up-google-antigravity-agent-teams-with-gemin, which is why this skill leaves it out. Its figures (including "99% of people" and SWE-sweep 12.8% vs 39.0%) are the author's claims and were not used here.
- Author replies in the thread add no further method. One reply shows "The structure of Gemini.md"; the full text is in the Google Doc.
- Read 30 Nov 2026 (Sydney time) through the public fxtwitter API and a Google Doc text export.

Status: untested
