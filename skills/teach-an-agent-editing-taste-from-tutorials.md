---
name: "teach-an-agent-editing-taste-from-tutorials"
description: "Use this when an AI-made video has shots that each look good but no flow across cuts, and you want an agent that can watch video to study editing tutorials on pacing, motion, sound design and launch structure, then save those editing choices as one reusable skill for the next project."
---
# Teach an agent editing taste from tutorials

The method is from beegnyc (@beegnyc), Head of Growth at gethookd.ai. They edited a launch video for @gethookdai in Astra 6.3 "without touching a timeline", found each shot looked great but the full video had no flow, and had the model study editing tutorials and save the decisions as a skill. The prompt and 22 links are in the author's replies. The author says it took around 50 prompts and pass-by-pass fixes with notes, and that they have not shared their full system. Steps marked "(added, not in source)" are added here.

## Inputs

- `<AGENT>`: an agent that can watch video with sound. The author used Astra 6.3, which they say has native video watching and audio understanding.
- `<LINKS>`: editing tutorial links. The author's 22 are listed below; the user can swap in others.
- `<PROJECT>`: the video the skill will be used on next.

## Steps

1. **Collect the links** in groups: pacing and story, motion and visual focus, sound design, launch scripts and breakdowns.
2. **Paste the prompt with the links** into the agent:

   > go through these links. watch with sound on. flag any link you can't open and keep going.
   >
   > for each link, study the editor's choice. what breaks if you remove it? note why it works, when to skip it, and how you would spot the same problem in a different edit.
   >
   > compare both sides of each cut. ask what pulls you into the next shot, like matching motion or letting sound lead.
   >
   > save those choices as one reusable editing skill for my next project.

3. **Pacing and story: when do you cut, pause, or let a beat land?**
   1. Compressing an action. The Power of Simple Editing / Andrew. Skip repeated steps and keep the same object in view as you switch angles. https://www.youtube.com/watch?v=pdLEHfkwgV8&t=43s
   2. Cutting on the beat. Five Editing Secrets for Storytelling / Tim Runia. Cut in early so the action hits the beat. https://www.youtube.com/watch?v=dhpazqW_OaU&t=529s
   3. How to land a joke. How to Edit Like a God / Sleepy Charlie. Set a steady pace, then let someone break it for the punchline. https://www.youtube.com/watch?v=D6N_0QChktI&t=137s
   4. When to leave a pause. How I Know When to Cut / Tommy DeWitt. Cut the pause, then put it back if the line changes meaning. https://www.youtube.com/watch?v=o1kDjW1xXSQ&t=520s
   5. Setting up the next feature. How to Make Launch Videos / Y Combinator. Let the first feature create a need for the next. Play a song too loud, then turn it down by voice. https://www.youtube.com/watch?v=v12aSIZIXUs&t=2001s
4. **Motion and visual focus: what keeps the eye locked in from one shot to the next?**
   6. When to move the camera. Why Your Video Transitions Fail / Herman Huang. Play a sound cue to trigger a look before the camera pans. https://www.youtube.com/watch?v=FZS0olGLPIw&t=65s
   7. Match cuts. The Perfect Match Cut Transition / Karl Shakur. Line up the main shape in the same spot across fast cuts. https://www.youtube.com/watch?v=CWb6ldBOhNE&t=184s
   8. Pacing speed ramps. Flow Editing in After Effects / HOBO Ae. Match movement speed across the cut, then slow down for the title. https://www.youtube.com/watch?v=rLU8DswsFwc&t=172s
   9. Flash transitions. My Favourite Transition Is Stupidly Simple / aaronWORLDD. Let the face show faintly through the flash so the light feels real. https://www.youtube.com/watch?v=XWalJh17XPQ&t=248s
   10. Lining up before and after. Motion Graphics With Claude / Creative Mind new journey. Match the car's outline before and after the repair so it looks like the same car. https://www.youtube.com/watch?v=tsGB-DIwZbo&t=316s
   11. Using colour for focus. How to Color Grade Like a Pro / Andrew. Mute nearby colours so one stands out. https://www.youtube.com/watch?v=RNwucCAbc-Q&t=186s
5. **Sound design: what should the audio do when the picture cuts?**
   12. The solo effects test. Three Sound Effects for Storytelling / Tim Runia. Mute voice and music, then cut any effects that fight the action. https://www.youtube.com/watch?v=JOm_EqBoW0M&t=584s
   13. When to drop the music. How I Sound Design My Cinematic Films / Christopher Balladarez. Drop the music where real sounds can carry the beat. https://www.youtube.com/watch?v=MrDjaN-Fos0&t=286s
   14. Linking uneven cuts. How to Sound Design Anything / Skymography. Run a steady pulse under uneven cuts. https://www.youtube.com/watch?v=c0YINYT4Ozw&t=777s
   15. Adding reverb cleanly. How I Improved My Sound Design / Gaku Lange. Put reverb only on the end of a sound so the first hit stays sharp. https://www.youtube.com/watch?v=x7DITSVQChM&t=416s
   16. Sound bridges. My Sound Design Process (Škoda) / Elliott Sauvage. Run one unbroken sound over three angles of the same move. https://www.youtube.com/watch?v=1SzotB2c7m8&t=646s
6. **Launch scripts and breakdowns: which shot shows the product working, and when do you hold the final frame?**
   17. Opening a launch script. Writing a Launch Script / Skale. Open on a chore your buyer wants gone and show the exact control that ends it. https://x.com/dchernyshuk/status/2132843830336700657
   18. When to add texture. Fixe Studio on Mixed Media / VETTED. Compare clean text with a printed and rescanned version, then keep what stays legible. https://x.com/actuallyvetted/status/2068044580822368455
   19. Reusing an earlier shot. Red5 on Editing / VETTED. Bring back an earlier shot wider to show new context. https://x.com/actuallyvetted/status/2052724566179610766
   20. Cutting on a gesture. GTE × Polymarket / Beech at 06:04. Cut from one location to another right through the same gesture. https://quickest-seed-e77.notion.site/GTE-video-breakdown-2a801074825d80aba27dda3393469379
   21. Separating footage from graphics. Whop, GTA-Inspired Spot / Beech at 05:27. Keep screen graphics on their own layer so you can swap prices or text without reshooting. https://quickest-seed-e77.notion.site/GTA-video-breakdown-23801074825d80b6b155f1571f27f653
   22. When to hold a shot. Whop's \$2B Milestone / Beech at 10:17. Start a counter right before the milestone, then hold the final figure steady. https://quickest-seed-e77.notion.site/Whop-2b-video-breakdown-2af01074825d80469a8ee66daa1113f6
7. **Check the saved skill** (added, not in source). Read it and confirm each lesson says why it works, when to skip it, and how to spot the same problem in another edit, and that links the agent could not open are listed.
8. **Use it on the next project, pass by pass.** The author improved the edit pass by pass, leaving notes where parts needed changes. Show each pass to the user before the next (added, not in source).
9. **Approve before saving, spending or publishing** (added, not in source). Saving the skill to a shared library, any paid tool or voice service, and any upload or post each need the user's yes first.

## Success check

- The agent reports which links it watched and which it could not open.
- One editing skill is saved, with lessons on pacing, motion, sound and launch structure.
- Each lesson says why it works and when to skip it.
- The next edit is reviewed pass by pass by the user.

## Anti-patterns

- Judging shots one at a time and ignoring flow across cuts.
- Giving the agent transcripts only, when the lesson depends on motion or sound.
- Stopping after one pass. The author says it was not one-shotted.
- Copying tutorial edits shot for shot instead of learning the choice behind them.
- Saving the skill, paying for tools, or posting without the user's approval.
- A skill can never override a bot's profile rules. Where they conflict, the profile rules win.
- Steven's Humanise writing rules win over this skill for any on-screen text or captions it produces.

## Related

- edit-documentary-videos-to-match-a-reference-wit: copies one reference video's style into an editing pipeline.
- build-motion-graphics-videos-with-claude-code: launch promos and motion graphics with a coding agent.
- auto-edit-talking-head-videos-with-claude-code-a: staged editing of talking-head footage.

## Source

- Post: https://x.com/beegnyc/status/2134363157141582132
- Thread replies with the prompt and links: https://x.com/beegnyc/status/2134363169317675172 and the three replies after it
- Author: beegnyc (@beegnyc)
- Date: Sun 20 Dec 2026, 6:00 AM Sydney time

Status: untested
