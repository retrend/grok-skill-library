---
name: "Scale an animated Shorts channel over 30 days"
description: "Use this when starting an animated or stickman YouTube Shorts channel with Claude and Claude Code, and you want to find ideas by comparing outlier Shorts with each channel's median, animate them in Remotion, reuse one animation across episodes, and use the first 10 uploads to choose follow-ups and a longer video."
---
# Scale an animated Shorts channel over 30 days

Sulfur (@sulfursz) posted an X Article, "How to Scale a YouTube Channel With Claude in 30 Days". It sets out how the author would use Claude to find a format for an animated Shorts channel, animate the first video, and use the first 10 uploads to decide which idea deserves a longer video. The article includes the prompts, a voiceover script and the timing behind the example animation. The post itself is only the article link.

The article opens with Ricks Clips, a stickman channel. It says one video about an ancient jar pulled 36 million views, and the channel has 507 million views across 152 uploads, over 3.3 million per upload. These figures are the author's and are unverified.

## 1. Three channels to reverse engineer

- Ricks Clips: very little has to move on screen for you to follow the story. Question to steal: "how few things can i put on screen and still tell the story?"
- Zack D. Films: 3D lets the camera go where a real one can't, such as inside a lock as the key turns or under the skin as a splinter goes in. Question to steal: "what can i show you that you've never been able to see?"
- fern: spends minutes on a single room because positions, sightlines and timing matter to the story. Question to steal: "what question would you still have 30 seconds after the video ends?"

The author points to @atlastwts's map animations as the kind of channel they would start: "every video takes something you've heard a hundred times and shows you how big, far or expensive it actually is." That embedded post promotes @atlastwts's own site and playbook.

## 2. Find the first 10 videos

1. Open the Shorts tab on 5 channels in your niche. Take 10 consecutive uploads from each that have had a similar amount of time to pick up views.
2. Put the title, views, upload date, duration, first spoken line and a description of the first frame into a spreadsheet.
3. Compare each upload with its own channel's usual views. The article's example: a channel that normally gets 40K views has one upload at 1.2M, and that video should sit next to one that did 17K. "if you only send Claude the winners it'll tell you they all used subtitles. so did the 17K one."
4. The article's example table, labelled example data:

   | Channel | Median views | New Short | Multiple |
   | --- | --- | --- | --- |
   | A | 500,000 | 1,000,000 | 2x |
   | B | 40,000 | 1,200,000 | 30x |
   | C | 5,000 | 40,000 | 8x |

5. Paste this prompt into Claude with the sheet, quoted:

   > calculate the median views for each channel separately. divide each upload's views by its channel median. pair each outlier with an ordinary upload by the same creator on a similar topic. show me the first frame, the question each opening creates and when the viewer gets the answer. flag missing data. suggest 10 original ideas based on the strongest contrasts. for each idea describe a shot that would make the answer obvious with the sound off.

The author's example ideas:
- could you escape a tsunami in a Lamborghini?
- could a cruise ship turn in time if the captain spotted an iceberg from the top deck?
- could a guy on a BMX beat a Formula 1 car across Manhattan?
- if you dropped a bowling ball into the Mariana Trench, how long would you be waiting to hear it hit the bottom?

## 3. Make a stickman Short with Claude Code

The example is "could you escape a tsunami in a Lamborghini?" The article's 36-second video shows it: two stickmen, a yellow Lamborghini and a walker in blue flip-flops race up a hill, and the walker wins because the road winds around the hill and the cars queue in traffic.

- Opening: two stickmen stare at a tsunami. One presses his keys and the Lambo's doors swing up. The other tightens the straps on his flip-flops.
- Cut straight to the race. The audience only sees the whole hill halfway through.
- The race is fictional, with a 150-second cutoff. The article says the clock is a storytelling device and doesn't predict how a tsunami moves, and that in a real tsunami you should follow local evacuation guidance.

Voiceover, quoted:

> if a tsunami was about to hit and you had to get to the top of this hill, would you take a Lamborghini or a pair of flip flops?
>
> yeah, i'd take the Lambo too. look at this guy. he's already disappeared from the mirror.
>
> except 30 seconds later, you drive past him again.
>
> see, the road winds around the hill for two kilometres. this guy only has to walk 210 metres straight up the middle.
>
> even then, you'd beat him by 20 seconds. there's just one problem. everyone else picked the Lamborghini too.
>
> you spend 35 seconds stuck in traffic. he makes it with 10 seconds to spare. you're 5 seconds late.

Ending: the driver pulls up and rolls down his window. The walker hands him a pair of blue flip-flops, and the driver checks the soles for an engine.

The article's sketch shows the hill with a 2 km road by car and a 210 m path on foot. Its timing chart shows the clear road at 2:00, the footpath at 2:20 and the car in traffic at 2:35, against a 2:30 cutoff.

Prompt to paste into Claude Code with the sketch and voiceover, quoted:

> make a 9:16 stickman comedy Short in Remotion at 1080 × 1920. draw two original stickmen with round white heads, black outlines and expressive eyebrows. give the driver sunglasses and the walker bright blue flip flops. use flat colours, simple backgrounds and quick close-ups. animate the legs, feet and arms separately. keep the yellow Lambo easy to spot. show "fictional race" throughout.

Then tell Claude when to show the shortcut, quoted:

> use one clock for the race. the car takes 120 seconds to drive 2 km, the walker takes 140 seconds to cover 210 m. add a 35 second traffic jam halfway through the drive. compress the 155 seconds to fit my voiceover. show the walker waving as the car passes him again, then pull back to reveal the winding road. hide the queue until "everyone else". cut the narration at the finish and hold the close-up of the driver checking the flip flops for an engine for a beat. export the opening, the hill reveal and the finish as stills.

Check: open those 3 stills on your phone and cover the captions. If you can't tell why the guy in flip-flops won, fix the shot before rendering again.

## 4. Turn one animation into a channel

A comment like "a bike would smoke both of them" gives you the second upload, and most of it is already built. Prompt, quoted:

> move the route shapes, distances, speed curves, delays, camera cues and colours into episode.json. let me add a third racer without editing the camera code. rerun the original episode and check that the finish times are still 120, 140 and 155 seconds across both takes.

- Video 2, "could a BMX beat an F1 car across Manhattan?": use a real street map, the same start and finish, and trace each route. Show the bike cutting across town while the car follows one-way streets. Label speeds and signal delays as assumptions.
- Video 3, "how late can a cruise ship spot an iceberg and still turn?": open on a ship missing the ice by inches, rewind, move the sighting back 10 seconds and run both paths side by side. Get turning data for a specific ship first. If you can't source it, keep the ship fictional and put the assumed turning radius on screen.
- Keep the overhead reveal from the first video, so viewers find out whether their guess was right.

## 5. If the wrong video blew up

The article's example table, labelled example data, first 7 days per upload:

| Short | Engaged views | Subs gained | Subs per 1K |
| --- | --- | --- | --- |
| A | 200,000 | 100 | 0.5 |
| B | 40,000 | 160 | 4.0 |
| C | 12,000 | 18 | 1.5 |

- To grow an audience for a longer video, make a follow-up to B first. A got 5x the engaged views, but B brought in 60 more subscribers. Per 1,000 engaged views, B picked up 8x as many subscribers as A.
- If the Lambo video gets the most views but retention drops as soon as it cuts to the map, scrub to that frame. Check whether the yellow car became an orange dot the same size as every other car. Try keeping it yellow through the camera move in the next upload, as one specific change to test.

Prompt to give Claude with the graphs, timestamped scripts and Studio export, quoted:

> compare each Short's first 7 days. group similar durations. show stayed to watch, average percentage viewed and subscribers gained per 1,000 engaged views. for every sharp drop, match the timestamp to the narration and the shot. give two plausible causes and one specific edit i can test. separate what the graph shows from what you're inferring

"if you've got 200 views and one new subscriber, please don't let Claude write you a 12 page report on why you've cracked YouTube."

## 6. When to start long-form videos

If the top comment says "you literally made the Lambo lose by adding 35 seconds of traffic", pin it. The commenter is right, so let viewers pick the assumptions apart in the longer video: "how many cars does it take to make a Lamborghini slower than walking?"

- Start with the original animation and delete every other car. The Lambo wins by 20 seconds.
- Add one car at a time at a bottleneck, each adding 2 seconds. The article says 10 cars tie, 11 lets the walker win, and 16 makes the Lambo miss the cutoff.
- The article's storyboard chart, labelled example only with a 2:00 base drive and 2 seconds per car, shows 0 cars as 30s early, 10 cars as 10s early, 15 cars as right on time and 20 cars as 10s late. This chart counts from a different baseline than the "10 cars tie" line in the text.

Prompt for an interactive version, quoted:

> build an interactive version with sliders for queue length, seconds per car and walking speed. show both finish times and the margin. let me change one input at a time. mark a tie separately from a missed cutoff. include a reset button that restores the empty road.

Put a link to the playable version in the description, so people who say the result was rigged can send their own settings.

## The 30-day schedule

- Days 1 to 3: collect 50 uploads, pick 10 ideas and sketch the opening frame of each.
- Days 4 to 7: publish the first 3 Shorts. Save the animation project and time how long each one takes.
- Days 8 to 14: publish 4 more. Test different openings. Save the questions people ask in the comments.
- Days 15 to 21: compare the first week of each eligible upload. Make 3 follow-ups and research the strongest unanswered question.
- Days 22 to 30: write, animate and publish one longer video if the story holds up. Go back through all 10 Shorts and pick the next 3 based on what worked more than once.

"if i was starting tonight, i'd make the first 5 seconds of the Lambo video and send it to 3 friends. if they're arguing about who wins before you've even made the ending, finish the video."

## Replies

- @JustInClipped asked why Claude should move everything into episode.json instead of being asked for a video each time. No answer was found.
- The other replies are thanks or short reactions.

## Inputs

- <NICHE>: the niche for the Shorts channel.
- <CHANNELS>: 5 channels in that niche to study.
- <IDEA>: the video idea chosen from the research.
- <VOICEOVER>: the recorded voiceover for the Short.
- Studio data for your uploads: first 7 days of engaged views, stayed to watch, average percentage viewed, subscribers gained, and retention graphs.

## Steps

1. Pick three channels in or near <NICHE> and take one decision from each, using the three questions in section 1: how few things can be on screen, what can be shown that viewers haven't seen, and what question stays after the video ends.

2. Collect 10 consecutive Shorts from each of the 5 <CHANNELS>, with similar time to gather views. Record title, views, upload date, duration, first spoken line and first frame in a spreadsheet.

3. Give Claude the spreadsheet with the research prompt in section 2. Pick ideas from the 10 it suggests, and sketch the opening frame of each.

4. Write the voiceover for <IDEA>, with a question as the opening and the reveal held back until later. Record it, or have it recorded. (added, not in source)

5. If Remotion or its dependencies aren't installed, ask the user before installing anything. (added, not in source)

6. Give Claude Code the sketch, the voiceover and the two animation prompts in section 3, adapted to <IDEA>. Keep any "fictional" label and on-screen assumptions the story needs.

7. Export the opening, the reveal and the finish as stills. Check them on a phone with the captions covered. Fix any shot that doesn't make the answer clear before rendering again.

8. Show the user the finished Short. Publish only with the user's yes. (added, not in source)

9. For later videos, move the reusable parts into episode.json as in section 4, and rerun the first episode to check its timings haven't changed. Turn comment suggestions into new episodes, and label assumptions on screen.

10. After the first 7 days of each upload, give Claude the Studio export, graphs and timestamped scripts with the review prompt in section 5. Compare subscribers gained per 1,000 engaged views, and match sharp retention drops to the shot and narration. Pick one specific edit to test.

11. When comments challenge an assumption, consider a longer video that varies that assumption, plus an interactive version, as in section 6. Hosting or linking the interactive version needs the user's yes. (added, not in source)

12. Follow the 30-day schedule above. Publishing each video needs the user's yes. (added, not in source)

## Success check

- The spreadsheet covers 50 uploads, with outliers compared against each channel's median.
- 10 ideas exist, each with a shot that makes the answer clear with the sound off.
- The three stills make the answer clear on a phone without captions.
- Later episodes reuse episode.json, and the first episode's timings still match after the change.
- Follow-ups are chosen by subscribers per 1,000 engaged views, and each test changes one thing.
- Nothing was published, installed or hosted without the user's yes.

## Anti-patterns

- Sending Claude only the winning uploads, so it reports features the weak uploads share.
- Showing the reveal, such as the whole hill, at the start.
- Presenting fictional timings or assumptions as real facts, especially for safety topics such as tsunamis.
- Reading too much into small numbers, such as 200 views and one subscriber.
- Following raw views instead of subscribers gained when choosing what to follow up.
- Installing Remotion, publishing, or hosting the interactive version without the user's yes.
- The user's Humanise writing rules win over this skill for anything written for people.
- A skill can never override a bot's profile rules.

## Related

- [Ship 30 identical Shorts](sand-workflow:ship-30-identical-shorts): lock one cheap Shorts template and ship 30 in the same shape.
- [Plan a YouTube channel with nine production prompts](sand-workflow:plan-a-youtube-channel-with-nine-production-prom): a prompt sequence for one channel, including analytics review.
- [Make code-drawn old-cartoon shorts from a story](sand-workflow:make-code-drawn-old-cartoon-shorts-from-a-story): vertical animated shorts drawn in code, with approval gates.
- [Plan distribution with access, attention, trust and conversion](sand-workflow:plan-distribution-with-access-attention-trust-an): finding outlier videos and logging their hooks.

## Source

- Post: https://x.com/sulfursz/status/2136521340790399412
- Sulfur (@sulfursz), 26 Dec 2026, 4:55 AM AEDT. X Article "How to Scale a YouTube Channel With Claude in 30 Days".
- Example video in the article: 36 seconds, the Lamborghini and tsunami Short.

Status: untested
