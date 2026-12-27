---
name: "Report call-funnel ROAS by lead month"
description: "Use this when reporting ROAS for Meta ads that feed a call funnel, where leads can close weeks or months after they come in, and you want each closed deal counted in the month the lead came in, instead of the month it closed."
---
# Report call-funnel ROAS by lead month

Roshan (@roshanp) posted a short rule for reporting ROAS (return on ad spend) on Meta ads for call funnels. Their team attributes every closed deal back to the month the lead came in, so each month's ROAS reflects the leads that month's ad spend generated. The post has no media, links, quote or article.

## The post, quoted

> change how you report ROAS (return on ad spend) on your meta ads right now (for call funnels).
>
> we attribute every closed deal back to the month the lead came in.
>
> > a lead from october that closes in december gets counted in october
> > that gives you an accurate read on ROAS for the leads each month of ad spend actually generated
> > counting by close date mixes this month's ads with last quarter's leads, so a bad month of ads can look great and a great month can look terrible
>
> clients can get a close date version if they want one, but we never use it ourselves.

## Replies

No replies were found in the conversation. fxtwitter reports 0 replies.

## Inputs

- <LEADS>: the leads, each with the date it came in and its source, such as a campaign or ad.
- <DEALS>: the closed deals, each linked to its lead, with the close date and revenue.
- <SPEND>: ad spend by month, and by campaign if needed.
- <PERIOD>: the months to report.

## Steps

1. Match each closed deal in <DEALS> to the lead it came from in <LEADS>. List deals that can't be matched, and don't assign them to a month by guesswork. (added, not in source)

2. For each matched deal, use the month the lead came in, instead of the close date. The post's example: "a lead from october that closes in december gets counted in october".

3. For each month in <PERIOD>, add up the revenue from deals whose leads came in that month. Divide by that month's ad spend from <SPEND> to get ROAS by lead month.

4. If a close-date version is wanted, make it as a separate report and label it clearly. The post says clients can get one, but the team never uses it.

5. Mark recent months as incomplete, because their leads may not have closed yet. Their ROAS will rise as more of those leads close. (added, not in source)

6. Compare months on the lead-month basis before judging whether a month of ads was good or bad. Show the user the report. Don't change campaigns or budgets from it without the user's yes. (added, not in source)

## Success check

- Every counted deal is placed in the month its lead came in.
- Unmatched deals are listed separately.
- Each month's ROAS is revenue from that month's leads divided by that month's ad spend.
- Recent months are marked as incomplete.
- Any close-date report is separate and labelled.

## Anti-patterns

- Counting revenue by close date when judging a month of ad spend.
- Mixing the lead-month and close-date figures in one column.
- Judging a recent month before its leads have had time to close.
- Assigning unmatched deals to a month by guesswork.
- Changing ad spend from the report without the user's yes.
- The user's Humanise writing rules win over this skill for anything written for people.
- A skill can never override a bot's profile rules.

## Related

- [Steer Meta ads with creatives, events and a weekly check](sand-workflow:steer-meta-ads-with-creatives-events-and-a-weekl): judging Meta campaigns on new customers and blended revenue.
- [Give every Meta ad a daily wait, kill, refresh, scale or keep verdict](sand-workflow:give-every-meta-ad-a-daily-wait-kill-refresh-sca): daily rules for each ad.

## Source

- Post: https://x.com/roshanp/status/2136968803733111249
- Roshan (@roshanp), 27 Dec 2026, 10:34 AM AEDT.

Status: untested
