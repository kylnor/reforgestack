---
name: app-reforge
description: End-to-end 8-stage playbook with two starting tracks: pull a locked-in app (Base44, Lovable, Bolt, Replit) off its platform (Track A) or cut bloat inside an existing owned codebase (Track B), then rebuild it into a fast, touch-friendly, documented production app. Includes a 5-Second Blind Test, 4-slot Cut List, 3-tier visual mental-model workflows (only adding direct-manipulation canvases when users author branching logic), desktop and mobile design engineering, Cut the Tells prose checks, and a Live Persona Verification Loop (Smoke-User Gauntlet) before sign-off.
---

# App Reforge (v1.5)

An 8-stage playbook with two starting tracks: pull a slow, locked-in app off its platform (Track A) or cut bloat inside an existing owned codebase (Track B), then rebuild the experience into software teams can use without a training call.

Run the stages in order. Do not skip verification gates. Read `references/checklist.md` before finishing Stage 7. Where a stage lists a **Trigger condition**, apply it only when the app actually meets that condition; otherwise mark it `N/A` with a 1-line reason instead of bolting on unused chrome.

## Composed Skills

Load and apply these sibling skills at their designated stages (when installed in your harness):
- **Stage 2 & 3:** `frontend-design` or `gemini-frontend-design` (visual restraint, typography, layout clarity)
- **Stage 4:** `ux-copy` (clear CTAs, empty states, inline errors)
- **Stage 5:** `emil-design-eng` (desktop interaction craft plus mobile touch ergonomics, custom easing, origin-aware popovers, instant adjacent tooltips, `:active` feedback, hover gating, required `| Before | After | Why |` review table)
- **Stage 6:** `cutthetells` (all 4 passes: `cutthetells_scan.py scan --ban-emdash`, judged rewrite, `compare` fidelity check, and reader review) and `kyleizer`

## Strict Operating Rules

- **Zero generic advice.** Never write "improve your value prop" or "simplify navigation." Cite the exact screen, exact button label, exact word, and exact `Before -> After` change.
- **Preserve domain truth.** Keep real business rules, security boundaries, data integrations, and passing domain tests from the source app. Never throw away working business logic just to rewrite code.
- **Calm predictability over consumer gimmicks.** Skip variable-reward dopamine loops and artificial daily streaks in business or operations software. Build durable user assets (saved layouts, templates, global libraries, remembered identity) instead.

## Before Starting (Pick Track + Settle Missing Inputs Once)

Auto-detect the starting track from the repository and ask only what is missing and materially changes the result:

1. **Starting Track:**
   - **Track A: Escape and Rebuild.** Use for slow or locked-in apps built on Base44, Lovable, Bolt, Replit, Bubble, or other proprietary app builders.
   - **Track B: Cut Bloat In-Place.** Use for apps already running on an owned stack (Next.js, Supabase, Postgres, Rails, Django, Cloudflare, Stripe, Vercel, or similar) that accumulated dead packages, god-files, or UI sprawl.
2. **If Track A (Escape and Rebuild), settle 3 migration inputs:**
   - **Target runtime:** Default to standalone Cloudflare Workers + D1 + R2 + Cron (or the user's explicit target stack).
   - **Auth model:** Self-contained session auth (PBKDF2 + optional OAuth + TOTP 2FA) vs. external IdP.
   - **Data path:** Seeded/replicated from existing recipes or imports + JSON export/import utility, vs. live migration.
3. **If Track B (Cut Bloat In-Place), settle 3 scope inputs:**
   - **Stack lock:** Confirm the existing runtime, database, auth, and billing stack stay intact (no greenfield rewrite).
   - **Live boundaries:** Flag any unpriced AI/compute routes, unapplied migrations, or live health gaps to verify before redesigning.
   - **Delivery shape:** Single branch vs. stacked PRs (recommended for live production repos).

---

## Stage 0: The 5-Second Blind Test (Run Before Redesigning)

Inspect Screen #1 and the primary workflow as a cold, impatient stranger with 4 seconds of patience and 10 other tabs open. Write out four concrete lines before proposing any redesign:
1. **50ms scan:** What the eyes hit first and the instant gut verdict.
2. **2-second friction check:** The exact word, button, table column, or layout that creates confusion.
3. **Drop-off moment:** The exact second a busy user gives up or asks a coworker for help.
4. **#1 Biggest Leak:** The single structural problem costing the most time or trust.

---

## Stage 1: Platform Freedom or In-Place Cleanup (Pick One Track)

Run **Track A** or **Track B** based on the repo. Both tracks converge at Stage 2 with fast loads, zero dead bloat, and automated security boundaries.

### Track A: Extract and Accelerate (Escape Platform Lock-In)

Goal: zero vendor lock-in, sub-second page loads, and automated security boundaries.

1. **Remove platform SDKs and dead packages.** Audit `package.json` and drop unused starter bloat (unused UI primitives, 3D/map/editor libs, platform SDK wrappers).
2. **Replace platform storage with edge-native primitives.** Move entities to SQLite/D1 with explicit indexes and file uploads to R2/object storage with short-lived signed download URLs.
3. **Eliminate N+1 queries and JS-side counting.** Combine startup fetches into single batched queries and move counts/rollups to SQL `GROUP BY`.
4. **Compile hot read paths on publish.** For public/high-read artifacts (forms, pages, menus), compile immutable snapshots on publish with edge `Cache-Control` headers and version rollback.
5. **Lock down every server endpoint.** Add a static audit test (like `access.test.mjs`) proving every server function or API route outside an explicit `PUBLIC` allowlist requires authentication and record-level ownership checks.
6. **Replace platform timers with native Cron.** Move scheduled reminders, retries, and sweeps into Worker `scheduled` handlers.

### Track B: Cut Bloat and Harden In-Place (Owned Codebase)

Goal: strip accumulated bloat and monolith drag without rewriting a working production stack.

1. **Keep the working engine intact.** Preserve the owned framework, database, auth provider, billing rules, and passing domain tests. Never replace a healthy stack just to start fresh.
2. **Cut dead code and dependency bloat.** Audit `package.json` and `src/` to remove unused dependencies, orphan routes, stale feature flags, dead scripts, and duplicate helper/UI components.
3. **Split god-file monoliths.** Break oversized 800+ line pages, wizards, or controllers into focused feature components and pure testable domain modules while keeping external contracts green.
4. **Eliminate query, payload, and bundle drag.** Combine N+1 queries, strip duplicated client payloads (such as repeated full-size images or redundant fetches), and trim heavy client-side imports.
5. **Lock down every endpoint and flag unguarded edges.** Add or expand a static auth and ownership audit test covering every API route outside an explicit `PUBLIC` allowlist, and surface unpriced AI/compute calls or missing rate limits.
6. **Verify live production and schema parity.** Confirm health checks, environment variables, and database migrations match what production actually runs before changing the UI.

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

## Stage 3: Make Complicated Workflows Visual (3-Tier Mental Model + Screenshot Artifact)

Goal: do **not** invent a workflow builder for every tool. Instead, whenever an app has a complicated, multi-step, or branching workflow that forces humans to hold hidden rules in their heads, turn that workflow into a visual one built for human brains, and ensure the app ships at least one screenshot-worthy visual.

First pick the app's workflow tier and state it explicitly before building:

### Tier 0: Simple Linear Tool (No branching, 3 or fewer obvious steps)
- **Trigger:** The primary flow is already self-evident on screen (e.g., upload -> process -> download, simple directory, or single-form utility).
- **Action:** Skip flowcharts and graph code completely. Mark flowchart checklist items `N/A` with a 1-line reason, and focus on a crisp **Screenshot Artifact** (executive summary card, status card, or export preview) if one helps sharing.

### Tier 1: Fixed Non-Obvious Lifecycle (Compliance, billing, delivery, or approval rules)
- **Trigger:** The app follows fixed multi-step rules, delays, alerts, or state transitions that users currently have to piece together across multiple settings or status pages, **without** authoring custom branches themselves.
- **Action:** Build a clean **Visual Explainer + Live Scenario Preview** (interactive step diagram where clicking a scenario like "2-star private note" or "opt-out" highlights the exact active path) paired with a numbered **Plain-English Flight Check** (plus missing-config warnings).
- **Restraint:** Do **not** build a draggable node canvas, drag-to-wire ports, or custom coordinate persistence when users are not authoring the graph. Keep the visual readable on mobile and desktop without pan/zoom friction, and let admins jump to or edit live rule parameters inline where appropriate.

### Tier 2: User-Authored Branching, Rules, or Multi-Step Automation
- **Trigger:** Users actually create, edit, or rewire conditional branches, triggers, routing rules, form logic, drip sequences, or approval chains that currently hide inside nested forms or tables.
- **Action:** Build a full **Direct-Manipulation Visual Canvas**:
  1. **Compile a pure, testable graph layer (`flowchart.js` / `workflow-graph.ts` + unit tests).** Keep graph building and layered auto-layout pure (zero React deps) so it runs in `node --test` or Vitest.
  2. **Collapse linear noise.** Group consecutive plain linear steps into compact Step cards so branching decisions stand out clearly.
  3. **Make the canvas directly editable:**
     - Draggable cards with per-item saved layout + `Fit` and `Auto-arrange` buttons.
     - Drag-to-wire connector ports (plus a `+ Branch` shortcut button) that open an inline popover to create rules on the spot.
     - Inline `+` buttons on workflow edges to insert actions right where they happen.
     - Clicking a card opens only that card's focused inspector on the right.
  4. **Add live simulation and Plain-English Flight Check.** Let users pick sample answers or outcomes to animate the active path, and render a numbered plain-English summary of everything that will fire (plus missing-config warnings).

### Every Tier: Ship a Screenshot Artifact
- Design at least one crisp visual surface (workflow explainer/chart, Flight Check card, or executive decision/status card) clean enough to screenshot straight into Slack, text, or a leadership update.

---

## Stage 4: Make It 10x Easier (Blank Page Kill + Closed Loops)

Goal: kill blank states, start users above 0%, and close broken operational loops. Every feature below must earn its place; skip any conditional item with a 1-line `N/A` reason when it does not fit the product.

1. **Blank Page Kill (starter recipes + 1-click clone).** Never drop users into an empty canvas or blank multi-field builder. Provide 2 to 4 pre-wired domain recipes/presets (or a 1-click clone picker) and seed realistic working examples locally.
2. **Plain-English command bar (Trigger: repetitive multi-field creation, filtering, or rule edits).** When users repeatedly enter structured requests, filters, or rule tweaks, add a deterministic local command parser (`nl-commands` + tests) that previews exact `Before -> After` diffs before applying. *Skip (`N/A`) on simple single-purpose tools with only 1 to 2 buttons.*
3. **Start above 0% and remove end-user friction:**
   - Remember user identity or active drafts locally (with a clear "Not you? Clear" or "Clear draft" escape hatch) plus URL prefill where appropriate.
   - Put an **At-a-Glance Executive Summary Card** at the top of approval/review pages for 5-second mobile decisions.
   - *Trigger (approval/review loops):* Replace binary Approve/Decline dead-ends with a **Request Changes** or structured follow-up loop that keeps the thread intact.
   - *Trigger (async submissions/requests):* Give end users a private zero-login **Live Status Tracker** (`/status/<token>` or `/s/<token>`) showing live milestone progress so they stop pinging staff for updates.
4. **Open integration edge (Trigger: apps that sync outward to external systems or team channels).** When the app already sends webhooks or notifications to Slack, Teams, CRMs, or email providers, surface delivery logs, honest failure states, and safe 1-click Retry or inspection in the workspace. *Skip (`N/A`) on standalone tools with no outbound integration surface.*

---

## Stage 5: Desktop and Mobile Design-Engineering Pass (`emil-design-eng`)

Run the full desktop and mobile audit using `emil-design-eng` (reporting results in a `| Before | After | Why |` table) and fix every item:

### Desktop Interaction Craft
1. **Kill `transition: all` and slow UI timings:** Replace generic `transition-all` and durations over `300ms` with explicit `transform`, `opacity`, or color/shadow transitions (`150-200ms` enter, `100-150ms` faster exit) using `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`.
2. **Origin-aware overlays and `scale >= 0.95` floor:** Anchor popovers, dropdowns, and selects to their trigger (`transform-origin: var(--radix-popper-transform-origin)` or `var(--transform-origin)`), keep centered modals on `origin-center`, and never animate from `scale(0)`.
3. **Zero animation on 100+/day keyboard actions:** Keep `Cmd+K` quick jump, plain-English command bars, and `j`/`k` queue focus completely instant.
4. **Instant adjacent tooltips:** Configure a shared `TooltipProvider` with an initial hover delay (`~350ms`) plus instant skip-delay (`~250ms`) and `0ms` transition on `instant-open` so scrubbing across toolbar icons feels immediate.
5. **Interruptible transitions:** Prefer CSS transitions over restart-from-zero keyframes on rapidly toggled controls, drawers, and toasts.

### Mobile Touch Ergonomics
6. **Kill iOS Safari input auto-zoom:** Force `font-size: 16px` on `input, select, textarea` under `768px`, add `viewport-fit=cover`, and set `touch-action: manipulation` on interactive controls.
7. **Gate hover and add press feedback:** Wrap `:hover` rules in `@media (hover: hover) and (pointer: fine)` and add `:active { transform: scale(0.97) }` with `140-160ms cubic-bezier(0.23, 1, 0.32, 1)`.
8. **Touch-native canvas gestures (Tier 2 canvases only):** When a Tier 2 interactive canvas is present, set `touch-action: none`, track active `pointerId` for multi-touch protection, support two-finger pinch-to-zoom, and use `12px` touch tap slop so finger taps never misfire as drags.
9. **Responsive mobile patterns:** Swap wide tables for touch-friendly mobile cards (`md:hidden`), turn split panes into true tap-to-open drill-downs with a Back bar, scope sub-headers so they never collide with the mobile top bar, disable HTML5 `draggable` on coarse pointers, and add a velocity swipe-to-dismiss mobile drawer (`velocity > 0.11`).
10. **Respect `prefers-reduced-motion`** on both desktop and mobile by preserving opacity/color feedback while removing position/scale motion.

---

## Stage 6: Onboarding, Support, and Collaborator Diff (`cutthetells` + `kyleizer`)

Goal: ship documentation inside the app and in Git that reads like a helpful human wrote it.

1. **In-app Help hub (`/help`) + dismissible Quick Start banner:**
   - Interactive Onboarding checklist that starts above 0% (first setup step pre-checked or live-detected) + role cards.
   - Searchable How-To Guide and Troubleshooting FAQ + Keyboard Shortcuts table.
   - Built-in "What Changed" tab with the **Why** right next to every change.
2. **Git-ready docs in `docs/`:**
   - `docs/HOW_TO_GUIDE.md`
   - `docs/WHATS_CHANGED.md` (crediting the original author's preserved work and pairing every change with its practical Why)
   - Updated `README.md` linking both docs.
3. **Prose quality gate (mandatory):** Run all four passes of `cutthetells` (`cutthetells_scan.py scan <file> --ban-emdash`, judged rewrite, `cutthetells_scan.py compare <original> <revised>`, and reader review) across every doc and help file until clean. Zero em dashes, zero AI tells, short plain sentences.

---

## Stage 7: Live Persona Verification Loop, Preview, and Clean Handoff

Green unit tests and `/api/health` are not proof a real human can sign up and finish the job. Stage 7 adds a mandatory live smoke-user gauntlet right before final sign-off.

### 7A. Automated Green Checks
1. Run unit tests, static security/access audits, linter (`0 errors`), typecheck, and production build. Every check must exit `0`.

### 7B. Live Persona Verification Loop (Smoke-User Gauntlet)
Run this against the **live deployed URL** (or a staging URL wired to the real auth, email, and database stack).

1. **Spawn 2 to 4 target-market persona subagents** (or isolated browser sessions when subagents are unavailable) tailored to the product's actual buyers and end users, never generic "QA tester" prompts:
   - **Cold solo buyer on mobile (`390x844`):** lands on the root URL with zero context, signs up, confirms email, logs in, and finishes the primary job one-handed.
   - **Skeptical agency or team owner on desktop (`1440x900`):** tests starter recipes, builder/editor flows, duplicate-email signup, wrong-password login, password reset, and invalid form states.
   - **Zero-login end client or recipient (mobile + desktop):** opens a shared public link, approval view, form, or Live Status Tracker without an account and completes the recipient action.
   - **Returning power user or admin *(optional 4th)*:** tests `Cmd+K`, undo/redo, draft recovery across page reload, and outbound delivery or error states.
2. **Run the mandatory end-to-end smoke-account test** *(mark auth steps `N/A` with a 1-line reason only if the app has no accounts)*:
   - **Fresh disposable signup:** create a disposable smoke account (a `+smoke-<timestamp>` alias, dedicated test mailbox, or provider test sink such as `delivered+smoke-<timestamp>@resend.dev`, never a real customer's address) through the public UI.
   - **Real email delivery and confirmation:** verify the confirmation email arrives and open the real link to confirm. This catches missing custom SMTP, org-only send limits, broken redirect allowlists, and dead sender domains.
   - **Duplicate-email and error honesty:** re-submit signup with an already-registered email and test a wrong password. Confirm the screen gives clear guidance (such as pointing to Sign in or Forgot password) instead of silently displaying a fake "Check your email" success message.
   - **Login, session reload, and password reset:** sign in, refresh the page to confirm session persistence, sign out, and run the password-reset flow end to end.
   - **Core job from blank state to finish:** complete the main workflow (starter recipe, edit/save, publish/send) and open any generated public or client link in an unauthenticated session.
   - **Live mobile ergonomics (`390x844`):** confirm zero horizontal overflow, inputs at `16px` minimum (no iOS focus zoom), clean touch targets, readable dialogs, and zero sticky-header collisions on the live build.
   - **Cleanup:** delete the disposable smoke account and test records afterward (or log exact IDs for cleanup if admin delete access is unavailable).
3. **Safety boundary:** Never spam real people, trigger paid charges, or run destructive production mutations without owner approval. If a step cannot run because mailbox access, test credentials, or a sandbox is missing, record it as `Blocked: <missing dependency>` instead of guessing or faking a pass.
4. **File findings in the required bug report format** (zero vague notes like "felt clunky"):

   | Persona & Viewport | Step & Route | Expected vs. Actual | Exact Evidence (URL, HTTP, Console) | Severity |
   | --- | --- | --- | --- | --- |
   | Cold buyer (`390x844`) | Signup at `/login` | Confirmation email arrives; actual: silent success with zero email | `POST /auth/v1/signup` -> `200`, `identities: []`, console clean | `P0 Blocker` |

   Severity tiers:
   - **`P0 Blocker`:** broken signup, missing auth email, silent duplicate-email trap, broken login or password reset, missing runtime env vars, 5xx error, auth/ownership leak, or broken core user job.
   - **`P1 Friction`:** confusing copy, dead-end screen, mobile overflow or focus zoom, broken shortcut or draft recovery, or misleading empty/error state.
   - **`P2 Polish`:** minor spacing, alignment, motion jank, or copy nits.

5. **Bounded fix-and-reverify loop (hard launch gate):**
   - **No reforge is complete while any `P0 Blocker` remains open.**
   - Group findings by root cause, fix every `P0` (and high-impact `P1`), rebuild/redeploy, and re-run the affected persona journeys plus a fresh smoke-account check.
   - Cap automated fix-and-reverify cycles at **3 rounds**. If a `P0` still fails after 3 rounds (or needs owner DNS, SMTP, or secret changes), stop and deliver a `Blocked` report with exact evidence. Never downgrade a `P0` to `P1` to claim green.

### 7C. Persistent Preview and Clean Git Handoff
1. **Persistent preview:** When sharing locally or over Tailscale, run the dev server under a user service (not an ephemeral shell) and verify HTTP `200`.
2. **Clean repo handoff (only when user approves):** Audit `.gitignore` so `.env*`, `.dev.vars*`, local DBs, and build output are never staged, push to a **private** repo if client/business data is present, invite collaborators, and draft a short plain-English handoff note.
