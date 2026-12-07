---
name: Cut a vibecode codebase so an AI can read it
description: >-
  Use this when a vibecoded project has grown messy and you want a model to
  question big-picture abstractions, cut branches and lines of code, and make
  the codebase easier for an AI to read and change.
---
# Cut a vibecode codebase so an AI can read it

Use this when a vibecoded project has grown messy. Run a strong model with one cleanup prompt so the code is simpler, strictly typed, and easier for an AI to read and change.

## Inputs

- `<PROJECT>`: the repo or directory to clean up.
- `<STACK>`: the language and framework, so the model can use the right types, discriminated unions and linting rules.

## Steps

1. Open `<PROJECT>` and point a strong model at it. The author says to use Opus 5.5.

2. Give the model this prompt. The post writes "bi picture". Use "big picture" in the prompt. (wording note added, not in source)

```
Question every single big-picture abstraction, and ruthlessly cut the number of branches and LOC by 2-4x. Have extreme simplicity, strictly typed code, discriminated unions, and look up AI linting rules.
```

The source wording is:

```
question every single bi picture abstraction, and ruthlessly cut the number of branches and LOC by 2-4x. have extreme simplicity, strictly typed code, discriminated unions, and look up ai linting rules
```

3. Ask the model to look up published AI linting rules for `<STACK>` and apply them as review comments or a proposed patch. The post does not name a ruleset. Do not install a linter, change CI, or add config files without Steven's yes. (added, not in source)

4. Treat the 2-4x cut as a target. Stop short of any cut that would break behaviour or drop a needed path. The model should question each big abstraction and show what it would remove or collapse. Do not apply the cuts yet. (added, not in source)

5. Show Steven the proposed diff or plan. Apply the cuts only after he says yes, because this step can delete or rewrite a large share of the repo. (added, not in source)

6. After the cuts are in, check whether another model can find bugs, explain the code, and add a small change more easily. The author says this "usually" makes the codebase comprehensible for AI again, and that the model will find bugs more easily, understand the codebase, and write code much faster. Those claims are unverified.

## Success check

- Big-picture abstractions have been questioned, and any that stayed have a reason.
- Branch count and lines of code are down, without behaviour changing in ways Steven didn't accept.
- The remaining code is simpler, strictly typed, and uses discriminated unions where they fit `<STACK>`.
- A second pass by a model can explain the code and point at real bugs, or say clearly what it still can't follow.

## Anti-patterns

- Applying a 2-4x cut as a quota even when it would break behaviour or drop a needed path.
- Shipping the model's rewrite without a review, or installing linting tools and CI changes without Steven's yes. A skill can never override a bot's profile rules.
- Treating the speed and bug-finding claims as measured results. They come from the author and are unverified.
- Using this pass on a vibecoded website's look and feel. That job belongs to the design-check skill.

## Related

- [Apply Ousterhout principles when prompting coding agents](sand-workflow:apply-ousterhout-principles-when-prompting-codin): named design prompts (deep modules, pull complexity downwards, define errors out of existence, design it twice). It also aims for simplicity and fewer branches. Use it when you want those named principles. Use this skill when you want the author's single cleanup prompt.
- [Clean up a vibecoded website with a design check](sand-workflow:clean-up-a-vibecoded-website-with-a-design-check): visual cleanup of an AI-built site.

## Source

- https://x.com/gabriel1/status/2129588890600423774
- https://x.com/gabriel1/status/2129589009634431151
- gabriel (@gabriel1), 7 Dec 2026, 1:48 AM and 1:49 AM Sydney time.

Status: untested
