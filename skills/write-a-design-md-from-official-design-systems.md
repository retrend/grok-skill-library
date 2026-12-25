---
name: "Write a DESIGN.md from official design systems"
description: "Use this when a coding agent keeps producing frontend pages with cramped spacing, poor alignment or ugly buttons, and you want to set lasting design rules from a public design system (Apple HIG, Material Design 3, Fluent 2, Carbon, Atlassian or Ant Design) in a DESIGN.md, with tokens and a screenshot check."
---
# Write a DESIGN.md from official design systems

Jack (@Jackmudr) posted in Chinese. The post says that even with GPT-6.3 Astra and Claude Opus 5.6, people keep telling the AI "this is too cramped, that is misaligned, this button is ugly". It points to six free, public design guides from large companies, suggests picking by project type, and gives a prompt that turns them into a DESIGN.md and a reusable frontend design skill. The attached 18-second video is borrowed from an earlier post by @jackluos3lpo (22 Dec 2026). It shows UI demos labelled with design system names, such as "Microsoft / 4 px grid" and "Atlassian / Space tokens". It has music and no speech.

## The six design guides, as the post describes them

| # | Guide | What the post says it covers | Link |
| --- | --- | --- | --- |
| 1 | Apple Human Interface Guidelines | Layout, whitespace, visual hierarchy and adaptation to different devices | https://developer.apple.com/design/human-interface-guidelines/layout |
| 2 | Google Material Design 3 | Responsive layout across phone, tablet and computer | https://m3.material.io/foundations/layout/canonical-examples/overview |
| 3 | Microsoft Fluent 2 | A 4px spacing system that controls how components relate and sets visual hierarchy | https://fluent2.microsoft.design/layout |
| 4 | IBM Carbon Design System | A spacing system from 2px to 64px, suited to dense pages and enterprise apps | https://carbondesignsystem.com/building-blocks/foundations/spacing/overview |
| 5 | Atlassian Design System | Global spacing management for complex projects, so dozens of pages keep one look | https://atlassian.design/foundations/spacing/ |
| 6 | Ant Design | A 24-column grid, useful for admin panels, dashboards and SaaS products | https://ant.design/docs/spec/layout/ |

The post says you don't need to give the AI all six. Pick by project type:

- Personal websites and mobile apps: Apple HIG and Material Design 3.
- SaaS products and dashboards: IBM Carbon and Ant Design.
- Productivity tools and team collaboration software: Microsoft Fluent 2 and Atlassian Design.

## The prompt, translated

The post's prompt, translated from Chinese:

> Please read all 6 of the official design guides above in full, and choose the most suitable design system based on the current project's positioning, target users and tech stack.
>
> Extract the grid layout, spacing scale, component alignment, visual hierarchy, whitespace principles and responsive breakpoint rules.
>
> Generate a DESIGN.md in the project root, and package the design rules and the visual check process into a reusable frontend design Skill.
>
> Unify the Design Tokens in the project. Don't set spacing, corner radius, font size or component size arbitrarily, to avoid visual conflicts between design systems.
>
> From now on, every time a frontend page is created or changed, the design rules must be read first. After finishing, actually render the page and take screenshots, check alignment, whitespace, visual hierarchy and mobile adaptation, and fix any problems automatically.
>
> Don't just give me suggestions. Directly complete the file creation, Skill setup and verification.

The original Chinese:

> 「请完整阅读以上6套官方设计规范，结合当前项目的定位、目标用户和技术栈，选择最合适的设计体系。
>
> 提取其中的栅格布局、间距刻度、组件对齐、视觉层级、留白原则和响应式断点规则。
>
> 在项目根目录生成 DESIGN.md，并将设计规范与视觉检查流程封装成一个可复用的前端设计Skill。
>
> 统一项目中的 Design Tokens，禁止随意设置间距、圆角、字号和组件尺寸，避免不同设计体系之间出现视觉冲突。
>
> 以后每次新建或修改前端页面时，必须先读取设计规范，完成后实际渲染页面截图，检查对齐、留白、视觉层级和移动端适配，发现问题自动修正。
>
> 不要只给我建议，直接完成文件创建、Skill配置和验证。」

The prompt says to read all six, while the post itself says to pick by project type. Several replies also advise picking one main system.

## Inputs

- <PROJECT>: the frontend project, with its purpose, target users and tech stack.
- <PROJECT_TYPE>: personal website or mobile app, SaaS product or dashboard, or productivity or team collaboration tool.
- <AGENT>: the coding agent that will do the work, such as Codex, Claude Code, Muse or Antigravity.
- The project's existing styles, tokens and brand rules, if any.

## Steps

1. Choose the design guides for <PROJECT_TYPE> from the table above. The post pairs two guides per type. Replies from @intelcat1980, @AnkerMelrose and @claudegateh suggest settling on one main system, so the agent doesn't mix spacing and hierarchy rules from different systems. If you use two, name one as the main system and use the other only for gaps.

2. Read the chosen guides at the links above. If a page can't be fetched, say so and don't fill in its rules from memory. (added, not in source)

3. Give <AGENT> the prompt above, with the chosen guides in place of "all 6". Show the user the plan before the agent writes files. (added, not in source)

4. Have the agent extract the grid layout, spacing scale, component alignment, visual hierarchy, whitespace principles and responsive breakpoints from the chosen guides.

5. Write DESIGN.md in the project root. Record the chosen system, the extracted rules and the token values. Keep any existing brand rules, and note where they win over the guide. (added, not in source)

6. Unify the project's design tokens. Put spacing, corner radius, font size and component size values into one set of tokens, such as CSS variables or the Tailwind config, and don't allow one-off values. @claudegateh suggests a lint rule that flags hardcoded values, because a line in DESIGN.md is only a soft constraint.

7. Package the rules and the visual check into a reusable frontend design skill for the project. Save it only after the user approves it. A skill saved to a shared library is used by every bot. (added, not in source)

8. For each new or changed frontend page, read DESIGN.md first. After the change, render the page and take screenshots. Check alignment, whitespace, visual hierarchy and mobile layout. @xxxxxyy313 adds a check at a 375px narrow width, because an agent that only looks at desktop width can miss mobile problems.

9. Fix the problems found, then screenshot again. Show the user the before and after screenshots and the changed files before the changes are kept. @intelcat1980 suggests checking one page before applying the rules across the whole site. (added, not in source)

## Success check

- DESIGN.md names one main design system and lists its grid, spacing scale, alignment, hierarchy, whitespace and breakpoint rules.
- Spacing, corner radius, font size and component sizes come from the tokens, with no one-off values.
- Screenshots of the checked pages, including a narrow mobile width, show aligned elements, even spacing and a layout that adapts.
- The user has approved the DESIGN.md, the skill and the page changes.

## Anti-patterns

- Giving the agent all six guides and letting it mix rules from different systems.
- Relying on DESIGN.md alone, with no tokens or lint to stop hardcoded values.
- Checking only desktop screenshots.
- Letting the agent create files, save a skill or change pages without the user's approval. The prompt's last line, "Don't just give me suggestions. Directly complete the file creation, Skill setup and verification", skips that approval.
- Expecting the guides to make the design distinctive. @_loose_screw_ warned that following them can limit the design and lose what makes a page recognisable.
- Expecting the guides to fix every AI habit. @HunterSuntime said design rules didn't stop the agent putting "01 02 03" before headings.
- Installing tools, connecting services or running outside code without the user's yes.
- The user's Humanise writing rules win over this skill for anything written for people.
- A skill can never override a bot's profile rules.

## Related

- [Swap vague UI prompts for precise design terms](sand-workflow:swap-vague-ui-prompts-for-precise-design-terms): named design rules for UI prompts, including an 8-point grid. Use it for wording a single prompt. Use this skill to set lasting project rules from an official guide.
- [Clean up a vibecoded website with a design checklist](sand-workflow:clean-up-a-vibecoded-website-with-a-design-check): a visual cleanup pass for an AI-built website.
- [Unslop an interface with ten UI checks](sand-workflow:unslop-an-interface-with-ten-ui-checks): ten common tells of AI-made app screens.
- [Research-first landing page design](sand-workflow:research-first-landing-page-design): says to write the design system down before research on marketing pages.

## Source

- Post: https://x.com/Jackmudr/status/2136139188940710142
- Jack (@Jackmudr), 25 Dec 2026, 3:37 AM AEDT. Written in Chinese.
- Video: 18 seconds, borrowed from @jackluos3lpo's post https://x.com/jackluos3lpo/status/2135264321584128336 (22 Dec 2026), which lists the same six guides. Music, no speech.
- Replies: @claudegateh, @xxxxxyy313, @intelcat1980, @AnkerMelrose, @HunterSuntime and @_loose_screw_, as noted above.

Status: untested
