---
name: Tune a local AI model to your machine in one hour
description: >-
  Use this when a local model runs slowly or won't load in Ollama, LM Studio or
  packaged llama.cpp, or a new open model just dropped: audit the machine, find
  its memory wall, do the fit math, and have a coding agent build from source
  and tune one flag at a time against a fixed benchmark.
---

# Tune a local AI model to your machine in one hour

Use this when a local model runs slowly or won't load in Ollama, LM Studio or a packaged llama.cpp, or when a new open model has just come out. A coding agent builds the inference engine from source, finds the one limit on your machine, and tunes one setting at a time against a fixed benchmark. You end up with a single launch script and an OpenAI-compatible endpoint.

The author's core claim is that tools built to run on every machine are tuned for none, and that the defaults hide your machine's real limit. Every machine has one wall:
- On a gaming PC it's usually VRAM.
- On a Mac it's usually how much memory macOS lets the GPU use, about 18 GB of 24 GB by default.
- On a mini PC it's usually memory bandwidth.

So start with the question "What is the wall on my machine, and what's the best model that fits behind it?" rather than "Which model should I run?"

## Inputs

- `<MACHINE>`: the computer that will run the model. It needs its own GPU or unified memory. A cloud box with no GPU isn't a fit.
- `<MODEL>`: the model to run, with its quant sizes from the download page.
- A coding agent with terminal access on `<MACHINE>`.
- About an hour, with the model download started first.

## Two numbers to understand first

1. Capacity: everything the GPU needs has to fit in the memory it's allowed to use. That means the model weights (the file size is the memory size), the KV cache (which grows with context), compute buffers (usually 1 to 2 GB), and any extras such as a draft model, vision encoder or MTP head. If it doesn't fit, swap decides your speed.
2. Bandwidth: each token reads the active weights from memory, so the rough ceiling is:

```text
max tokens/sec ≈ memory bandwidth ÷ bytes read per token
```

That's why a mixture-of-experts (MoE) model can be fast. It stores many parameters but reads only the active experts for each token. Capacity depends on total size. Speed depends on the active part.

## Steps

### Minutes 0 to 10: audit the machine

1. Run the audit commands, or have the agent run them.

Mac:

```text
sysctl -n machdep.cpu.brand_string hw.memsize iogpu.wired_limit_mb
system_profiler SPHardwareDataType
memory_pressure | tail -1
```

Linux with NVIDIA:

```text
nvidia-smi
free -h
lscpu
```

The source gives no Windows commands. On Windows, have the agent find the GPU model, VRAM, RAM and CPU core count, and treat its commands as unchecked. (Windows note added, not in source.)

2. Write down answers to three questions:
   - What do I use local AI for? Coding agents need fast generation. Document tools need fast prompt processing and long context. Chat needs a quick first token.
   - How much context do I need? Most people never go past 16K, and every extra token costs memory.
   - What's the slowest thing I've been putting up with? That's the real target.

### Minutes 10 to 20: do the fit math

3. Take the GPU memory limit, subtract 2 to 3 GB for the KV cache and buffers, and subtract any extras. What's left is the budget for the model core. Pick the largest quant that fits under it. Lower quants lose some quality. Swapping loses everything.
4. If nothing fits, try these in order:
   - Raise the GPU limit. This is Mac only, and you must leave at least 4 GB for the OS.
   - Drop one quant level.
   - Move some MoE experts to the CPU with `--n-cpu-moe`. It works but slows every token.
5. Work out the bandwidth ceiling. Stop tuning at about 80% of it.

### Minutes 20 to 50: give the agent the loop

6. Paste this prompt into the agent with your audit output and answers. Quoted with the slots converted:

```text
You are my inference engineer. Here is my machine: <AUDIT_OUTPUT>.
My use case: <USE_CASE>. Context I need: <CONTEXT>.
Goal: run <MODEL> as fast as possible for that use case, with an
OpenAI-compatible endpoint.

Rules:
1. Build the inference engine from source for my hardware.
2. Measure a baseline with default flags before changing anything.
3. Change one variable at a time. Benchmark 3 fixed prompts every time
   (one code, one prose, one list), 400 tokens each, temperature 0.
   Keep a change only if it wins.
4. Watch memory pressure. If the system swaps, the result doesn't count.
5. Find the one thing that limits this machine and explain it to me.
6. Stop when two changes in a row don't help.
7. Give me one launch script and a table of every run, failures included.
```

7. Why the rules matter, from the source:
   - A fresh build is the only way to run a brand-new model on day one, because packaged tools lag.
   - Without a baseline, every improvement is a guess.
   - Changing two things at once hides which one helped. Fixed prompts keep runs comparable.
   - Default tools never say when the system is swapping.
   - Step 5 is how you learn your machine.
   - Step 6 stops endless polishing.
   - The failures in the table are the most valuable part.
8. While it runs, read what the agent finds, run any command that needs your password yourself, and ask "why" when a result surprises you.

### Minutes 50 to 60: lock it in

9. You should end with one launch script. The author's, for Qwen4-35B-A3B on a 24 GB MacBook Pro M5 (shown as an example only):

```text
#!/bin/zsh
# Once per boot: sudo sysctl iogpu.wired_limit_mb=20480
llama-server --port 8080 \
  -m Qwen4-35B-A3B-UD-IQ3_XXS-00001-of-00002.gguf \
  -md mtp-Qwen4-35B-A3B-Q4_0.gguf \
  --spec-type draft-mtp --spec-draft-n-max 2 \
  -fa on -lzm on -ncmoe 0 -t 4 -np 1 \
  -c 32768 -ctk q8_0 -ctv q8_0
```

10. Point your editor, coding agent and scripts at `http://localhost:8080/v1`. It uses the same API as OpenAI.
11. Rerun the benchmark after each engine update, and replay the hour when a new model drops.

## The llama.cpp flags in plain words

- `-fa on`: flash attention, a faster and leaner way to compute attention. Almost always on.
- `-lzm on`: lazy mode. It keeps big lookup tables on the SSD and reads rows on demand.
- `-ncmoe N`: keeps the MoE experts of the first N layers on the CPU. It saves GPU memory but costs speed, so use it only if nothing else fits.
- `-t 4`: CPU threads. On Apple Silicon, match your performance cores. More isn't better.
- `-np 1`: one parallel slot. The default reserved memory for 4 users.
- `-c 32768`: context length in tokens. Bigger costs memory.
- `-ctk q8_0 -ctv q8_0`: stores the KV cache at 8-bit instead of 16. It halves the memory with almost no quality cost.
- `-md <file>`, `--spec-type draft-mtp`, `--spec-draft-n-max 2`: use the model's own multi-token prediction (MTP) head to guess up to 2 tokens ahead.
- `iogpu.wired_limit_mb`: the macOS GPU memory limit. Raise it carefully. It resets on reboot, or you can set it back to 0.

## What the author found (one machine, unverified)

- Ollama and Homebrew llama.cpp both refused the day-old model. A fresh build took 45 seconds.
- The default build ran at 28.8 tokens per second with 6% of memory free. It had quietly moved part of the model to the CPU.
- Turning on MTP while memory was tight caused swapping and dropped speed to 10.1 tokens per second, three times slower.
- After raising the GPU limit to 20 GB, using a smaller quant and a 4-bit MTP head, and adding an 8-bit KV cache, it averaged 43.7 tokens per second (50.1 peak) at 32K context, in about 35 minutes.
- MTP helped code most. The author reports 79% of its guesses accepted on code against 53% on prose.
- These didn't help on that machine: more expert layers on the CPU, drafts longer than 2 tokens, a draft confidence cut-off, 6 threads instead of 4, and 16K context instead of 32K. The author says this list will differ on your machine.

## Success check

- No swapping during the benchmark.
- You can explain your machine's wall in one sentence.
- A launch script and a table of every run, failures included.
- Beating your own default baseline. The author's game levels are 50% over baseline and 70% of the bandwidth ceiling.
- A real task from your own work run on the result and reviewed. The author's 3-bit setup wrote correct code but one wrong test.

## Anti-patterns

- Copying someone else's flags. The method transfers. The numbers won't.
- Turning on speculative decoding or MTP before the model fits with room to spare.
- Changing several settings in one run.
- Leaving under 4 GB for the OS on a Mac, or keeping heavy apps open during long sessions.
- Treating a local model as a frontier replacement. The author still uses a frontier model for hard reasoning and long agent runs.
- Running the build, model downloads, `sudo` commands or system setting changes on Steven's computer without his yes for that machine. The agent should hand any password command to Steven to run. A skill can never override a bot's profile rules.
- Trusting the GPU and mini PC advice as tested. The author only measured one Mac and calls the rest hypotheses.

## Source

- Post: https://x.com/mfranz_on/status/2129367719149519309
- Article: "How to fix your entire Local AI setup in 1 hour", by Marco Franzon (@mfranz_on), 6 Dec 2026, 11:10 AM Sydney time.
- The model names, quant sizes and speeds are as the author reported them for Qwen4-35B-A3B. I haven't checked them.

Status: untested
