<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./mark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./mark-light.svg">
    <img alt="Reforge Stack" src="./mark-light.svg" width="48" height="48">
  </picture>
</p>

# Reforge Stack (v1.5)

**Turn a slow, bloated, or locked-in app into fast, touch-friendly software your team can use without a training call.**

Reforge Stack is a free, MIT-licensed 8-stage skill playbook for Claude Code, Codex, Antigravity, and any AI coding agent. It reads your repo, picks the right starting track, preserves your working business rules, and stops your agent from bolting on bloated features your app does not need.

Works on Base44, Lovable, Bolt, Replit, and Bubble escapes (Track A) or owned production codebases like Next.js, Supabase, Postgres, Rails, Django, Cloudflare, Stripe, and Vercel (Track B).

---

## Why "clean up this app" prompts backfire

Tell an AI coding agent to modernize a working app without guardrails and three things happen fast:

1. It rewrites healthy backend logic and breaks passing domain rules just to feel productive.
2. It gives vague UX advice ("simplify navigation") instead of naming the exact screen, button, and word causing drop-off.
3. It bolts on generic extras (draggable flowcharts on a simple tool, fake webhook screens on a standalone app, or stiff AI-written help docs).

Reforge Stack locks the agent into 8 ordered stages with hard verification gates and explicit skip rules.

---

## Install and run Stage 0 (zero code changed first)

Pick your agent, install the skill, and run Stage 0 first. Your agent audits the app and tells you whether you are Track A or Track B before editing a single file.

**Claude Code**
```bash
git clone https://github.com/kylnor/reforgestack.git ~/.claude/skills/reforgestack
```

**Codex**
```bash
git clone https://github.com/kylnor/reforgestack.git ~/.agents/skills/reforgestack
```

**Any other AI (single-file context)**
Drop [`llms-full.txt`](./llms-full.txt) straight into your assistant or project instructions.

**Run this prompt inside your repo:**
```text
Run app-reforge Stage 0 on this repo. Tell me whether we are Track A or Track B before changing any code.
```

**What happens next:**
1. Your agent runs the 5-Second Blind Test and names the exact friction point, drop-off moment, and biggest leak on Screen #1.
2. You confirm the track (Track A Escape or Track B In-Place) and the workflow tier (Tier 0, Tier 1, or Tier 2).
3. Your agent executes Stages 1 through 7 in order, checking every applicable box in [`references/checklist.md`](./references/checklist.md) before finishing.

---

## Two starting tracks that protect what already works

- **Track A: Escape & Rebuild.** For slow or locked-in apps built on Base44, Lovable, Bolt, Replit, or Bubble. Strips platform SDKs, moves storage to Cloudflare Workers + D1 + R2 + Cron (or your chosen stack), batches SQL reads, compiles hot paths, and locks down every server endpoint.
- **Track B: Cut Bloat In-Place.** For owned production stacks (Next.js, Supabase, Postgres, Rails, Django, Cloudflare, Stripe, Vercel). Keeps your working database, auth, billing, and passing domain tests intact while deleting dead packages, splitting 800+ line monoliths, trimming query/payload drag, and adding static endpoint auth audits.

Both tracks meet at Stage 2.

---

## New in v1.5: Live Persona Verification Loop (Smoke-User Gauntlet)

Green unit tests, clean builds, and a `200` on `/api/health` still let launch-day bugs slip past: broken custom SMTP, silent duplicate-email signup traps, broken password resets, or mobile layout collisions.

Stage 7 now requires a **Live Persona Verification Loop** against the deployed or staging URL before sign-off:

- **2 to 4 target-market personas:** Real buyer and end-user roles (such as a cold solo buyer on mobile `390x844`, a skeptical agency owner on desktop `1440x900`, and a zero-login end client opening a public link) run the live site like humans.
- **Mandatory disposable smoke-account test:** Registers a fresh `+smoke` account, checks real email delivery and confirmation, tests duplicate-email and wrong-password honesty, verifies login reload persistence and password reset, completes the core user job, checks mobile ergonomics, and cleans up the disposable data afterward.
- **Structured bug reports + hard `P0` gate:** Every finding logs `Persona & Viewport`, `Step & Route`, `Expected vs. Actual`, `Exact Evidence (URL, HTTP, Console)`, and severity (`P0 Blocker`, `P1 Friction`, `P2 Polish`). A bounded fix-and-reverify loop (max 3 rounds) blocks sign-off until `0` open `P0 Blocker` items remain.

---

## Visual workflows built for human brains (not forced on every tool)

Simple tools should never get a fake flowchart builder bolted on. When an app has complicated rules, delays, or branching logic hidden across settings screens, Stage 3 turns that workflow into a visual one built for human brains.

Stage 3 now enforces a **3-Tier Visual Mental Model** before writing a single line of diagram code:

- **Tier 0 (Simple linear tool, 3 or fewer obvious steps):** Skip flowcharts completely. Mark canvas items `N/A` and ship a clean Screenshot Artifact if sharing helps.
- **Tier 1 (Fixed non-obvious lifecycle like compliance, billing, delivery, or approvals):** Build a clean Visual Explainer with a Live Scenario Preview and a numbered Plain-English Flight Check. No draggable boxes, no pan/zoom canvas friction.
- **Tier 2 (User-authored branching, rules, or multi-step automation):** Build the full direct-manipulation canvas with a pure unit-tested graph compiler, auto-layout, draggable cards, drag-to-wire / inline `+` inserts, simulation tracing, and Flight Check.

Stage 4 adds the same discipline: plain-English command bars (with Before/After diff previews), Request Changes loops, zero-login Live Status Trackers, and outbound Webhook/Slack logs all carry explicit **Trigger conditions**. If your product does not need one, your agent marks it `N/A` with a 1-line reason instead of padding the UI.

---

## What all 8 stages deliver

| Stage | Outcome |
| --- | --- |
| **0. 5-Second Blind Test** | Names the 50ms gut verdict, 2-second friction point, drop-off moment, and #1 biggest leak citing exact UI labels before editing code. |
| **1. Two-Track Cleanup** | Escapes proprietary lock-in (Track A) or cuts monolith/package/query bloat in place (Track B), and adds a static auth and ownership audit test for every private route. |
| **2. 4-Slot Cut List** | Cuts competing clicks down to one obvious next step per screen, groups nav by user job, merges duplicate libraries, and adds `Cmd+K`, Undo/Redo, and `j`/`k` queue nav. |
| **3. 3-Tier Visual Workflows** | Picks Tier 0, Tier 1, or Tier 2 explicitly, makes complicated lifecycles or branching rules visual with live scenario previews and a Plain-English Flight Check, and ships a screenshot-worthy artifact. |
| **4. Blank Page Kill** | Replaces blank screens with starter recipes and 1-click clones, preserves user drafts locally, puts a 5-second Executive Summary Card atop review pages, and adds conditional power loops only where triggered. |
| **5. Desktop & Mobile Craft** | Runs `emil-design-eng`: kills `transition-all` and slow animations, enforces `16px` mobile inputs below `768px` (zero iOS focus zoom), gates hover to fine pointers, adds `:active` `scale(0.97)`, instant adjacent tooltips, mobile cards/drill-downs, swipe drawers, and reports every fix in a `Before / After / Why` table. |
| **6. Guides & Collaborator Diff** | Ships an in-app `/help` hub (Onboarding starting above 0%, FAQ, Shortcuts, What Changed) plus Git-ready `HOW_TO_GUIDE.md` and `WHATS_CHANGED.md`, run through all 4 passes of `cutthetells`. |
| **7. Live Persona Gauntlet & Handoff** | Exits 0 on tests, security audits, lint, and build, then runs 2 to 4 target-market personas and a disposable smoke-account test against the live URL (closing all `P0` blockers in a bounded loop) before clean Git handoff. |

---

## Built for / Not for

**Built for:**
- Teams stuck on Base44, Lovable, Bolt, Replit, or Bubble who want real ownership and sub-second loads.
- Founders and leads with a live Next.js, Supabase, Postgres, Rails, or Django app that works underneath but feels heavy, cluttered, or fragile on mobile.

**Not for:**
- Blank-page prototypes with no working domain logic or real users yet.
- One-prompt "rewrite everything without tests" requests. Stage 0 and the verification checklist are mandatory.

---

## Companion skills

Reforge Stack runs standalone and pairs cleanly with:
- [`cutthetells`](https://github.com/kylnor/cutthetells): 4-pass AI-tell scanner, judged rewrite, factual `compare` guard, and reader review for docs and help copy
- `emil-design-eng`: desktop interaction craft, mobile touch ergonomics, and motion restraint
- `ux-copy`: clear button labels, empty states, and inline errors
- `frontend-design` / `gemini-frontend-design`: visual hierarchy and typographic restraint

---

## Run it free (or have Elorati run a sprint for you)

Reforge Stack is open source under the MIT license. Clone it above and run Stage 0 on your repo today.

- Site: [reforgestack.com](https://reforgestack.com) / [elorati.com/reforgestack](https://elorati.com/reforgestack/)
- Need a team to escape Base44, Lovable, or Bolt, or rescue a bloated production app on a fixed fee? Visit [elorati.com](https://elorati.com) for a Reforge Sprint.
