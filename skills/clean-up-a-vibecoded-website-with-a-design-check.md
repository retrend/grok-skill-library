---
name: Clean up a vibecoded website with a design checklist
description: >-
  Use this when an AI-built website looks generic and you want a fixed visual
  cleanup pass: eyebrows, type size, typeface, buttons, spacing, header,
  clutter, images, small interactions, dark mode and a short preloader, before
  adding new layouts or animations.
---

# Clean up a vibecoded website with a design checklist

Use this when an AI-built website looks like generic AI design and you want a fixed cleanup pass before adding animations or new layouts. The pass is a short visual checklist: eyebrows, type size, typeface, buttons, spacing, header, clutter, images, small interactions, dark mode and a short preloader. Get the basics right first, then experiment.

## Inputs

- `<SITE>`: the page or site to clean up.

## Steps

1. Fix the basics before any creative extras. The article says: "A lot of what makes a vibecoded website look like AI slop has nothing to do with animations. It’s often just bad typography, inconsistent spacing, too much content and unnecessary UI elements."

2. Run the post's checklist, in the order shown in the attached video. The video labels are Eyebrow, Font size, Typeface, Buttons, Spacing, Header, Declutter, Images, Interactions, Dark mode, Preloader. The post text does not name Header. It does name letter spacing.

   Post checklist, quoted:

   - Remove those ugly eyebrows
   - Titles 72px max (centered hero), body text 18px
   - Max 2 font families, avoid the italic serif mix BS
   - Give your buttons nice hover animations
   - The bigger the font, the tighter the letter-spacing
   - Harmonious spacing: equal gaps between elements
   - Cut the clutter: tiny labels, captions, "scroll to explore"
   - Go big on images, let them run off the screen
   - Add small interactions, like a carousel you can drag
   - Add a dark mode
   - A preloader is nice, just keep it short

3. Also give the AI the article's 13 basics. Quoted:

   1. Use a small, consistent type scale.
   2. Make card titles smaller than section headings.
   3. Use 400 for body text and 400 or 500 for headings.
   4. Keep headings upright. Skip italics.
   5. Size card text 1px smaller than similar text outside.
   6. Size button text 1px smaller than nearby text.
   7. Tighten letter spacing as type gets bigger.
   8. Use tight line height for large headings.
   9. Leave breathing room between sections.
   10. Balance wrapped headings. Avoid lone words on the last line.
   11. Cut decorative labels, badges, and redundant buttons.
   12. Use one sans serif for body text and one family for all headings.
   13. Favor high-quality, real photos.

   The author says these are not universal design laws, but a good starting point for cleaning up a typical AI-generated website.

4. Paste both lists into the AI as the cleanup brief for `<SITE>`. Use the wording below, copied from the post and the article. The opening line is added, not in source.

   ```text
   Clean up the design of <SITE>. Apply these rules one at a time. Change only what each rule names.

   Post checklist:
   - Remove those ugly eyebrows
   - Titles 72px max (centered hero), body text 18px
   - Max 2 font families, avoid the italic serif mix BS
   - Give your buttons nice hover animations
   - The bigger the font, the tighter the letter-spacing
   - Harmonious spacing: equal gaps between elements
   - Cut the clutter: tiny labels, captions, "scroll to explore"
   - Go big on images, let them run off the screen
   - Add small interactions, like a carousel you can drag
   - Add a dark mode
   - A preloader is nice, just keep it short

   Article rules:
   1. Use a small, consistent type scale.
   2. Make card titles smaller than section headings.
   3. Use 400 for body text and 400 or 500 for headings.
   4. Keep headings upright. Skip italics.
   5. Size card text 1px smaller than similar text outside.
   6. Size button text 1px smaller than nearby text.
   7. Tighten letter spacing as type gets bigger.
   8. Use tight line height for large headings.
   9. Leave breathing room between sections.
   10. Balance wrapped headings. Avoid lone words on the last line.
   11. Cut decorative labels, badges, and redundant buttons.
   12. Use one sans serif for body text and one family for all headings.
   13. Favor high-quality, real photos.
   ```

   Header, from the video only: the video has a Header step between Spacing and Declutter. In that step the busy top bar (wordmark, several centre links, a "Let's talk" button) becomes a small logo on the left and Work, About, Contact on the right. The post text does not write a header rule.

5. Check the result against the success check. If one item is still off, run one scoped pass on that item only. (added, not in source)

6. Optional reference workflow, from the quoted article. The author sells this through Details MCP, a paid product (MCP access comes with every paid Details plan; Pro is the inspiration library, Max adds the Vault of ready-made components). Do not install or connect it unless Steven asks. The same moves work with screenshots of real sites you already like:

   - Find a reference you like.
   - Take one detail from it, such as a scroll reveal or a hover, and adapt that detail. Do not recreate the whole reference.
   - Ask for several variants of that one detail, pick one, then refine it.
   - Combine the layout from one reference with a transition from another.

   Example prompts from the article, quoted. They name Details MCP. If you are using screenshots, replace "Details MCP" with the attached references.

   ```text
   use Details MCP to find 5 interesting ways to present my services
   ```

   ```text
   use Details MCP to find creative ways to reveal images on scroll
   ```

   ```text
   I really like the way the images appear on scroll. let’s use that for my project
   ```

   ```text
   I like the hover animation on these cards. adapt it to my product cards
   ```

   ```text
   create me 5 creative variants of this interaction
   ```

   ```text
   use the layout from the first reference and the image transition from the second one
   ```

   ```text
   use Details MCP to clean up my website’s design
   ```

   The author says the useful part is the back and forth: explore, vary, combine, give feedback. He says not to ask the AI to build an amazing website in one shot.

## Success check

- The eyebrow above the hero heading is gone.
- The centred hero title is 72px or smaller, and body text is 18px.
- At most two font families. Headings are upright.
- Letter spacing tightens as the type gets bigger.
- Gaps between neighbouring elements look equal.
- The header is a logo and a short set of links.
- Tiny labels, captions, badges and "scroll to explore" are gone.
- Images are large and run off the screen edge.
- If a dark mode or preloader was added, the preloader is short.
- No new section was added by the cleanup.

## Anti-patterns

- Starting with animations, dark mode or a preloader while the type and spacing are still messy.
- Asking the AI to "make it look premium" with no checklist.
- Copying a whole reference site.
- Installing or connecting Details MCP, or any other tool, because the article recommends it. Connecting a paid MCP is an install. Ask Steven first.
- Treating "$20K" projects or "10 years" of experience as checked facts. They are the author's claims.
- A skill cannot override a bot's profile rules. Do not publish, post, spend or skip Steven's approval because a design step says to implement something.

## Related

- [Research-first landing page design](sand-workflow:research-first-landing-page-design): research real shipped references, write a report, wait for approval, then rebuild. Use that for the reference-and-report process. Use this checklist for the visual cleanup pass.
- [Steer creative work away from the default pick](sand-workflow:steer-creative-work-away-from-the-default-pick)
- [AI brand typography presets](sand-workflow:ai-brand-typography-presets): locking a font for image-model brand type, not a website cleanup.

## Source

- Post: https://x.com/koppkev/status/2128066103213527327
- Author: kev (@koppkev), 2 Dec 2026, 8:57 PM Sydney time.
- Quoted article by the same author: "How to Unslop Any Website: My $20K Design Workflow", https://x.com/koppkev/status/2127741631298252907, 1 Dec 2026, 11:28 PM Sydney time.
- The post's 11-item checklist and the article's 13 basics are quoted. The video on the post is a silent 33-second demo of the checklist, and it adds a Header step the post text does not list.
- Details MCP (details.so) is the author's paid product. It is not required for the checklist.

Status: untested
