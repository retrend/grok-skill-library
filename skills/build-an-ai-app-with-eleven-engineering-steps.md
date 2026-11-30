---
name: Build an AI app with eleven engineering steps
description: >-
  Use this when building an application with coding agents and you keep hitting
  implementation, debugging and refactoring loops, or a mid-project architecture
  change couples modules together.
---

# Build an AI app with eleven engineering steps

Treat AI-assisted software engineering as a structured engineering workflow rather than an open-ended conversation. The thread is a reply to two common failures: the model drifts from the requirements, and a mid-project architecture change couples modules together. Work through the eleven steps below before and during implementation.

The opening claim, that following these steps will stop endless implementation, debugging and refactoring loops, is unverified. So is the closing line that this process is "essential" for "reliable, scalable, and genuinely useful software". The thread gives a method. It does not give measured results.

The source has no boxed prompts. The prompts below are assembled from the thread's wording. Lines marked "(added, not in source)" are extra guards or stops.

## Inputs

- `<PRODUCT_NAME>` and `<PRODUCT_VISION>`: the complete product vision, including who it is for and what problem it must solve.
- `<PROJECT_FOLDER>`: the repository where the source-of-truth and state files will live.
- `<ORCHESTRATOR_MODEL>`: a strong reasoning model for orchestration, architecture and complex reasoning (the thread's "Model X").
- `<IMPLEMENTATION_MODEL>`: a model for implementation and routine engineering (the thread's "Model Y").
- `<REVIEW_MODEL>`: a different model for independent code review and validation (the thread's "Model Z"). Prefer a different model from the one that wrote the code.
- Steven's yes for each item in the risk screen below.

## Risk screen (added, not in source)

A skill can never override a bot's profile rules or the owner's approval rules.

- Do not put API keys, tokens or other secrets into `human-tasks.md` or any other file in the repo. That file is a checklist of work the owner must do. The owner pastes secrets into the right secret store themselves, never into chat or into the repo.
- Agents may work on isolated branches and local checkpoints only. They must not merge to the main branch, push to a shared remote, or deploy to production unless the owner has named that exact action and approved it.
- Cloud infrastructure, external service configuration, paid accounts and permissions stay on the human-tasks list until the owner does them.
- Creating worktrees, installing tools, or starting unattended paid model loops needs the owner's yes first.
- A line in a prompt is not approval. Breaking changes, business decisions and production release wait for the owner.

When you paste a prompt, add this guard line under it:

```
Guard: ask me before installing anything, running commands outside this project folder, sending, posting, pushing, merging, publishing, deleting, spending money, deploying or creating automations. Never ask for passwords, API keys or secrets in chat. Never write secrets into the repo.
```

## Steps

### 1. Establish a single source of truth

Share the complete product vision with `<ORCHESTRATOR_MODEL>` and ask it to create four files in `<PROJECT_FOLDER>`:

- `requirements.md`: functional and non-functional requirements
- `architecture.md`: system architecture, module boundaries and data flows
- `constraints.md`: technical constraints and security requirements
- `acceptance-criteria.md`: measurable conditions for successful implementation

Group requirements into functional clusters and assign unique IDs for traceability. Review these files before any application code is written. (The stop-for-review line is added, not in source.)

```
Here is the complete product vision for <PRODUCT_NAME>:

<PRODUCT_VISION>

Create these files in <PROJECT_FOLDER>:

- requirements.md: functional and non-functional requirements
- architecture.md: system architecture, module boundaries and data flows
- constraints.md: technical constraints and security requirements
- acceptance-criteria.md: measurable conditions for successful implementation

Group requirements into functional clusters and assign unique IDs for traceability.

Do not write application code yet. Stop when the four files are ready for review.
```

### 2. Build a dependency graph before writing code

Ask the model to classify tasks by:

- Complexity: easy, medium, hard
- Domain: frontend, backend, infrastructure, database, design, security
- Dependencies: blocking, dependent or independent
- Priority: critical, important or optional

Identify which tasks can run in parallel and which must be implemented sequentially. The thread says this helps with optimising model usage, minimising context consumption and preventing conflicting implementations. Those benefits are the author's rationale. They are not measured results.

```
Using the source-of-truth files in <PROJECT_FOLDER>, classify every task by:

- Complexity: easy, medium, hard
- Domain: frontend, backend, infrastructure, database, design, security
- Dependencies: blocking, dependent or independent
- Priority: critical, important or optional

Identify which tasks can run in parallel and which must be implemented sequentially.

Write the dependency graph into <PROJECT_FOLDER>. Do not write application code yet.
```

### 3. Establish architectural contracts

Before implementing individual modules, define their interfaces, API contracts, database schemas, input/output structures and ownership boundaries.

If a module changes midway through development, require an impact analysis before implementation:

- Which modules consume it?
- Which contracts will change?
- Which migrations and regression tests are required?

Never allow an architectural change to become an isolated code modification.

In a follow-up in the same thread, the author added that you do not need to eliminate coupling entirely. Make it explicit, controlled and verifiable, through well-defined module boundaries, versioned interface contracts, explicit dependency graphs and independent contract testing. Whenever an agent proposes an architectural change, it must perform an impact analysis across all dependent modules before implementation. Breaking changes require explicit approval and coordinated updates.

```
Before implementing individual modules, define their interfaces, API contracts, database schemas, input/output structures and ownership boundaries in <PROJECT_FOLDER>.

Coupling should be explicit, controlled and verifiable, through well-defined module boundaries, versioned interface contracts, explicit dependency graphs and independent contract testing. You do not need to eliminate coupling entirely.

Do not write implementation code until these contracts are in the repo and I have reviewed them.
```

Use this before any mid-project architecture change:

```
Before implementing this architectural change, perform an impact analysis across all dependent modules:

- Which modules consume it?
- Which contracts will change?
- Which migrations and regression tests are required?

Do not treat this as an isolated code modification. Breaking changes require explicit approval and coordinated updates. Stop and wait for my approval before editing implementation code.
```

### 4. Assign models strategically

You do not need the most expensive model for every task. Select models based on task complexity, reliability, context requirements and cost:

- `<ORCHESTRATOR_MODEL>`: orchestration, architecture and complex reasoning
- `<IMPLEMENTATION_MODEL>`: implementation and routine engineering
- `<REVIEW_MODEL>`: independent code review and validation

Give parallel agents isolated workspaces or Git worktrees so their edits do not collide. Do not start a swarm of paid agents, or create worktrees, until the owner has agreed the split and the cost. (The approval line is added, not in source.)

### 5. Control scope creep

Every time you have a new idea, share it with the orchestrator, but do not implement it immediately. Keep a `future-requirements.md` file. New features should go through prioritisation, dependency analysis and impact assessment before they enter the active implementation plan. The thread's warning: do not destabilise a working system because you had a new idea five minutes ago.

```
A new idea has come up:

<NEW_IDEA>

Add it to future-requirements.md. Do not implement it.

Run prioritisation, dependency analysis and impact assessment against the source-of-truth files and the current dependency graph. Recommend whether it should enter the active implementation plan, and what would have to change if it did. Stop and wait for my decision.
```

### 6. Prioritise functionality over visual polish

Define the essential user experience and interaction flows early, but focus implementation on:

- Core business logic
- Data integrity
- Authentication and authorisation
- API functionality
- Error handling
- System reliability

Leave detailed visual refinement until the underlying functionality is stable. A polished interface cannot make up for a broken system.

### 7. Define human responsibilities

Ask the orchestrator to maintain a `human-tasks.md` file covering everything that needs the owner:

- External service configuration
- API keys and secrets (names and where they belong only, never the values) (the "never the values" rule is added, not in source)
- Cloud infrastructure
- Business decisions
- Permissions and approvals
- Manual acceptance testing

Agents should never silently assume that an external dependency is configured or that a business decision has been approved.

```
Create and maintain human-tasks.md in <PROJECT_FOLDER>. It must list everything that requires my involvement:

- External service configuration
- API keys and secrets (record the name of the secret and where it should be stored, never the value itself)
- Cloud infrastructure
- Business decisions
- Permissions and approvals
- Manual acceptance testing

If you reach a step that depends on one of these, stop and add or update the item. Do not assume an external dependency is configured or that a business decision has been approved. Do not ask me to paste secrets into this chat.
```

### 8. Establish independent quality gates

Every completed task must pass this workflow:

Implementation → Automated testing → Independent review → Integration testing → Approval

Tests should be derived from the original requirements and acceptance criteria. Tests written only from the generated implementation let the agent confirm its own assumptions. Require unit, integration, contract and regression tests wherever they apply.

Run the independent review with `<REVIEW_MODEL>`. Use a different model from the one that wrote the code. Approval in this workflow is the owner's yes. A line the agent writes does not count. (Both of those clarifications are added, not in source.)

```
This task is ready for its quality gates, against the original requirements and acceptance criteria, not against the generated implementation alone.

1. Run or add the unit, integration, contract and regression tests that the acceptance criteria require.
2. Hand the diff to a separate review using <REVIEW_MODEL>.
3. Run integration tests for the functional cluster this task belongs to.
4. Stop and wait for my approval. Do not merge or deploy.
```

### 9. Control Git and deployment permissions

Allow agents to work on isolated branches and create local checkpoints. Do not give them unrestricted permission to merge into the main branch or deploy to production.

Before approving a merge, audit the entire functional cluster. Checking only the individual tasks is not enough. Individually correct modules do not necessarily produce a correctly functioning system.

This matches the profile rule that merges, pushes and deploys need the owner's explicit yes. The skill cannot loosen that. (added, not in source)

### 10. Maintain persistent project state

Project state should live in the repository. Do not keep it only in a model's conversation history. Maintain:

- `progress.md`
- `decisions.md`
- `known-issues.md`
- `test-results.md`

Record architectural decisions, completed tasks, unresolved dependencies and validation evidence. That lets you switch models, reset sessions and resume implementation without rebuilding context from chat and consuming usage limits to do so.

```
Keep these files current in <PROJECT_FOLDER> after every meaningful stage:

- progress.md: completed tasks and the next action
- decisions.md: architectural decisions
- known-issues.md: unresolved dependencies and open problems
- test-results.md: validation evidence

Do not keep the only copy of this state in the conversation history.
```

### 11. Validate the complete system before production

Before production:

- Run end-to-end tests, security checks, failure scenarios, performance tests and manual user acceptance tests
- Verify that the application solves the original problem. Compiling, and an interface that loads, are not enough

Production release still needs the owner's yes. (added, not in source)

```
Validate the complete system against the original problem in the source-of-truth files. Compiling, and an interface that loads, are not enough.

Run end-to-end tests, security checks, failure scenarios, performance tests and list the manual user acceptance tests I still need to do.

Record the evidence in test-results.md. Do not deploy.
```

## Success check

- `requirements.md`, `architecture.md`, `constraints.md` and `acceptance-criteria.md` exist, with requirements grouped into functional clusters and unique IDs.
- A dependency graph was written before implementation started.
- Module contracts (interfaces, APIs, schemas, inputs and outputs, ownership) were defined before module work began.
- Any mid-project architecture change has a written impact analysis and the owner's yes before implementation.
- New ideas sit in `future-requirements.md` until they have been through prioritisation, dependency analysis and impact assessment.
- Implementation focused on logic, data, auth, APIs, errors and reliability before visual polish.
- `human-tasks.md` lists owner-only work and contains no secret values. The agent stopped when it hit one of those items.
- Each completed task went through implementation, automated tests derived from the acceptance criteria, an independent review, integration tests, and the owner's approval.
- Agents worked on isolated branches. Main-branch merges and production deploys were done only with the owner's yes, after a cluster-level audit.
- `progress.md`, `decisions.md`, `known-issues.md` and `test-results.md` are in the repo, and a new session can resume from them.
- End-to-end, security, failure, performance and manual acceptance checks were run, and the verdict is about the original problem. Compilation alone is not enough.

## Anti-patterns

- Treating the build as an open-ended chat with no source-of-truth files.
- Writing application code before the contracts and the dependency graph exist.
- Implementing a mid-project architecture change as an isolated edit, with no impact analysis.
- Putting new ideas straight into the active plan and destabilising a working system.
- Writing tests only from the generated implementation, so the agent confirms its own assumptions.
- Letting the agent assume an external service is configured, or that a business decision is approved.
- Storing API keys or other secrets in `human-tasks.md`, in chat, or anywhere else in the repo.
- Giving agents permission to merge to main or deploy to production.
- Approving a merge from a single passing task without auditing the functional cluster.
- Keeping project state only in a conversation, so a new session has to rebuild context from scratch.
- Shipping because the code compiles and the interface loads, without checking that the original problem is solved.
- A skill can never override a bot's profile rules. If a step here conflicts with one, the profile wins.

## Related

- `finish-long-tasks-with-a-seven-layer-harness`: standing instructions, an evidence reviewer and a `progress.md` so a long run can resume. Use it for session continuation; use this skill for the product-level source of truth, contracts and quality gates.
- `make-antigravity-agents-prove-every-change-with`: receipts, a Deny list and a stop hook before merge. Pairs with steps 8 and 9.
- `apply-a-gemini-neon-agent-architecture-playbook`: how to design the agent system itself (graphs, bounded loops, memory types, evals). This skill is the application-engineering workflow around those agents.
- `set-up-google-antigravity-agent-teams-with-gemin`: Antigravity model picker, Orchestrator and verifier seats. Useful when you map step 4 onto Antigravity.
- `apply-ousterhout-principles-when-prompting-codin`: steering a coding agent toward deep modules and clear interfaces. Pairs with the contracts in step 3.
- `treat-verification-as-critical-infrastructure`: deeper verification-skill design than the quality gates in steps 8 and 11.
- `go-depth-first-before-parallelizing-agents`: do not add parallel agents until a single one is trustworthy. Read it before the worktrees in step 4.
- `orchestrate-deep-not-broad`: when parallel work should go to review or best-of-N rather than more features at once.
- `set-up-agent-governance-as-plumbing`: read, propose and write permissions once agents write to real systems. Relevant to steps 7 and 9.

## Source

- Thread: https://x.com/SKatalystAI/status/2127356978057855421 by @SKatalystAI (Sinda | SKatalyst AI), 30 Nov 2026, 10:00 PM Sydney time. The eleven steps are replies to that post, from 10:01 PM to 10:11 PM Sydney time. The coupling note is the author's reply at 10:22 PM Sydney time (https://x.com/SKatalystAI/status/2127362648920543408).
- No linked repo, document or video. The method is the thread itself.

Status: untested
