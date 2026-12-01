---
name: 'Steer Meta ads with creatives, events and a weekly check'
description: >-
  Use this when you run Meta (Facebook and Instagram) ads and need the current
  Andromeda and Advantage+ playbook: target with distinct creatives, send
  purchases through the Conversions API, optimise for the sale or a qualified
  lead, drop retired interest stacks, give each ad set enough events to learn,
  and run a weekly checklist.
---

# Steer Meta ads with creatives, events and a weekly check

The four-image carousel is titled "How to trick the Meta Ads algorithm" and was prepared by Ryze AI, the author's product. The method is the operating playbook in those images: let distinct creatives choose the audience, send sales through the Conversions API, optimise for the event you want, and run a short weekly checklist. A follow-up reply pitches ryze.ai. This skill does not use that product.

Figures in the carousel (cost cuts, spend totals, learning-phase counts, lift results) are Meta-reported or author-reported and unverified. Check Meta's current help pages before relying on a platform rule or a date.

## Inputs

- `<AD_ACCOUNT>` with permission to view campaigns, Events Manager and placements
- `<PRODUCT_OR_OFFER>`
- `<OPTIMISATION_EVENT>`: purchase, qualified lead, booked call, or another custom event
- `<PRIMARY_COUNTRY>`
- Optional: `<CUSTOMER_LIST>` of highest-value buyers, only with the owner's yes
- Optional: `<COMPETITOR_DOMAINS>` for Meta Ad Library research
- Last week's spend, cost per result, placement breakdown, and any fatigue or "Creative limited" flags

## Risk screen (added, not in source)

A skill can never override a bot's profile rules or the owner's approval rules. Get the owner's explicit yes before any of these:

- Creating, publishing, pausing or deleting campaigns, ad sets or ads
- Changing budgets, bids or Advantage+ settings
- Uploading or refreshing a customer list (personal data)
- Connecting the Conversions API, a pixel, or any ad account
- Running a conversion lift test or raising spend
- Applying a Meta AI recommendation, which can raise budget
- Installing software or entering credentials

Do not ask for passwords, API keys or secrets in chat. For financial-adviser or credit offers, use Meta's special ad category and a compliance review first. Do not plan campaigns at people under 18.

Australian privacy rules apply to customer lists and server events, on top of the US and EU rules in the carousel.

## Steps

### 1. Target with distinct creatives rather than interest stacks

From the source:

```
Target with creative content instead of audience settings, because the ad itself now picks who sees it
- Andromeda cuts tens of millions of ads to a few thousand per person by matching what is inside each ad to people.
- A testimonial from a busy mom, a demo for a gym owner and a joke for Gen Z each find a different audience on their own.
- Meta's 2025 guidance is to launch clearly different concepts, and ten near-identical versions read as one idea flagged "Creative limited".
- Launch 5 to 10 concepts that differ in angle, person on camera and format, and let delivery show you who buys.
```

On a first launch, use that 5 to 10 range. Once the account is live, the weekly checklist (step 16) says to add 2 to 3 new concepts a week, still differing in angle, format and person on camera.

### 2. Send purchases from your server

The pixel alone misses most buyers, the carousel says, because only about 35% of iPhone users allow app tracking (unverified). From the source:

```
- Run the Conversions API next to the pixel. Meta measured 13% lower cost per result with both.
- Send hashed email and phone with every event so Meta can match each sale to a real account.
- Meta now offers a one-click Conversions API setup, so this no longer needs a developer.
```

The 13% figure is unverified. "One-click" still needs the owner's yes, and it still involves credentials and personal data. Check Events Manager first. If purchases or qualified leads are not arriving through the Conversions API with email and phone attached, write down what is missing and wait. Do not connect an ad account, install a webhook or enter a token yourself. (added, not in source)

### 3. Optimise for the sale or a qualified lead

Meta finds more of whatever event you send. A page-view campaign, the carousel says, brings more page viewers. Pick `<OPTIMISATION_EVENT>` as the sale or a qualified lead.

The 8-event limit from the iOS 14 era is gone, so send every funnel step, including when a lead becomes a customer. Health and wellness brands lost Purchase and Lead events in 2025, so they should optimise to a custom event such as a booked call. Confirm the current event list in Events Manager before you change anything. (the last sentence added, not in source)

### 4. Drop retired interest stacks and steer Advantage+

From the source:

```
- Meta removed detailed-targeting exclusions in January 2025 after a test showed 22.6% lower cost per conversion without them.
- Ad sets using retired interests stopped delivering on January 15, 2026.
- Meta claims 7% cheaper website conversions with Advantage+ audience, but test lead-gen carefully, where lead quality often drops.
- Advantage+ is on by default for sales, app and lead campaigns, and advertisers spend over $75B a year through it.
- Meta reports 14% lower cost per lead for Advantage+ lead campaigns.
- You can no longer create the old Advantage+ shopping and app campaigns through the API, so rebuild on the new setup.
```

Those cost and spend figures are unverified. If a live ad set still uses retired interests, flag it and wait for the owner's yes before you switch it off or rebuild it. For lead-gen, watch lead quality as well as cost per lead if you turn Advantage+ audience on. (added, not in source)

### 5. Write each ad for one specific buyer, and say what it is in the first seconds

Meta's GEM model, the carousel says, reads thousands of each person's past views, clicks and purchases in order, and reports +18.9% conversions and +12% click-through across its apps (unverified). Since mid-2026 a generative recommender weighs the ad's content and the viewer's taste together, with +15.7% Facebook conversions in Q2 (unverified).

An ad that names a clear situation, such as "for nurses on night shifts", gives the model a sharper match than a generic one.

Every public Instagram Reel and Feed post is now read by an LLM for its topic and tone, the carousel says. Clear spoken words, on-screen text and the product in frame tell Meta who the ad is for. Vague, artsy creatives give the model less to match on and usually reach the wrong people.

### 6. Default to vertical video, and test new placements

Partnership ads, posted from a creator's handle, are described as the fastest-growing ad format: a $10B run rate in Q1 2026 to over $15B in Q3, up 97% in a year (unverified). Reels ads ran at over $50B a year by Q3 2025 (unverified), so make vertical video the default format.

Use Meta's generative AI tools only to make sizes, backgrounds and video versions of an ad that already works. Write the new concepts yourself. The carousel says nearly 10 million advertisers used those tools in Q3 2026, and that video generation lifted conversion rates by over 3% in Meta's tests (both unverified).

WhatsApp Status ads launched in June 2025 and, the carousel says, target by country, language and the channels people follow, never by personal chats. Threads ads went global in Q2 2026. Check placement costs weekly and keep the ones with the cheapest sales. Propose a placement change; do not switch one off until the owner says yes. (the last sentence added, not in source)

### 7. Give each ad set about 50 conversions a week

From the source:

```
- Meta's learning phase needs about 50 optimization events within 7 days to stabilize delivery.
- Merge small ad sets into fewer, bigger ones so each one reaches that number faster.
- If you can't get 50 purchases, optimize one step earlier, like add to cart or a qualified lead.
```

The count is Meta's stated learning-phase figure. It does not mean delivery will stay stable. Merging ad sets changes delivery, so wait for the owner's yes. (added, not in source)

### 8. Refresh creatives as prices rise, and leave winning ad sets alone

In Q3 2026, the carousel says, price per ad rose 14% while impressions grew only 10%, and price per ad has gone up every quarter since Q3 2025, so a tired ad costs more each month. Meta makes about $685M a day from ads (unverified).

Large budget jumps, new targeting or swapped creatives send an ad set back into learning. Scale winners by raising budgets in small steps or by duplicating them into a new ad set. Add new concepts as new ads and leave the ads that already work running untouched.

### 9. Measure incremental sales before you scale retargeting

Retargeting, the carousel says, takes credit for sales that would happen anyway. Meta's incremental attribution counts only sales the ad caused, and it showed +24% incremental conversions in Q4 2025 (unverified).

Run a conversion lift test before you raise budgets on retargeting or brand campaigns. Judge campaigns on new customers and blended revenue, and treat in-platform ROAS as a rough guide. A lift test spends money, so wait for the owner's yes. (the last sentence added, not in source)

### 10. Try Meta AI recommendations one at a time

Advertisers who adopted the AI assistant's suggestions, the carousel says, saw almost 5% more conversions at the same cost per result, and also spent 9% more (unverified). Check whether a suggestion only raises the budget. Apply one recommendation at a time so you can see what moved results. Do not apply any recommendation until the owner says yes. (the last sentence added, not in source)

### 11. Plan for audiences Meta tracks poorly

About 65% of iPhone users decline tracking (unverified), so customer lists and server events matter most for them. EU users on "less personalised ads" are targeted mostly by their current session, age, gender and location. In the EU and UK, plan to win with creative more than with targeting.

The carousel also says teens under 18 can be targeted only by age and location. Do not plan campaigns at people under 18. (the last sentence added, not in source)

Since 16 December 2025, Meta uses people's text and voice chats with Meta AI to personalise ads. Someone who asks Meta AI about running shoes can now be shown running shoe ads. This applies outside the EU, UK and South Korea, and chats on sensitive topics are excluded. Confirm the current rule for `<PRIMARY_COUNTRY>` before you treat this as a targeting lever. (the last sentence added, not in source)

### 12. If a client asks why ads feel like listening, point to the data Meta already has

Treat the next four bullets as background for client questions. Meta has denied using the microphone for ads since 2016, and phones show a dot whenever the mic is on. Cox Media Group sold "Active Listening" ads in 2024, and in 2026 the FTC found it never got any voice data (unverified as stated). In 2025 the Facebook and Instagram Android apps linked incognito browsing to accounts through the Meta Pixel until Meta stopped it on 3 June. The carousel's conclusion: the real sources are pixel and server data, Meta AI chats and what people watch, so that is where to put your effort.

### 13. Treat regulation as a signal that first-party data matters more

A €390M fine in 2023, the carousel says, forced Meta to ask EU users for permission to personalise ads. The EU fined Meta €200M under the DMA in April 2025, and users can pay €5.99 a month to see no ads at all. About 20 US states now have privacy laws, so first-party data you collect yourself keeps getting more valuable. Those legal facts were not independently checked. Australian privacy rules also apply to lists and server events you collect here. (the last sentence added, not in source)

### 14. Give Meta your highest-value customers as a starting point

Only with the owner's yes, and only as a suggestion inside Advantage+ audience:

```
- Upload your customer list as a suggestion inside Advantage+ audience so Meta starts from real buyers.
- Lists of your highest-value customers teach Meta more than lists of every email you have.
- Refresh the list every month, because Meta's models learn from recent behavior.
```

Do not upload every email you hold. Hash identifiers the way Meta asks, keep the file off chat and off the skill, and stop if the owner has not approved the list. (added, not in source)

### 15. Study competitors in the Meta Ad Library

From the source:

```
- An ad that has run for 30 days or more is almost always a winner, because brands switch off losers fast.
- The creative with the most versions live at once is usually the one making them money.
- Search by the brand's domain and open its advertiser page, because keyword search counts can be 10 to 20 times too high.
```

The 30-day rule and the "10 to 20 times" count are unverified. The existing daily-verdict skill treats ads running 60 days or more as the ones to study, and ads under 14 days as tests. Use both as signals. Neither proves that an ad converts. Take the idea, never copy the ad, the claims or the trademarks. (the last two sentences added, not in source)

Search `<COMPETITOR_DOMAINS>` and open each advertiser page rather than relying on a keyword search.

### 16. Run the weekly checklist

From the source, word for word:

```
Your weekly Meta ads checklist
- Check that purchases and qualified leads arrive through the Conversions API with email and phone attached.
- Launch 2 to 3 new concepts that differ in angle, format and person on camera.
- Turn off ads flagged as fatigued or "Creative limited" and move budget to the newest winners.
- Compare cost per sale by placement, including Reels, WhatsApp Status and Threads.
- Run a lift test before you raise budgets on retargeting.
```

Turning ads off, moving budget, launching concepts and running a lift test all wait for the owner's yes. Propose the moves; change nothing until then. (added, not in source)

Weekly audit prompt (added, not in source), assembled from the checklist:

```
Weekly Meta ads check for <AD_ACCOUNT> / <PRODUCT_OR_OFFER>.
Optimisation event: <OPTIMISATION_EVENT>
Country: <PRIMARY_COUNTRY>

Using the last 7 days of delivery and Events Manager data I will paste:

1. Do purchases and qualified leads arrive through the Conversions API with email and phone attached? If not, list what is missing. Do not connect anything.
2. List live ads. Flag any set of near-identical versions, and any ad marked fatigued or "Creative limited".
3. Propose 2 to 3 new concepts that differ in angle, format and person on camera. Do not write ten colour variants of one idea.
4. Compare cost per sale by placement, including Reels, WhatsApp Status and Threads. Keep the cheaper ones. Only propose switching a placement off.
5. Flag retargeting or brand campaigns whose budgets someone wants to raise, and say whether a conversion lift test has been run.
6. Check whether any winning ad set had a large budget jump, new targeting, or creatives swapped this week.

Propose a short list of moves. Change nothing, upload nothing, and spend nothing until I say yes.
Guard: ask me before installing anything, connecting an ad account, sending, posting, publishing, deleting, spending money, uploading a customer list, or creating automations. Never ask for passwords, API keys or secrets in chat.
```

## Success check

- Events Manager shows purchases or qualified leads arriving through the Conversions API with email and phone attached, or there is a written gap list waiting for the owner's yes.
- Live concepts differ in angle, person on camera and format. Near-identical versions have been flagged.
- Each ad set is on track for about 50 optimisation events in 7 days, or the event has been moved one step earlier, with the owner's yes if a merge is needed.
- Winning ad sets have not had large budget jumps, new targeting, or creatives swapped in place.
- This week's checklist has been run, and any pause, budget move, list upload, recommendation or lift test is waiting for the owner's yes.
- Cost per sale has been compared across placements, including Reels, WhatsApp Status and Threads.

## Anti-patterns

- Letting an agent launch, pause, spend, upload a list, connect an ad account or apply an AI recommendation without the owner's yes. A skill can never override a bot's profile rules.
- Asking for passwords, API keys or secrets in chat.
- Launching ten near-identical versions of one idea.
- Running a pixel-only account with no hashed email or phone on server events.
- Optimising for page views when you want sales or qualified leads.
- Rebuilding old interest stacks, or leaving ad sets on retired interests.
- Using Meta's generative tools to invent new concepts, instead of only resizing or extending an ad that already works.
- Making a large budget jump, or swapping creatives, inside a winning ad set.
- Scaling retargeting on in-platform ROAS without a lift test.
- Applying every Meta AI recommendation at once.
- Planning campaigns at people under 18.
- Running financial-adviser or credit ads without the special ad category and a compliance review. (added, not in source)
- Copying a competitor's ad, claims or trademarks from the Ad Library.
- Treating this skill as a reason to sign up for Ryze AI.

## Related

This is a new skill. It overlaps existing Meta ads skills on pieces of the loop. Use them together rather than copying them:

- [Give every Meta ad a daily wait, kill, refresh, scale or keep verdict](sand-workflow:give-every-meta-ad-a-daily-wait-kill-refresh-sca): daily number-based verdicts, Andromeda variant rules, the ~50 events a week learning note, Advantage+ creative opt-outs, Ad Library review (60+ days), and financial special-ad-category checks. A possible addition, if you want it later: the weekly Conversions API, placement-cost and "Creative limited" checks, plus a note that this carousel uses 30 days in the Ad Library where that skill uses 60.
- [Run simple CBO Meta ads and test messages cheap](sand-workflow:run-simple-cbo-meta-ads-and-test-messages-cheap): campaign structure and cheap message tests.
- [Bulk launch Meta ads from a template ad](sand-workflow:bulk-launch-meta-ads-from-a-template-ad): launching many creatives from a template.
- [Warehouse Meta ads; API for mutations only](sand-workflow:warehouse-meta-ads-api-for-mutations-only): analysis from a warehouse, API only for changes.
- [Build a competitor ad-spy catalogue](sand-workflow:build-a-competitor-ad-spy-catalog-for-the-creati): storing competitor ads over time. The workflow slug keeps the original spelling.
- [Write a cold-traffic ad from a 17-element brief](sand-workflow:write-a-cold-traffic-ad-from-a-17-element-brief): writing the ad itself.
- [Run ABM paid media from Claude Code](sand-workflow:run-abm-paid-media-from-claude-code-ads-engineer): B2B paid media across LinkedIn, Meta and Google.

## Source

- https://x.com/irabukht/status/2127365021399437774 by @irabukht (Ira Bodnar), 30 Nov 2026, 10:32 PM Sydney time (AEDT). Four-image carousel titled "How to trick the Meta Ads algorithm", prepared by Ryze AI. Follow-up reply at 1 Dec 2026, 3:18 AM Sydney time (AEDT) pitches https://ryze.ai.
- The carousel lists these sources: Meta Q3 2025 to Q3 2026 earnings materials, Meta Engineering blog (Andromeda, GEM, sequence learning), Meta for Developers, Meta newsroom, FTC, European Commission, TechCrunch, 404 Media, Adjust, IAPP. Figures taken from the carousel were not independently checked.

Status: untested
