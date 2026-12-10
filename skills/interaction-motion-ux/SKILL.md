---
name: forge:interaction-motion-ux
description: "Motion and interaction rules with exact numbers — animation durations, CSS view transitions, :has() selectors, file drop/upload, Kanban/canvas drag and drop, swipe actions, pull-to-refresh, hover vs touch, 375px mobile fixes, safe areas, resizable split panels, inline editing, chat UI, multiplayer cursors/presence, hold-to-record voice messages, scroll restoration, sticky-header offsets, focus rings and keyboard navigation. Use whenever building, animating or reviewing any interactive component or gesture — modals, drawers, lists, boards, uploaders, editable titles, chat threads, split views, mobile layouts — or when the user says 'animate', 'transition', 'drag', 'swipe', 'make it work on mobile', 'hover doesn't work on touch', 'focus ring', 'keyboard accessible', or 'scroll jumps'."
---

# Interaction & Motion UX

How things move, respond to input, and stay usable across mouse, touch and keyboard. Rules come with numbers; open a reference for code and checklists.

## Step 1 — Read the Project First

1. Find the project's own rules: `CLAUDE.md`, design tokens (`src/index.css` or the Tailwind config), and the shared components barrel. If `kit.lock.json` exists at the repository root, read `../_shared/rsk-kit.md`.
2. Project decisions win. Where an existing token, component or recorded decision differs from a number here, keep the project's value and mention the difference. Use these numbers where the project has no rule.
3. Reuse an existing shared component before building a new one.
4. Treat the CSS, hex values and pixel sizes in the references as illustrations. In project code use theme tokens and the Tailwind scale, logical or RTL-safe directions (`start`/`end`), and `prefers-reduced-motion` for any movement.

Values marked "(suggested)" are implementation defaults rather than sourced rules.

## Step 2 — Open the Matching Reference

| Topic | Read when | File |
|---|---|---|
| Animation timing, view transitions | Choosing durations; card→page morphs, list reorder, theme toggle, modal-from-button, MPA transitions | [references/motion-timing.md](references/motion-timing.md) |
| Modern CSS `:has()` | Styling from child state (checked, invalid, present, count, dialog open) without JS | [references/modern-css.md](references/modern-css.md) |
| Gestures & drag | File upload, Kanban/canvas drag, swipe rows, pull-to-refresh, resizable panels, voice recording | [references/gestures-and-drag.md](references/gestures-and-drag.md) |
| Touch & mobile | Hover-only UI, tap targets, 375px phones, tables on mobile, iOS input zoom, home-bar safe area | [references/touch-and-mobile.md](references/touch-and-mobile.md) |
| Editing & collaboration | Click-to-edit fields, chat threads/composers, live cursors and presence | [references/editing-and-collaboration.md](references/editing-and-collaboration.md) |
| Navigation state & focus | Back button loses scroll, sticky header covers anchors, focus rings, modals, skip links | [references/navigation-state-and-focus.md](references/navigation-state-and-focus.md) |

## Step 3 — Apply the Rules

**Timing**
- Feedback (press, hover, toggle) < 100ms. Exits 150–200ms. Entrances 200–300ms. Attention (error shake, notification) 500–800ms with bounce. List stagger 50ms/item.
- Exits are always faster than entrances (e.g. in 250ms / out 150ms).

**View transitions**
- Same `view-transition-name` on old + new element = morph (size, position, radius). SPA: wrap the update in `document.startViewTransition()`.
- Lists: one unique name per item; a duplicate name skips the whole transition.
- Theme toggle: `clip-path: circle()` on `::view-transition-new(root)` from the click point (e.g. 600ms).
- Modal: move the name from the button to the dialog inside the transition. MPA: `@view-transition { navigation: auto; }` on both pages. Unsupported browsers swap instantly.

**`:has()` (all browsers since 2023)**
- `.plan:has(:checked)`, `.field:has(:user-invalid)`, `form:has(:user-invalid) button`, `.app:has(aside)` (280px + 1fr), `.plans:has(> :nth-child(n + 5))`, `body:has(dialog[open]) { overflow: hidden }`. Delete JS state that only exists for styling.

**File upload**
- Drop zone reacts with 3 signals (border, glow, copy). Progress = % + time left, not a spinner. Inline retry resumes (fail at 90% → resume from 90%). Preview = thumbnail + type + size. Per-file progress and retry in batches.

**Board / canvas drag**
- Pick-up = cursor change + card lift + background fade. Insertion line between items, fill highlight for whole zones. Snap for lists/Kanban, free for canvas. Undo toast for 5s after a move.

**Swipe rows**
- Two thresholds: reveal (no action) and commit (fires on release). Rubber-band resistance, icon pop + haptic at commit. Right = safe (archive), left = destructive (red). Peek-hint the first row on first launch only. Full-swipe delete: no dialog, 5s undo.

**Pull-to-refresh**
- Fires only past the threshold (85px in the demo). Resistance ≈ half the finger travel, never 1:1. Indicator hands off to spinner + one haptic tick at threshold. Overshoot then settle. List stays scrollable during reload.

**Resizable panels**
- 1px visible line, 12px grab target. Clamp min/max (240–640px in the demo). Snap fully closed near the edge, no slivers. Full-page overlay or pointer capture during drag (iframes steal the pointer). `cursor: col-resize` on `body` while dragging. Persist width across reloads.

**Voice messages**
- Press: timer starts + button swells past the thumb. Slide left past a fixed line → trash, release deletes. Slide up → lock with a Stop button. Live waveform; flat for 2s = mic problem. Playback: duration, scrubbable waveform, speed (1x/1.5x).

**Hover vs touch**
- Guard reveals with `@media (hover: hover)`; grow targets with `@media (pointer: coarse)`. Never UA-sniff.
- Hover reveals extras only, never the primary action; on touch move them into the card, a swipe, or a bottom sheet.
- Tap targets ≥ 44px (Apple 44pt, Material 48dp): 20px icon + 12px padding.

**375px phone**
- Tables → cards under 640px. KPI figures `white-space: nowrap`, tabular, ≤ ~30px on phones. Inputs 16px (under 16px iOS zooms) + `inputmode`/`autocomplete`/`enterkeyhint`. 44px targets on touch only; mouse stays dense. Fixed bottom bars: `padding-bottom: env(safe-area-inset-bottom)` + content room below (`viewport-fit=cover`).

**Inline editing**
- Hover: pencil + soft tint. Text→input swap moves 0px (same font/size/padding, transparent border). Enter commits, Esc cancels, one blur rule app-wide (save like Notion or discard like spreadsheets). Optimistic save; on failure roll back, keep draft, explain. Explicit edit mode where a typo is costly.

**Chat UI**
- Group same sender within 2 min; 4px inside groups, 16px between. Day dividers; exact time on hover. Bubble appears on Enter; red inline retry on failure; no spinners. No jump while reading — "N new" pill; auto-scroll only if already at bottom. Typing dots inline with avatar. Composer grows to 5 lines; Enter sends, Shift+Enter newline; attachments above text.

**Multiplayer**
- Interpolate ~10 updates/s to 60fps. Color hashed from user ID. Avatar stack: 3 faces + "+N". Lock grabbed objects in the owner's color. Click avatar → follow viewport.

**Scroll & focus**
- Save/restore scroll per history entry (`history.scrollRestoration = 'manual'`). Offset jumps by sticky header height (`y - 88`). Anchors: `scroll-margin-top` (96px for an 88px header). Infinite scroll must not trap the footer.
- Never bare `outline: none`. `:focus-visible` ring: 2px, offset 2px, ≥ 3:1 contrast (WCAG 2.4.7, 1.4.11). DOM order = visual order. Modals trap focus, wrap, Esc closes, focus returns to trigger. Skip link first, visible on focus.

## Step 4 — Build or Review

**While building**
- Put the timing numbers in tokens (`--dur-feedback`, `--dur-exit`, `--dur-enter`, `--dur-attention`, `--stagger`) and use them everywhere instead of ad-hoc ms values.
- Reach for platform features first: view transitions before an animation library, `:has()` before React state, `<dialog>` before a custom focus trap, `:focus-visible` before JS input-mode detection.
- For every gesture define: the signal before commit, the threshold, the feedback at threshold (haptic/visual), and the undo after.
- Default every component to touch-safe: hover only enhances, 44px targets under `pointer: coarse`, 16px inputs, safe-area padding on fixed bars.
- Test at 375px wide, with a keyboard only (Tab/Shift+Tab/Enter/Esc), and with a mouse.

**While reviewing**
- Run the `- [ ]` checklists in the relevant reference files.
- Report each violation as: `location — current value — rule-compliant value`, e.g.
  - `Modal.tsx exit animation — 300ms — 150–200ms (exits faster than 250ms entrance)`
  - `Card.css .actions — revealed on :hover only — wrap in @media (hover: hover), keep primary action visible`
  - `Input.css font-size — 14px on mobile — 16px (prevents iOS zoom)`
  - `globals.css button:focus — outline: none — :focus-visible { outline: 2px solid; outline-offset: 2px } at ≥ 3:1`
  - `Splitter — 1px hit area — 12px grab target`
- Group findings by topic and fix order: accessibility/focus and touch breakage first, then gestures, then motion polish.

Related skills: `forge:ui-visual-system` (type, color, spacing tokens), `forge:ui-components` (component anatomy), `forge:ux-states-and-flows` (empty/error/loading, undo toasts), `forge:data-display-ux` (tables, KPIs, table→card).

## Checklist

- [ ] Durations come from shared tokens, and exits are faster than entrances
- [ ] `prefers-reduced-motion` is respected
- [ ] Hover only reveals extras; touch has another route to every action
- [ ] Each gesture has a signal, a threshold, feedback and an undo
- [ ] Swipe and slide directions are correct in RTL
- [ ] Focus is visible, trapped in modals and returned to the trigger
- [ ] Checked at 375px, with the keyboard only, and with a mouse
