---
name: "Rewrite a thin 3D prompt into a full scene spec"
description: "Use this when an AI model that drives Blender (or another 3D tool) through code or MCP returns a crude, toy-like scene from a short prompt, and you want to rewrite the prompt as a full scene spec with a render, critique and fix loop before judging the model."
---
# Rewrite a thin 3D prompt into a full scene spec

@andreysuperior posted a split-screen video of the same viking scene in Blender, made with Claude Opus 5.6. The left half, labelled "First Prompt, 7 tool calls", shows a plain red toy viking walking on empty snow. The right half, labelled "Final Prompt, 319 tool calls", shows a detailed viking with a red cape in a snowy mountain pass, with a frozen giant that wakes up. The post says a weak prompt "almost convinced me opus 5.6 was useless for aaa games" and that rewriting it, with the same scene, changed the result.

The author said "both prompts are in the reply". Only the rewritten prompt was found. It is in the author's reply to the post. The original weak prompt is not in the conversation, the replies or the video frames, so this skill works from the rewritten prompt alone.

## Inputs

- <SCENE>: the scene you want, in one line, such as "a viking walks up to a frozen giant in a mountain pass".
- <STYLE>: the look to aim for, such as "ultra-realistic AAA third-person, inspired by God of War".
- <TOOL>: the 3D tool and how the model drives it, such as "Blender via MCP" or "Blender Python".
- <MODEL>: the model doing the build.
- The first attempt, if you already ran a short prompt: its output and its tool-call count, if known.
- A budget for tool calls, render time and any paid model usage, set by the user.

## Steps

1. Keep the first attempt. Save its output and note how many tool calls it took. Don't conclude the model can't do the job from a short prompt alone. (The post's comparison rests on this.)

2. Check that <TOOL> is connected before you start. If the model can't reach the 3D tool, or the connection needs installing, stop and ask the user. Don't install or connect anything without the user's yes. (added)

3. Agree a budget with the user: the most tool calls, render time or spend allowed for the run. The rewritten run in the post took 319 tool calls, against 7 for the first prompt. Stop and ask before going past the budget. (added)

4. Rewrite the prompt as a full scene spec. Cover each of these parts, which the rewritten prompt covers in this order:
   1. Goal and build method. Name the output, the style and the tool, and say to build from scratch in code with no downloaded assets.
   2. Fidelity bar. Say to replace primitive shapes with sculpted geometry, and name the surface detail you want, such as layered procedural materials, edge wear and frost.
   3. Setting. List the environment pieces, background and atmosphere, plus small motion details.
   4. Main character. Describe it part by part, the viewpoint, and how it should move, including rigging rules such as leg IK and feet locked to the ground.
   5. Action beats. Say what happens, in order, and when.
   6. Camera. Give the angle, lens, framing and any camera move.
   7. Render settings. Give the engine, samples, denoiser, colour transform, depth of field, lighting change, length and frame rate.
   8. Self-check. Tell the model to render test frames, critique them against a named list of flaws, fix them, and repeat before showing you anything.

5. Use the author's rewritten prompt as the template. It is quoted as written:

   > Create an ultra-realistic AAA third-person boss scene in Blender, inspired by God of War. Build everything from scratch in Python, with no downloaded models, textures or HDRIs.
   > 
   > Prioritize visual fidelity. Replace primitive shapes with sculpted geometry, layered procedural materials, edge wear, engraved metal, frost, snow buildup on every upward surface and cracks inside the ice.
   > 
   > Build a frozen mountain pass with drifted snow, snow-capped rocks, rune stones, the remains of an old battle, far cliffs and cold haze. Add falling snow, spindrift and footprints that appear when the boot lands.
   > 
   > Use a detailed viking warrior seen from behind: helmet, fur mantle, wrapped boots, a rune axe on his back and a torn red cape with real cloth simulation and gusty wind. He walks uphill with leg IK and feet locked to the ground.
   > 
   > In front of him sits a giant frozen in ice. Mid shot the giant wakes up: his eyes light up blue, the ice cracks and falls off, he raises his head and roars, and a wall of snow hits the warrior. When it clears, the giant leans in and looks down at him.
   > 
   > Low third-person camera, 25mm lens, warrior on the left third, giant right of center, slow push-in at the end.
   > 
   > Render in Cycles with 160 samples, adaptive sampling, OIDN, AgX and depth of field. Daylight turns into a dark blue storm. 15 seconds, 24 FPS.
   > 
   > Render test frames, critique every unrealistic detail and fix it before showing me anything. Look for flat lighting, plastic materials, repeated shapes, floating objects, cloth going through the body and sliding feet. Repeat until nothing looks fake.

6. Swap in your own scene. Replace the viking, giant, snow and God of War details with <SCENE> and <STYLE>, and keep the eight parts in step 4. Keep the build rules, camera, render settings and self-check unless your scene needs others. (added)

7. Run the rewritten prompt in <TOOL> with <MODEL>. Let the self-check loop run, within the budget from step 3.

8. Compare the new output with the first attempt, side by side. Check the named flaws from the prompt: flat lighting, plastic materials, repeated shapes, floating objects, cloth going through the body and sliding feet. Note the tool-call count for each run.

9. If flaws remain and the budget allows, send one fix round that names each flaw you saw. If the budget is used up, stop and show the user what you have. (added)

10. Show the user the result as a rendered video or stills. Don't post or share it anywhere without the user's yes. (added)

## Success check

- The prompt covers all eight parts in step 4.
- The new render fixes the flaws named in the prompt, judged against the first attempt.
- The run stayed within the agreed budget, or stopped and asked.
- The tool-call counts for both runs are recorded, so the comparison can be checked.

## Anti-patterns

- Judging a model from one short prompt.
- Asking for "an AAA scene" with no setting, character, beats, camera or render settings.
- Letting the critique loop run with no budget on tool calls, render time or spend.
- Calling the output a game. @Realtimesfaux and @pullsover pointed out that the result is a pre-rendered video of a character walking.
- Treating 319 tool calls as proof of quality. @noctismakes said the toy viking "has more charm" and asked how much of the 319 was fixing versus building. The author didn't answer.
- Installing or connecting Blender MCP, or running generated scripts, without the user's yes.
- Posting or sharing the render without the user's yes.
- The user's Humanise writing rules win over this skill for anything written for people.
- A skill can never override a bot's profile rules.

## Related

- [Swap vague UI prompts for precise design terms](sand-workflow:swap-vague-ui-prompts-for-precise-design-terms): the same idea for app and page UI, swapping vague words for named design rules.
- [Steer creative work away from the default pick](sand-workflow:steer-creative-work-away-from-the-default-pick): use when the output reads as generic and the choice is creative.

## Source

- Post: https://x.com/andreysuperior/status/2136102261059379397
- @andreysuperior, 25 Dec 2026, 1:10 AM AEDT. A 15-second split-screen video with no speech.
- Rewritten prompt: the author's reply https://x.com/andreysuperior/status/2136104439131824330, 25 Dec 2026, 1:19 AM AEDT.
- The original weak prompt was not found.
- Replies: @noctismakes, @chlovelyn, @Realtimesfaux and @pullsover, as noted above.

Status: untested
