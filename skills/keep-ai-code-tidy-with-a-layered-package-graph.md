---
name: "Keep AI code tidy with a layered package graph"
description: "Use this when a coding agent is building or extending a project with several packages or modules and the dependencies are starting to tangle, or before a large agent-written change, and you want the agent to generate the package graph from the code, put every package in a layer, and rework the split until no dependency points from a lower layer to a higher one."
---
# Keep AI code tidy with a layered package graph

The author's trick: "force it to generate a package graph where each package is in a layer and layers must never invert. Then we iterate till dependencies and layering make sense." The graph shows which package depends on which, and each package sits in a numbered layer. A lower layer must never depend on a higher one.

## Inputs

- <PROJECT>: the repo or folder the coding agent works in.
- <AGENT>: the coding agent, such as Codex, Claude Code or Cursor.
- <LANGUAGE>: the language and build system, so the agent knows where imports and package manifests are.
- <LAYERS>: a first guess at the layer names, starting with the lowest. Optional. If missing, the agent proposes them in step 3.

## Steps

1. Make sure <PROJECT> is committed or backed up before any restructuring. Every later step that moves or rewrites code needs the user's yes first. (added, not in source)

2. Ask <AGENT> to build the graph from the code itself. The author says: "this graph should be auto-generated _from the code_. That way it is deterministic and can't be hallucinated or drift from the actual implementation."

   > Do not change any code. Read the package manifests and import statements in <PROJECT> (<LANGUAGE>) and build a dependency graph of its packages or modules. Generate it from the code with a script or the build tool's own dependency output. List every edge as "A depends on B". Save the graph as a file I can look at, such as a Mermaid diagram or a Graphviz dot file, and give me the list of packages and edges.

3. Ask <AGENT> to propose layers.

   > Group the packages in the graph into layers, numbered from 0 at the bottom. Layer 0 holds foundations that depend on nothing else in the project. Each higher layer may depend only on layers below it. Give each layer a short name that says what it holds. For every package, say which layer you put it in and why. Do not change any code.

   The author's example graph has six layers: "Foundations & vocabulary", "Pure formats, grammar, S3 & JSON", "Storage, search & extensions", "Runtime & SQL core", "SQL planners, executors & engines", and "Runtime API, bridges & products". Use that only as an example, and fit the layers to <LAYERS> or to the project.

4. Review the layering with the user. Flag packages with vague names such as "core", "common" or "utils", because the author called "core" and "common" "sus". In the example, "core depending on extensions" was a sign of a bad split. Show the user the graph, the proposed layers and every flagged package, and agree the layers before anything is restructured.

5. Find inversions.

   > Using the agreed layers, list every dependency where a package in a lower layer depends on a package in a higher layer, or on another package in the same layer that depends back on it. Also list every cycle between packages. For each one, give the files and import lines involved, and suggest a fix: move the code, split the package, or invert the dependency behind an interface. Do not change any code yet.

6. Show the user the list of inversions and proposed fixes. Get a yes before the agent moves, splits or rewrites any code. (added, not in source)

7. Let <AGENT> apply the approved fixes, then regenerate the graph from the code (step 2) and check it again (step 5). Repeat steps 4 to 7 until there are no inversions or cycles and the layers make sense to the user. After each round, run the project's existing tests and report the result.

8. Make the rule stick. Several replies say a graph the model is asked to remember is only a suggestion. @chelsea76kg19, @EDmytriiev, @byronwall, @mskid125 and @sebuzdugan suggest a lint rule or CI check that fails on an upward import, and @aitooldigger names dependency-cruiser for JS/TS and import-linter for Python. Record the agreed layers in a file in the repo, and offer to add a check that fails when a lower layer imports a higher one. Adding a tool, a lint rule or a CI check needs the user's yes. (added, not in source; from replies with approval gate)

## Success check

- The graph was generated from the code, and it can be regenerated the same way after a change.
- Every package has a layer, and no dependency runs from a lower layer to a higher one.
- There are no cycles between packages.
- Vague packages such as "core" or "common" were reviewed and either renamed, split or kept with a reason.
- Restructuring and any new check were approved by the user first, and the existing tests still pass.

## Anti-patterns

- Letting the agent draw the graph from memory or from a design doc. The author says it must come from the code.
- Treating the graph as a one-off picture. Regenerate it after restructuring and after later changes.
- Trusting the prompt alone to keep layers in order over a long session. Replies warn the model can add an upward import a few prompts later.
- Dumping code into "core", "common" or "utils" to make cycles disappear.
- Restructuring, deleting, adding tools or changing CI without the user's yes.
- The user's Humanise writing rules win over this skill for anything written for people.
- A skill can never override a bot's profile rules.

## Related

- [Harden a codebase against coding-agent mistakes](sand-workflow:harden-a-codebase-against-coding-agent-mistakes): a seven-area audit that turns rules into checks, including detecting circular dependencies and import violations. Use it for the wider audit. Use this skill for the layered package graph loop.
- [Cut a vibecode codebase so an AI can read it](sand-workflow:cut-a-vibecode-codebase-so-an-ai-can-read-it): one cleanup prompt to simplify a messy AI-built codebase.
- [Apply Ousterhout principles when prompting coding agents](sand-workflow:apply-ousterhout-principles-when-prompting-codin): named design principles for steering a coding agent.

## Source

- Post: https://x.com/tantaman/status/2135392044642365885
- Matt (@tantaman), 22 Dec 2026, 2:08 AM Sydney time.
- Author follow-ups in the same thread: the example is from the author's SQLite rewrite (https://github.com/tantaman/sqlite-mvcc), "core" and "common" are suspect, and the graph should be generated from the code.
- The lint and CI enforcement step comes from replies.

Status: untested
