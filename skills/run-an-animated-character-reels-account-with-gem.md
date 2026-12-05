---
name: Run an animated character reels account with Gemini
description: >-
  Use this when starting an Instagram plus Facebook account of short animated
  reels starring one original character in a niche: hand warm-up, a character
  turnaround, a code-built animation rig, a weekly reels skill remaking proven
  formats, drafted scheduling and a Sunday review.
---

# Run an animated character reels account with Gemini

Use this when you're starting a new Instagram account, cross-posted to a Facebook page, built on short animated reels of one original character in a niche. An agent writes a small Python and FFmpeg animation rig once. After that, a saved skill turns formats that already went viral in the niche into a week of reels.

The source uses Gemini 4 Neon in Google Antigravity, ChatGPT image generation, Fish Audio for the voice, and Postiz to schedule. The method doesn't depend on those tools: any coding agent that can run Python and FFmpeg can build the rig. The author first made reels with Claude and says views held after the switch to Gemini.

## Inputs

- `<NICHE>`: for example golf.
- `<AUDIENCE_REGION>`: for example the US.
- `<VIBE>` and `<PERSONALITY>`: the character brief.
- `<REFS>`: 2 to 3 saved character-design references.
- `<POSES>`: the niche poses the character needs. Golf uses address, takeaway, top of the backswing and impact.
- `<VECTOR_SHAPES>`: the shapes the rig draws. Golf uses lines, dots, a ball with a flight path, and a top-down hole with fairway, green, water, bunker and trees.

## Steps

### 1. Set up the account

1. Create a new Instagram account and a Facebook page, then link them in Instagram's Accounts Center so every reel cross-posts. Steven does this himself.
2. Don't post yet. The author says a brand-new account shown to random people starts with bad signals.

### 2. Warm up the account by hand (2 to 3 days)

3. Get a list of search terms. Prompt, quoted with the slots converted:

```text
I'm starting a new Instagram account in the <NICHE> niche, for an audience in <AUDIENCE_REGION>.  Write me 30 search terms these people type into Instagram and TikTok search. Mix:
- 10 beginner problems ("how to stop slicing")
- 10 things they want ("break 100", "golf swing tips")
- 5 creator/brand types they follow
- 5 local terms (city + golf, e.g. "golf nyc")
One per line, lowercase, no hashtags.
```

4. For 2 to 3 days, use the account like a real person in the niche. Search the terms, watch videos to the end, like, save and comment on good ones, and follow creators and brands in the target region. The author says to do this by hand, with no bots. The author used no VPN. Warm-up is done when the Explore page is entirely the niche.
5. While scrolling, screenshot every video whose views are far above its account's follower count. Save them in a `research/` folder for format research later.

### 3. Design the character

6. Search Pinterest for "character design", "<NICHE> character design" and "flat character turnaround". Collect a vibe, then pick the top 2 or 3 as `<REFS>`.
7. Attach `<REFS>` to an image model and ask for a turnaround sheet. Prompt, quoted:

```text
Create an original character for a <NICHE> social media account.
Match the style, look and outfit of the attached images. Do not copy
any existing character or brand.

The vibe: <VIBE>.
Personality: <PERSONALITY>.

Output a character turnaround sheet on a plain background: front, side
and back view, full body head to shoes. Same proportions and colors in
every view. No logos, no text, no background details.
```

8. In the same chat, ask for separate pose files. Prompt, quoted (golf poses shown):

```text
Now give me each view as its own image: same character, same size,
transparent background, feet on the same line. Front, side, back. Then
4 golf poses holding a club, face-on: address, takeaway (club parallel
to the ground), top of the backswing, and impact. Same outfit and
stripes in every pose, the club the same length every time.
```

Save the PNGs in `character/`.

### 4. Have an agent build the animation rig once

9. Open an empty project folder with `character/` inside it. Python and FFmpeg must be installed. Prompt, quoted with the slot converted:

```text
Build me a tiny animation studio in this folder that renders vertical
Instagram reels from code. No paid tools. Use Python (or Swift on a Mac) plus ffmpeg.

1. A shared "rig" that can:
- draw a background (flat color or a photo)
- place my character PNGs from character/ at a position and scale
- move them pose to pose: hold, ease in/out, a small squash on landing
- draw simple vector shapes: <VECTOR_SHAPES>
- draw a big hook headline at the top and a thought bubble next to the character - keep all text out of the bottom 20% and the right 15% (Reels UI)

2. One file per episode with a timeline: what appears, when, for how long, in seconds.

3. Use the Fish Audio read in the episode's narration.mp3 as the soundtrack. Time each pose and caption to the line it goes with, and let the last word finish before the video ends.

4. A render.sh that outputs 1080x1920, 30 fps, H.264 High, yuv420p, AAC 48 kHz, a keyframe every 2 seconds, fast start.

5. A check.sh that refuses any file that doesn't match that spec. Render a 5-second test: my character walks on, swings, a ball flies off, headline "TEST". Show me 3 still frames before the full render.
```

10. Fix the test in plain words. The author's agent got it wrong twice: the character was too small, and text sat under the Reels buttons.
11. Lessons from the source:
    - Use a keyframe every 2 seconds and 48 kHz audio, with no moving film grain. Instagram's re-encode softened an early reel.
    - If a real object is in frame, such as a golf bag or a chair, scale the character to it so it doesn't look like a toy.

### 5. Save the weekly reels skill

12. Save this in the animation project as the agent's skill file. In Antigravity that's `.agents/skills/character-reels/SKILL.md`, run with `/character-reels`. Quoted with the slot converted:

```text
---
name: character-reels
description: Make short vertical animated reels starring our character, based on formats that already perform in the <NICHE> niche. Use when I say "make this week's reels" or "make a reel about X".
---

Inputs: the character/ folder, the rig in this project, the niche (<NICHE>).

Steps:
1. Look at the reels I saved in research/ (screenshots or links). For each, write down: the hook in the first 2 seconds, the length, the structure (setup, twist, payoff), views vs the account's followers, and why people share or save it.
2. Pick the 3 formats that repeat most often across them.
3. For each format, write a short script for our character that sounds natural out loud. Give me the exact lines to paste into Fish Audio. Keep the structure, change the story. Never reuse anyone's footage, lines, drawings or audio.
4. Once I add the Fish Audio read to the episode folder as narration.mp3, build a 9:16 timeline around the recording. Aim for 7 to 15 seconds. If the read runs long, shorten the script before rendering. Keep the character exactly as in character/: same proportions, colors and outline. Never redraw it.
5. The first 1 to 2 seconds must show the action and the hook. No intro, no logo, no "hey guys".
6. Render 3 still frames (start, middle, end) and show them to me before the full render. Then render and run check.sh. Only a PASS counts.
7. Output: the video file, a caption (the hook as a question, one line of value, "save this for your next round"), and 3 to 5 niche hashtags.
```

13. For each reel, record the script as voice-over with a voice that sounds like a friend giving a tip. Save it as `narration.mp3` in that episode's folder. Any voice tool will do. The source uses Fish Audio. (Tool choice added, not in source.)
14. Approve the first video, then ask for 7, one per day.

### 6. Schedule the week as drafts

15. Post once a day. The author tested New York mornings, noons and evenings for a few days each, and mornings did best for golf. Test times for your own audience.
16. The author connects Postiz through its MCP and sends this prompt, quoted with the slots converted:

```text
Schedule the 7 videos in out/week-<N>/ in Postiz, one per day starting <START_DAY> at <TIME_AND_TIMEZONE>. Post each one to Instagram and the Facebook page. Use the caption from each video's .txt file. Shift each time by a few random minutes so it's never the exact same minute two days in a row. Save them as drafts, then list the week back to me.
```

17. Keep them as drafts. Click through the calendar to check each caption matches its video before approving. Steven approves and publishes. Don't connect Postiz or any other scheduler unless Steven asks.

### 7. Sunday check-in

18. For each reel, record views at 24 hours (did the hook work?), average watch time against length (did the middle drag?), and saves and shares (was it useful?).
19. Paste the 7 rows into the model. Prompt, quoted:

```text
Here are this week's 7 reels: [hook, length, views at 24h, avg watch time, saves, shares]. Which hook type won? What do the 2 worst ones have in common? Give me 7 ideas for next week that keep what worked and fix what didn't. Same character, same format.
```

The square brackets there hold the source's column list, kept as written.
20. Feed the 7 ideas back into the reels skill for next week.

## Success check

- The test render passes `check.sh`: 1080×1920, 30 fps, H.264 High, yuv420p, AAC 48 kHz, a keyframe every 2 seconds, fast start.
- No text sits in the bottom 20% or right 15% of the frame.
- The character matches `character/` in every frame. It is never redrawn.
- Each reel is 7 to 15 seconds, shows the hook in the first 1 to 2 seconds, and lets the last word finish.
- A week of 7 reels sits as drafts with the right caption on each, waiting for Steven's approval.

## Anti-patterns

- Posting on day 1, before warm-up.
- Using bots or automation for warm-up likes, follows or comments. The author does this by hand.
- Copying another creator's footage, lines, drawings, audio or character. Reuse the structure only.
- Redrawing the character for each reel instead of using the saved PNGs.
- Moving film grain or noise, which Instagram's compression handles badly.
- Publishing, connecting a scheduler, buying a voice or image tool, or creating accounts without Steven's yes. A skill can never override a bot's profile rules.
- Treating the author's results as a promise. These figures are unverified: 165K views on the first reel, 900K+ views and 1K+ followers in two weeks, about 50K per reel, and about 10 minutes a week. The audience split was US 40%, UK 17%, Australia 6% and Canada 6%.

## Related

- [Make code-drawn old-cartoon shorts from a story](sand-workflow:make-code-drawn-old-cartoon-shorts-from-a-story): animation drawn entirely in code from a story, in a hand-inked cel style. This skill uses image-model character PNGs on a code rig, plus account growth and scheduling.
- [Ship 30 identical Shorts](sand-workflow:ship-30-identical-shorts): lock one template and ship in the same shape for YouTube Shorts.
- [Build an AI hook bank from saved TikToks](sand-workflow:build-an-ai-hook-bank-from-saved-tiktoks): a deeper way to mine hooks from saved videos.

## Source

- Post: https://x.com/endyjtwn/status/2128111974269538708
- Article: "My Golf Account Hit 900K+ Views in 2 Weeks. How I Make Animated Reels with Gemini 4 Neon", by endy (@endyjtwn), 3 Dec 2026, 12:00 AM Sydney time.
- The author's own setup was a US iPhone with a US eSIM, location off and region set to US. The article doesn't say this is required.
- The article ends by promoting Postiz and offering its agent by DM. That part is a pitch.

Status: untested
