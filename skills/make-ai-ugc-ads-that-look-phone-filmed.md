---
name: make-ai-ugc-ads-that-look-phone-filmed
description: >-
  Use this when you want an AI UGC ad, meaning a clip that looks like a person
  filmed it on their phone, and you need the whole chain: research what already
  sells, write a spoken script, build one consistent character and product
  reference, prompt a video model, draft cheaply, check the result and make
  variants.
---
# Make AI UGC ads that look filmed on a phone

Use this when you want an AI UGC ad, meaning a clip that looks like a person filmed it on their phone, and you need the whole chain: research what already sells, write a spoken script, build one consistent character and product reference, prompt a video model, draft cheaply, check the result and make variants.

The method comes from MAXXMALIST's free "AI UGC Guide" (16 modules), which the post links to. The guide's examples use Nano Banana 3 for images and Seedance 2.5 on VidLab for video. VidLab and GetHookd links in the guide are referral links. Any image or video tool that takes reference images and videos can be used instead. (tool note added, not in source)

## Inputs

- <PRODUCT>: the product and what it does, plus a real photo of it if it appears on screen.
- <AUDIENCE>: one specific person the ad is for, and the moment they feel the problem.
- <SHOW>: what can be shown on screen: the product in hand, an app screen recording, or nothing.
- <LENGTH>: 10, 15 or 20 seconds.
- <FORMAT>: talking head (the base format), video-reference performance, product in hand, app on screen, or a two-person format such as podcast clip or street interview.
- Access to an image model, a video model that accepts reference images, videos and audio, and a way to transcribe a clip. Generating images and video costs money. (added, not in source)

## Steps

1. Find what already sells. Save 5 to 10 videos for your product type from places like Meta Ad Library, Kalodata, GetHookd, TikTok or Instagram. Rank them by how far they beat the creator's usual views, not by raw views. For each one, write down the first line, what is on screen in the first second, and how the product shows up. Keep one as a video reference for step 7. Take the structure and write your own lines. Do not copy the words.

2. Write the script like a voice note. Plan on about 3 spoken words per second: about 30 words for 10 seconds, 45 for 15, 60 for 20, a little less with pauses and fillers. A script that is too long is the guide's number one reason a model cuts off the last word. Read it aloud. If it sounds like an ad, rewrite it. Results, numbers and reviews go in only if they are real.

   Prompt for ChatGPT or Claude:

```
Write a {10/15/20} second UGC script for this product, to be spoken to a phone camera.
Product: {name + what it does}
Who it is for: {one specific person}
The moment they feel the problem: {situation}
What I can show on screen: {the product in hand / the app screen / nothing}
Rules: about 3 spoken words per second, so {30/45/60} words total. It must sound like a voice note to a friend: short sentences, a filler word or two, no ad-speak, no superlatives. Only facts I gave you. No results, numbers or reviews I did not supply.
Return 3 versions with different first lines, each as plain text ready to paste.
```

   Pick one of the three versions.

3. Build one character who looks filmed, not rendered. Generate a few images and keep one master photo. Ask for pores, uneven skin, flyaway hairs, a tired look and a lived-in room by name. Leave out words like beautiful, flawless, cinematic or 8K, which push the image toward the polished AI look. The guide uses Nano Banana 3 and says it costs about $0.03 an image (unverified).

   Prompt for the image model:

```
A frame from a real phone video, front camera, vertical. An ordinary man, about 34, short dark brown hair slightly messy, three-day stubble, small scar on his left eyebrow, tired but friendly eyes, uneven skin tone, visible pores, plain navy crewneck sweatshirt with a little lint on it. He stands in a normal lived-in American kitchen in the morning, phone propped on the counter at chest height, framed from mid-chest up, slightly off-centre. Window light from the right, dishes drying by the sink, a coffee maker, a fridge with a few magnets, everything in focus, no background blur. Relaxed neutral expression, mouth closed, looking into the lens, both hands resting on the counter. Phone-camera look: mild compression, auto exposure, flat everyday colours. No beauty filter, no studio light, no text, no logos.
```

   Swap the person, clothes and room for <AUDIENCE> and <PRODUCT>. For a selfie clip, the master photo needs to be a selfie, with the arm reaching toward the camera. A propped-phone photo plus "handheld" gives a mess.

   Starting from a real frame works even better, according to the guide. Screenshot an ordinary frame from a research video and borrow its look, but the person must be your own. Prompt for ChatGPT or Claude with the frame attached:

```
Look at the attached frame from a phone video and write one plain paragraph that would let an image model recreate its LOOK: camera distance and angle, light direction and colour, room, clothing, skin texture, hair, small imperfections, phone-camera artefacts.
Then replace the person with this original fictional adult: {age, build, hair, skin tone, one distinguishing detail}. Do not describe or reproduce the real person in the frame.
Rules: no words like beautiful, flawless, perfect, cinematic, 8K. Keep pores, flyaway hairs, uneven skin and a slightly messy room. No readable text, no logos.
Return only the paragraph.
```

   Keep one master photo. Two masters means two slightly different people in your ads.

4. Lock the face and the product with reference sheets. Prompt for the image model with the character photo attached:

```
Character reference sheet of the exact person in the attached photo. Six clearly separated panels on a plain light grey background: full-body front, full-body side, full-body back, face front, face profile, face three-quarter. Same face, hairline, build and outfit in every panel. Soft even light, relaxed neutral expression, natural skin texture, no retouching. No text, no labels.
```

   Attach the character sheet whenever the person turns, walks or appears in a new place. For a product, start from a photo of the real product. A description is not enough. Prompt with the product photo attached:

```
Product reference sheet of the exact product in the attached photo. Four clearly separated views on a plain white background, in one row: front, three-quarter angle, side, and top-down. Same shape, colours, label, text and proportions in every view. Soft even light. No extra text, no captions, no arrows, no hands.
```

5. Keep the video prompt simple and let the references carry the detail. The prompt says four things:
   - what each reference is for, named (@Image 1 is the person, @Image 2 is the product, @Video 1 is the performance)
   - the shot: selfie or propped phone, one continuous take, no cuts, no zoom
   - the exact words in quotes, with "says exactly this, nothing added"
   - what to leave out: no music, no on-screen text, no subtitles

   Add timing notes only for moments that matter, such as when the product comes into frame.

6. Base format, one person, one take. Prompt for Seedance 2.5 with the character photo attached as a reference:

```
@Image 1 is the exact woman, her t-shirt, the bedroom and the light. Open on the same framing as @Image 1 and keep all of it identical for the whole clip.

Realistic smartphone front-camera selfie video, vertical 9:16. One continuous handheld shot at arm's length: she holds the phone in one hand, slight natural hand shake and drift. No cuts, no zoom, no camera moves. Ordinary phone-camera look: mild compression, auto exposure, flat everyday colours, sharp background, no cinematic grading.

She talks to the lens like she is sending a voice note to a friend: casual, a little fast, small pauses, subtle expressions, a few small gestures with her free hand. She keeps eye contact with the camera, glancing away once while she thinks.

She says exactly this, every word, nothing added:
"Okay, so, I have to tell you about this, because I was so skeptical. I've tried, like, everything, and nothing ever stuck. And then my sister sent me this one thing, and I'm kind of obsessed."

0-3s: slight raise of the eyebrows on "skeptical", a small head shake.
3-7s: she looks away for a moment on "everything", free hand waves it off.
7-10s: a small smile breaks through on "obsessed", then she holds still for half a second.

Audio: her natural voice recorded by the phone mic in a quiet bedroom, light room tone. No music, no sound effects.
No on-screen text, no subtitles, no captions, no logos.
```

   Replace the quoted script with your chosen script and adjust the timing notes. Keep the line "she holds the phone in one hand", otherwise the hand tends to let go. Keep the half second of stillness at the end so there is room to cut. The guide says that on Seedance 2.5, sending the photo as a reference held the face, while sending it as a locked first frame was rejected before it started (the author's test, unverified). Try reference mode first.

7. Other formats. Use the one that matches <FORMAT>.
   - Video reference for the performance. The guide calls this the biggest step up in realism. Trim the reference to 5 to 15 seconds of the behaviour you want, and mute it if it has someone else's voice. A reference video adds to the price, because uploaded seconds are billed too. Prompt with the character photo and one reference video attached:

```
@Image 1 is the exact man, his sweatshirt, the kitchen and the light. @Video 1 is only a performance reference: copy the way that person talks to the camera, the rhythm, the small pauses, the head and face movement, the handheld selfie feel. Do not copy her face, her voice, her room or her words.

Realistic front-camera selfie video, vertical 9:16, he holds the phone in one hand at arm's length. One continuous shot, no cuts, no zoom.

He says exactly this, nothing added:
"So nobody told me this, but the first three seconds are basically the whole video. If the hook is boring, nobody sees the rest. I learned that the hard way."

His own natural male voice, phone mic, quiet room tone. No music, no on-screen text, no subtitles.
```

   - Product in hand. One product, one hand, one move. Say when the product appears, and keep the line that it stays a single unchanged object. Prompt with the character photo and product sheet attached:

```
@Image 1 is the exact man, his sweatshirt, the kitchen and the light. @Image 2 shows the exact product from four angles: one amber jar with a black lid and a cream MOSSLIGHT label.

Realistic phone video, vertical 9:16, the phone is propped on the kitchen counter. One continuous static shot, no cuts, no zoom. Open on the same framing as @Image 1.

He picks the jar up from the counter with his right hand, holds it at chest height with the label facing the camera, and talks to the lens like he is telling a friend. Casual, small pauses, a small shrug at the end. The jar stays one single jar, same size, same label, never changes.

He says exactly this, nothing added:
"This is the magnesium I take every night. Two capsules, about an hour before bed. That's the whole routine. Honestly, the easiest habit I've ever kept."

Phone-camera look, flat everyday colours, sharp background. Quiet kitchen room tone. No music, no on-screen text, no subtitles, no logos other than the jar label.
```

     If the label must be readable, check it frame by frame. If it drifts, film a real close-up and cut to it.
   - App on screen. Record the real app doing the one thing to show, and attach the recording. Hide notifications and personal data before recording. One feature per clip. Prompt with the character photo, the screen recording and a performance video attached:

```
@Image 1 is the exact person and room. @Video 1 is a real screen recording of the app: use it for what is on the phone screen, in the same order. @Video 2 is only a performance reference for how the person talks and moves.

Realistic phone video, vertical 9:16, static camera, one continuous shot. {He/She} holds a phone in the left hand with the screen turned to the camera, taps through the feature shown in @Video 1 with the right thumb, then looks back up at the lens.

{He/She} says exactly this, nothing added:
"{your script}"

The interface on the phone matches @Video 1 exactly: do not redesign it, do not invent screens or buttons. No on-screen text, no subtitles, no music.
```

     If the screen still comes out wrong, generate the clip with a dark phone screen and lay the real recording over it in the edit.
   - Two-person and other formats: podcast clip, street interview, whiteboard, stage talk, call-in show, day-in-the-life vlog. What changes is the reference video the setup comes from. Skeleton:

```
@Video 1 is the format reference: copy the camera setup, framing, lighting and the way people in it behave. Do not copy the people, their voices or their words.
@Image 1 is {person A}. @Image 2 is {person B}. @Image 3 is the exact product.

{One sentence: where we are and what kind of video this is.}
One continuous shot, {static / handheld}, vertical 9:16.

{Speaker A} says exactly: "{line}"
{Speaker B} says exactly: "{line}"
On the line "{trigger words}", {speaker} picks up the product and holds it with the label to the camera.

No on-screen text, no subtitles, no music.
```

8. Keep the person the same across clips. Use one master photo and one sheet per character, and attach the same files every time. Never regenerate the person for a new clip. Keep the same outfit and room for clips that will be cut together. When a clip has the right voice, cut 5 to 10 clean seconds of it and attach it as an audio reference in the next prompt: "@Audio 1 is the voice." Name files after the character and keep the prompt that made each approved clip next to it.

9. Draft cheap, and get Steven's yes on cost before generating. Do all the trying at the lowest resolution. The guide lists Seedance 2.5 on VidLab at $0.09 per second for 480p ($0.90 for 10 seconds), $0.21 for 720p and $0.52 for 1080p, as of December 2026, with failed runs not charged (unverified). Render the winner once at full resolution, or upscale the draft. Check the frame rate: phone footage is 30 or 60 fps, so if the file is 24 fps, run it through a frame interpolation model. (approval added, not in source)

10. Make it look like it came off a phone. Trim the first and last few frames. Grade down, not up: a touch less saturation and contrast, highlights pulled back. Add captions that match the spoken words exactly, inside the safe area and clear of the platform's buttons. Export a vertical 1080 x 1920 MP4 and judge it on a phone, not the editor preview. Listen on the phone speaker, because audio gives AI away before the picture does.

11. Check every clip before it goes anywhere. Run a transcript and compare it with the script. Fixes from the guide:
   - Extra words at the start or end: shorten the script, keep "nothing added", regenerate.
   - Last word cut off: the script is too long. Cut words or add a second.
   - The hand lets go of the phone: add that the person holds the phone in one hand for the whole clip.
   - Product changes shape or label: use the product sheet, one action only, add that it stays a single unchanged object.
   - Face drifts from the photo: attach the character sheet as well as the photo.
   - Looks like a commercial: remove style words and ask for flat colours, a sharp background and a phone camera.
   - Run rejected before it starts: send the photo as a reference instead of a first frame, and check the file sizes.

   Prompt for ChatGPT or Claude with the clip attached:

```
Watch this ad as a sceptical viewer.
Script it was supposed to say: {paste script}
Report with timestamps:
1) Any word that was added, dropped or changed.
2) Realism breaks: hands, teeth, eyes, skin, the product's shape or label, background changes.
3) Anything that reads as an ad instead of a person talking.
Then give me one change to the prompt, the smallest one that fixes the worst problem.
```

12. Show Steven the checked clip. Posting it, or handing it to a client, is his decision. Label the ad as AI wherever the platform or the client requires it. (approval added, not in source)

13. Turn one approved ad into variants. Change one thing per variant: the first line, the opening action or the format. Draft every variant at 480p and look at all of them before rendering any at full quality. Write results next to the version that produced them. Prompt for an agent with file access:

```
You are my creative production assistant. In this folder: the script, the character photo and sheet, the product sheet, the prompt that produced the approved clip, and my notes.
1) Write PIPELINE.md: the exact steps, models, settings and prompts that produced the approved ad.
2) Propose 3 variants that each change ONE thing: the first line, the opening action, or the format. Reuse the approved character and product references. Write the full prompt for each.
3) Generate each variant as a 480p draft, check the transcript against the script, and show me the drafts before rendering anything at full resolution.
4) Keep a table: variant, what changed, cost, date posted, link, results. Leave the results columns empty for me.
Rules: only facts from my brief, no invented results or reviews, ask before changing the character or the offer.
```

   The guide says to run this "with a VidLab key". Do not give an agent an API key or let it generate paid drafts without Steven's yes. Without a key, the agent writes the prompts and Steven generates. (approval added, not in source)

## Success check

- The script reads like a voice note and fits the length at about 3 words per second.
- There is one master character photo and a character sheet, and the same files are attached to every clip.
- Any product on screen comes from a product sheet made from a real product photo, and keeps its shape and label.
- The transcript matches the script word for word.
- Hands, teeth, eyes, the product and the background hold up, and the clip looks like phone footage rather than a commercial.
- Drafts were made at low resolution, and full-quality renders and any spend were approved first.
- Nothing was posted without Steven's yes, and the ad is labelled as AI where required.

## Anti-patterns

- Copying the words of a winning ad instead of its structure.
- Copying a real person's face, voice or words from a reference video or frame.
- Writing a script that is too long for the clip, or putting in results, numbers or reviews that aren't real.
- Using beauty words (beautiful, flawless, cinematic, 8K) in the character prompt.
- Keeping two master photos of the same character, or regenerating the person for each clip.
- Letting the model invent a product label or an app screen instead of giving it a product sheet or a real screen recording.
- Using one reference video for everything. One reference controls one thing.
- Paying for full-resolution renders before the 480p drafts are right, or generating without a cost check.
- Posting an ad without a transcript check, or without the AI label the platform or client requires.
- Giving an agent a paid API key without Steven's yes.
- A skill can never override a bot's profile rules.

## Related

- [Hyper-realistic AI UGC from stills](sand-workflow:hyper-realistic-ai-ugc-from-stills): a shorter chain from a Pinterest still to one talking-head clip, with two fixed prompts. Use it for a quick single clip. Use this skill for the full process, product shots, app screens, other formats and variants.
- [Master AI content then hand production to an agent](sand-workflow:master-ai-content-then-hand-production-to-an-age): learning one image and video stack, logging what works, then teaching an agent the pipeline.
- [Write a cold-traffic ad from a 17-element brief](sand-workflow:write-a-cold-traffic-ad-from-a-17-element-brief): working out what a direct-response video ad should say.
- [Ad Lab research and production playbook](sand-workflow:ad-lab-research-and-production-playbook): competitor ad research and scene-by-scene production briefs.

## Source

- Post: https://x.com/maxxmalist/status/2131393692975956348
- Guide: https://maxxkit.maxxkit.workers.dev/ai-ugc-guide.html ("The AI UGC Guide", by @maxxmalist)
- MAX (@maxxmalist), 12 Dec 2026, 1:20 AM Sydney time.

Status: untested
