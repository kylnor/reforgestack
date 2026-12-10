<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./mark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./mark-light.svg">
    <img alt="Reforge Stack" src="./mark-light.svg" width="48" height="48">
  </picture>
</p>

# Reforge Stack

**Pull it off the platform, or cut the bloat in place. Build it for real.**

Reforge Stack (v1.3) is an open-source 8-stage AI agent skill stack with two starting tracks:
- **Track A: Escape & Rebuild.** Pull a slow, locked-in app off Base44, Lovable, Bolt, Replit, or Bubble onto infrastructure you own.
- **Track B: Cut Bloat In-Place.** Keep your owned production stack (Next.js, Supabase, Postgres, Rails, Stripe, Vercel) while stripping dead packages, splitting god-files, hardening every API route, and rebuilding the UX.

Both tracks converge at Stage 2 and finish with fast, touch-friendly software teams can use without a training call.

- Site: [reforgestack.com](https://reforgestack.com) / [elorati.com/reforgestack](https://elorati.com/reforgestack/)
- License: MIT
- Works with: Claude Code, Codex, Antigravity, and any agent that reads `SKILL.md`

## Install

### Claude Code
```bash
git clone https://github.com/kylnor/reforgestack.git ~/.claude/skills/reforgestack
```

### Codex
```bash
git clone https://github.com/kylnor/reforgestack.git ~/.agents/skills/reforgestack
```

### Single-file (any AI)
Drop [`llms-full.txt`](./llms-full.txt) straight into your assistant or project instructions.

Then paste one line into your agent inside your repo:
```text
Run app-reforge Stage 0 on this repo. Tell me whether we are Track A or Track B before changing any code.
```

## What the 8 Stages Do

| Stage | Goal |
| --- | --- |
| **0. 5-Second Blind Test** | Inspect Screen #1 as an impatient stranger. Name the 50ms gut verdict, 2-second friction point, drop-off moment, and #1 biggest leak before touching code. |
| **1. Two-Track Cleanup** | **Track A (Escape):** strip platform SDKs, move to Workers/D1/R2/Cron, batch SQL reads, compile hot paths. **Track B (In-Place):** keep your working stack, drop dead packages, split 800+ line monoliths, fix payload/query drag, and lock down every API route with static auth audits. |
| **2. 4-Slot Cut List** | List every competing click per screen and cut until one clear next step wins. Collapse bloated tabs into 3 clear verbs, merge duplicate libraries, and add `Cmd+K` and Undo/Redo. |
| **3. Visual Flowcharts** | Turn hidden conditional logic and workflows into movable-box canvases with drag-to-wire connectors, inline `+` adds, simulation tracing, and a screenshot-worthy Plain-English Flight Check. |
| **4. Blank Page Kill** | Replace empty screens with starter recipes and 1-click clones. Add plain-English commands, local identity memory, Request Changes loops, Live Status Trackers, and outgoing webhooks. |
| **5. Desktop & Mobile Polish** | Kill `transition-all` and slow animations, add origin-aware popovers, instant tooltips, `16px` mobile inputs (kills iOS auto-zoom), hover gating, tactile `:active` scale, pinch-zoom canvases with `12px` tap slop, swipe drawers, and mobile drill-downs. |
| **6. Guides & Collaborator Diff** | Ship an in-app Help, Onboarding (starting above 0%), and Support hub plus Git-ready `HOW_TO_GUIDE.md` and `WHATS_CHANGED.md` pairing every change with its Why, run through `cutthetells`. |
| **7. Verify & Handoff** | Run unit tests, security audits, zero-error lint, fast production build, persistent preview, and a clean private Git handoff with zero leaked secrets. |

## Recommended Companion Skills

Reforge Stack works on its own and pairs with:
- [`cutthetells`](https://github.com/kylnor/cutthetells) (Cut the Tells) for stripping AI tells from docs and help copy without flattening voice
- `emil-design-eng` for desktop interaction craft, mobile touch engineering, and motion restraint
- `ux-copy` for clear labels, empty states, and inline errors

## Built by Elorati

Run Reforge Stack yourself for free under the MIT license. If your team outgrew Base44, Lovable, or Bolt, or needs a bloated production app rescued fast, visit [elorati.com](https://elorati.com) for a fixed-fee Reforge Sprint.
