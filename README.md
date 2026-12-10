<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./mark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./mark-light.svg">
    <img alt="Reforge Stack" src="./mark-light.svg" width="48" height="48">
  </picture>
</p>

# Reforge Stack

**Pull it off the platform. Build it for real.**

Reforge Stack is an open-source 8-stage AI agent skill stack for pulling slow, locked-in apps (Base44, Lovable, Bolt, Replit, or legacy internal web apps) off their platform and rebuilding them into fast, touch-friendly software you own.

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

## What the 8 Stages Do

| Stage | Goal |
| --- | --- |
| **0. 5-Second Blind Test** | Inspect Screen #1 as an impatient stranger. Name the 50ms gut verdict, 2-second friction point, drop-off moment, and #1 biggest leak before touching code. |
| **1. Extract & Accelerate** | Strip platform SDK lock-in and dead npm packages. Move to edge-native Cloudflare Workers, D1, R2, and Cron with batched SQL reads, compile-on-publish artifacts, and static auth audits. |
| **2. 4-Slot Cut List** | List every competing click per screen and cut until one clear next step wins. Collapse bloated tabs into 3 clear verbs, merge duplicate libraries, and add `Cmd+K` and Undo/Redo. |
| **3. Visual Flowcharts** | Turn hidden conditional logic and workflows into movable-box canvases with drag-to-wire connectors, inline `+` adds, simulation tracing, and a screenshot-worthy Plain-English Flight Check. |
| **4. Blank Page Kill** | Replace empty screens with starter recipes and 1-click clones. Add plain-English commands, local identity memory, Request Changes loops, Live Status Trackers, and outgoing webhooks. |
| **5. Mobile Touch Polish** | Force `16px` mobile inputs (kills iOS auto-zoom), gate `:hover` to fine pointers, add tactile `:active` scale, touch-native pinch-zoom canvases with `12px` tap threshold, swipe drawers, and mobile drill-downs. |
| **6. Guides & Collaborator Diff** | Ship an in-app Help, Onboarding (starting above 0%), and Support hub plus Git-ready `HOW_TO_GUIDE.md` and `WHATS_CHANGED.md` pairing every change with its Why, run through `cutthetells`. |
| **7. Verify & Handoff** | Run unit tests, security audits, zero-error lint, fast production build, persistent preview, and a clean private Git handoff with zero leaked secrets. |

## Recommended Companion Skills

Reforge Stack works on its own and pairs with:
- [`cutthetells`](https://github.com/kylnor/cutthetells) (Cut the Tells) for stripping AI tells from docs and help copy without flattening voice
- `emil-design-eng` for mobile touch engineering and motion restraint
- `ux-copy` for clear labels, empty states, and inline errors

## Built by Elorati

Run Reforge Stack yourself for free under the MIT license. If your team outgrew Base44, Lovable, or Bolt and wants a fixed-fee Reforge Sprint, visit [elorati.com](https://elorati.com).
