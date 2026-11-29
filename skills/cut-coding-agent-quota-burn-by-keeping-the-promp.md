---
name: Cut coding-agent quota burn by keeping the prompt cache warm
description: >-
  Use this when a coding agent (Antigravity, Gemini, T3 Code or similar) burns
  through its usage quota too fast and you want to cut cost per hour through
  prompt cache hits, batched code reads and capped tool output, without changing
  models.
---

Stretch a coding agent's usage quota by stopping three kinds of waste: prompt cache misses, whole-file reads and oversized tool replies. The source ran Gemini 4 Neon (high) in Antigravity and the T3 Code app on Windows, on a $200 Ultra plan. The method should carry over to any agent whose provider caches prompts, but the timings below are Gemini's and need checking for other models.

The author warns that his setup is custom and that readers should test it on their own work. His figures come from his own telemetry and haven't been checked independently. The method saves quota. It doesn't make the code more correct, so keep a review step.

## Inputs
- `<AGENT_APP>`: the coding agent and harness, for example Antigravity or T3 Code.
- `<MODEL>`: the one model you'll use for each thread.
- `<CACHE_TTL>`: how long the provider keeps an idle prompt cache. The source measured about 120 seconds for Gemini.
- `<REPOS>`: the codebases the agent works in.
- Usage telemetry: cost per hour, cached and uncached input tokens, cache breaks per hour. If your app doesn't show these, see step 1.

## Steps

1. **Measure first.** Record a baseline for one normal working session: spend per hour, uncached input tokens per hour, cache breaks per hour, cache-rewrite cost per hour and cache reuse ratio. Without a baseline you can't tell which change helped. (If your app shows no cache figures, use the provider's billing or usage export. Added, not in source.)

2. **Use one model per thread.** Pick `<MODEL>` at the start of a thread and keep it until the thread ends. Switching models mid-session resets the cached prompt prefix, and the next turn pays full price for the whole context. Start a new thread when you need another model.

3. **Find the cache cliff.** In the telemetry, look at how long the session sat idle before each cache miss. The source found misses spiking just past two minutes idle, which matches Gemini's roughly 120-second cache life. Note your own `<CACHE_TTL>`.

4. **Check in before the cache expires.** When the agent starts a long shell command (a build, test run or install), have it check the command's progress every 90 seconds, or about three quarters of `<CACHE_TTL>`. Each check is a small turn that keeps the cached prefix alive. Waiting silently for a ten-minute build lets the cache expire, and the next turn rewrites it. Put this in the agent's rules, for example:

   ```text
   When a shell command runs longer than 60 seconds, check its status every 90 seconds until it finishes. Don't wait silently for longer than 90 seconds.
   ```
   (The rule wording is added, not in source. The source gives only the 90-second interval.)

5. **Stop whole-file reads and serial greps.** Put a local code-index tool in front of `<REPOS>`, reached over MCP (Model Context Protocol, the standard way to plug tools into an agent). The agent then asks for exact line ranges and symbol traces in one batched call instead of opening files one at a time. The source's version, called Loom, is custom and not public. It:
   - keeps a live Tree-sitter syntax tree and call graph of the code in memory
   - tracks which code slices are already in the agent's context and doesn't re-send unchanged lines
   - lets the agent make edits across several files in one call, addressing lines by a hash instead of rewriting big blocks

   The author says it's close to Claude Code's code mode (code.claude.com/docs/en/code-mode) or a similar tool from "PI". Look for an existing tool with these features before building one. Installing or running one is outside code, so Steven approves it first.

6. **Nudge the agent onto the tool.** Add a small hook or rule that steers the agent back to the code-index tool whenever it tries a raw file read or grep on source files. Agents drift back to raw reads without one. For example:

   ```text
   For source code, use the code-index tool to fetch line ranges, symbols and call traces. Don't open whole source files or run grep across the repo. Raw reads are fine for config, logs and docs.
   ```
   (Example wording added, not in source.)

7. **Cap tool output size.** Find the size at which your agent app stops putting a tool reply inline and writes it to a file. In the source's setup this happened above about 30 KB, and the agent then spent extra turns reading the file. Hard-cap every MCP tool's inline reply below that limit. The source used 8.5 KB.

8. **Skip schema loading on turn one.** If tool schemas load lazily, the agent spends its first turn fetching them every session. Put a one-line syntax card for each tool in the agent's rules so it can call tools straight away. For example:

   ```text
   loom.read(path, start, end) | loom.symbol(name) | loom.trace(name, depth) | loom.edit(path, line_hash, new_text)
   ```
   (Example card added, not in source. The source doesn't give its card or Loom's real function names.)

9. **Keep a review agent.** After every piece the agent says is finished, run a separate review agent, ideally on a different model. The source used GPT 6.2 Sol (high) or Astra 6.2 (xhigh). The savings stretch usage. They don't reduce bugs.

10. **Measure again.** Repeat the step 1 session and compare each figure. Keep only the changes that moved a number.

## Source's reported results
These are the author's own figures and are unverified:
- Cache breaks fell from 46.6 to 8.5 an hour.
- Cache-rewrite waste fell from $28.17 to $5.77 an hour.
- Cache reuse rose from 10.1x to 20.1x.
- Uncached input fell from 17.73M to 3.54M tokens an hour.
- From his chart: live Gemini spend fell from $68.71 to $29.12 an hour over 8.8 active hours, and planner steps fell from 692 to 305 an hour.

## Success check
- Uncached input tokens an hour and cache breaks an hour are clearly below the step 1 baseline.
- Tool replies never spill to disk.
- The review agent finds no more problems than it did before the changes.

## Anti-patterns
- Copying the numbers or the 90-second interval without measuring your own model's cache life.
- Switching models mid-thread to save a little on one turn.
- Sending pointless check-in turns when nothing is running. Check-ins are only worth it during long commands.
- Installing an unvetted MCP server or hook. Treat any install as outside code that needs Steven's approval.
- Dropping the review step because usage went down.
- A skill never overrides a bot's profile rules. If a step here conflicts with one, the profile wins.

## Related
- `set-up-google-antigravity-agent-teams-with-gemin`: setting up Antigravity agent teams.
- `finish-long-tasks-with-a-seven-layer-harness`: harness design for long agent runs.
- `go-depth-first-before-parallelizing-agents`: run one agent well before adding more.

## Source
- Post: https://x.com/diakou/status/2126834640677634283 by @diakou (Diakou), 29 Nov 2026, 11:24 AM Sydney.
- Earlier post in the thread, with the telemetry chart: https://x.com/diakou/status/2126673163442397468, 29 Nov 2026, 12:42 AM Sydney.

Status: untested
