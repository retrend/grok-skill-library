---
name: get-named-in-ai-answers-through-fan-out-queries
description: >-
  Use this when a brand wants to be recommended by ChatGPT, Claude, Gemini,
  Perplexity or Google's AI, and needs to find the searches those assistants run
  for buyers' prompts, get into those results, and check whether each page gets
  found and cited.
---
Use this when a brand wants AI assistants to recommend it. The method finds the searches (fan-out queries) that assistants run for buyers' prompts, gets the brand into those results and onto the pages that come back, and tests each page. The post's rule: "AI recommends whoever the pages it reads say is best". The author says the method works without their tool, supereo.

The SEO and AEO Bible skill (follow-steven-s-seo-and-aeo-bible) takes priority where this method conflicts with it. Two conflicts are noted in the steps. (added, not in source)

## Inputs

- <BRAND>: the product or business to get recommended.
- <BUYER_PROMPTS>: the questions buyers ask AI assistants, such as "best <CATEGORY> for <BUYER_TYPE>".
- <COMPETITORS>: the rivals assistants already name.
- <PROMPT_LOG>: a sheet or file for prompts, fan-out queries, results and citations.
- Access to ChatGPT in a desktop browser, for reading fan-out queries by hand.
- Search Console, Bing Webmaster Tools and Brave's site tools, to check indexing.

## Steps

1. Build the prompt list. Collect the questions buyers ask AI about <BRAND>'s category, starting with "best <CATEGORY>" prompts. The post tracks 100+ prompts every day on ChatGPT, Claude, Gemini, Perplexity and Google's AI (unverified). Start smaller if needed (added, not in source). Log each prompt word for word in <PROMPT_LOG>.

2. Pull the fan-out queries for each prompt. For ChatGPT, the post gives these steps:
   1. open the chat in ChatGPT in your browser
   2. copy the id after /c/ in the url
   3. right click, inspect, open the network tab
   4. paste the id into the filter and refresh
   5. click the request that shows up, open its response and search for "queries"

   Record each search in order, the pages it returned, their rank, and whether <BRAND> or <COMPETITORS> appear. The post's example for "best AEO tool for a startup" on 11 Nov:
   - best AEO tools for startups 2026 answer engine optimization pricing features
   - Profound AEO official pricing startup answer engine optimization
   - Peec AI official pricing answer engine optimization
   - Otterly AI official pricing AI search monitoring

   Reading your own chat's network responses is fine. Don't script or automate ChatGPT in a browser without the user's yes (added, not in source).

3. Read what the queries show. Findings from the post, all unverified:
   - "best X" prompts get searched. ChatGPT searched on all 11 of its answers to "best AEO tool for a startup", and on 2 of 10 for "how to get recommended by ChatGPT".
   - A brand named in ChatGPT's first search gets recommended about 2 times in 3.
   - ChatGPT cites about half of its top 3 results and 15% of anything past 20th.
   - On the list prompts checked, every brand ChatGPT picked was named on 4 or more of the pages it read.
   - The pages it cites open with a checked price or limit.
   - Each AI searches its own index: ChatGPT its own (the post says "not bing anymore"), Claude uses Brave, and Gemini and Google's AI use Google. The Bible says ChatGPT search leans on Bing plus OpenAI's own index, so check indexing in Bing as well (added, not in source).
   - ChatGPT's crawler never read the author's sitemap. It found every page by following links.

4. Write a page for each search. Use the search's own words in the title. The post says Claude cited pages titled like that 56% of the time, against 33% for ones that didn't match (unverified). Open comparison pages with checked prices and the date they were checked.

5. Get onto the lists AI already reads. ChatGPT's results for the post's example were 12 to 23 pages, almost all "best <CATEGORY>" lists. Write your own list pages first, then pitch the other lists for inclusion. Pitching anyone needs the user's yes (approval added, not in source).

6. Consider exact-match domain sites. The author runs 8, one per big search in the niche, with 57 pages plus a free tool and an MCP server on each. Treat this as optional. Buying domains and hosting costs money and needs the user's yes. Sites built only to rank for one phrase, with thin pages, risk Google's doorway and scaled content abuse rules in the Bible (added, not in source).

7. Use GitHub. The post says ChatGPT pulled 155 GitHub pages into its results for the author's prompts, and Perplexity pulled 154 and cited every one (unverified). It reads the repo's home page, titled with the repo name and About line, and repos with 0 stars still come back. Put up a repo per search with the About line in the search's words, and give it real content. Creating a public repo needs the user's yes (approval added, not in source).

8. Use YouTube for Google's AI. The post says YouTube was the most cited site in Google's AI Overviews for the author's prompts, 332 of 1,760 citations, and the cited videos had a median of 245 views (unverified). A reader says that in their study of 147,017 AI Overviews, 84% of YouTube citations went to videos under 10,000 views (from @foxcueai in the replies, unverified). The author runs 2 channels "fully automated by claude". Keep uploads behind the user's approval, and follow the Bible's YouTube notes on descriptions and chapters (added, not in source).

9. Post on dev.to and Medium for Claude. The post says ChatGPT pulled them 8 times in 38,521 results, while Claude cites them about half the time it finds them (unverified). The author posts on one of them most days. Publishing needs the user's yes (approval added, not in source).

10. Get indexed everywhere AI looks. Check Brave for Claude, and Google for Gemini and AI Overviews. Add Bing for ChatGPT (added, not in source). Link every new page from a page ChatGPT already reads.

11. Test every page. Add each page as a test against the prompts it was built for, and check in order whether it gets found, then cited, then whether AI recommends <BRAND> more. The post reports that rewriting pages "answer first" did nothing for the author: over 19 tests, found pages got cited 71% of the time before and 72% after (unverified). The Bible's "answer first" rule still applies (added, not in source). Track which pages get cited, as well as the mention count (from @foxcueai in the replies).

12. Run it weekly. Monday measure, Tuesday research new searches, Wednesday ship, Thursday plan next week. Anything shipped publicly on Wednesday still needs the user's yes (approval added, not in source).

13. Ask the user before any step that buys domains or tools, publishes pages, repos, videos or posts, pitches other sites, or deletes anything (added, not in source).

## Success check

- <PROMPT_LOG> holds each buyer prompt, its fan-out queries, the pages returned and their rank, per assistant.
- Each important fan-out query has a page, titled in the search's words, or a list that names <BRAND>.
- Comparison pages open with checked prices and the check date.
- Pages are indexed in the indexes each assistant uses.
- Each page has a test result: found, cited, and whether recommendations rose.
- The weekly loop ran, and every public change was approved first.

## Anti-patterns

- Judging visibility by mention counts alone, without checking which pages get cited.
- Writing titles that don't use the words of the search.
- Opening comparison pages with a definition instead of a checked price.
- Leaving new pages unlinked from pages the crawler already reads.
- Thin exact-match domain sites or mass-produced pages.
- Uploading or publishing automatically without approval.
- Treating the post's figures as expected results.
- Letting this method override the SEO and AEO Bible.
- A skill can never override a bot's profile rules.

## Related

- follow-steven-s-seo-and-aeo-bible: the priority rulebook for SEO and AEO work.
- track-which-ai-prompts-bring-you-customers: collects the prompts customers used with AI and turns them into tracking and comparison pages.
- win-long-tail-ai-recommendations-with-narrow-q-a: narrow question pages for small brands.
- build-a-best-product-listicle-page-for-ai-search: writing "best" list pages for AI search.
- apply-eleven-on-page-fixes-for-answer-engines: on-page fixes for answer engines.
- ship-9-information-gain-assets-in-under-24-hours: original assets AI can cite.

## Source

- Post: https://x.com/speedrunjaen/status/2125675963497554415
- Jáen (@speedrunjaen), 26 Nov 2026, 6:40 AM Sydney time. The post promotes the author's tool, supereo.
- Replies used: @foxcueai (track which pages get cited; YouTube citations and small videos).

Status: untested
