---
name: reforgestack
description: Open-source 8-stage playbook to pull an existing or vibe-coded app (Base44, Lovable, Bolt, Replit, or legacy web app) off platform lock-in and rebuild it into a fast, touch-friendly, documented production app. Includes a 5-Second Blind Test, 4-slot Cut List, visual direct-manipulation flowcharts, mobile touch engineering, and Cut the Tells prose checks.
---

# Reforge Stack (v1.1)

An 8-stage playbook for pulling a slow, locked-in web app off its platform and rebuilding it into software non-technical teams can use without a training call.

Run the stages in order. Do not skip verification gates. Read `references/checklist.md` before finishing Stage 7.

## Composed Skills (Optional)

Load and apply these sibling skills at their designated stages when installed in your harness:
- **Stage 2 & 3:** `frontend-design` (visual restraint, typography, layout clarity)
- **Stage 4:** `ux-copy` (clear CTAs, empty states, inline errors)
- **Stage 5:** `emil-design-eng` (mobile touch ergonomics, custom easing, `:active` feedback, hover gating, required `| Before | After | Why |` review table)
- **Stage 6:** `cutthetells` (Cut the Tells: `cutthetells_scan.py scan`, judged rewrite, `compare` fidelity check, and reader review; add `--ban-emdash` if your house style bans em dashes)

## Strict Operating Rules

- **Zero generic advice.** Never write "improve your value prop" or "simplify navigation." Cite the exact screen, exact button label, exact word, and exact `Before -> After` change.
- **Preserve domain truth.** Keep real business rules, security boundaries, data integrations, and passing domain tests from the source app. Never throw away working business logic just to rewrite code.
- **Calm predictability over consumer gimmicks.** Skip variable-reward dopamine loops and artificial daily streaks in business or operations software. Build durable user assets (saved layouts, templates, global libraries, remembered identity) instead.

## Before Starting (Settle 3 Inputs Once)

Ask only what is missing and materially changes the result:
1. **Target runtime:** Default to standalone Cloudflare Workers + D1 + R2 + Cron (or the user's explicit target stack).
2. **Auth model:** Self-contained session auth (PBKDF2 + optional OAuth + TOTP 2FA) vs. external IdP.
3. **Data path:** Seeded/replicated from existing recipes or imports + JSON export/import utility, vs. live migration.

---

## Stage 0: The 5-Second Blind Test (Run Before Redesigning)

Inspect Screen #1 and the primary workflow as a cold, impatient stranger with 4 seconds of patience and 10 other tabs open. Write out four concrete lines before proposing any redesign:
1. **50ms scan:** What the eyes hit first and the instant gut verdict.
2. **2-second friction check:** The exact word, button, table column, or layout that creates confusion.
3. **Drop-off moment:** The exact second a busy user gives up or asks a coworker for help.
4. **#1 Biggest Leak:** The single structural problem costing the most time or trust.

---

## Stage 1: Extract and Accelerate (Platform Freedom + Speed)

Goal: zero vendor lock-in, sub-second page loads, and automated security boundaries.

1. **Remove platform SDKs and dead packages.** Audit `package.json` and drop unused starter bloat (unused UI primitives, 3D/map/editor libs, platform SDK wrappers).
2. **Replace platform storage with edge-native primitives.** Move entities to SQLite/D1 with explicit indexes and file uploads to R2/object storage with short-lived signed download URLs.
3. **Eliminate N+1 queries and JS-side counting.** Combine startup fetches into single batched queries and move counts/rollups to SQL `GROUP BY`.
4. **Compile hot read paths on publish.** For public/high-read artifacts (forms, pages, menus), compile immutable snapshots on publish with edge `Cache-Control` headers and version rollback.
5. **Lock down every server endpoint.** Add a static audit test (like `access.test.mjs`) proving every server function or API route outside an explicit `PUBLIC` allowlist requires authentication and record-level ownership checks.
6. **Replace platform timers with native Cron.** Move scheduled reminders, retries, and sweeps into Worker `scheduled` handlers.

---

## Stage 2: First-Principles Redesign (4-Slot Limit + Mandatory Cut List)

Goal: simplify the workspace around the 3 to 4 real jobs users actually do.

1. **Enforce the 4-slot choice limit and write a Cut List.** On every primary screen, list every competing element asking for a click (tabs, buttons, filters, toggles). Explicitly name what gets deleted, merged, or moved until only **one obvious next step** stands out.
2. **Group navigation by user job.** Use a persistent left rail (Operations, Authoring, Library, Workspace, Support) with live badges where action is needed.
3. **Collapse bloated builders into 3 clear verbs.** For example: `1. Build`, `2. Automate`, `3. Share & Configure`. Delete duplicate legacy tabs that edit the same data in an older style.
4. **Merge overlapping libraries.** If users ask "is X a field or a group?", put both under one `Library` screen with a clean switcher while keeping existing deep links working.
5. **Add speed primitives everywhere:**
   - Global `Cmd+K` / `Ctrl+K` Quick Jump command palette (and mobile search icon).
   - Undo / Redo (`Cmd+Z` / `Cmd+Shift+Z`), `Cmd+S` save, and local auto-draft recovery on refresh.
   - Keyboard navigation (`j` / `k`, `Esc`) in high-volume queues and split-pane inboxes.
6. **Move dangerous toggles off overview tables.** Delivery/live switches belong beside the workflow preview with a confirmation step, never on every row of a directory table.

---

## Stage 3: Visual Direct Manipulation and the Screenshot Artifact

Goal: whenever conditional logic or multi-step automation hides inside nested forms, make it a movable-box flowchart, and ensure the app produces at least one screenshot-worthy visual.

1. **Compile a pure, testable graph layer (`flowchart.js` + unit tests).** Keep graph building and layered auto-layout pure (zero React deps) so it runs in `node --test`.
2. **Collapse linear noise.** Group consecutive plain linear steps into compact Step cards so branching decisions stand out clearly.
3. **Make the canvas directly editable:**
   - Draggable cards with per-item saved layout + `Fit` and `Auto-arrange` buttons.
   - Drag-to-wire connector ports (plus a `+ Branch` shortcut button) that open an inline popover to create rules on the spot.
   - Inline `+` buttons on workflow edges to insert actions right where they happen.
   - Clicking a card opens only that card's focused inspector on the right.
4. **Add live simulation and Plain-English Flight Check.** Let users pick sample answers or outcomes to animate the active path, and render a numbered plain-English summary of everything that will fire (plus missing-config warnings).
5. **Ship a Screenshot Artifact.** Design at least one crisp visual surface (workflow chart, Flight Check card, or executive decision/status card) clean enough to screenshot straight into Slack, text, or a leadership update.

---

## Stage 4: Make It 10x Easier (Blank Page Kill + Closed Loops)

Goal: kill blank states, start users above 0%, and close broken operational loops.

1. **Blank Page Kill (starter recipes + 1-click clone).** Never drop users into an empty canvas. Provide 3 to 4 pre-wired domain recipes plus a 1-click clone picker, and seed realistic working examples locally.
2. **Plain-English command bar.** Add a deterministic local command parser (`nl-commands.js` + tests) that previews exact diffs before applying common edits.
3. **Start above 0% and remove end-user friction:**
   - Remember user identity fields locally across submissions (with a clear "Not you? Clear" escape hatch) plus draft autosave and URL prefill.
   - Put an **At-a-Glance Executive Summary Card** at the top of approval/review pages for 5-second mobile decisions.
   - Replace binary Approve/Decline dead-ends with a **Request Changes** loop that re-opens the submission inline and resumes the same thread on resubmit.
   - Give every submission a private zero-login **Live Status Tracker** (`/s/<token>`) showing live milestone progress (open loop) so end users stop pinging staff for updates.
4. **Open integration edge.** Add outgoing Webhook / Slack / Teams sync nodes with delivery logs and 1-click Retry in the inbox.

---

## Stage 5: Mobile Design-Engineering Pass

Run a full mobile design-engineering audit (reporting results in a `| Before | After | Why |` table) and fix every item:

1. **Kill iOS Safari input auto-zoom:** Force `font-size: 16px` on `input, select, textarea` under `768px`, add `viewport-fit=cover`, and set `touch-action: manipulation` on interactive controls.
2. **Gate hover and add press feedback:** Wrap `:hover` rules in `@media (hover: hover) and (pointer: fine)` and add `:active { transform: scale(0.97) }` with `140-160ms cubic-bezier(0.23, 1, 0.32, 1)`.
3. **Touch-native canvas gestures:** Set `touch-action: none` on interactive canvases, track active `pointerId` for multi-touch protection, support two-finger pinch-to-zoom, and use `12px` touch tap slop so finger taps never misfire as drags.
4. **Responsive mobile patterns:** Swap wide tables for touch-friendly mobile cards (`md:hidden`), turn split panes into true tap-to-open drill-downs with a Back bar, scope sub-headers so they never collide with the mobile top bar, disable HTML5 `draggable` on coarse pointers, and add a velocity swipe-to-dismiss mobile drawer (`velocity > 0.11`).
5. **Respect `prefers-reduced-motion`** by preserving opacity/color feedback while removing position/scale motion.

---

## Stage 6: Onboarding, Support, and Collaborator Diff

Goal: ship documentation inside the app and in Git that reads like a helpful human wrote it.

1. **In-app Help hub (`/help`) + dismissible Quick Start banner:**
   - Interactive Onboarding checklist that starts above 0% (first setup step pre-checked or live-detected) + role cards.
   - Searchable How-To Guide and Troubleshooting FAQ + Keyboard Shortcuts table.
   - Built-in "What Changed" tab with the **Why** right next to every change.
2. **Git-ready docs in `docs/`:**
   - `docs/HOW_TO_GUIDE.md`
   - `docs/WHATS_CHANGED.md` (crediting the original author's preserved work and pairing every change with its practical Why)
   - Updated `README.md` linking both docs.
3. **Prose quality gate (mandatory):** Run all four passes of `cutthetells` (`cutthetells_scan.py scan <file>`, judged rewrite, `cutthetells_scan.py compare <original> <revised>`, and reader review; pass `--ban-emdash` when your house style bans em dashes) across every doc and help file before shipping.

---

## Stage 7: Verify, Live Preview, and Clean Git Handoff

1. **Green checks:** Run unit tests, security/access audits, linter (`0 errors`), and production build.
2. **Persistent preview:** When sharing locally or over Tailscale, run the dev server under a user service (not an ephemeral shell) and verify HTTP `200`.
3. **Clean repo handoff (only when user approves):** Audit `.gitignore` so `.env*`, `.dev.vars*`, local DBs, and build output are never staged, push to a **private** repo if client/business data is present, invite collaborators, and draft a short plain-English handoff note.
