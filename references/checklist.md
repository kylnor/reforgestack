# App Reforge Acceptance Checklist (v1.5)

Verify every applicable box before calling a reforge complete. Items marked *(Conditional)* require either passing verification or an explicit `N/A` with a 1-line reason explaining why the trigger condition does not apply.

## Stage 0: 5-Second Blind Test
- [ ] Starting track selected explicitly: **Track A (Escape & Rebuild)** or **Track B (Cut Bloat In-Place)**
- [ ] Recorded 50ms scan, 2-second friction point, drop-off moment, and #1 Biggest Leak citing exact UI labels/elements

## Stage 1: Platform Freedom or In-Place Cleanup

### If Track A: Extract & Accelerate (Platform Escape)
- [ ] Zero references to removed platform SDKs (`base44`, etc.) remain in `src/` or `package.json`
- [ ] Unused starter dependencies removed; production build is fast and clean
- [ ] Hot read paths use batched queries or compiled immutable artifacts with edge caching
- [ ] Static security audit test verifies every private endpoint checks auth + ownership

### If Track B: Cut Bloat & Harden In-Place (Owned Stack)
- [ ] Owned runtime, DB, auth, billing logic, and existing domain tests preserved intact
- [ ] Unused packages, orphan routes/flags, and duplicate components removed
- [ ] Oversized god-file monoliths split into focused feature components and pure domain modules
- [ ] N+1 queries, duplicated client payloads, and heavy client imports trimmed
- [ ] Static security audit test verifies every private endpoint checks auth + ownership; unpriced/unguarded edges surfaced
- [ ] Live production health and schema parity verified before UI overhaul

## Stage 2 & 3: Architecture, Cut List & Visual Mental Model
- [ ] Explicit Cut List executed so primary screens respect the 4-slot choice limit with one clear next action
- [ ] Top-level workspace nav grouped by user job; duplicate tabs/libraries merged
- [ ] Global `Cmd+K` quick jump works across primary records and routes
- [ ] Undo/Redo (`Cmd+Z` / `Cmd+Shift+Z`) + local auto-draft recovery active in primary editors
- [ ] Workflow tier selected explicitly: **Tier 0** (simple linear, skip flowchart), **Tier 1** (fixed non-obvious lifecycle -> visual explainer + scenario preview + Flight Check, no draggable canvas), or **Tier 2** (user-authored branching/automation -> full direct-manipulation canvas)
- [ ] *(Tier 1 & Tier 2)* Visual workflow model + live scenario simulation + Plain-English Flight Check covered by unit tests
- [ ] *(Tier 2 only; otherwise N/A)* Draggable canvas supports drag-to-arrange, drag-to-wire or inline `+` adds, and pure auto-layout
- [ ] At least one Screenshot Artifact surface designed cleanly for sharing

## Stage 4: 10x Easier Experience
- [ ] Blank Page Kill: starter recipes/presets or 1-click clone replace blank creation dialogs, with working examples seeded
- [ ] *(Conditional: repetitive multi-field creation or rule tweaks)* Plain-English command bar previews exact `Before -> After` diffs before applying and is covered by unit tests
- [ ] *(Conditional: approval/review workflows)* Support Request Changes / structured follow-up loop instead of dead-end Reject, with an At-a-Glance Executive Summary Card
- [ ] *(Conditional: async end-user submissions)* End users get a private zero-login Live Status Tracker (open loop) and local draft/identity memory with clear escape hatch
- [ ] *(Conditional: apps with outbound integrations/messaging)* Delivery logs, honest failure states, and safe 1-click retry or inspection are surfaced in the workspace

## Stage 5: Desktop and Mobile (`emil-design-eng`)
- [ ] Zero `transition-all` or `>300ms` UI transitions on primary desktop controls; custom `--ease-out` with faster exit timings
- [ ] Popovers/selects/dropdowns are trigger origin-aware (modals stay centered) and never animate from `scale(0)`
- [ ] High-frequency keyboard actions (`Cmd+K`, command bar, `j`/`k`) have zero enter/exit animation
- [ ] Tooltips use initial hover delay plus instant adjacent switching (`skipDelayDuration` + `0ms` instant-open)
- [ ] Inputs/selects/textareas render at `16px` below `768px` (zero iOS focus zoom)
- [ ] Hover rules gated behind `@media (hover: hover) and (pointer: fine)`
- [ ] Pressable controls have `:active { transform: scale(0.97) }` with `--ease-out`
- [ ] *(Tier 2 canvases only; otherwise N/A)* Canvases use `touch-action: none`, multi-touch guard, pinch-zoom, and `12px` touch tap slop
- [ ] Wide tables have mobile cards; split panes have mobile drill-down; zero sticky header overlap
- [ ] Desktop and mobile reviews summarized in `| Before | After | Why |` tables

## Stage 6 & 7: Docs, Live Persona Verification & Handoff
- [ ] In-app `/help` hub ships Onboarding (starting above 0%), How-To Guide, Support/FAQ, Shortcuts, and What Changed
- [ ] `docs/HOW_TO_GUIDE.md` and `docs/WHATS_CHANGED*.md` pair every change with its Why
- [ ] All docs and help copy pass `cutthetells` (clean `cutthetells_scan.py scan --ban-emdash`, `compare` fidelity check, and reader review)
- [ ] Full test suite, static security/access audit, linter, typecheck, and production build exit 0
- [ ] Live Persona Verification Loop (Smoke-User Gauntlet) executed against the live or staging URL with 2 to 4 target-market personas (covering mobile `390x844`, desktop `1440x900`, and zero-login public/client links where applicable)
- [ ] *(Conditional: apps with accounts; otherwise N/A)* Disposable smoke-account test verified real signup, email delivery and confirmation, honest duplicate-email and wrong-password handling, login reload persistence, and password reset, with smoke data cleaned up afterward
- [ ] Core user job verified end to end from blank state to finished output on live desktop and mobile viewports (zero horizontal overflow, zero iOS focus zoom)
- [ ] Every finding logged in the structured report (`Persona & Viewport`, `Step & Route`, `Expected vs. Actual`, `Exact Evidence`, `Severity`) and bounded fix-and-reverify loop (max 3 rounds) closed with **0 open `P0 Blocker` items**
- [ ] `.gitignore` verified clean of secrets and local DB state before any `git push`
