---
name: "Unslop an interface with ten UI checks"
description: "Use this when an app screen, dashboard or form built or edited by AI looks generic, cluttered or jumpy, and you want a fixed pass over ten common tells: coloured left borders, extra text, nested modals, slogan copy, leftover filler, badges on every row, layout shift, tiny click targets, invented patterns and mismatched loading skeletons."
---
# Unslop an interface with ten UI checks

Gokhan's video, "How to unslop your UI, part 1", lists "10 things that make an interface look AI-generated, and how to fix each one". The video has no narration. Each point is a title card followed by a before and after screen. The explanations below come from the video's screens and from an infographic that @Damon_Cole9 posted in the replies.

## Inputs

- <SCREEN>: the screen, page or component to check. Use a screenshot, the running app, or the source files.
- <AGENT>: the coding agent that will make the changes, if one is used.
- Screenshots of the screen in its loading, empty and loaded states, if it has them.

## Steps

1. Take a screenshot of <SCREEN> in each state it has: loading, empty, loaded, and with any modal open. Work from the screenshots, so the check covers what users see.

2. Go through the ten checks in order and write down each problem with the element it affects. Don't change anything yet.

   1. No coloured left borders. Remove coloured accent bars on the left edge of cards or rows. Use spacing, type weight and alignment to separate rows. Keep colour for real status.
   2. Delete extra text. If a label is self-evident, its helper sentence is clutter. Cut intros, field explanations and button footnotes until only the decision remains.
   3. Never nest modals. A modal inside a modal traps the user. Put guest-picking inline in the form, or use chips plus autocomplete. One layer, no stacking.
   4. Write plain copy. Replace slogans and clever lines with names that say what the thing is, such as Files, Storage, Backups, Deleted files.
   5. Critique it, then delete more. After the first pass removes the obvious problems, do a second pass and remove filler tabs, "booked via website" meta lines and stat cards nobody asked for. Keep the name, place and dates: the job.
   6. Badges are for exceptions. If every row has a badge, none of them mean anything. Badge only the unusual state, such as Delayed, and let normal rows be quiet text.
   7. No layout shift. Reserve space for images before they load, with a fixed-aspect placeholder, so content doesn't jump down.
   8. Make the full row clickable. Don't make a tiny "View" link the only target. Make the whole row the hit area, add a chevron, and show a hover state across the row.
   9. Study real apps. Don't invent a checkout from scratch. Copy proven patterns: fields in task order, the total repeated right above the pay button, one primary action.
   10. Use one skeleton. Loading placeholders should match the final layout: same rows, same shapes. Don't switch between different placeholder layouts before the content appears.

   Notes from the author's replies:
   - On point 1, the author says borders on rows are fine. The problem is "the left border on cards or rounded elements".
   - On point 8, the author says they sometimes add a helper so a click doesn't fire after a drag or text selection, and sometimes skip it because it adds complexity. @Cool_Goose dislikes full-row clicks because they make it harder to select and copy text in the row.

3. If an agent will make the changes, give it this prompt (added, not in source):

   > Review <SCREEN> against these ten checks and list every problem you find, with the file and element. Do not change any files yet.
   >
   > 1. No coloured left borders. Remove coloured accent bars on the left edge of cards or rows. Use spacing, type weight and alignment to separate rows. Keep colour for real status.
   > 2. Delete extra text. If a label is self-evident, its helper sentence is clutter. Cut intros, field explanations and button footnotes until only the decision remains.
   > 3. Never nest modals. A modal inside a modal traps the user. Put guest-picking inline in the form, or use chips plus autocomplete. One layer, no stacking.
   > 4. Write plain copy. Replace slogans and clever lines with names that say what the thing is, such as Files, Storage, Backups, Deleted files.
   > 5. Critique it, then delete more. After the first pass removes the obvious problems, do a second pass and remove filler tabs, "booked via website" meta lines and stat cards nobody asked for. Keep the name, place and dates: the job.
   > 6. Badges are for exceptions. If every row has a badge, none of them mean anything. Badge only the unusual state, such as Delayed, and let normal rows be quiet text.
   > 7. No layout shift. Reserve space for images before they load, with a fixed-aspect placeholder, so content doesn't jump down.
   > 8. Make the full row clickable. Don't make a tiny "View" link the only target. Make the whole row the hit area, add a chevron, and show a hover state across the row.
   > 9. Study real apps. Don't invent a checkout from scratch. Copy proven patterns: fields in task order, the total repeated right above the pay button, one primary action.
   > 10. Use one skeleton. Loading placeholders should match the final layout: same rows, same shapes. Don't switch between different placeholder layouts before the content appears.
   >
   > For each problem, propose the smallest change that fixes it. Keep anything that carries real information, such as a status colour or a needed explanation.

4. Show the user the list of problems and proposed changes. Get a yes before the agent edits the interface, especially where a change removes text or controls. (added, not in source)

5. Apply the approved changes one check at a time. After each check, take a new screenshot and confirm the fix didn't remove information the user needs or break the layout.

6. Do the second pass from point 5 again on the result: "Critique it, then delete more." Stop when removing more would make the screen harder to use.

## Success check

- No coloured left borders on cards or rounded elements.
- Helper text, intros and footnotes that repeat the label are gone, and needed explanations remain.
- No modal opens another modal.
- Labels and headings say plainly what things are.
- Badges appear only on unusual states.
- Content doesn't jump while images or data load, and the loading skeleton matches the final layout.
- List rows that open a detail can be clicked across the whole row.
- Common flows such as checkout follow a pattern users already know.

## Anti-patterns

- Removing every border or every badge, including ones that show real status.
- Cutting helper text that users need, such as a warning before a destructive action.
- Making whole rows clickable where people need to select and copy the text in the row, without handling drags and selection.
- Treating the ten checks as a full design review. They cover common AI tells. Check accessibility, contrast and brand separately.
- Editing the interface without the user's yes.
- The user's Humanise writing rules win over this skill for anything written for people.
- A skill can never override a bot's profile rules.

## Related

- [Clean up a vibecoded website with a design checklist](sand-workflow:clean-up-a-vibecoded-website-with-a-design-check): a visual cleanup pass for AI-built marketing websites, covering eyebrows, type, buttons, spacing and clutter. Use it for websites. Use this skill for app screens, forms and lists.
- [Swap vague UI prompts for precise design terms](sand-workflow:swap-vague-ui-prompts-for-precise-design-terms): precise design words for briefs, including skeleton screens.

## Source

- Post: https://x.com/gkurttech/status/2136014514784989589
- Gokhan (@gkurttech), 24 Dec 2026, 7:22 PM Sydney time. A 63-second video with no narration.
- Explanations of each fix: infographic posted by @Damon_Cole9 in the replies.
- The author said part 2 is coming. A search of the author's posts found no part 2 yet.

Status: untested
