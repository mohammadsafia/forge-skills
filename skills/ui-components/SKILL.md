---
name: forge:ui-components
description: "Concrete build and review rules (with px, ms, counts) for individual UI components and navigation structures — buttons, text inputs and their states, checkbox/switch/radio/segmented/dropdown choice, toggles, sliders, date pickers, OTP and credit-card inputs, color pickers, star ratings, dropdowns, tooltips, context menus, modals, bottom sheets, side drawers, toasts, z-index, tabs, tab bars, sidebars, hamburger menus, breadcrumbs, command palettes (Cmd+K), tree views, toolbars, search bars, avatars, notification badges, filter chips, copy-to-clipboard and AI chat inputs. Use whenever building, styling, choosing or reviewing any of these components, or when a user says things like 'make this dropdown/tooltip/toast better', 'which control should I use', 'build a date picker', 'mobile nav', or 'my dropdown hides behind the modal'."
---

# UI components

Per-component rules for how each control should look, behave and be built. Pair with `forge:ui-visual-system` (tokens, color, type), `forge:ux-states-and-flows` (empty/loading/error/disabled states, form flows), `forge:interaction-motion-ux` (animation timing), and `forge:data-display-ux` (tables, charts, lists).

## Step 1 — Read the Project First

1. Find the project's own rules: `CLAUDE.md`, design tokens (`src/index.css` or the Tailwind config), and the shared components barrel. If `kit.lock.json` exists at the repository root, read `../_shared/rsk-kit.md`.
2. Project decisions win. Where an existing token, component or recorded decision differs from a number here, keep the project's value and mention the difference. Use these numbers where the project has no rule.
3. Reuse an existing shared component before building a new one.
4. Treat the CSS, hex values and pixel sizes in the references as illustrations. In project code use theme tokens and the Tailwind scale, logical or RTL-safe directions (`start`/`end`), and `prefers-reduced-motion` for any movement.

Values marked "(suggested)" are implementation defaults rather than sourced rules.

## Step 2 — Open the Matching Reference

| Topic | Read when | File |
|---|---|---|
| Buttons | Any button, CTA, submit, loading button | [references/buttons.md](references/buttons.md) |
| Inputs & form controls | Text fields, input states, checkbox/switch/radio/segmented, toggle, slider, date picker, OTP, card number, color picker, star rating | [references/inputs-and-form-controls.md](references/inputs-and-form-controls.md) |
| Menus & overlays | Dropdown, tooltip, context menu, modal vs sheet vs drawer, toasts, z-index bugs | [references/menus-and-overlays.md](references/menus-and-overlays.md) |
| Navigation | Picking nav pattern, tabs, tree view, command palette, toolbars (Hick's law) | [references/navigation.md](references/navigation.md) |
| Search | Search bars, autocomplete, zero results, mobile search flow | [references/search.md](references/search.md) |
| Small components | Avatars, notification badges, filter chips, copy button, AI chat input | [references/small-components.md](references/small-components.md) |

## Step 3 — Apply the Rules

**Buttons**
- Hit area ≥ 44px tall even if the visual is 32px. Label = the action ("Create workspace", not "Submit").
- One primary per screen; Cancel is ghost. Loading keeps width, shows spinner, ignores 2nd click.
- Never `outline: none` without a visible focus ring. Disabled says why (see `forge:ux-states-and-flows`).

**Text inputs**
- Label outside (placeholder is not a label). 44px tall, 16px font (below 16px iOS Safari zooms).
- Focus: 2px accent ring, 2px offset, ≥ 3:1 contrast. Resting border ≥ 3:1 (WCAG 1.4.11).
- Six states: default, focus, error, success, disabled, loading. Error = color + icon + message below, shown after blur only. Success = check inside the field, not a toast. Disabled = gray fill + `cursor: not-allowed`, not `opacity: .5`. Loading = spinner inside + input disabled.
- Set `type` + `autocomplete` (`email`, `one-time-code`).

**Selection controls**
- Switch acts now (no Save ever); checkbox waits for Save; don't mix in one form.
- Radio ≤ 5 options all visible; > 5 → dropdown; 2-4 always-visible → segmented control.
- Parent checkbox is tri-state (checked / empty / mixed via `el.indeterminate`). Label wraps input; row ≥ 44px.

**Toggle switch**: rail = 2× knob, padding = knob radius; morph rail color + knob slide + shadow + label in 250ms ease-out; `role="switch"` + `aria-checked` + Space; optimistic flip, spinner in knob, roll back on error.

**Slider**: full-row hit area, filled track, snap to steps, floating value while dragging, two thumbs for ranges, arrows step / Home-End jump.

**Date picker**: presets (Today, Yesterday, Last 7/30 days, Last quarter, Custom) cover most cases; hover preview → click start → click end → drag to refine; 2 months side by side (3 on wide); typed MM/DD/YYYY, Enter/Esc, PgUp = month, Shift+PgUp = year; mobile = full-screen sheet, today on top, Confirm at bottom.

**OTP**: paste strips non-digits and fills all boxes; auto-advance, Backspace on empty goes back; one string state; `inputmode="numeric"` + `autocomplete="one-time-code"`; resend locked 30s; wrong = shake, clear, refocus box 1; right = all green.

**Card number**: group 4-4-4-4; brand from first digit (4 Visa, 5 Mastercard, 3 Amex); keep caret position; validate on blur; strip pasted dashes; store raw digits.

**Color picker**: offer OKLCH; last 5 recents + saved palettes; live contrast badge (3:1, 4.5:1 AA, 7:1 AAA); preview alpha on checkerboard on light and dark; generate a 10-step scale from one hue.

**Star rating**: hover preview layer separate from committed value (snap back on leave); render true fraction (4.4 = 4 + 44% clip, never round up); 30ms left-to-right stagger; ring/arc for the summary.

**Dropdown**: trigger ≥ 44px with caret + hover; flip up at viewport edge; arrows/Enter/Esc; > 10 items add search, > 100 virtualize; open animation < 150ms.

**Tooltip**: 300ms delay; arrow to trigger; flip at edges; dismiss on mouseleave / Esc / blur / outside tap; max 300px, one sentence.

**Context menu**: measure then flip/mirror inside viewport; group by intent with dividers, destructive last in red; safe-triangle hover intent for submenus; arrows + type-ahead letters, Esc closes one level; mobile long-press 500ms → bottom sheet.

**Modal / sheet / drawer**: need the page → sheet; need a hard stop (delete account) → modal. Snap points peek ~15% / half 50% / full ~92%. Dismiss if velocity > threshold (e.g. 1.4 px/ms) OR drag > 50%. Desktop drawer 320px ≤ width ≤ 40%. Never stack sheets: replace content + back arrow.

**Toasts**: desktop bottom-right, mobile top, never center. Info 4s, warning 7s, error until acknowledged. Max 3 visible, spring damping 20 / stiffness 180. Close button, swipe, hover pauses. Icon + left border color per type (never tint alone).

**z-index**: needs `position` (or a flex/grid child); parent context caps child (9999 inside 1 < 2 outside); use `isolation: isolate` on components; debug with DevTools Layers panel.

**Navigation patterns**: mobile = bottom tabs (3-5); desktop = persistent sidebar for > 5 sections/hierarchy, not collapsed by default; hamburger = mobile secondary items only (never hide primary nav); Cmd+K = power-user shortcut, never the only nav; breadcrumbs only at depth ≥ 3.

**Tabs**: indicator slides (spring stiffness 200, damping 22); overflow scrolls horizontally with edge fades (+ chevrons on desktop), never wraps; arrows/Home/End; focus color ≠ active color; mobile < 5 → segmented, > 5 → bottom sheet; content fade out 80ms, pause 80ms, fade in 80ms, height interpolates.

**Tree view**: 16px indent per level + guide lines; chevron rotates 90° (180ms), no glyph swap; Right opens, Left closes, Up/Down move (`role="tree"`, `aria-expanded`); lazy-load children with skeleton rows; spring-load folders on ~600ms drag hover.

**Command palette**: fuzzy match with highlighted letters ("stg" → Settings); group Recent → Actions → Pages; arrows/Enter/Esc; show recents when empty; async = inline spinner, palette stays open; nested commands, Esc goes back one level.

**Toolbars (Hick's law)**: 3-5 daily tools by usage; one accent action; text label under every icon; rare tools behind More; group by job; shortcuts for experts.

**Search**: placeholder states scope ("Search by name, SKU, or brand"); recent searches on focus; autocomplete ranked by clicks with category badges, 3 results > 10; keyboard + 2px visible focus ring; zero results offers alternatives / popular / category. Mobile (Airbnb): full-screen sheet, where→when→who one step at a time folding to summary lines, live count on the button ("Show 312 places"), floating Map/List pill at the bottom, recents before typing.

**Avatars**: image → initials → icon, never broken; color hashed from name; 2 initials (1 only ≈16px); overlap stack capped (e.g. 4 + "+3"); presence on the ring; sizes 24 / 32 / 40 only.

**Badges**: cap 99+; pinned to corner, icon never moves; count (red, act) ≠ status (green, state); dot or number, never both; clear on open; roll up, never blink to 0; badge only decisions.

**Filter chips**: idle / active (fill + check) / disabled; OR within group, AND across; live result count per tap; Clear all with count; one scrolling row + edge fade on mobile; pin active filters above results.

**Copy button**: flip to check instantly; reset after ~2s; copy raw value; `aria-live="polite"` "Copied to clipboard"; fallback to `execCommand('copy')` when Clipboard API is blocked.

**AI chat input**: focus ring not border swap; Send enabled only with content; grows upward, toolbar fixed; inline upload progress, no modal; Send becomes Stop while streaming.

## Step 4 — Build or Review

**While building**
- Treat the numbers above as defaults/tokens: 44px targets, 16px input text, 2px/2px focus ring, 250ms toggle, < 150ms dropdown, 300ms/300px tooltip, 4s/7s/∞ toasts, 320px-40% drawers, 24/32/40 avatars, 99+ badges.
- Pick the control by behavior first (acts now vs on Save; need context vs hard stop; mobile vs desktop nav), then style it.
- Before shipping a component, open its reference file and run its `- [ ]` checklist; implement every state and keyboard path listed.

**While reviewing**
- Identify every component on the screen, open the matching reference section, and run its checklist.
- Report each violation as: `location — current value — rule-compliant value`, e.g. `SettingsForm > email input — height 36px, font 14px — 44px, 16px` or `Toast — centered, 3s for errors — bottom-right, persist until acknowledged`.
- Group findings by severity: broken behavior or accessibility (keyboard, focus, contrast, hit area) first, then wrong control choice, then polish (timing, animation).

## Checklist

- [ ] The control matches the behavior (acts now vs on Save; keep context vs full stop)
- [ ] Every state exists: default, hover, focus, error, success, disabled, loading
- [ ] Full keyboard path works, with a visible focus ring
- [ ] Touch targets are at least 44px and inputs use 16px text on phones
- [ ] Overlays flip at viewport edges, close with Esc, and never stack sheets
- [ ] Directional behavior (arrows, drawers, sliders) is correct in RTL
- [ ] Project tokens and shared components are used; no raw colors
