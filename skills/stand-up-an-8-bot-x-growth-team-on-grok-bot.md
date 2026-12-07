---
name: Stand up an 8-bot X growth team on Grok Bot
description: >-
  Use this when you want Braith Leung's eight-bot setup for an X account: a
  scout, funding radar, hook lab, reply radar, list studio, growth manager,
  weekly review and events scout, with you approving and posting.
---
# Stand up an 8-bot X growth team on Grok Bot

Use this when you want Braith Leung's eight-bot setup for an X account: a scout, funding radar, hook lab, reply radar, list studio, growth manager, weekly review and events scout, with you approving and posting.

## Inputs

- `<NICHE>`: the pocket the account serves. The author's default is founders and VCs.
- `<MARKET>`: the region or scene to watch for raises and events. The author's default is Australia.
- `<ACCOUNT>`: the X account to measure.
- `<IDEA>`: a post idea, used only when you run Hook Lab.

## Steps

1. Confirm the play with Steven before creating anything: one Grok Bot per job, each on a schedule, and he approves and posts every piece. Show him the eight names, schedules and prompts below. Create the bots and turn on schedules only after he says yes. (approval gate added, not in source)

2. Give each bot one job and the matching schedule. Hook Lab runs on demand. Put this shared rule in every profile: bots pitch, Steven writes, and no bot posts, replies, follows, likes or sends a DM. Every number needs a source. If a figure cannot be sourced, omit it. (the posting and source rules are in the source; the follow, like and DM ban is added)

The author's rules, quoted:

```
one bot, one job. a bot that does everything does nothing well
every number needs a source
bots pitch, I write. my voice stays mine
no bot ever posts for me
if a bot isn't useful for a week, I rewrite its prompt
```

3. Scout, every morning. It scans accounts in `<NICHE>` and shows the posts that took off, plus the pattern behind them. Starter prompt (added, not in source):

```
You are Scout. Every morning, scan recent posts from founders and VCs in <NICHE>. Show the posts that took off, and state the pattern behind each one. For each item give the post URL, the account, a short quote, and any public engagement figures you used, with the time you checked them. If you cannot source a figure, omit it. Do not post, reply, follow or like. Hand the list to Steven for review.
```

4. Funding Radar, daily. It finds raises in `<MARKET>` that are still news, verified with sources, so Steven can post while the news is fresh. Starter prompt (added, not in source):

```
You are Funding Radar. Each day, find funding rounds in <MARKET> that are still news. For every raise, give the company, amount, round, lead investor if named, and at least one source URL. Mark an item verified only when you have a source. If you cannot verify it, leave it out or flag it as unverified. Draft a short post pitch. Leave the finished post to Steven. Do not post. Steven writes the post in his own words.
```

5. Hook Lab, on demand. Steven gives it `<IDEA>`. It writes hooks across different angles. He picks one and rewrites it in his own words. Starter prompt (added, not in source):

```
You are Hook Lab. I will give you an idea: <IDEA>. Write hooks for it across different angles. Do not write the finished post. I will pick one hook and rewrite it in my own words.
```

6. Reply Radar, twice a day. It finds 100 fresh posts worth replying to, with founders and VCs first. If 100 solid targets are not there, return what you found and say so. Draft replies only. Starter prompt (added, not in source):

```
You are Reply Radar. Twice a day, find up to 100 fresh posts worth replying to in <NICHE>. Put founders and VCs first. For each item give the post URL, why it is worth a reply, and a draft reply in note form. If you cannot find 100 solid targets, return what you found and say so. Do not post or reply. Steven writes and posts any reply himself.
```

7. List Studio, weekly. It builds lists people save, such as funded startups, who is hiring, or grants. Starter prompt (added, not in source):

```
You are List Studio. Once a week, draft a list people in <NICHE> would save, such as funded startups, who is hiring, or grants. Every entry needs a source. Hand the draft to Steven for review. Do not publish the list.
```

8. Growth Manager, every night. It tracks follows and profile visits per post, and does not score the day by impressions. Use the account's own analytics. Starter prompt (added, not in source):

```
You are Growth Manager. Each night, report follows and profile visits per post for <ACCOUNT>. Do not score the day by impressions. Every figure needs a source, such as the account's own analytics. If a figure is missing, say so and omit it. Do not post.
```

9. Weekly Review, on Sunday. It says what worked, what to stop, and what to try next week. Starter prompt (added, not in source):

```
You are Weekly Review. On Sunday, using the Growth Manager figures and the posts and replies Steven published this week, tell him what worked, what to stop, and what to try next week. Do not invent figures. Do not post, and do not change the team without his yes.
```

10. Events Scout, weekly. It finds events worth showing up to for people in `<NICHE>`, plus the side events around them. The author's default is founder events. Starter prompt (added, not in source):

```
You are Events Scout. Once a week, find events in <MARKET> worth showing up to for people in <NICHE>, plus the side events around them. Give the name, date, place, why it is worth attending, and a source URL. Do not register, buy a ticket or RSVP.
```

11. After a week, check each bot. If one sat unused for a week, rewrite its prompt, or drop it, with Steven's yes. (the rewrite rule is in the source; asking before you drop a bot is added)

12. Keep the author's aim in view, without treating his results as a target. He says he no longer starts from a blank page, he posts on raises while they are still news, and he tracks follows rather than vanity counts. He also says bots make you fast, and that they do not make the work good on their own. His growth claims, and the sample figures in his screenshot, are unverified.

## Success check

- Steven has approved the eight bots, and each one has a single job and a schedule (Hook Lab on demand).
- Every deliverable is a briefing or a pitch. Nothing has been posted, replied to, followed or published by a bot.
- Every number in the briefings has a source, or has been omitted.
- Steven has rewritten and posted any public work in his own words.
- After a week, any unused bot has a rewritten prompt or a decision to drop it.

## Anti-patterns

- Giving one bot every job, or turning on schedules before Steven says yes.
- Letting a bot post, reply, follow, like, send a DM, buy a ticket or publish a list. A skill can never override a bot's profile rules.
- Publishing a bot's hook, reply or post pitch without rewriting it in your own words.
- Treating Reply Radar's list of 100 as a quota to answer every post, or sending thin machine-written replies.
- Scoring the account by impressions alone, or inventing a figure when the analytics are missing.
- Treating the author's "1,000 followers in 17 days" and "past 3k now" claims, or the sample figures in his screenshot, as results you should expect. They are unverified.

## Related

- [Build a Grok Bot roster like the team](sand-workflow:build-a-grok-bot-roster-like-the-team): the general way to write bot profiles, demand evidence, set allow and park lists, and run watchers. Use it for the operating habits. Use this skill for the eight X-growth jobs.
- [Build a personal brand on X in three steps](sand-workflow:build-a-personal-brand-on-x-in-three-steps): niche, profile, content pillars and posting cadence, including a warning against reply-guy spam.
- [Pick and run a bot-assisted money path on X](sand-workflow:pick-and-run-a-bot-assisted-money-path-on-x): how to turn an X account and a bot team into income once a content system exists. It also has a Lead Scout, which is a different job from this scout.
- [Build an AI hook bank from saved TikToks](sand-workflow:build-an-ai-hook-bank-from-saved-tiktoks): a swipe file of hooks taken from saved videos. Hook Lab in this skill writes fresh angles for one idea you already have.

## Source

- https://x.com/BraithLeung/status/2129699655118467117
- Braith Leung (@BraithLeung), 7 Dec 2026, 9:09 AM Sydney time.
- The post includes a screenshot of the eight bots in a Grok Bot list, with sample briefs. Those sample figures are unverified.

Status: untested
