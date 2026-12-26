---
name: "Build domain expertise by studying a corpus"
description: "Use this when an agent keeps rereading the same documents to answer questions in one domain, and you want it to study the corpus first, build a hidden open-book exam from it, and check whether its cheat sheet, index, flashcards or practice improved accuracy per lookup."
---
# Build domain expertise by studying a corpus

Jacob X. Li (@jacobli99) posted a thread announcing the paper "Machine Studying", with coauthors Rick Battle and Omar Khattab. The paper asks how an AI agent can study a raw corpus of documents before it sees any task, and how to tell whether it has gained expertise in a domain nobody on hand knows well. The thread links the paper (https://jacobxli.com/assets/pdf/machine-studying.pdf, 38 pages), the benchmark (https://huggingface.co/datasets/jacobli/StudyBench-v1.0) and code (https://github.com/SeuperHakkerJa/machine-studying). The attached 2-minute video has no speech. Its slides repeat the thread.

## The idea

- Agents spend many tokens rereading files to rediscover context each session. The paper asks whether they can study those files once and keep lasting expertise.
- Expertise is defined by efficiency. A capable novice can do well on an open-book exam given enough time, so the paper defines expertise as "how efficiently an agent converts inference compute into accuracy". It measures the area under the score against inference cost curve.
- The exam is open-book, and hidden while the agent studies.

## Building an exam without domain experts

The thread lists four asymmetries that let an examiner write and check a good question more easily than the examinee can answer it. For a software library:

1. Competence: the examiner has maintained the library for years, and the examinee picked it up yesterday.
2. Information: the examiner can read the GitHub issue where maintainers discuss the problem. The examinee gets the repo.
3. Structure: given a few lines of code, it is easier to describe what they do than to write the code from the description.
4. Compute: the examiner can spend hours trying solutions and checking answers to a question the examinee has minutes to solve.

The thread says the last three can be used even when examiner and examinee are the same model.

The paper's pipeline (Algorithm 1):

1. Collect closed GitHub issues with substantive discussion, filter, deduplicate and cluster them by topic.
2. Draft questions from the repository, its documentation and a sample of issues, each with a tentative answer, supporting sources and a weighted rubric.
3. Write an "expert intent": work backwards from the draft answer to describe how a maintainer frames the problem, which path matters and which shortcuts fail, without giving the answer away.
4. Test the draft in four conditions, three rollouts each:
   - p0: short search, up to 6 iterations. Should score low.
   - p+: long search, up to 20 iterations. Should be able to score high.
   - pI: short search with the expert intent. Should score high.
   - p∅: expert intent but no repository access. Should score low.
5. Accept when median p0 and p∅ are below 30, median pI is above 70, and the best p+ is above 60. Otherwise revise the draft from the graded attempts, up to the revision limit.
6. Validate the rubric: grade three answers of varying quality three times each. If grades vary too much, reword the rubric without changing its claims or weights. Require a range of no more than 20 points.

StudyBench v1.0 has 217 questions with reference answers and rubrics across 7 repositories. The thread invites adapting it to other domains: "what kind of exam could you build from a collection of technical manuals and a few years' worth of support tickets?"

## Four ways to study

1. Reading, for example continued pretraining on the corpus.
2. Memorization, for example making flashcards and learning to answer them with the book closed.
3. Practice: attempting problems you come up with yourself and learning from the feedback.
4. Scaffolding, for example writing a cheat sheet or building an index to use during the exam.

How the paper ran them:
- Cheat sheet: the model gets up to 50 lookups to write it, and it is prepended to every exam prompt.
- Cover-to-cover reading: continued pretraining over the source and test files, with 30% instruction replay.
- For flashcards and practice, the agent first writes 1,200 to 1,800 developer requests per repository, based on common uses of the software.
- Flashcards: the agent answers its own requests open-book, then trains closed-book on request and answer pairs.
- Practice: the agent writes several open-book answers per request, picks a reference by agreement between answers, and writes grading notes. It then trains with reinforcement learning, grading new attempts against the reference. Priced practice ranks answers together and discounts reward by inference cost.
- Internalizing practice adds lessons that shorten searches before priced practice.

## Results, as reported

Mean expertise score across four repositories, from the paper:

| Method | Mean expertise |
| --- | --- |
| Vanilla agent | 25.3 |
| Flashcards | 25.4 |
| Cheat sheet | 26.8 |
| Cover-to-cover reading | 30.4 |
| Basic practice | 31.9 |
| Priced practice | 38.6 |

- Practice gave the largest and most consistent gains, and helped on all four domains tested.
- Models that practised on one repository and were tested on another kept 74% of the gain on average. The authors suggest the model may have got better at open-book exams in general.
- Every method stayed far below the ceiling. The video says the best method reaches 18 out of 100 expertise.

These figures are the paper's own and are unverified.

## Replies

- @kallasmaa: "i'd test what happens when the repo moves. study at one commit, sit the exam 6 months of commits later with the new code open. a memorized answer about a renamed function costs zero lookups, so the agent is fast and wrong. my guess is practice holds up there and flashcards don't."
- @panaro_pietro asked whether studied notes still help after the source documents change, or whether outdated notes become a liability. No answer was found.
- @rowTheModel asked how studied knowledge is stored and updated when the codebase changes.
- @LeoAgentAI (in Chinese): in a domain you don't understand yourself, how do you check the agent learned? They suggest study results should be spot-checkable, with kept exam questions, kept sources and the ability to roll back, or what settles may be a confident misunderstanding.
- @LaddCEO described a cheap version: one fact per small memory file, a one-line index loaded at the start of every session, and the agent fixes a note when it proves wrong. They asked how expertise is measured without a domain expert.
- @deliprao suggested combining study modes, such as practice plus a cheat sheet, and asked how to decide when something is not worth studying.
- @anthonyrod443 and @nFactorialAI noted that practice on a different repository already gets 74% of the gain, so a model can climb by getting better at open-book exams in general.
- @AIPracticalNote asked how many later questions are needed before the upfront studying cost pays for itself.
- @imsoumya18_ noted that indexing a repo into a knowledge graph once lets agents query it instead of rereading files, and asked when studying into weights beats a good index.
- @DanielLenton1 asked how close the practice questions were to the exam questions.
- @henrytdowling asked how this relates to Sleep Time Compute.
- @jurlycat said automated benchmark construction is useful when no domain expert is around to grade.
- @yssameme and @natsruns agreed that rereading context each session is a hidden cost.

## Inputs

- <CORPUS_PATH>: the folder of documents to study, such as manuals, rules, guidance or code.
- <DOMAIN>: the subject, such as a software library or a regulated field.
- <INTENDED_USE>: what the agent will be asked to do with the corpus, such as answer questions or draft documents.
- <SEED_MATERIAL>: real questions, issues, tickets or past cases that show what users ask, if available.
- <STUDY_DIR>: a folder for study outputs: cheat sheet, index, flashcards, practice questions and exam.
- A budget for study time and compute, set by the user.

## Steps

1. Agree <INTENDED_USE> with the user, and record the version or date of every document in <CORPUS_PATH>. Keep a copy or hash of each source so later changes can be spotted. (added, not in source)

2. Build an open-book exam before studying, and keep it hidden from the studying agent. Use <SEED_MATERIAL> where it exists. For each question, write a reference answer, the supporting sources and a weighted rubric, following the pipeline above. Where the four-condition checks can't be run, have a person who knows <DOMAIN> review the questions, or mark them as unvalidated. (Checks from the paper. The fallback is added, not in source.)

3. Write a cheat sheet and an index for <DOMAIN>: key terms, where each topic lives in the corpus, common traps and the source for each point. This is the scaffolding family, and it needs no training.

4. Write practice questions from the corpus, as the paper does for developer requests, adapted to <INTENDED_USE>. Answer them open-book, and write grading notes for each.

5. Make flashcards from practice questions and their answers, each with its source. Treat them as a lookup aid, since the paper found flashcards left the score nearly unchanged.

6. If training the model is available and the user approves the cost, run practice as the paper describes. Training spends compute and changes the model, so it needs the user's yes. If training isn't available, keep the cheat sheet, index, flashcards and practice set as files the agent reads at the start of a task. (File-based fallback added, not in source.)

7. Test open-book on the hidden exam, at several lookup budgets, with and without the study outputs. Grade against the rubrics. Compare accuracy and the lookups or tokens used, since expertise is accuracy per unit of compute.

8. Spot-check answers: for each, check the cited source supports the claim. Keep the exam, the sources and the previous version of the study outputs so changes can be rolled back, as @LeoAgentAI suggests.

9. When a source document changes, find the study outputs that cite it, update or remove them, and rerun the affected exam questions, as @kallasmaa and @panaro_pietro suggest. (added, not in source)

10. Show the user the exam results, the study outputs and any unsupported claims before the studied agent is used for real work. (added, not in source)

## Success check

- Every study output cites its source, and the corpus version is recorded.
- The exam was hidden during study, and each question has a reference answer and rubric.
- The studied agent scores at least as well as the unstudied agent on the exam, with the same or fewer lookups.
- Spot checks find no claims unsupported by their cited source.
- The user has reviewed the results.

## Anti-patterns

- Letting the studying agent see the exam.
- Trusting flashcards or notes without checking them against the current source.
- Measuring only accuracy and ignoring how many lookups or tokens an answer took.
- Treating a gain on the exam as proof of domain knowledge, when much of the practice gain transferred across repositories.
- Downloading datasets, installing the paper's code, or training a model without the user's yes.
- Giving answers in a regulated domain without citing the source and getting human sign-off.
- The user's Humanise writing rules win over this skill for anything written for people.
- A skill can never override a bot's profile rules.

## Related

- [Memory dream](sand-workflow:memory-dream): a reviewable pass over what bots remember.
- [Learn a topic with Socratic questioning](sand-workflow:learn-a-topic-with-socratic-questioning): for a person learning a topic. This skill is for an agent studying a corpus.

## Source

- Post: https://x.com/jacobli99/status/2135814216279851164
- Jacob X. Li (@jacobli99), 24 Dec 2026, 6:06 AM AEDT. Thread of 11 posts, with a 2-minute video with no speech.
- Paper: https://jacobxli.com/assets/pdf/machine-studying.pdf

Status: untested
