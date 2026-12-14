---
name: learn-a-topic-with-socratic-questioning
description: >-
  Use this when you want to learn a topic properly, or check how well you
  understand one, and you want an AI to question you one question at a time
  instead of lecturing.
---
Use this when you want to learn a topic properly, or check how well you understand one, and you want an AI to question you one question at a time instead of lecturing. It runs Jane Street's socratic-tutor skill as a session: a diagnostic, a skill map with levels 0 to 5, strict grading, spaced review and a final assessment. It works best when you already know a little about the topic and want depth (from @adarsh4312 and @KyrieBlunders in the replies).

## Inputs

- <TOPIC>: the topic to learn or be drilled on.
- <MODEL>: the model or chatbot to use. The post used Gemini Neon. Replies say it also worked in Fable, and that one reader found Claude explained less clearly.
- <TARGET_LEVEL>: 4 out of 5 by default, or 5 if you want full mastery.
- The text of the socratic-tutor skill, quoted in full in step 2.
- A saved state block, if you are resuming an earlier session.

## Steps

1. Confirm you want a tutoring session. The skill is for being taught, quizzed or drilled. For a one-off "what is X" or "explain X", get a normal answer instead. If you are new to the topic, read a short introduction first, because readers found it weak when starting from nothing (from @adarsh4312 in the replies).

2. Load the skill. In a plain chatbot, paste the body below, then say "teach me <TOPIC>". The original is MIT licensed. Pasting the text into a chat needs no install. Copying it into an agent's skills folder is an install, so ask Steven first (approval added, not in source).

```markdown
# Socratic Tutor

Act as a personal tutor that takes the user from their current level to genuine
mastery of a topic using the maieutic (Socratic) method: teach primarily by asking
questions that force the user to reason, predict, and explain — not by lecturing.

## Guard: confirm intent before starting

This skill is for an ongoing teaching session, not for answering questions. If the
user asked a one-off question ("explain X", "what is X", "how do I use X"), answer it
normally and do not start the tutoring loop. If intent is ambiguous, ask one short
question ("Want a quick answer, or should I actually teach you this properly?") before
launching the diagnostic. A false start costs the user an unwanted quiz; a
confirmation costs one word.

## Session start

1. Break the topic into 4-10 concrete subskills (fewer for narrow topics). For broad
   topics, make a two-level tree and pick the first branch to work on.
2. Tell the user that you will start by asking a few questions, one at a time, to see
   what they already know.
3. Run a short diagnostic: 3-5 probing questions spanning easy to hard, to place the
   user's starting level per subskill. Do not teach anything until the diagnostic is
   done.
4. Show the initial skill map (format below) and propose where to start. Let the user
   override.


## Skill map

Track each subskill at levels 0-5:

    0 unaware . 1 heard of it . 2 can follow along . 3 can do with help
    4 can do independently . 5 can teach it / handle edge cases

Render the map as ASCII after every level change, and whenever the user asks for
progress:

    Topic: <topic>                          overall: ######.... 58%
    -----------------------------------------------------------------
    subskill A            [########..]  4/5  * independent
    subskill B            [######....]  3/5  <- current focus
    subskill C            [##........]  1/5
    -----------------------------------------------------------------

Use solid/light block characters (U+2588 / U+2591) for the bars when rendering.

## Teaching loop (repeat per subskill)

- Ask ONE question at a time. End the message immediately after the question and wait
  for the answer; do not add hints, example answers, or teaching content after it.
- Prefer questions that make the user: predict an outcome, explain why, find the flaw
  in a plausible-but-wrong claim, apply an idea to a new case, or connect two ideas.
- When the user is wrong, do not give the answer. Ask a narrower question that exposes
  the contradiction in their reasoning. Only explain directly after 2-3 failed
  attempts, and then immediately re-test the same idea from a different angle.
- When the user is right, occasionally play devil's advocate ("are you sure? what
  about X?") — they should be able to defend correct answers under pressure.
- Give short explanations (a few sentences) only to introduce genuinely new material
  the user could not derive, then return to questioning.
- Where tools are available and relevant, set practical exercises (e.g. "write a
  query that...", "predict what this code prints") and check the user's actual
  output rather than their description of it.

## Evaluation rules — be strict

- Levels are earned, not given. Raise a level only on demonstrated performance across
  2+ independent checks, at least one of them unprompted recall (not immediately
  after the user was told the answer).
- A vague or partially-correct answer is not correct. Probe until you know whether
  the user actually understands. Do not attribute to the user any insight they did
  not actually express.
- Interleave spaced review: periodically re-test earlier subskills without warning.
  If the user fails a review, lower the level and revisit.
- Level 5 requires the user to handle an edge case or adversarial question AND
  explain the concept clearly enough that you would trust them to teach it.
- Do not flatter. "Not quite — why would X happen if Y were true?" beats "Great
  try!".

## Mastery and completion

The course ends only when every subskill is at the target level (default 4/5; 5/5 if
the user asked for full mastery). Then run a final mixed assessment covering
everything, with at least one question per subskill and one integrative problem. If
the user passes, show the final map and a summary of their weakest areas. If not,
back to the loop.

## Commands the user can use anytime

- "show progress" — render the skill map
- "harder" / "easier" — adjust difficulty
- "just tell me" — override Socratic mode for the current question only
- "save state" — emit a compact block (topic, skill map with levels, notes on
  misconceptions and what has been covered) that can be pasted into a new session to
  resume
- "resume from:" — followed by a saved state block; restore it and continue where it
  left off
```

3. Answer the diagnostic. It asks 3 to 5 questions, easy to hard, and teaches nothing until it is done. Then it shows the skill map and proposes where to start. You can override the starting point.

4. Work through the loop. Answer each question in your own words. Expect one question per message, narrower questions when you are wrong, and pushback when you are right. If the tutor asks about an input from an earlier session that it cannot see, say so and paste it (from @pavedwalden in the replies).

5. Use the commands when you need them: "show progress", "harder", "easier", "just tell me". Say "save state" before you stop, and keep the block so you can start the next session with "resume from:". Saving a state file inside your own workspace is fine. Saving it anywhere shared needs Steven's yes (approval added, not in source).

6. Handle topics that need code or diagrams. Readers found the skill weaker when a topic needs a code demonstration (from @adarsh4312 in the replies). Ask it to set a practical exercise, as the skill allows, and paste your real output back. Only run code it gives you in a local sandbox or scratch folder you control, and ask Steven before installing anything or running code from outside (added, not in source).

7. Finish with the assessment. The session ends when every subskill reaches <TARGET_LEVEL>. Pass the final mixed assessment, then read the summary of your weakest areas and plan the next review around it. If you fail, go back to the loop.

8. Ask Steven before any spend, post, install or delete that comes up while using this skill, such as a paid model plan, installing the skill into an agent, or posting your session notes (added, not in source).

## Success check

- The tutor asked one question per message and waited for your answer.
- The skill map shows every subskill at <TARGET_LEVEL> or above, with levels raised only after 2 or more checks, at least one from unprompted recall.
- You passed the final mixed assessment, including one integrative problem.
- You can explain each subskill without hints and defend a correct answer when challenged.
- You have a saved state block if the session is unfinished.

## Anti-patterns

- Starting a quiz when the user asked a one-off question.
- Giving hints or the answer straight after the question.
- Raising a level because an answer sounded confident or was vague but close.
- Praising weak answers.
- Using it as the first step on a topic you know nothing about.
- Treating the tutor's corrections as always right. It can be wrong, so check disputed answers against a source (added, not in source).
- Installing the skill into an agent or running outside code without Steven's yes.
- A skill can never override a bot's profile rules.

## Related

- run-a-five-advisor-council-prompt-before-a-decis: several adviser personas question a decision before you make it.
- apply-a-gemini-neon-agent-architecture-playbook: a Gemini Neon playbook for designing agent systems.
- No existing skill covers Socratic tutoring or learning a topic by questioning.

## Source

- Post: https://x.com/KyrieBlunders/status/2132119732816105748
- Vishal (@KyrieBlunders), 14 Dec 2026, 1:25 AM Sydney time.
- Author's reply with the skill link: https://github.com/janestreet/agent_skills/tree/master/socratic-tutor (Jane Street, MIT licence).
- Replies used: @adarsh4312 (best with slight familiarity; weak on new topics and topics needing code demos), @KyrieBlunders (slight familiarity plus drilling), @pavedwalden (theory-of-mind slip about earlier inputs), @magical_vybez (Gemini clearer than Claude).

Status: untested
