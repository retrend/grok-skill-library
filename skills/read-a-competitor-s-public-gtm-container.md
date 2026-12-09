---
name: Read a competitor's public GTM container
description: >-
  Use this when you want a quick read on a competitor's tracking setup before an
  ads or conversion review: which Google Tag Manager container they load, how
  many Google Ads IDs it carries, which visitor-tracking and retargeting tools
  they use, and which event names appear in it.
---
# Read a competitor's public GTM container

Use this when you want a quick read on a competitor's tracking setup before an ads or conversion review: which Google Tag Manager container they load, how many Google Ads IDs it carries, which visitor-tracking and retargeting tools they use, and which event names appear in it.

The container file is public. A browser has to download it to load the tags, so anyone can read it. It shows what tags and events are set up. It does not show what the competitor bids on, spends, or optimises for. (limit added, not in source)

## Inputs

- <COMPETITOR_DOMAIN>: the competitor's homepage or a key landing page.
- <YOUR_DOMAIN>: your own site, to run the same check on yourself for comparison. Optional.
- A browser, or a command-line fetch such as curl, to read two public files: the page source and the container script.

## Steps

1. Get the page source of <COMPETITOR_DOMAIN>. In a browser: open the homepage, press Ctrl+U, then Ctrl+F and search "GTM-". The ID looks like GTM-XXXXXXX. Copy it.

   With a command-line fetch (added, not in source):

   ```
   curl -sL https://<COMPETITOR_DOMAIN>/ -o page.html
   grep -oE 'GTM-[A-Z0-9]+' page.html | sort -u
   ```

   Some sites load Google Tag Manager from an external script, so also check the scripts the page loads if the first search finds nothing. If the site has no GTM container, it may send tags directly with gtag.js. Search the page source for "AW-" and "G-" in that case. (added, not in source)

2. Open the container script and add the ID on the end: https://www.googletagmanager.com/gtm.js?id=<GTM_ID>

   Save it to a file if you work on the command line (added, not in source):

   ```
   curl -sL 'https://www.googletagmanager.com/gtm.js?id=<GTM_ID>' -o container.js
   ```

3. Search the container for "AW-". Each AW- ID is a Google Ads conversion or remarketing ID. The post says more than one ID means more than one account. Treat that as a hint: the same ID can appear many times, and conversions can be imported or shared across accounts. List the distinct IDs and say "distinct AW- IDs found". (caveat added, not in source)

   ```
   grep -oE 'AW-[0-9]+' container.js | sort | uniq -c
   ```

4. Search for visitor-tracking and retargeting tools: "linkedin", "6sense", "clearbit", "hubspot". You can also try other common ones, such as "facebook", "fbq", "tiktok", "bing", "hotjar", "rb2b", "zoominfo" and "demandbase". (extra tool names added, not in source)

   ```
   for w in linkedin 6sense clearbit hubspot facebook fbq tiktok bing hotjar rb2b zoominfo demandbase; do
     printf '%s: ' "$w"; grep -oi "$w" container.js | wc -l
   done
   ```

5. Look for event names, such as "demo_booked", "trial_start" and "pricing_view". Search for words like "event", "_booked", "trial", "pricing", "signup", "purchase" and "lead". Write down each event name you find.

   An event name shows that the site records that action. It does not prove the ads bid towards it, and a closed-won deal is often sent later from a CRM, so it may never appear in the container. Say "event recorded". (caveat added, not in source)

6. Put the four findings in one short table:

   | What | Where | What it tells you |
   |---|---|---|
   | Container ID | page source | which GTM container loads |
   | Distinct AW- IDs | container | how many Google Ads IDs the site uses |
   | Tool names | container | which tracking and retargeting tools they run |
   | Event names | container | which actions they record |

7. Compare with your own setup. Run steps 1 to 6 on <YOUR_DOMAIN> too. The post's closing point is that if a competitor optimises for form fills and you optimise for closed deals, you bid in the same auctions with a smarter signal. You can only confirm your own side of that, from your own Google Ads conversion settings. For the competitor, you can see which events exist. (comparison partly from the post; the limit is added, not in source)

8. Write the findings as observations, each with the file it came from and the date you checked. Mark any conclusion about their strategy as a guess.

## Success check

- You have the competitor's GTM container ID, or you noted that the site has none and checked for gtag.js.
- The container script was saved or viewed, and the searches for AW-, tool names and event names were run.
- The table lists distinct AW- IDs, tool names and event names, with no claim about spend, bids or which conversion they optimise for.
- Your own site was checked the same way, if <YOUR_DOMAIN> was given.
- Nothing was installed, no login was used, and no form on the competitor's site was submitted.

## Anti-patterns

- Reading a tag that fires on leads as proof they optimise for leads.
- Counting each AW- match as a separate Google Ads account.
- Expecting offline conversions, such as closed-won deals from a CRM, to appear in the container.
- Calling the container "their entire tracking setup" when tags loaded outside GTM, server-side tagging or consent settings can hide part of it. (added, not in source)
- Submitting a form or booking a demo on the competitor's site to trigger their events. Only read the public files.
- Installing a browser extension or scraping tool to do this. A browser or curl is enough.
- Copying a competitor's IDs into your own site.
- Treating the author's "9 years inside Google" line, or the claim that most companies have never opened their own container, as checked facts. They are his claims.
- A skill can never override a bot's profile rules.

## Related

- [Reverse-engineer a competitor's Google Ads weekly](sand-workflow:reverse-engineer-a-competitor-s-google-ads-weekl): uses Auction Insights, the Ads Transparency Center and Semrush to see who bids against you and which ads they run. This skill adds what the competitor's site records.
- [Build a competitor ad-spy catalog for the creative team](sand-workflow:build-a-competitor-ad-spy-catalog-for-the-creati): collects competitor ads from public ad libraries into a stored catalog.

## Source

- Post: https://x.com/googlewaqas/status/2130390961524191643
- Waqas | Ex-Google (@googlewaqas), 9 Dec 2026, 6:56 AM Sydney time.
- The author's own reply under the post invites readers to book a call with his agency. That is a sales pitch and is left out of the method.

Status: untested
