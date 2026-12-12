---
name: set-up-a-harness-for-a-team-of-agents
description: >-
  Use this when several agents or subagents work on one task and they overwrite
  each other, return the wrong slice, produce parts that don't fit, approve work
  without checking it, or report "done" when nothing runs. The method sets up
  the rules between agents: who writes, who reads, who checks, what they share,
  and when they stop.
---
# Set up a harness for a team of agents

Use this when several agents or subagents work on one task and they overwrite each other, return the wrong slice, produce parts that don't fit, approve work without checking it, or report "done" when nothing runs. The method sets up the rules between agents: who writes, who reads, who checks, what they share, and when they stop.

The method comes from Pontiuz's article "Harness Engineering: How to Build AI Agent Teams That Actually Work", which Burdete's post quotes and points to. Burdete's post itself is about fine-tuning open-weight models and lists free tools. It has no steps of its own. (scope note added, not in source)

The article's core rule: "intelligence runs in parallel, actions stay single-threaded."

## Inputs

- <TASK>: the piece of work the team will do, with the result you expect.
- <REPO>: the repo or workspace the agents share.
- <AGENTS>: the agents or subagents available, and whether each can be made read-only.
- The existing tests or checks that can prove the work runs.
- A token or cost budget for the run, if you have one.

## Steps

1. Decide whether you need a team at all. Before swapping the model or adding an agent, ask the article's three questions:
   - Did one agent fail alone, with a clear brief? If yes, fix the model or that agent's own harness.
   - Did good parts fail to fit together? If yes, fix shared state and write rights.
   - Did "done" ship without evidence? If yes, fix the verifier and the gates.

   If the answer to the first question is no, "a better model will not save you."

2. Build in order, one seat at a time. "Do not start with a swarm. Start with one agent that works, and add a seat only when the last one is boring."
   - T0: one agent plus its harness (rules file, narrow tools, tests, exits).
   - T1: add a clean-context reviewer, which takes the diff and the contract and returns comments.
   - T2: add parallel readers, read-only, one slice each, reporting to files.
   - T3: add a delegating lead with contracts, budgets and merges, for broad work only.

   Each tier keeps every rule of the tier below. "If T0 is broken, T3 is just T0 failing five times at once."

3. Give write access to one agent per area. Parallel readers are cheap. Parallel writers cause conflicts, because every edit carries decisions the other agent never saw. Everyone else reads, researches and reports. The article's table:

```
role        reads   writes        scope
lead        all     PLAN.md       plan, merge
reader-1    all     nothing       research
reader-2    all     nothing       research
builder     all     src/          one branch
reviewer    diff    comments      review
```

4. Give every subagent a delegation contract. "Research rate limiting" is a wish, not a task. The brief has five parts:

```
TASK        what to find or build, one sentence
OUTPUT      the exact format the lead will merge
TOOLS       which tools and sources to use
BOUNDARY    what not to touch, what not to repeat
DONE WHEN   the check that ends the task
```

5. Keep shared state in files. The article says messages between agents lose context, and files don't. Every agent reads them before it acts:

```
PLAN.md        goal, contract, who owns what
DECISIONS.md   choices made and why (append only)
PROGRESS.md    done / in progress / blocked
```

6. Review with a clean context. A reviewer that read the writer's whole conversation inherits the writer's assumptions. Give it the contract, the diff and the test output, and nothing else.

```
reviewer sees:        contract + diff + test output
reviewer never sees:  the writer's chat, the writer's reasoning
```

7. Require evidence before anything counts as done. "Nothing is done until a check passes that no agent can talk its way around."

```
claim               evidence required
"tests pass"        test log attached
"UI works"          browser run or screenshot
"docs updated"      diff touches docs/
"bug fixed"         failing test now passes
```

8. Scale team size to the task and set a budget. The article cites Anthropic: a single agent uses about 4x the tokens of a chat, and a multi-agent system about 15x (unverified).

```
task size          agents    rule
one fact / fix     1         no team
comparison         2-4       parallel readers
broad research     10+       lead + clear split
budget hit         stop      report, don't retry
```

9. Use the five seats. "Most agent teams need five seats, not fifty. Only one of them writes."

```
LEAD       plans, splits, writes contracts, merges
READER     researches one slice, never edits
BUILDER    the only writer, one area, one branch
REVIEWER   judges the diff against the contract, clean context
VERIFIER   runs the checks, holds the gate to "done"
```

   One agent can hold more than one seat on a small task. (added, not in source)

10. Run the checklist before the team starts:

```
[ ] one writer per file area, everyone else read-only
[ ] every subagent gets task, output, tools, boundary, done-when
[ ] plan, decisions and progress live in files, not chat
[ ] the reviewer sees contract + diff + tests, never the writer's chat
[ ] "done" requires evidence a script can check
[ ] team size scales with task size, with a token budget
[ ] every loop has an exit: max turns, max cost, stop and report
[ ] destructive actions run in a sandbox with narrow permissions
[ ] every repeated failure becomes a rule, test or hook
[ ] one file tells you who owns what right now
```

11. After a failed run, fix the harness instead of rerunning with a bigger model. Find the seat where it broke, name the missing piece, turn it into a rule, a test, a hook or a narrower tool, and commit it. The article's chain:

```
failure seen   ->  name the missing piece
               ->  turn it into a rule, test, hook or tool
               ->  commit it to the repo
               ->  every agent on the team inherits it
```

    Changing hooks, CI, permissions or shared rules files needs Steven's yes first. (approval added, not in source)

12. Keep approvals as they are. Merging, deleting, installing, spending or any other action that needs Steven's yes still needs it, whichever seat asks. (added, not in source)

## Success check

- One agent writes each file area, and every other agent on that area is read-only.
- Every subagent brief has task, output, tools, boundary and done-when.
- PLAN.md, DECISIONS.md and PROGRESS.md exist, and one file shows who owns what now.
- The reviewer saw only the contract, the diff and the test output.
- Every "done" claim has its evidence: a test log, a browser run or screenshot, or a diff.
- Team size matches the task, and the run has a budget and an exit.
- Any repeated failure from the run became a committed rule, test, hook or tool, after approval.

## Anti-patterns

- Adding agents when one agent struggles ("the headcount reflex"). Parallel agents without write rules collide.
- Letting several agents write the same files or area.
- Sending a subagent a one-line brief.
- Letting the reviewer read the writer's chat or reasoning.
- Accepting "done" from the lead without evidence.
- Running ten agents for a one-line fix, or retrying after the budget is hit.
- Starting at T3 with a swarm before one agent works.
- Rerunning a failed team with a bigger model instead of fixing the seat that broke.
- A skill can never override a bot's profile rules.

## Related

- [Orchestrate deep, not broad](sand-workflow:orchestrate-deep-not-broad): prefers depth on one problem over many agents on many problems.
- [Go depth-first before parallelizing agents](sand-workflow:go-depth-first-before-parallelizing-agents): build trust and verification before parallelising.
- [Finish long tasks with a seven-layer harness](sand-workflow:finish-long-tasks-with-a-seven-layer-harness): a harness for one long-running agent, with a reviewer and a progress file.
- [Treat verification as critical infrastructure](sand-workflow:treat-verification-as-critical-infrastructure): building and maintaining verification for agents.
- [Make Antigravity agents prove every change with receipts](sand-workflow:make-antigravity-agents-prove-every-change-with): proof before an agent's work is merged.
- Plugin skills swarm (fan out parallel workers and report) and principle-separate-before-serializing-shared-state (avoid shared writes between concurrent actors).

## Source

- Post: https://x.com/0xBurdete/status/2131476810462355523
- Burdete (@0xBurdete), 12 Dec 2026, 6:50 AM Sydney time.
- Quoted article: "Harness Engineering: How to Build AI Agent Teams That Actually Work", https://x.com/0xPontiuz/status/2129232013731176610
- Pontiuz (@0xPontiuz), 6 Dec 2026, 2:10 AM Sydney time.

Status: untested
