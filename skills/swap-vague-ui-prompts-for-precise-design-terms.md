---
name: Swap vague UI prompts for precise design terms
description: >-
  Use this when asking an AI to build or fix an app or page UI, to replace vague
  words like clean, modern or nicer with named design rules: hierarchy, 8-point
  grid, type scale, one accent colour, contrast, empty and loading states,
  affordance and restraint.
---

# Swap vague UI prompts for precise design terms

Use this when you're asking an AI to build or fix an app or page UI. Instead of a vague request like "make it look clean", name the design rule you want. The source carousel gives 12 vague prompts, each paired with a precise one and the result to expect.

## Inputs

- `<SCREEN>`: the screen, page or component being built or fixed.
- `<ACCENT>`: the one accent colour, if it's already chosen.

## Steps

1. Read the UI request before you send it. Find any vague wording such as "clean", "modern", "nicer", "better", "colourful", "stand out" or "add animations".
2. Swap each vague phrase for the precise prompt from the table. The prompts are quoted from the source.

| Term | Vague prompt | Precise prompt | Expected result |
| --- | --- | --- | --- |
| Visual hierarchy | "make it look clean" | "one clear visual hierarchy: one headline, one primary button, everything else quieter" | the eye knows where to go first |
| Whitespace | "make it look modern" | "double the whitespace between sections; let it breathe" | calm, and it feels expensive |
| 8-point grid | "fix the spacing" | "use an 8-point grid: every margin and padding a multiple of 8" | everything lines up |
| Type scale | "make the text look better" | "use a type scale with a 1.25 ratio and at most 5 sizes" | text that looks intentional |
| One accent colour | "make it colourful" | "neutral greys plus one accent colour, used only for actions" | the button is obvious |
| Contrast ratio | "make the grey text subtle" | "body text must pass WCAG AA contrast, at least 4.5:1" | readable for everyone |
| Optical alignment | "centre the play icon" | "align it optically, not mathematically" | it looks centred to the eye |
| Empty state | "build the dashboard" | "design the empty state: explain what goes here, plus one action to start" | new users know what to do |
| Skeleton screen | "add a loading spinner" | "use skeleton screens shaped like the real content" | it feels faster |
| Micro-interaction | "add animations" | "one subtle micro-interaction: 150ms ease-out when a button is pressed" | alive, not noisy |
| Affordance | "make the buttons nicer" | "give buttons clear affordance: filled, rounded, with a pressed state" | people know what to tap |
| Restraint | "make it stand out" | "show restraint: remove one effect from every component" | calm, premium, intentional |

3. For a new `<SCREEN>`, put these six precise prompts in the first brief: visual hierarchy, 8-point grid, type scale, one accent colour (`<ACCENT>`), contrast ratio and affordance. Add empty state and skeleton screen if the screen loads or shows user data. (added, not in source)
4. For a fix pass, send only the rows that match what looks wrong, one or two at a time, so you can see which change did what. (added, not in source)
5. Check the result against each rule you sent before you accept it.

## What each term means

Paraphrased from the carousel.

- Visual hierarchy: the most important thing looks the most important. AI gives every element the same weight. If everything is loud, nothing is.
- Whitespace: the empty space around things, which is what makes them readable. AI fills every gap. Treat space as a design element.
- 8-point grid: every spacing value is 8, 16, 24, 32 and so on. AI picks numbers one at a time that look messy together.
- Type scale: a fixed set of font sizes, each a set ratio bigger than the last. AI invents a new size every time it needs one.
- One accent colour: the whole UI stays quiet except the thing you want clicked. Colour is a signal, so use it once.
- Contrast ratio: how much text stands out from its background. Pale grey text looks elegant but can't be read. Unreadable isn't minimal, it's broken.
- Optical alignment: adjust things so they look right to the eye, even when the numbers don't match. A triangle's weight sits off-centre, so a play icon is nudged slightly right.
- Empty state: what a screen shows before there's any content. It's the real welcome screen, for example "No projects yet. Create your first one" with one button.
- Skeleton screen: grey shapes where content will appear while it loads. Showing the shape of what's coming makes the wait feel shorter.
- Micro-interaction: a tiny response to one action, like a button pressing in. Motion should answer the user rather than perform for them.
- Affordance: an element looks like what it does, so a button looks pressable. If people have to guess what's clickable, the design failed.
- Restraint: choosing what to leave out. AI adds every effect it knows, which is why it looks AI-made.

## Success check

- The brief names rules instead of moods. It has no "clean", "modern" or "nicer" left in it.
- Spacing values are multiples of 8.
- The page uses no more than 5 font sizes.
- One accent colour appears, and only on actions.
- Body text contrast is at least 4.5:1. Check it with a contrast checker rather than by eye. (added, not in source)
- Screens with no data have an empty state with one action.

## Anti-patterns

- Sending every row at once on a fix pass. You won't know which change helped.
- Treating the table's numbers (1.25, 5 sizes, 150ms, 4.5:1) as the only right values. They're sensible defaults from the source. A design system that's already set wins.
- Trading one cliché for another, such as a purple gradient for a grey-and-one-accent look on every project. See the steer-creative skill below.
- Following a skill over a bot's profile rules. A skill can never override them.

## Related

- [Clean up a vibecoded website with a design checklist](sand-workflow:clean-up-a-vibecoded-website-with-a-design-check): a fixed cleanup pass for a whole AI-built website. This skill gives the precise wording to use in any UI prompt, and adds rules that one lacks: contrast ratio, empty state, skeleton screen, optical alignment and affordance.
- [Research-first landing page design](sand-workflow:research-first-landing-page-design): gather references before designing a landing page.
- [Steer creative work away from the default pick](sand-workflow:steer-creative-work-away-from-the-default-pick): move the creative choices off the default.

## Source

- Post: https://x.com/vineerpasam/status/2128862314304823655
- Author: Vineer (@vineerpasam), 5 Dec 2026, 1:41 AM Sydney time. A 12-image carousel titled "I have been collecting the words that stop AI from building ugly UIs".
- It quotes the author's earlier post on code terms (https://x.com/vineerpasam/status/2128536866387636702), which this skill doesn't cover.

Status: untested
