---
name: "build-an-ai-operating-system-for-a-business"
description: "Use this when a business wants AI and automation across how it runs, or an agency is scoping, pricing and keeping such a build for a client: map how the work is done in practice, design the system on paper, put the database first and agents last, get the team using it, and price from the cost of the problem."
---
Use this when a company wants AI and automation across its operations, or someone is planning, pricing or maintaining that build for a client. It follows the six modules in Luke Pierce's 2-hour video: map how the company runs, design the system on paper, get the team to use it, get paid before building, price and propose the build, and turn one build into a long-term client.

The video's starting rule: an AI implementation is two steps. First get everything into one source of truth, then put agents and automations on top. Companies that bolt AI onto a mess get wrong outputs, and the team stops trusting it.

No conflicts found with the SEO and AEO Bible or the Humanise writing rules. (checked, not in source)

## Inputs

- <COMPANY>: the business, its size, departments and headcount.
- <SPONSOR>: one leader, usually the CEO or COO, who owns the mapping.
- <DEPARTMENTS>: the departments, with at least one person per department who does the day-to-day work.
- <TOOLS>: every tool, spreadsheet, shared folder and inbox in use.
- The client's own figures: hours per week on manual work, and the fully loaded hourly cost of the people doing it.
- <BUILD_COST>: what it costs the builder to deliver, for the margin check.
- Interview notes, process maps, the tool list and the ranked opportunity list, as they are produced.

## Steps

### Module 1. Map how the company runs

1. Don't take the request at face value. The speaker says that on Upwork, 75% of the time what the client asked for wasn't what they needed (unverified). Find the real problem first.

2. Set up the audit before interviewing anyone:
   - One sponsor in leadership owns the mapping, tells the team it is happening, clears calendars and is the contact when something is stuck.
   - The team hears about it from leadership first, framed as finding what slows them down and taking busy work off their plate, so they don't fear a headcount review.
   - Book every interview in the first week, within one to two weeks depending on company size, so mapping doesn't drag on for a month.

3. Interview the people who do the work. Allow 60 to 90 minutes per person, with at least one person in every department, and never only the managers, because managers give the executive map. Starter questions from the video:
   - "walk me through this from the very beginning to the very end"
   - "where does information come from? Where do you send it?"
   - "What do you type or copy by hand more than once?"
   - "where does work sit in wait? Who is it waiting on?"
   - "Which numbers won't you trust until you've gone over them yourself?"
   - "what workaround does nobody officially know about?"
   - "what part of your job do you hate doing?"
   - "if volume doubled next quarter what would break first?"

   Follow up a couple of days later, because people remember forgotten steps and exceptions then. The speaker says those exceptions can be another 20% of cases (unverified).

4. Draw the floor map. Each lane is a role or department. Each box is one step: who does it, in what tool, and roughly how long it takes. Arrows show where the work goes next. Mark where something gets retyped, where work waits and for how long, and any spreadsheet or workaround outside the main system. Make one map per core workflow, such as lead to close, handoff, delivery and invoicing. It should be detailed enough that a new hire could follow it. Show each map back to the people interviewed and ask "is this right? What did we miss?"

5. Build the tool list. For every tool, spreadsheet, shared folder and inbox, record what it holds, who writes to it, who reads it, what it overlaps with, and what it costs per month or year. Two tools written to about the same thing show where data starts to disagree.

6. Put a dollar figure on each problem, using their numbers:
   `hours per week on the manual work × cost per hour of those people × 52`, plus the cost of mistakes and stalled deals.
   The video's example: 10 hours a week at $77 an hour is about $40,000 a year for one re-entry loop. Read the figure back: "you said this takes 10 hours a week and this person costs $77 an hour so that's roughly $40,000 a year. Is that right?"

7. Score every opportunity on four things: what it's worth a year, how hard it is to build in weeks, whether it depends on the foundation being in place, and whether the team will use it. Pick the first three: the foundation (core data in one place), the biggest return that is easy to build, and a quick win the team can see in the first couple of weeks. Lower-scoring ideas go later on the list.

8. Write the blueprint: process maps, the tool list, every problem with its dollar figure, opportunities ranked by return against build difficulty, the future system, and a phase plan with budget ranges. Walk through it live with every decision maker. Never email it first. Go through what was found, where time and money go, read the dollar figures back, let them push back, agree the first phase, and book the next call before hanging up.

   Mapping takes one to four weeks depending on company size. If interviews keep being rescheduled, answers are one line, the sponsor goes quiet, or the CEO wants to skip to a demo, the speaker walks away. (judgement call for the user, not an automated action)

### Module 2. Design the system on paper before building

9. Design the data model by answering three questions: what are the core things the business runs on, what does each carry, and how do they connect. Take the fields from the floor map. The model must work for every department at once, with one client record linked across departments.

10. Apply the one write path rule. Every piece of data is created in one place and updated through one path, and everything else reads it. Go field by field and ask where it gets written, who does it and who may change it. If the answer is more than one place, fix the design.

11. Sort every piece of work into three buckets:
    - A rule you can write down completely, such as "form comes in, creates the record, assign the owner, notify the channel": a plain automation, with no AI.
    - Reading or writing, such as sorting inbound email, pulling details from a PDF, drafting a document or summarising a call: an AI agent.
    - Decisions, such as approving a quote or hiring: a person decides, and the system puts the history, numbers and context in front of them.

12. Label every tool on the tool list:
    - Absorb: the new system takes over the job and the tool is cancelled.
    - Keep: a good tool doing its job well, connected rather than replaced, such as accounting software or systems with compliance reasons.
    - Kill: redundant or unused, cancelled with nothing rebuilt.
    Cancelling any subscription or deleting data needs the user's yes (approval added, not in source).

13. Write the switchover plan before building. Choose one:
    - Full move: all data comes over, and both systems run side by side for about a week.
    - Cutover date: new work goes to the new system, and old work finishes in the old one.
    - Mix: clients, contacts and vendors move over, and old projects finish where they are.
    The choice depends on how long work cycles run and how often the team looks up old records.

14. Clean the data before moving it. Find duplicates, dead records and deals that never closed. Agree upfront what counts as a duplicate, what counts as dead, and how far back to go. Someone on the client side owns the cleanup decisions and signs off before anything moves. Deleting or merging records needs the user's yes (approval added, not in source).

15. Build in a fixed order: the database first (tables, relationships, permissions, views), then the workflows that move information (plain automations), then the AI agents on top of clean data. Each phase meets its standard before the next starts. Pick tools after the design. The speaker's team builds mid-market systems on Cloudflare D1, in a sandbox first, with observability and eval boards. Small companies can use low-code tools. Buying hosting or tools needs the user's yes (approval added, not in source).

16. Connect kept tools in one direction per piece of data. Decide which side owns each piece. Example: the new system sends the invoice, and the accounting software reports back whether it is paid. If there's no good connection, use a scheduled export and import, or read the emails the tool already sends. Don't sync everything both ways.

17. Set security deliberately: permissions by role, an audit log of who or which agent changed what and when, building and testing in a sandbox with test data, and agents limited to the data their job needs.

18. Design each agent like a hire:
    - One agent gets one job.
    - It sees only the data that job needs.
    - Decide what it may do alone and what it only drafts. Early on, almost everything is a draft reviewed by a person.
    - A person reviews anything that costs money, goes to a client, or can't be undone, every time.
    - Build a test set of real past examples with the right answer for each. If the agent isn't consistent, it doesn't ship.

19. Keep the client close during the build. Show them something every day, and demo to the people who will use it. Hold structured calls: prep internally, send the agenda the day before, then recap, demo, feedback and next steps, with a written summary the same day. Sending agendas and summaries needs the user's yes (approval added, not in source). Keep scope on a project board. Anything new goes on a change list: it gets scoped and priced on its own, swaps out something of the same size, or waits for the next phase.

20. Build the handoff from day one: names a stranger could follow, documentation written for a new hire, an admin guide, and troubleshooting steps. Before shipping, test four ways: does it work, including permissions checked by logging in as each role; what happens with missing data, bad formats, duplicates or a spike in volume; can a normal team member use it without the docs; and are agent answers consistent and accurate against the test set. Push to production only after all four pass. Going live needs the user's yes (approval added, not in source).

### Module 3. Get the team to use what you build

21. Plan adoption from the first two weeks. Announce the switch date weeks ahead, finish training before it, and cancel the old tools on schedule. Don't keep the old spreadsheet "for a couple of weeks", because it becomes a competing source of truth.

22. Hand off in order: a full walkthrough with leadership, then training split by role, kept short and focused on what each person does daily. Record every session. Write docs step by step with screenshots for someone on their first day.

23. Track adoption rate: the share of mapped workflows running through the new system, per workflow as well as overall. In the first 30 days, look for shadow spreadsheets by asking and by checking for workflows with low numbers. Low use means either poor training or a missing case, so retrain or build what's missing. For a person who won't switch, find out why: fear of looking slow, fear of replacement, or a real gap. Fix real gaps, and bring sceptics in early as testers. Avoid rebuilding the system around one person or keep the old tool alive for them.

24. When adoption stalls, find which workflows aren't running through the system and watch the owners work for 30 to 60 minutes. Causes are usually one of five: a case the system doesn't handle, too many clicks, missing training, the old tool still available, or a manager who isn't using it. Fix that, then tell everyone what changed.

25. Keep it alive after launch: logs of clean and failed runs and unused features, alerts on failures, and a channel for small annoyances fixed fast. The first 90 days: week one, daily check-ins and same-day fixes; weeks two to four, watch adoption per workflow; month two, time the workflows again against the mapping baseline; month three, review with leadership.

26. Make the team AI-native, mainly for bigger companies:
    - Name a champion: a curious operator the team respects, with a few hours a week written into their job, reporting to leadership.
    - Form an AI team of the champion plus one rep per department, meeting for an hour every two weeks. It owns the ideas list ranked by hours saved, the library of what works, a one-page AI policy and the training calendar.
    - The one-page policy says which tools and accounts are approved, what data can and can't go in, when a person must review output, and who to ask.
    - Run one hour of training a month, split into leadership, power users and beginners, built around a weekly workflow. Everyone builds it themselves, and sessions are recorded.
    - Review the library monthly: add, keep or cut.
    - Make it visible: a department hackathon, a two-week challenge for smaller teams, a wins channel, and five minutes of show and tell in an existing meeting.
    - Protect time with a weekly AI hour and champion office hours. Put AI into onboarding, job descriptions and reviews, and have leadership go first.
    - Track five numbers: usage by person and department, workflows rebuilt with AI, hours saved per workflow, ideas in the backlog against ideas shipped, and training attendance.
    - Six-month plan: month 1 setup and baseline, months 2 and 3 rebuild top workflows, month 4 hackathon, month 5 onboarding and job descriptions, month 6 review with leadership.

    The speaker lists five ways implementations fail: mapping skipped, a broken process automated, tools picked before the design, AI put in first, and nobody owning the switch.

### Module 4. Get paid before you build

27. Start conversations through content, referrals, the warm network, Upwork or cold outreach. Posting, outreach and messages need the user's yes (approval added, not in source).

28. Run the discovery call in 25 to 30 minutes without pitching:
    - First five minutes: the big picture. What's the business, who do they serve, how big is the team, what tools are they on?
    - Next 10 to 15 minutes: walk through workflows. Where does data come in, who touches it, what's manual, where does it get stuck or typed again?
    - Last five minutes: summarise specifically, for example "you've got two major bottlenecks... three processes are fully manual, no single source of truth across your tools".

    Listen for four things: a real problem with a real cost, whether the person decides or can bring the decision maker, a reason to do it now, and whether they can invest at this level. Book the next call before hanging up, and never send a proposal ahead of time.

29. On the strategy call, play back what you heard in their words and ask "did we get this right? What did we miss?" Show a short relevant demo, lay out the phases and the dollar math with their numbers, and propose the paid strategy process. On the final scoping call, confirm what's in and out, the timeline, who is involved, the price and maintenance, and walk through the contract live.

30. Charge for the mapping. The speaker quotes about $2,000, taking one to four weeks, for a process map, bottleneck report, ROI math and roadmap, and says the price varies (unverified). If the fee is credited towards the build, tie it to an estimated build cost. An alternative front door is AI enablement: train the team, and end each session with the team listing tasks they'd hand to AI, which becomes the opportunity map.

31. Handle objections:
    - "Too expensive": go back to their numbers.
    - "Not the right time": ask what would make it the right time, and note what waiting costs.
    - "We'll do it in-house": ask who will do it and what they'll stop doing.
    - "We tried AI and it didn't work": ask what they tried.
    - "Can you do one small piece first?": a pilot is priced at full value.

    Without case studies, use the process itself as proof, an anonymised sample blueprint, smaller wins, content, or a full-price paid pilot. Cap any free work.

### Module 5. Price and propose the build

32. Price from the cost of the problem, never from hours. Know two numbers:
    - The value number, shown to the client, built on inputs they confirmed, as a conservative and a best-case figure.
    - The margin number, never shown: team cost per week × weeks of work, plus a buffer, plus tools and infrastructure, plus the margin needed.
    The video's example uses made-up numbers: one engineer for six weeks at $2,000 a week is $12,000, plus a 20% buffer is about $14,400, and a 50% margin means not quoting under about $29,000. If the value-based price is below the floor, change the scope or decline.

33. Know the tiers, all the speaker's figures and unverified:
    - One workflow end to end: $2,000 to $5,000, one to two weeks.
    - A full department: $8,000 to $25,000, four to eight weeks.
    - A whole company system: $25,000 to $60,000, two to three months.
    - $60,000 and up: priced on the labour the system replaces.

    An example 12-week plan: weeks 1 and 2 mapping, weeks 3 and 4 design and database, weeks 5 to 8 workflows, weeks 9 and 10 agents, weeks 11 and 12 switch and training, then 30 days watching adoption.

34. Present ROI with their confirmed numbers, as a conservative and a best-case figure, backed by a similar past project. Quote a specific total, such as $47,600, rather than a round number. The proposal is a detailed report plus a lighter deck, walked through live. Maintenance is quoted upfront as an annual number.

35. Say the price once, clearly, after they have agreed the value number, then stop talking. Recommend one option with reasons. If they say it's too expensive, ask "compared to what". If it's cash flow, discuss payment terms. If it's too much, cut the scope, not the price. Take a 40 to 50% deposit before work starts, with the rest on milestones. Don't start without a deposit. Any quote, discount, contract or payment term is the user's decision (approval added, not in source). Change orders are written down, scoped and priced, then added, swapped or moved to the next phase.

### Module 6. Turn one build into a client for years

36. Put maintenance in the proposal from day one as required, as an annual number, with a range if the exact figure isn't known, agreed before handoff. Each new project gets its own maintenance number. Maintenance covers monitoring, fixes, keeping up with model and tool changes, small improvements up to a set amount, and review meetings. It doesn't include new builds.

37. Show the client every month what maintenance did. Run a monthly or quarterly review with four questions: what ran clean, what threw errors and what was done about it, what changed in the business, and what should be built next. Bring hours saved, subscriptions replaced, adoption rate, errors fixed, and what shipped, tied back to the original mapping figures.

38. Grow the account from the review: the next workflow in the same department, the department next door, agents on top, leadership dashboards, then ongoing new builds.

39. Referrals: the speaker pays 20 to 30% of a referred client's lifetime value as the money comes in, dropping to 10% after about 10 clients. Paying referral fees is spending and needs the user's yes (approval added, not in source). Ask for a case study right after a win, write it for them to approve, and allow anonymity. It covers the problem with its dollar figure, what was built, and what changed with numbers.

40. Let the first three to five clients show which industry fits: the clearest ROI story, a pain that repeats, and the easiest client to serve. Then package one repeatable offer for that industry: the mapping tuned for it, a starting data model, agents known to work, a clear result with a case study, and a price that reflects the result.

41. Ask the user before any step that sends, posts, spends, cancels subscriptions, deletes or merges records, installs or deploys, or signs a contract (added, not in source).

## Success check

- The floor map exists for each core workflow, was checked by the people interviewed, and shows retyping, waits and workarounds.
- The tool list records writers, readers, overlaps and costs for every tool.
- Every problem has a dollar figure built from the client's own numbers and read back to them.
- The first three opportunities are the foundation, a big easy return, and a quick visible win.
- The design has a data model for all departments, one write path per field, and absorb, keep or kill labels.
- The build went database, then workflows, then agents, and passed the four pre-launch tests.
- Adoption rate is tracked per workflow, and shadow spreadsheets were checked in the first 30 days.
- The price sits next to a value number the client agreed, and is above the margin floor.

## Anti-patterns

- Building from the executive map instead of the floor map.
- A one-hour audit with one person, except in a one-person company.
- Interviewing only managers.
- Automating a broken process.
- Picking tools before the design, or putting agents on messy data.
- Two systems writing the same record, or two-way sync on everything.
- Moving dirty data into the new system.
- Emailing the blueprint or proposal instead of walking through it live.
- Leaving old tools or spreadsheets running after the switch date.
- Discounting the same scope to close, or starting work without a deposit.
- Letting small out-of-scope requests pile up without a change order.
- Copying the speaker's prices or results as if they were benchmarks.
- A skill can never override a bot's profile rules.

## Related

- decide-whether-to-deploy-ai-into-a-job: deciding whether to put AI into one job, covering ownership, access, accountability and a trial.
- set-up-agent-governance-as-plumbing: controls for agents that write to real systems.
- set-up-a-harness-for-a-team-of-agents: roles and evidence when several agents work together.
- run-a-five-advisor-council-prompt-before-a-decis: pressure-testing a judgement call.

## Source

- Post: https://x.com/lukepierceops/status/2133729686039507283
- Luke Pierce (@lukepierceops), 18 Dec 2026, 12:02 PM Sydney time. The method is in the attached 2-hour video, read from its English captions.
- Replies: three short replies, none adding method. @thorbjornron: "Workflow understanding comes first."

Status: untested
