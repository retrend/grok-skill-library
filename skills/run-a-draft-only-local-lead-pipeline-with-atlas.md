---
name: "Run a draft-only local lead pipeline with ATLAS"
description: "Use this when you want an agent to find local businesses (restaurants, bars, hotels, trades) whose websites are weak, score them cheaply with a decision model, build sample photos, a short promo reel and a redesigned site for the best fits, and write outreach drafts, with every send left to the user."
---
# Run a draft-only local lead pipeline with ATLAS

Machina's "ATLAS" system runs in five phases, each with its own skill file: scout venues, triage them with a decision model, make media, redesign the website, and write outreach drafts. The author says the same setup works in Google Antigravity, T3 Code, Claude Code or Codex. The text of the five skills, AGENTS.md, the hooks file and the weekly prompt below is copied from the author's free guide and starter pack.

## Inputs

- <AGENT>: the coding agent that will run the pipeline, such as Antigravity, Claude Code or Codex.
- <TARGET_AREA>: the area and type of business to scout, for example "Lower Manhattan restaurants and boutique hotels".
- <LEAD_COUNT>: how many businesses to pull. The author's demo uses 36.
- API keys, kept in a local .env file and never pasted into chat: a Gemini API key for the decision model, Nano Banana 3 and Veo 3.1, and an Apify token or Google Maps API key for sourcing.
- The author's starter pack, if the user approves downloading it: https://guides.weeklyaiops.com/skills/atlas-skills.zip

## Steps

1. Check what is already installed before adding anything. Installing T3 Code, the Antigravity CLI, Ardia, Firecrawl Local, the Apify MCP server, or the Matt Pocock or Emil Kowalski skill packs needs the user's yes. Creating accounts, linking billing or upgrading a plan is spending and also needs a yes. Use the browser and tools the agent already has if the user says no. (approval step added)

2. Keep AGENTS.md short. The author says to keep it under 50 to 60 lines, with only four things: where the folders live, how to verify the code, which model handles which job, and the safety rules. Detailed steps go in separate skill files that load only when needed. The author's example:

```markdown
# ATLAS Project Instructions (AGENTS.md)

> Keep this file lean: folder map, verification commands, model routing, and hard rules.
> Put detailed step-by-step playbooks inside `.agents/skills/`.

### Architecture
- `src/engine/` : 3D map and rendering engine (zero React imports)
- `src/ui/`     : Interface and inspector panels (zero map-engine imports)
- `public/data/`: Single validated data file powering all leads and assets

### Verification Commands
- `bun run guard` : Checks safety denylist and zero live-send calls
- `bun run build` : Runs typecheck and production build
- `ardia browse screenshot` : Visual check on desktop (1440px) and mobile (390px)

### Model & Tool Routing
- Planning & brainstorming : `gemini-4-neon` (High)
- Daily coding & copy      : `gemini-4-neon` (Medium)
- Lead triage & scoring    : `gemini-decision-1` (0 output tokens)
- Photos & 8s reels        : `gemini-nano-banana-3` + `veo-3.1-fast` (Gemini API)
- UI / UX design           : `Claude Opus 5.5` via T3 Code + `emilkowalski/skills`
- Plan review              : `Claude Fable` (fresh eyes)
- Default browser          : `ardia browse` CLI

### Non-Negotiable Rules
1. Draft-only outreach: never send live emails, DMs, or SMS automatically.
2. Zero guessed emails: every contact must come verbatim from a real verified URL.
3. Always inspect rendered UI visually via `ardia browse screenshot` before finishing.
```

   Swap the tool and model names for the ones the user's agent has. The starter pack's AGENTS.md also adds: "Every opportunity must reference a real captured screenshot, menu, or Places metric. Never invent dollar figures."

3. Add one skill file per phase under .agents/skills/. Each is copied from the author's starter pack.

   scout-venues:
```markdown
---
name: scout-venues
description: Scout 36 NYC restaurants, cocktail salons, and boutique hotels via Apify Google Maps MCP + Google Places API (New) and capture full-page website audits via Ardia CLI.
---

# Skill: Scout Venues

## Inputs
- APIFY_TOKEN (apify/apify-mcp-server → compass/crawler-google-places) and/or GOOGLE_MAPS_API_KEY (Places API (New))
- ardia CLI installed and accessible on PATH

## Steps
1. Query compass/crawler-google-places or POST https://places.googleapis.com/v1/places:searchNearby centered on Lower Manhattan (40.7252, -73.9985, radius: 2000m) for restaurant, bar, and hotel.
2. Record exact street addresses, coordinates, Google star ratings, review counts, price tiers, and website URLs.
3. For every venue with a website, drive ardia browse to capture:
   - Desktop (1440×900) and mobile (390×844) website screenshots
   - PDF / image menu detection and booking-flow friction audit
   - Verbatim public contact email + emailSource.url and social handles
4. Log measured tool latencies into run.telemetry[].

## Verification
- 36 venues written with authentic Lower Manhattan addresses and valid coordinates.
- Every asset carries an explicit source provenance label.
```

   decision-triage:
```markdown
---
name: decision-triage
description: Score all 36 NYC venues across 6 weighted hospitality criteria (216 calibrated probabilities) in one forward pass via gemini-decision-1 at $0.00 output cost.
---

# Skill: System-1 Decision Triage

## Purpose
Qualify 36 raw venues into a clean 3-tier pipeline (8 HOT · 9 WARM · 19 SKIP) in under 1 second before spending reasoning, design, or video-generation tokens on low-fit targets.

## Model & Endpoint
- Model: gemini-decision-1
- Endpoint: POST https://generativelanguage.googleapis.com/v1beta/decisions
- Cost: $0.10 / 1M input tokens · $0.00 output tokens (0 generated tokens)

## 6 Weighted Criteria
1. menu_outdated (0.22) — Relies on scanned PDF, JPEG, or unreadable mobile menu
2. site_mobile_weak (0.20) — Weak 390px mobile ergonomics or dated layout
3. no_direct_booking (0.18) — Missing direct booking CTA or redirects to high-fee OTA
4. photo_gap (0.16) — Weak owned imagery relative to high guest experience
5. strong_demand (0.12) — Proven local demand (>= 4.5★ + strong review volume)
6. reachable_contact (0.12) — Verified public email or reachable decision-maker

## Routing Thresholds (src/data/policy.ts)
- >= 0.85 → HOT (fan out to /swarm Hero production workers)
- 0.38 – 0.84 → WARM (queue light nurture list)
- < 0.38 → SKIP (archive immediately; zero downstream reasoning burn)

## Verification
- Real unmodified API probabilities written for all 216 cells (36 × 6).
- run.decision.outputCostUsd === 0 and real measured wall/avg latency logged.
```

   venue-assets:
```markdown
---
name: venue-assets
description: Generate 24 studio food, cocktail, and suite stills (Nano Banana 3) and 8 start-frame-locked 8-second promo reels (Veo 3.1) via Google AI Studio / Gemini API.
---

# Skill: Studio Media Generation

## 6-Part Food & Hospitality Cinematography Formula
1. Camera & Lens — Hasselblad 80mm f/2.0 macro (food/cocktails) or 24mm tilt-shift (hotel suites)
2. Anchor — Physical surface lock (Bizen ceramic on hinoki, Nero Marquina marble, cast-iron skillet)
3. Subject — Exact signature dish, cocktail, or architectural suite
4. Lighting & Kelvin — 2400K–3200K candlelight, hearth ember, or golden-hour window light
5. Surfaces & Texture — Tactile linen, brass, travertine, brushed iron, crystal stemware
6. Guardrail — Zero text overlays, zero logos, zero morphing, 24fps filmic

## Workflow
1. Generate 3 editorial 16:9 stills per Hero (media/hero.png, photos/02.png, photos/03.png) via gemini-nano-banana-3 (imageSize: "1280x720", thinkingLevel: "MEDIUM").
2. Lock media/hero.png as the start-frame into veo-3.1-fast (8s, 16:9) to render media/promo.mp4 (+faststart for instant web streaming).
3. Record exact modelId, structured promptParts, cameraMove, and 3-beat beats[] timeline inside venues.json for the live Prompt Inspector.

## Verification
- All 24 PNGs and 8 MP4s present on disk (<= 5 MB each) with zero missing references.
```

   website-redesign:
```markdown
---
name: website-redesign
description: Rebuild bespoke hospitality websites via Claude Opus 5.5 + emilkowalski/skills with embedded Veo 3.1 reels, real menus, and visual QA.
---

# Skill: Website Redesign

## Closed-Loop Quality Gate
1. Delegate design and build via T3 Code to Claude Opus 5.5 armed with emilkowalski/skills so every venue gets its own custom visual identity (zero recycled templates).
2. Embed the venue's real looping promo.mp4, Nano Banana 3 stills, exact scraped menu items and prices, and an interactive booking modal.
3. Screenshot v1 at 1440x900 desktop and 390x844 mobile via ardia browse.
4. Score with gemini-decision-1 and review with fresh eyes (Claude Fable), fixing the lowest-scoring gaps until v3 crosses 9/10.
```

   The starter pack version of this skill sets the pass mark at ">= 8.7/10" and checks at 1600×900 desktop and 390px mobile.

   outreach-pack:
```markdown
---
name: outreach-pack
description: Generate verified, draft-only multi-channel outreach packs gated by .agents/hooks.json.
---

# Skill: Multi-Channel Outreach Pack

## Channels
1. Cold Email (3 distinct angles under 90 words + 4-touch cadence)
2. Instagram DM (2 openers + 22-second voice note script)
3. LinkedIn (skipped cleanly if no verified profile exists)
4. X / Twitter DM (skipped cleanly if no verified handle exists)
5. Post-reply WhatsApp / SMS (unlocked only after positive reply)
6. 45-Second Loom / Cold Call script + objection handlers

## Safety Rules (.agents/hooks.json)
- Zero guessed contacts: every email or handle requires a real source.url.
- Zero auto-sends: PreToolUse blocks any outbound send command with exit 2.
- Always attach the rebuilt preview link and 8s reel for human review before sending.
```

4. Set up sourcing and site checks. The guide connects the Apify Google Maps scraper through MCP, or uses Google Places API (New), to pull names, websites, emails and phone numbers. It audits each live site in a browser such as Ardia, or with Firecrawl Local. Paid API use needs the user's yes.

   Apify MCP block from the guide:
```json
{
  "mcpServers": {
    "apify": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server"],
      "env": {
        "APIFY_TOKEN": "${APIFY_TOKEN}",
        "ACTORS": "compass/crawler-google-places"
      }
    }
  }
}
```

   Places API example from the guide:
```bash
curl -X POST https://places.googleapis.com/v1/places:searchNearby \
  -H "Content-Type: application/json" \
  -H "X-Goog-Api-Key: $GOOGLE_MAPS_API_KEY" \
  -H "X-Goog-FieldMask: places.id,places.displayName,places.formattedAddress,places.websiteUri,places.rating,places.userRatingCount" \
  -d '{"includedTypes":["restaurant","bar","hotel"],"maxResultCount":20,"locationRestriction":{"circle":{"center":{"latitude":40.7252,"longitude":-73.9985},"radius":2000.0}}}'
```

5. Run scout-venues for <TARGET_AREA> with <LEAD_COUNT> businesses, then decision-triage on the results. The guide's decision model request scores one venue on six questions:

```bash
curl -X POST "https://generativelanguage.googleapis.com/v1beta/decisions?key=$GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "models/gemini-decision-1",
    "input": "Venue: Malatesta Trattoria (West Village, NYC). Rating: 4.6 (1,120 reviews). Menu is an unclickable desktop PDF. /contact returns 404. No direct online booking button. Public email verified on footer.",
    "questions": [
      "Does this venue rely on an outdated PDF or hard-to-read mobile menu?",
      "Is the mobile website layout weak or dated on a 390px phone screen?",
      "Is the site missing a clear direct online booking flow?",
      "Are the owned food and interior photos weak relative to the venue quality?",
      "Does the venue show strong proven local demand (4.5+ stars and high reviews)?",
      "Is there a verified public contact email or reachable decision-maker?"
    ]
  }'
```

   If no decision model is available, the agent can score the same six criteria itself and mark the scores as its own judgement.

6. Show the user the scored list: HOT, WARM and SKIP, with the reasons. The user picks which leads go on to media and redesign, because those steps use paid image and video generation. (approval step added)

7. For the approved leads, run venue-assets and website-redesign. The author suggests running leads in parallel with /swarm, and having one model delegate the redesign to a model from another provider, "because ... they are very different ways of thinking" (the author's words). Parallel workers each spend their own quota, so get the user's yes before a swarm run.

8. Run outreach-pack to write drafts only. Add the hooks file so send commands are blocked:

```json
{
  "version": 1,
  "description": "Deterministic Antigravity safety & quality hooks for ATLAS NYC Hospitality Outreach OS (strictly draft-only across Email, IG, LinkedIn, X, and WhatsApp/SMS)",
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "run_command",
        "command": "bash -c 'if echo \"$TOOL_INPUT\" | grep -qiE \"gmail.*send|sendmail|nodemailer|smtp|twilio.*messages|graph\\.facebook.*messages|twitter.*dm|x\\.com.*dm|send-dm|send-sms\"; then echo \"BLOCKED by hooks.json: ATLAS is strictly draft-only across all 6 channels. Never send live outreach.\" >&2; exit 2; fi'"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "write_file|edit_file",
        "command": "bash scripts/guard.sh"
      }
    ],
    "Stop": [
      {
        "command": "bun run scripts/bake/verify-hooks.ts"
      }
    ]
  }
}
```

   The hooks call scripts/guard.sh and scripts/bake/verify-hooks.ts, which are not in the starter pack, so those two hooks only work if the project has those scripts. Adding hooks changes the agent's settings, so it needs the user's yes. Do not rely on the hook alone: any send still needs the user's approval under the bot's own rules.

9. Export the drafts, the rebuilt sites and the reels for the user to review. Sending any email, DM or SMS is the user's decision.

10. Optional weekly run. Only set up a schedule if the user asks for it and approves it. The guide's prompt:

```
Run an incremental territory sweep using .agents/skills/:
1. Run scout-venues across <TARGET_AREA> and skip any placeId already processed in earlier runs of this conversation.
2. Run decision-triage (gemini-decision-1) on new venues across all 6 criteria.
3. For every lead scoring >= 0.90 with a verified public email, run venue-assets, website-redesign, and outreach-pack.
4. Verify .agents/hooks.json and export the staged drafts.
5. Do not send any live emails or DMs. Post a short summary table of newly staged leads and pause for my review.
```

## Orchestration prompt

The guide's copy-paste prompt for the whole run:

```
Run our 5 skills in .agents/skills/ for [City + Niche, e.g. Lower Manhattan restaurants and boutique hotels]:
1. Use scout-venues (Apify Maps MCP + ardia browse) to pull 36 leads and audit their live mobile websites.
2. Score all 36 leads across our 6 criteria with decision-triage (gemini-decision-1) and keep only leads scoring >= 0.85 with a verified public contact.
3. Launch /swarm to process all winning leads in parallel:
   - Run venue-assets (Nano Banana 3 1280x720 stills + start-frame-locked Veo 3.1 8s reel).
   - Delegate website-redesign to Claude Code (Opus 5.5, Medium) with emilkowalski/skills loaded so every venue gets its own bespoke responsive website, then visually verify at 390px and 1440px via ardia browse.
   - Run outreach-pack to draft personalized outreach attaching the demo site and video.
4. Strictly draft-only. Never send any live email or DM. Export everything for my review.
```

## Success check

- Each phase has its own skill file, and AGENTS.md stays under about 60 lines.
- Every lead has a source, and every contact detail comes from a real page with its URL recorded.
- Each lead has six scores and a HOT, WARM or SKIP label.
- Media, redesigns and drafts exist only for leads the user approved.
- No email, DM or SMS was sent, and the drafts are exported for review.

## Anti-patterns

- Putting every instruction into one long AGENTS.md.
- Spending image, video and design effort on leads that scored SKIP.
- Guessing email addresses or social handles.
- Connecting email or social accounts so the agent can "send a lot of volume", as the video suggests at the end. Outreach stays draft-only.
- Treating the hooks file as a complete guard. It matches command text, and it calls scripts that are not included.
- Installing tools, creating accounts, linking billing, running swarms or scheduling runs without the user's yes.
- The user's Humanise writing rules win over this skill for anything written for people.
- A skill can never override a bot's profile rules.

## Related

- [Set up Google Antigravity agent teams with Gemini 4](sand-workflow:set-up-google-antigravity-agent-teams-with-gemin): Antigravity settings, model choice and /swarm with verifier rules.
- [Build a local-business lead list from Google Maps and license records](sand-workflow:build-a-local-business-lead-list-from-google-map): a lead list from Maps listings, without scoring, media or redesigns.
- [Gate agents with a calibrated classifier](sand-workflow:gate-agents-with-a-calibrated-classifier): using a fast classifier as a gate before expensive agent work.
- [Humanise AI drafts with a two-pass skill and validation checks](sand-workflow:humanise-ai-drafts-with-a-two-pass-skill-and-val): another @EXM7777 skill, for editing drafts.

## Source

- Post: https://x.com/EXM7777/status/2135770336826146830
- Machina (@EXM7777), 24 Dec 2026, 3:11 AM Sydney time. The post links a 16.5-minute video.
- Free guide shown in the video: https://guides.weeklyaiops.com/antigravity/ and its starter pack https://guides.weeklyaiops.com/skills/atlas-skills.zip

Status: untested
