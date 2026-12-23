---
name: "Run many coding agents with leads and loopers"
description: "Use this when running many coding agents at once and work slows down from chatter, reverts, repeated slow paths or drift, and you want flat lead-and-worker teams, a quiet task system, hourly and two-hourly lead reviews, a looper that removes slow paths, a review inbox, fix forward, DRY, and a daily sweep."
---
# Run many coding agents with leads, loopers and sweeps

The method is from Nate (@natebirdman), "How to move way faster with lots of agents". It is a list of operating rules for many agents, with a few clarifications in the author's replies. Steps marked "(added, not in source)" are added here. Figures are the author's and are unverified.

## Inputs

- `<PROJECT>`: the codebase or project the agents work on.
- `<AGENTS>`: the agents available, with their models. The post names Neon, Opus and Astra.
- `<TASK_SYSTEM>`: the task tracker agents read and update.
- `<INBOX>`: a place where agents can share results and media and the user can reply quickly. The author uses Team Machines, which is their own product.
- `<METRICS>`: metrics for the daily sweep.

## Steps

1. **Keep teams flat.** Use leads and workers, with a maximum of 10 workers per lead. In a reply the author clarified: "10 workers unlimited leads really. It's just a feel that things get disorganized past that."
2. **Leads report hourly.** Leads write an hourly report. During the hour, leads actively improve their team. In the report they name what is slowing their team down most and how they will improve it.
3. **Leads think meta every two hours.** Ask: are we doing the right work, should we scale up or down, should we shift, are we missing anything big?
4. **Pick leads carefully.** The author says Neon is the best lead "by 2-3x" and that Opus "will always enter 'delegation mode'". For Neon, say: "stay active and help hands on". The author says this gives about 20 solid pieces of work each hour.
5. **Use a task system with a "quiet work" rule.** No messages between agents unless one is blocked, or unless coordination clearly improves speed. No acknowledgements. This also allows handoff to other models. Agents update tasks with only the information the next agent needs.
6. **Keep two standing teams.** Always have at least one team for CI/CD and one for "the system", meaning making sure things aren't breaking, and cleaning and fixing.
7. **Add a looper agent or skill, run on Neon.** The author calls this the most useful recent change. The skill says, in the author's words: "you never stop, you scan what's going on, you identify what's slowing down agents, and you optimize it, and make it so it's impossible for agents to fall into the slow path again". Check this agent through the day. The author says fixes like "agent Y was spending 30 minutes and now it takes 1 minute" come constantly. "NEVER STOP LOOPING." Consider two or more loopers.
8. **Set up an inbox.** Agents share results and media there, and the user replies quickly, for example with "Approve" or shortcuts. The author finds it cleaner if only leads share, apart from agents doing visual work.
9. **Add one standing reviewer.** The author says one standing Astra agent can review about 25 Neon agents at once and find quality problems. Tell it not to be pedantic.
10. **Fix forward.** Agents tend to waste hours reverting and rebuilding over minor issues. Fix forward instead. This depends on taste and on being able to ship small bugs.
11. **Keep it DRY.** Tell agents to keep code DRY, constantly, in context and all the time.
12. **Run a daily sweep.** A sweep agent scans with many medium or small agents. Give it metrics and things to clean. The author calls it a "24-hour psychic anchor" and says it takes time to dial in.
13. **Approve changes with outside effects** (added, not in source). Loopers, sweeps and CI/CD teams that install tools, change CI config, delete code or spend money wait for the user's yes first.

## Success check

- Each lead has 10 or fewer workers, and hourly reports name the biggest slowdown and a fix.
- Agents coordinate through tasks, with messages only when blocked.
- CI/CD and system teams exist.
- At least one looper is running and logs the slow paths it removed.
- Results reach the user through the inbox for approval.

## Anti-patterns

- Deep hierarchies of leads.
- Agents sending acknowledgements or chatter when not blocked.
- Reverting and rebuilding over minor issues.
- Duplicated code.
- Letting agents repeat a slow path instead of fixing it.
- A reviewer that is pedantic.
- Letting loopers or sweeps change systems without approval.
- A skill can never override a bot's profile rules. Where they conflict, the profile rules win.
- The user's Humanise writing rules win over this skill for anything written for people.

## Related

- set-up-a-harness-for-a-team-of-agents: rules for who writes, reads and checks in a team of agents.
- set-up-a-slow-turn-retro-hook-for-coding-agents: a Stop hook that makes an agent fix its own slow turns.
- orchestrate-deep-not-broad: choosing depth over breadth when parallelising agents.
- go-depth-first-before-parallelizing-agents: build depth before adding parallel agents.

## Source

- Post: https://x.com/natebirdman/status/2135440435384643662
- Author: Nate (@natebirdman)
- Date: Wed 23 Dec 2026, 5:20 AM Sydney time
- Clarification on the 10-worker cap: author's replies in the same thread

Status: untested
