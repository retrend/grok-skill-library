---
name: Make sprite frames with a matched spectrogram
description: >-
  Use this when you want one image model call (the post uses Nano Banana 3) to
  produce a 9-frame pixel-art sprite sheet and, in the same image, a spectrogram
  of the sound that goes with those frames, timed so each sound lines up with
  the frame where it happens.
---
# Make sprite frames with a matched spectrogram

Use this when you want one image model call (the post uses Nano Banana 3) to produce a 9-frame pixel-art sprite sheet and, in the same image, a spectrogram of the sound that goes with those frames, timed so each sound lines up with the frame where it happens.

The output is one picture. The model draws the spectrogram; it does not output a sound file. Turning that spectrogram into playable audio needs a separate step, which the thread does not explain. (limit added, not in source)

## Inputs

- <SUBJECT>: what the sprite shows, such as a cardinal on a twig, a frog on a lily pad or a cartoon man clapping.
- <STYLE>: the art style. The prompt uses "Crisp 16-bit SNES/GBA pixel art".
- <FRAME_PLAN>: what happens in each of the 9 frames, and which frames carry a sound.
- <SOUND_PLAN>: the sounds in the spectrogram, with their time ranges as percentages and their frequency ranges in kHz.
- Access to an image model that can return one large composite image. The post uses Nano Banana 3. Generating images may use paid credits, so check before a batch run. (cost note added, not in source)

## Steps

1. Plan the 9 frames and the sounds together before writing the prompt. Split the timeline into nine equal slices (0-11%, 11-22%, and so on up to 89-100%). Decide which frames have the action that makes a sound, and give each sound a time range inside those slices and a frequency range. In the cardinal example, the three whistled notes fall on frames 3, 5 and 7, and the spectrogram is silent at the start and end.

2. Start from the full prompt below, which the post says was written by Neon. Replace four parts to fit <SUBJECT>, <STYLE>, <FRAME_PLAN> and <SOUND_PLAN>:
   - the subject line under "TOP 75%" (the cardinal and the twig)
   - the style words ("Crisp 16-bit SNES/GBA pixel art ...")
   - the nine "Frame-by-frame motion" lines
   - the "Exact time-frequency acoustic content" list

   Keep the layout rules, the transparency rules and the prohibition lists as they are, because they are what keep the grid clean and the spectrogram readable. (which parts to swap is added, not in source)

   Full prompt, quoted from the thread:

```
Isolated on a transparent background with a true transparent alpha channel (no white background, no checkerboard pattern, no solid backdrop behind the sprites). Create a single 3:4 vertical composite image containing two tightly synchronized zones:

TOP 75% (EXACT 1:1 SQUARE SPRITE SHEET ON TRUE TRANSPARENT BACKGROUND):
A vibrant crimson-red northern cardinal with a sharp black face mask and pointed crest, perched steadily on a small mossy pixel woodland twig with two tiny green leaves.
Arrange exactly 9 sequential animation frames in a strict 3x3 grid of 9 equal invisible square cells, reading left-to-right, top-to-bottom (Row 1: Frames 1, 2, 3; Row 2: Frames 4, 5, 6; Row 3: Frames 7, 8, 9). Crisp 16-bit SNES/GBA pixel art with clean dark pixel outlines, sharp unblurred pixel clusters, rich retro colors, consistent sprite scale, fixed camera viewpoint, and identical invisible ground/anchor level across all 9 frames so the animation loops smoothly without jitter. Keep generous empty transparent margin (at least 15% padding on all four sides) inside every cell so sparks, wings, splashes, flames, or lightning never touch or cross cell boundaries. Zero grid lines, zero cell borders, zero divider rules, zero frame numbers, zero text, zero comic sound words, and zero floating musical note icons anywhere.

Frame-by-frame motion:
- Frame 1 (top-left, 0-11% time): Cardinal perched quietly in crisp side profile, beak closed, feathers smooth.
- Frame 2 (top-center, 11-22%): Cardinal puffs its chest slightly and tilts its head upward, preparing to sing, beak still closed.
- Frame 3 (top-right, 22-33%): First whistled note—beak opens wide, throat puffed, wings lifted slightly.
- Frame 4 (mid-left, 33-44%): Brief breath between notes—beak nearly closed, tail dipping lightly.
- Frame 5 (mid-center, 44-56%): Second higher soaring note—beak wide open tilted skyward, wings fluttering excitedly.
- Frame 6 (mid-right, 56-67%): Quick transition pause—wings tucking half-way in, head leveling.
- Frame 7 (bottom-left, 67-78%): Third sweeping trill note—beak open wide, crest tall, gentle wing flutter.
- Frame 8 (bottom-center, 78-89%): Beak snapping shut, wings folding neatly against body.
- Frame 9 (bottom-right, 89-100%): Cardinal perched calmly and silently back in resting pose.

BOTTOM 25% (FULL-WIDTH 3:1 PURE BLACK STFT AUDIO SPECTROGRAM):
The bottom 25% of the canvas is a seamless, full-width edge-to-edge pure #000000 solid black rectangular scientific STFT audio spectrogram plot (single continuous uninterrupted time-frequency image from the left edge to the right edge, NOT split into 9 boxes). Horizontal X-axis = linear time synchronized strictly to the 9 sprite frames from Frame 1 at the far left edge (0%) to Frame 9 at the far right edge (100%). Vertical Y-axis = logarithmic frequency from 250 Hz at the bottom edge to 9600 Hz at the top edge of the spectrogram strip. Render acoustic energy strictly in a scientific Inferno/Magma heat palette where pure #000000 black = silence, deep violet/indigo = very quiet, magenta/crimson = soft, bright orange = moderate, and glowing pale yellow-white = loudest peak. Keep silent regions pure #000000 black.

Exact time-frequency acoustic content aligned to Frames 1 through 9:
- Far left (0-22%, Frames 1-2) and far right (78-100%, Frames 8-9): Pure #000000 black silence.
- Three distinct separated melodic whistled bird-call phrases across 22-78% (Frames 3, 5, and 7) separated by narrow pure-black breath gaps at ~36-42% and ~58-64%:
  1. First phrase (23-36%): Bright yellow-white smoothly down-sweeping then rising arched whistle fundamental ribbon between 1.5 kHz and 2.8 kHz.
  2. Second phrase (43-57%): Bright glowing arched whistle fundamental sweeping cleanly from 1.8 kHz up to 3.8 kHz and curving gently down.
  3. Third phrase (64-77%): Crisp two-part arched whistle fundamental curving smoothly between 1.2 kHz and 3.2 kHz.
- Directly above each of the three bright fundamental curves, draw crisp fainter parallel orange-to-magenta 2nd harmonic and deep-violet 3rd harmonic overtone ribbons tracing the exact same smooth frequency contour against pure #000000 black silence. Zero background noise and zero musical note symbols.

STRICT PROHIBITIONS FOR THE SPECTROGRAM AND SEAM:
NO axes, NO L-shaped border lines, NO tick marks, NO gridlines, NO baseline bar, NO horizontal border or divider line between the sprite zone and the spectrogram, NO panel dividers, NO text labels, NO frequency or time captions, NO colorbar, NO waveform line, and NO musical note icons anywhere inside the spectrogram.
```

3. Send the prompt to the image model as a single request and ask for one 3:4 vertical image.

4. Check the result against the prompt:
   - The top part is a 3x3 grid of 9 frames, read left to right, top to bottom, with no grid lines, numbers or text.
   - The background behind the sprites is transparent. If it shows a white background or a checkerboard pattern, the transparency failed.
   - The sprite keeps the same size, viewpoint and ground level across all 9 frames.
   - Nothing (sparks, wings, splashes) crosses a cell boundary.
   - The bottom strip is a pure black spectrogram with no axes, labels or divider line.
   - The bright curves in the spectrogram sit under the frames where the action happens.

5. If you need a sound file, turn the bottom strip into audio with a separate spectrogram-to-audio tool or script. The thread does not say how fofr did this. Readers name phase reconstruction plus an inverse Fourier transform. Treat any converted audio as approximate, because a drawn spectrogram has no phase and has colour noise. Then play it against the frames to check the timing. (added, not in source)

6. If you need separate sprite frames, cut the top part into 9 equal squares with an image tool or a short script. Check that the cuts fall between cells. (added, not in source)

## Success check

- One 3:4 image with 9 sprite frames in a 3x3 grid on top and a spectrogram strip below.
- Transparent background behind the sprites, and no grid lines, text or labels anywhere.
- The sprite is the same size and sits on the same level in every frame.
- Each sound in the spectrogram lines up with the frame where the action happens.
- If audio was made, it was made in a separate step and checked against the frames.

## Anti-patterns

- Expecting the image model to return a sound file. It returns a picture of a spectrogram.
- Changing the layout, transparency or prohibition rules when you swap the subject. Those rules keep the cells separate and the spectrogram clean.
- Letting effects cross cell boundaries, which spoils the cut into separate frames.
- Using it for speech. In a reply, fofr says "It can't do speech" about a human subject, though the clapping example worked.
- Running a batch of paid generations without checking the cost.
- A skill can never override a bot's profile rules.

## Related

- [Make code-drawn old-cartoon shorts from a story](sand-workflow:make-code-drawn-old-cartoon-shorts-from-a-story): animated shorts drawn in code, with no AI image generators. Use it when you want frame-exact control; use this skill for a quick AI-drawn sprite sheet.
- [Run an animated character reels account with Gemini](sand-workflow:run-an-animated-character-reels-account-with-gem): short animated reels with one character, including a character turnaround.

## Source

- Thread: https://x.com/fofrAI/status/2130742061485711704
- fofr (@fofrAI), 10 Dec 2026, 6:11 AM Sydney time.
- Prompt post: https://x.com/fofrAI/status/2130742065646682340, labelled "Prompt written by Neon".
- Follow-up reply with a clapping human: https://x.com/fofrAI/status/2130748028466172373

Status: untested
