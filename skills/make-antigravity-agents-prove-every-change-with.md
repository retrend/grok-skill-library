---
name: Make Antigravity agents prove every change with receipts
description: >-
  Use this when an Antigravity (or similar) coding agent's work needs proof
  before you merge it: grounded docs, a signed plan, a Deny list, a Stop hook
  that blocks "done" on red tests, a browser check, a test-weakening review, a
  security sweep and a headless JSON receipt.
---

Set up Google Antigravity so the agent has to show evidence for each step before you merge its work. The evidence is a set of "receipts": docs it checked, a plan you signed off, tests that stayed honest, a browser check, a security pass and a JSON result from a headless run. The source's rule is "no receipt, no merge". It's written for Gemini 4 Neon, but the prompts work with any model in Antigravity.

The source says the same Neon model scores 12.8% on SWE-sweep, Google's bug-fixing test, in a bare setup and 39.0% inside Antigravity. That figure is from Google's launch post as quoted by the author. It shows the setup matters as much as the model. It doesn't prove that this exact setup gets you 39%.

## Inputs
- An Antigravity install on a paid Google AI Pro or Ultra plan. Trials and the free tier don't get Neon.
- `<PROJECT>`: the repo the agent works in, with a test command (`<TEST_CMD>`, for example `npm test`) and a lint command (`<LINT_CMD>`).
- `<MAIN_FLOW>`: the main user path to check in the browser, if the project has a UI.
- Steven's yes for each item flagged in the risk screen below.

## Risk screen (added, not in source)
- Connecting the Developer Knowledge MCP server (step 2) adds a tool and uses Google sign-in credentials on the machine. Steven approves it first.
- Hooks (step 4) and the headless CI script (step 8) run scripts automatically. Read each script before turning it on.
- The post tells you to "pull these 3 repos into antigravity" (google-gemini/gemini-skills, googleapis/mcp-toolbox, modelcontextprotocol/servers). The article never explains what to use them for. Don't install them as part of this method. Treat each one as a separate install decision.
- The post's line "run agy -p in sandbox mode so nothing merges without a passing json receipt" overstates it. The headless script reports the result. It doesn't block merges unless you wire it into CI branch protection yourself.

## Steps

1. **Check your plan and model picker.**
   - Free and Google AI Plus get no Neon (they get Gemini 4 Hydrogen). Paid Pro gets Neon within the shared Gemini quota. Ultra gets the highest quota, reset every 5 hours. A standard Pro trial gets fewer models and a lower quota.
   - Neon is the default model for new chats, but its default thinking level in the app is Medium. Choose High or Extra on purpose for hard work.
   - Gemini 4 Argon, Gemini 3.8 Flash, GPT-OSS-120b, Claude Sonnet 4.6 and Claude Opus 4.6 leave Antigravity on 30 Nov 2026 (US time). Update any rules or scripts that name them.
   - The Antigravity app allows up to 512K tokens of context, even though the API allows 1M. Plan for the smaller number.
   - On Pro and Ultra, set AI Credit Overages to Never until you know your usage.

2. **Ground the agent before it writes.** Connect Google's Developer Knowledge MCP server (developers.google.com/knowledge/mcp). It searches Google's public developer docs. Antigravity connects with Application Default Credentials, so there's no key to paste. Open every real task with Prompt 1:

   ```text
   Before you write any code, ground yourself.

   1. Read package.json (or pyproject.toml) and list the exact
      versions of every library this task touches.
   2. For every Google API, SDK or CLI flag you plan to use, look
      it up with the Developer Knowledge MCP server and quote the
      doc name next to it.
   3. If a doc search returns nothing for a feature, stop and tell
      me. Do not guess an API from memory.
   4. Output a short "Grounding receipt": library, version, the
      doc you checked, and one line on what you will call.

   Then wait for me to say go.
   ```
   For non-Google libraries, point step 2 at the project's own docs or manifests instead. (Adaptation added, not in source.)

3. **Sign off a plan before any file changes.** Set the Plan Review Policy to Always Ask. Antigravity then pauses on every implementation plan, and you can leave inline comments on it. For daily work, pick Orchestrator: Neon plans in a read-only phase, Hydrogen does the edits, builds and tests, and control goes back to Neon when a check fails twice. On Pro and Ultra you choose the planner and executor under Settings, Models, Orchestrator Settings. Add Prompt 2 to every plan request:

   ```text
   Write the plan, then stop.

   The plan must include:
   - Files you will touch, and files you promise not to touch.
   - The exact checks you will run at the end (type check, lint,
     unit tests, browser check) and what "pass" looks like.
   - Conditions that should trigger a re-plan.
   - One risk I might not see.

   Keep it under 25 lines. I will comment inline before you start.
   ```

4. **Fence in the machine.** Antigravity has four layers of control:
   - Permission presets: Request Review, Default, Auto or Turbo. Default runs commands in the sandbox and asks before anything outside it.
   - The terminal sandbox: OS-level isolation that blocks outbound network by default and keeps files like `.ssh` and `.env` off limits. On Windows it needs Windows 11 24H2 or later.
   - Deny rules, checked in the order Deny, then Ask, then Allow, whatever the preset.
   - Hooks: scripts that run every time, which a line in the prompt can't guarantee.

   The source's standing Deny list:
   ```text
   command(sudo)
   command(rm -rf)
   command(git push)
   command(regex:curl .*)
   write_file(.git/)
   write_file(.env)
   ```

   Then add the hook that stops the agent saying "done" while tests fail. Antigravity reads hooks from `.agents/hooks.json` in the project. A Stop hook can answer "continue", and the agent goes back to work with your reason as a message:
   ```text
   .agents/hooks.json
   {
     "lint-after-edits": {
       "PostToolUse": [
         {
           "matcher": "write_to_file|replace_file_content|multi_replace_file_content",
           "hooks": [{ "command": "npm run lint --silent", "timeout": 60 }]
         }
       ]
     },
     "no-done-while-red": {
       "Stop": [
         { "command": "./scripts/receipt-check.sh", "timeout": 300 }
       ]
     }
   }

   scripts/receipt-check.sh
   #!/usr/bin/env bash
   if npm test --silent > /dev/null 2>&1; then
     echo '{"decision":"stop"}'
   else
     echo '{"decision":"continue","reason":"Tests are red. Fix the root cause. Do not delete or loosen assertions."}'
   fi
   ```
   Swap `npm run lint` and `npm test` for `<LINT_CMD>` and `<TEST_CMD>`.

5. **Make the browser see it.** Passing unit tests don't prove a page renders. Blank screens, broken layouts and missing files get through. Run Prompt 3 after every UI change:

   ```text
   Verification pass, no new features.

   1. Run the unit tests and paste the summary line.
   2. Start the dev server.
   3. Use /browser to open the main flow on a desktop viewport
      and a 390px mobile viewport.
   4. For each viewport, report: console errors (count and text),
      failed network requests, horizontal overflow yes or no.
   5. Save a screenshot of each viewport as an artifact.
   6. If anything fails, fix it and run this whole pass again.

   Finish with a table: check, result, evidence link.
   ```
   A row in that table with no evidence didn't happen.

6. **Read the tests first.** An agent under pressure can turn a test green by weakening it. Google's docs name this failure: removed or loosened assertions. Open the test files in the Review pane before the code, or run Prompt 4 on every branch before merge:

   ```text
   You are a read-only reviewer. Do not edit any file.

   Look only at the diff of this branch against main.
   1. List every test file that changed.
   2. For each one, flag any assertion that was removed, loosened,
      skipped, or replaced with a weaker check. Quote the old and
      new lines.
   3. Flag any new mock that hides a real API call.
   4. Flag any change outside the files listed in the approved plan.

   Verdict: SAFE TO MERGE or NEEDS WORK, plus the 3 lines I
   should read myself.
   ```
   For high-stakes changes, run the reviewer on a different model from the one that wrote the code.

7. **Run a security pass.** Before shipping, run Prompt 5:

   ```text
   Security sweep, read-only. Do not change any file.

   Scope: the files changed on this branch, plus anything they import.
   Check for:
   - secrets or tokens in code, config or logs
   - user input reaching SQL, shell, HTML or file paths unescaped
   - auth checks missing on new routes or handlers
   - new dependencies: name, version, why it is needed

   For each finding: file and line, severity (high, medium, low),
   how it could be exploited in one sentence, and the smallest fix.
   If you find nothing, say what you checked so I can verify it.
   ```
   Keep the last line. "Nothing found" without a list of what was checked isn't a receipt.

8. **Automate the receipt.** The Antigravity CLI (`agy`) has a headless mode: one prompt in, one JSON result out, with status, response, run time, turn count and token usage. Sign in once in an interactive session first. The source's script:

   ```text
   #!/usr/bin/env bash
   set -euo pipefail

   result=$(agy -p "Run the unit tests and the lint. Do not edit files.
   Return: tests passed, tests failed, lint errors, and the names
   of any failing tests." \
     --model "Orchestrator (Neon)" \
     --sandbox \
     --output-format json \
     --print-timeout 20m)

   status=$(echo "$result" | jq -r '.status')
   echo "$result" | jq -r '.response' > receipt.txt
   echo "$result" | jq '.usage' > receipt-usage.json

   if [[ "$status" != "SUCCESS" ]]; then
     echo "Agent run failed: $(echo "$result" | jq -r '.error')" >&2
     exit 1
   fi
   ```
   The source says there's also a JSON-schema flag for structured fields. It doesn't name the flag, so check the CLI headless docs. Hooking the script into CI so a failed receipt blocks the merge is a separate step you set up yourself. (Added, not in source.)

9. **Keep static rules at the top of the prompt.** Cached input on the API costs $0.15 per million tokens against $3.00 uncached. Rules that don't change, kept first in the prompt, stay in the cache. Use Orchestrator for daily work, Neon on High or Extra only when every step needs depth, and Hydrogen for chores like package upgrades, boilerplate and docs.

## Success check
- Every merged change has a grounding receipt, a signed plan, a passing Stop hook, a browser table (for UI work), a SAFE TO MERGE verdict and a security sweep that lists what it checked.
- The agent can't report "done" while `<TEST_CMD>` fails.
- No test file loses an assertion without you seeing it.

## Anti-patterns
- Merging whatever the agent returns from a bare chat window.
- Accepting "nothing found" from a review without the list of what was checked.
- Letting the agent loosen or delete a failing test to finish.
- Installing the three repos from the post, or turning on hooks and CI scripts, without reading them and getting Steven's yes.
- Treating the benchmark figures as a promise for your own project.
- A skill never overrides a bot's profile rules. If a step here conflicts with one, the profile wins.

## Related
- `set-up-google-antigravity-agent-teams-with-gemin`: Antigravity settings, model choice, the agent modes and swarms. Use it first, then this skill for the proof steps.
- `cut-coding-agent-quota-burn-by-keeping-the-promp`: more ways to keep the prompt cache warm and stretch the quota.
- `finish-long-tasks-with-a-seven-layer-harness`: the same ideas (permissions, an evidence reviewer, a completion goal) for Claude Code.
- `treat-verification-as-critical-infrastructure`: building a verification tool the agent can drive.

## Source
- Post: https://x.com/gippp69/status/2126648060679782793 by @gippp69 (Gipp), 28 Nov 2026, 11:03 PM Sydney.
- Article it quotes: "Stop Babysitting AI Agents and Wire Google Antigravity With Gemini 4 Neon (Full Setup)", https://x.com/gippp69/status/2126252749952061795, 27 Nov 2026, 8:52 PM Sydney. The steps, prompts, Deny list, hook and script are taken from it. It cites Google's launch post, the Antigravity docs (verification and guardrails, hooks, CLI headless mode, plans, models) and Artificial Analysis.

Status: untested
