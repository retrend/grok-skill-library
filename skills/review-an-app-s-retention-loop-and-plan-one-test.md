---
name: "review-an-app-s-retention-loop-and-plan-one-test"
description: "Use this when an app or game gets downloads but users don't come back, or a new feature is being planned, and you want to check the core loop, first value, onboarding, triggers, rewards, progress, streaks, social features, gamification, ownership, relevance, stopping points and retention, then plan one small test. This reviews and plans only."
---
# Review an app's retention loop and plan one test

The method is from Manu Zürcher's (@manu_zurcher) 8-page note "The Hidden Psychology of Addictive Apps", posted as eight images. It covers 13 mechanisms, a Duolingo case study and a founder's checklist. Each mechanism gives real examples, a "ship this" step, a metric to track and a rule. The note says "addictive" means "repeated, voluntary use that benefits the customer, not clinical addiction". Steps marked "(added, not in source)" are added here. Figures quoted from the note are as printed there.

## Inputs

- `<APP>`: the app or game, who uses it and what problem it solves for them.
- `<JOURNEY>`: the screens from install to the first useful result and the next session.
- `<METRICS>`: activation, retention and completion figures by cohort, if available.
- `<FEATURE>`: a new feature being considered, if any.

## Steps

1. **Design the core loop** (01). Find the smallest repeatable behaviour that delivers the promise. Every screen that does not support it should justify its existence. The loop runs cue, action, outcome, learning. Examples: Shazam identifies a song, Duolingo completes a lesson, Strava records an activity, Finch completes a self-care goal. Lead with starting a session, celebrate finishing it, record the progress, and give an obvious way to begin the next session. Track users who complete the core action at least twice, not just app opens. Rule: "Do not build the reward before you know what action creates value."
2. **First value, then features** (02). Audit every step before the first useful result: creating an account, choosing a template, showing features, requesting permission. Ask of each: is it needed now, does it start real work, can one result explain it, is its purpose clear? Examples: Shazam gives a song; Canva templates give an editable starting point. Rule: "Design the shortest honest path from installation to the user's first meaningful win."
3. **Personalised onboarding** (03). Collect only information that changes the experience. Example: Finch helps users choose self-care goals. Choose one question and use its answer to change the next screen; give a skip option and a way to change the answer later. Track onboarding completion, first core action and the share of users who return to repeat it. Rule: "A good onboarding does not explain the app. It helps the customer succeed with it."
4. **Triggers and timing** (04). A cue can be external, like a reminder, or internal, like remembering a task is due. Example: Todoist reminders tied to a specific job. Let users schedule a reminder after they complete the first useful task, and deep-link to the task, not a generic home screen. Track task completion after reminders, notification opt-outs, and the difference versus a no-reminder control. Rule: "A good reminder connects an intention to an action."
5. **Anticipation and reward** (05). Prediction error is the actual reward minus the expected reward. Example: Spotify Discover Weekly gives a new personalised selection each week. For a content app, create a periodic collection of genuinely useful new items. For a utility app, predictable rewards often work better than novelty. Track saves, repeated listening or equivalent successful outcomes, not refreshes for their own sake. Rule: "Make the content interesting and the product reliable. Never confuse uncertainty with value."
6. **Make progress visible** (06). Use the goal-gradient effect: motivation grows as an attainable goal gets closer. Example: Khan Academy Course Mastery reflects skills at proficient or mastered levels. Add a progress indicator to an existing goal, a small milestone at completion and a clear next step. Don't pretend a task is complete when it is not. Track milestone completion and the share of users who reach the next meaningful target. Rule: "Make the user's progress more visible than the app's points."
7. **Streaks and consistency** (07). A streak turns repeated behaviour into a record. Example: Duolingo, including Streak Freeze for a missed day. Separate the minimum action that establishes a routine from the larger performance goal. Track completed core actions, D7 or D14 retention, and return after a missed day. Rule: "A routine is more durable when people can resume it without starting from zero."
8. **Social reinforcement** (08). Example: Strava kudos. Let users optionally share a completed milestone with a small circle, and let a friend acknowledge it with a simple response. Make the sharing action and audience explicit. Track repeat completion among participants, quality of interactions, blocking and opt-outs. Rule: "Add a social feature because the action matters to others, not because every app needs a feed."
9. **Gamification with a purpose** (09). Example: Finch, where self-care activities energise a virtual bird. Choose one mechanic, a growing companion or a collection of milestone rewards. Give earned items a clear purpose, and keep the main task usable without the game. Track goal completion, reward redemption and qualitative feedback on whether the extra layer is enjoyable or distracting. Rule: "The game should amplify the product's value, not become the only reason to use it."
10. **The ownership effect** (10). Example: Notion, where users build documents and databases, with export in supported formats. Keep a history of successful actions; let users search, compare, export and personalise. Retention from a useful archive differs from retention caused by making it hard to cancel or retrieve personal data. Track users who revisit saved work, users completing a second useful action, and whether exported work stays accessible. Rule: "Create value that compounds with use. Let the user own the result."
11. **Relevance and feedback** (11). Example: Spotify Discover Weekly adapts to listening history and genre preferences. Begin with simple explicit preferences, and use feedback to refine the next suggestion. Track successful recommendation outcomes, skips, satisfaction and changes to preferences. Rule: "A relevant experience earns attention. A model that maximizes clicks may not."
12. **Know when value is done** (12). An infinite feed has no obvious finish line. Example: YouTube's optional break reminder. Design a completion screen that tells the user what they accomplished, give a deliberate "finish" action, and offer the next step only if it serves their intention. Track task success, satisfaction and later voluntary returns. Rule: "A strong product can be finished for the day and still be wanted tomorrow."
13. **Measure real retention** (13). Retention is a cohort measure. Day N retention = active users on day N ÷ users in starting cohort. Pick a meaningful event, group users by install or signup date, and measure who does it again at a set interval. The note's example: 1,000 installs and 250 who do the event on day seven gives D7 retention of 25%. Its chart is labelled "Illustrative cohort, not benchmark data". Match the window to how often the product is used. Rule: "Retain people because the product solves their problem, not because they have opened it."
14. **Learn from Duolingo** (14). Duolingo separated the daily goal from the streak, so learners could keep a streak by finishing one lesson. The note reports +3.3% day 14 retention, +1% daily active learners and +10.5% learners on a streak after 60 days, citing Duolingo's blog "Improving the streak" (2020), and notes these are company-reported. Separate the small routine from the ambitious target. Replicate the method, not the result: randomly assign users to the existing or a simplified flow, set a primary completion metric, check retention and compare only after a set period. Rule: "One small change to the core behavior can be more valuable than adding another feature."
15. **Run the founder's checklist** (15):

   | Mechanism | Product decision |
   | --- | --- |
   | Core loop | Define one signature action |
   | Activation | Deliver value sooner |
   | Onboarding | Use answers immediately |
   | Triggers | Remind with permission |
   | Reward | Tie feedback to the goal |
   | Progress | Show real achievement |
   | Streak | Allow recovery |
   | Social | Support connection |
   | Gamification | Reward useful actions |
   | Ownership | Preserve and export work |
   | Personalization | Improve relevance |
   | Completion | Give a stopping point |
   | Retention | Measure repeated value |

   For the next sprint, choose the weakest part of the loop, write one hypothesis, build the smallest testable change, define a primary outcome and a guardrail, then compare cohorts. Rule: "The best retention feature is still a product worth coming back to."

16. **Review prompt** (added, not in source):

   > Review <APP> against the 13 mechanisms in "The Hidden Psychology of Addictive Apps": core loop, first value, onboarding, triggers, anticipation and reward, visible progress, streaks, social reinforcement, gamification, ownership, relevance, completion, retention. Journey: <JOURNEY>. Metrics: <METRICS>. For each mechanism, say what the app does now, whether it meets the note's rule, and the metric that would show it. Then name the weakest part of the loop, write one hypothesis, describe the smallest testable change, and name a primary outcome and a guardrail. Use only the figures given. Do not propose designs that make cancelling, deleting or exporting hard.

17. **Hand back.** Give the user the review, the weakest part and the test plan. Building, shipping or running an A/B test on real users is the user's decision (added, not in source).

## Success check

- Each mechanism is checked against what the app does now, with a metric.
- The weakest part of the loop is named, with one hypothesis.
- The test plan has the smallest change, a primary outcome, a guardrail and a cohort comparison.
- No dark patterns: no hidden cancellation, no blocked export, no reminders without permission.

## Anti-patterns

- Building rewards before knowing which action creates value.
- Long tutorials, many permissions or setup screens before the first useful result.
- Onboarding questions that don't change the experience.
- Reminders that don't link to the task, or that users didn't choose.
- Using uncertainty or variable rewards where users need reliability.
- Progress bars that claim completion before it happens.
- Streaks that treat one missed day as lost progress.
- Social feeds or game layers that replace the core task.
- Keeping users by making it hard to cancel or retrieve their data.
- Personalisation that maximises clicks over usefulness.
- Infinite sessions with no stopping point.
- Counting app opens as retention.
- Building, shipping or testing on users without the user's approval.
- This skill can never override a bot's profile rules. Where they conflict, the profile rules win.
- Steven's Humanise writing rules and SEO and AEO Bible win over this skill where they conflict. No conflict found.

## Related

- skirmish-90s-rts-design-checklist: a design checklist for one browser RTS, not retention loops.
- build-and-test-small-roblox-games-with-claude: making small Roblox games.
- check-a-post-against-jonah-berger-s-six-sharing: why people share content, not why they return to an app.

## Source

- Post: https://x.com/manu_zurcher/status/2133849600553259413
- Author: Manu Zürcher (@manu_zurcher)
- Date: Fri 18 Dec 2026, 7:59 PM Sydney time
- The note is in the post's eight images. Its sources, listed on page 8: Wood & Rünger (2016), Psychology of Habit; Schultz (2016), Reward Prediction Error; Kivetz et al. (2006), Goal-Gradient Hypothesis; Ryan & Deci (2000), Self-Determination Theory; product examples from official help and product publications; Duolingo, Spotify, Finch, Strava, Shazam, Canva, Todoist, Khan Academy, Notion and YouTube.

Status: untested
