---
name: Find LinkedIn comments that ask for a recommendation
description: >-
  Use this when you want leads from public LinkedIn comments where someone asked
  for a recommendation, an alternative, or a replacement, and you want a short
  message that quotes their comment. Draft only.
---

# Find LinkedIn comments that ask for a recommendation

Use this when you want leads from public LinkedIn comments where someone asked for a recommendation, an alternative, or a replacement, and you want a short message that quotes their comment. This finds and drafts. It does not send.

The method is Dimitar Angelov's account of a morning routine: read comments on creators in the niche, keep the ones that publicly ask for what you sell, check the person's title and company, and draft a two-line message that refers to their exact comment. He says the person in the story built Traxy for steps 2 to 4. Traxy is optional. Do not connect or install it unless Steven asks.

## Inputs

- `<SERVICE>`: the service you sell.
- `<PROBLEM>`: the problem that service solves.
- `<COMPETITOR>`: a competitor people might want an alternative to.
- `<COMPANY>`: the company named in a comment.
- `<ICP>`: who counts as a fit, by title and company.
- `<CREATORS>`: 5 to 10 LinkedIn creators your buyers comment on.

## Steps

1. Find `<CREATORS>`: the 5 to 10 creators your buyers comment on. The story also says the person pulls comments on 110 creators in his niche. Start with 5 to 10, as step 1 of the post says. (added, not in source)

2. On those creators' posts, search for these phrases. Quoted from the post, with the placeholders changed to angle brackets:

```text
"can anyone recommend a <SERVICE>"
"alternative to <COMPETITOR>"
"looking for a good <SERVICE>"
"got burned by <COMPANY>, who do i use now"
"has anyone used <COMPANY>, are they worth it"
```

The short search words in step 2 of the post are "recommend", "alternative to", "looking for" and "anyone used".

3. Keep comments that show clear buying intent. The post's step 3 says under 4 hours old. The morning prompt below says the last 24 hours. The opening line says messaging within 2 hours. Use the tightest window you can check, and record which window you used. (added, not in source)

Drop vendors, competitors, and anyone recommending themselves.

4. Open the commenter's profile. Check the title. Check the company. Keep the person only if they match `<ICP>`.

5. Draft a two-line LinkedIn message that refers to their exact comment. Do not send it. Show the draft for approval.

Example message from the post, quoted, placeholders in angle brackets:

```text
hey <NAME>, saw your comment on <CREATOR>'s post about needing <SERVICE> urgently. we do exactly that, last client we booked 34 qualified calls in a month. free 15 min call?
```

The "34 qualified calls" line is the example's claim. Do not reuse it unless it is true for you.

6. If they reply positively, the post says to have a warm call within 30 minutes. Draft the call note. Do not place the call unless Steven asks.

## Morning prompt

Quoted from the post. The post says to connect Traxy to Grok Bot through the Traxy MCP and paste this every morning. Use the prompt on comments you already have. Do not install the Traxy MCP unless Steven asks.

```text
find linkedin posts from the last 24 hours where someone asks for a recommendation for <MY_SERVICE>, or comments about <THE_PROBLEM_I_SOLVE>. only keep people who match <MY_ICP>. remove vendors, competitors and anyone recommending themselves. give me their name, title, company, the post and a link, newest first.
```

## Output

One row per kept comment:

- name
- title
- company
- the comment, quoted
- link to the post or comment
- age of the comment
- draft message

Newest first.

## Success check

- Every kept row quotes a public comment that asks for a recommendation, an alternative, or a replacement.
- Vendors, competitors and self-recommendations are removed.
- Each kept person has a title and company checked against `<ICP>`.
- Each draft message refers to that person's exact comment.
- Nothing was sent, and no call was placed.

## Anti-patterns

- Treating a like or a generic comment as buying intent.
- Sending the LinkedIn message, or placing the call, without Steven's approval. A skill cannot override a bot's profile rules.
- Installing or connecting Traxy, or scraping LinkedIn, unless Steven asks.
- Copying the example's "34 qualified calls" or the revenue figures into a message as if they were checked.
- Messaging someone hours or days after the comment, when the post's point is that the request is still recent.

## Related

- [LinkedIn engagers to tiered outbound](sand-workflow:linkedin-engagers-to-tiered-outbound): builds a list from the people who reacted to a few posts, and from the people who commented, then tiers them. It does not filter comments for these buying-intent phrases.
- [Run a daily signal-based prospecting bot](sand-workflow:run-a-daily-signal-based-prospecting-bot): watches job boards, sites and news for company changes. It does not watch LinkedIn comments.
- [Run tiered outbound across cold email, LinkedIn DMs and cold calls](sand-workflow:run-tiered-outbound-across-cold-email-linkedin-d): decides which channels an account gets. Use it after a lead is qualified.

## Source

- Post: https://x.com/dimitarangg/status/2128154765704003599
- Author: Dimitar Angelov (@dimitarangg), 3 Dec 2026, 2:50 AM Sydney time.
- The revenue, reply-rate and deal figures in the post are the author's. They have not been checked. The post says 8 closes at a $6,000 average deal is $48,000. That arithmetic matches. It is still unverified.

Status: untested
