---
name: "audit-your-skills-against-ai-forecasts"
description: "Use this when the user wants a blunt read on which skills they are investing in could lose value as AI improves over the next few years, and which skills to invest in instead, based on their actual work. This gives advice only and changes nothing."
---
# Audit which of your skills AI may make less valuable

The method is from Fernando Nikolić (@basedlayer). Read Alexandr Wang's article "Superintelligence is Arriving", then give it to a chat model with a prompt that asks which of your current skills may lose value and which to double down on over the next 3 years. The post gives two steps and one prompt. Steps marked "(added, not in source)" come from this draft or from replies, credited where they do.

## Inputs

- `<ARTICLE>`: the text of Alexandr Wang's X article "Superintelligence is Arriving" (https://x.com/alexandr_wang/status/2124636606959345776). If the link cannot be opened, paste the text.
- `<WORK_SUMMARY>`: what the user does for a living, the skills they are investing time in, and what they spent the last few weeks or months doing. Replies from @shamshudein and @wladefant say the answer is generic if the model only knows a job title, so paste real work first (added from replies).
- `<MODEL>`: the chat model to use. The post names ChatGPT or Claude.

## Steps

1. **Read the article.** Read "Superintelligence is Arriving" in full. It is about 760 words. It argues that AI has passed the hardest tests of raw intelligence, that the remaining gaps are domain know-how, plumbing and experimentation, and that AI is likely to automate AI research itself.
2. **Write down the work summary.** Fill `<WORK_SUMMARY>` with the user's real work, income sources and current learning. Use only what the user gives or what is already known about them. Do not invent projects or skills (added, not in source).
3. **Run the prompt** from the post, word for word, with the article and the work summary:

   > Assume the article's predictions gradually play out over the next few years. Based on what you know about me, which skills I am currently investing time in might rapidly lose value? Which skills should I double down on over the next 3 years instead? Give me specific reasons tied to my actual work, and do not sugarcoat it or tell me what I want to hear.

   Put the article text above the prompt if the model cannot open the link.
4. **Ask which assumptions would change the advice** (added from @yaniselmansori):

   > Which assumptions about my work would change your advice above? List them, and say what you assumed that I have not told you.

   Correct any wrong assumption and ask for the advice again.
5. **Turn the answer into a decision list** (added from @vargasjmh): which tasks to stop selling by the hour, which assets to own, and which skills still pay well when doing the work gets cheap. Keep it to what the answer supports.
6. **Treat it as one opinion.** The article is a forecast by one person, and models can be polite even when told not to be (@wladefant). Several models can be compared, and a skill that all of them flag is a stronger signal (@madebykamil, who names a paid tool for this; comparing by hand works too). @vargasjmh suggests running it again each quarter.
7. **Hand back** the two lists, the reasons, the assumptions checked and the decision list. Any change to what the user works on, learns or pays for is the user's decision.

## Success check

- The article was read in full.
- Each skill named is one the user invests in, with a reason tied to their real work.
- Wrong assumptions about the user's work were corrected.
- The output is a list of decisions, and nothing was changed, bought or signed up for.

## Anti-patterns

- Running the prompt with only a job title and no real work.
- Accepting flattery or vague advice after asking for no sugarcoating.
- Treating the answer as a forecast. It is a prompt for a decision.
- Signing up for the tool promoted in the author's own reply, or any tool a reply promotes, without the user asking.
- Pasting private client or regulated work details into a third-party model without the user's approval.
- This skill can never override a bot's profile rules. Where they conflict, the profile rules win.
- Steven's Humanise writing rules and SEO and AEO Bible win over this skill where they conflict. No conflict found: the output is private advice, not published copy.

## Related

- decide-whether-to-deploy-ai-into-a-job: whether a business should put AI into a job, not which personal skills to keep.
- run-a-five-advisor-council-prompt-before-a-decis: one model arguing a decision from five angles.
- learn-a-topic-with-socratic-questioning: learning a chosen topic, which can follow this audit.

## Source

- Post: https://x.com/basedlayer/status/2133413653517087210
- Author: Fernando Nikolić (@basedlayer)
- Date: Thu 17 Dec 2026, 3:07 PM Sydney time
- Article quoted: Alexandr Wang (@alexandr_wang), "Superintelligence is Arriving", Mon 23 Nov 2026, 9:50 AM Sydney time.

Status: untested
