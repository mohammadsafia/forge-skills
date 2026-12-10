# Menus and overlays

Covers: dropdowns, tooltips, context menus, modal vs bottom sheet vs side drawer, toasts, z-index and stacking contexts. Animation curves in general: see `forge:interaction-motion-ux`.

## Dropdown

Problem: dropdowns ship with tiny triggers, clipped menus and no keyboard support.

1. **Obvious trigger:** a clear caret icon, a hover state, and a click target ≥ 44px (the "after" example uses 48px). A 30px, low-contrast, no-hover trigger looks unclickable.
2. **Flip on edge:** measure before opening; if the menu would hit the viewport bottom, open upward. Never clip the last item.
3. **Keyboard is mandatory:** arrows move, Enter selects, Esc closes.
4. **More than 10 items → add a search/filter field** at the top. Filter beats scroll. **Above 100 items → virtualize** the list.
5. **Animate in under 150ms.** 50ms feels abrupt, 500ms feels janky; ~150ms reads instant yet smooth.

- [ ] Trigger ≥ 44px, caret, hover state
- [ ] Collision detection flips the menu
- [ ] Arrow / Enter / Esc
- [ ] Search when > 10 options; virtualization when > 100
- [ ] Open animation ≤ 150ms

_Source: reel [1291637032335837](https://www.facebook.com/reel/1291637032335837)_

## Tooltip

Problem: tooltips that fire instantly, float without a pointer, clip, stick, or hold paragraphs.

1. **Wait 300ms before showing** so only intentional hovers trigger it (0ms fires on every cursor graze).
2. **Point with an arrow** (tail) to the trigger so it's clear which element is being explained.
3. **Flip near viewport edges:** detect bounds and move the anchor; a clipped tooltip is worse than none.
4. **Dismiss everywhere:** mouse leave, Esc, focus out (blur), tap outside. A sticky tooltip traps the user.
5. **Max 300px wide, one sentence.** A tooltip is a hint, not documentation.

```css
.tooltip { max-width: 300px; }
```
```ts
// open after 300ms hover/focus; close on mouseleave, blur, Escape, outside pointerdown
```

- [ ] 300ms show delay
- [ ] Arrow pointing at the trigger
- [ ] Edge flipping
- [ ] All four dismiss paths
- [ ] ≤ 300px, one sentence

_Source: reel [1280965717578919](https://www.facebook.com/reel/1280965717578919)_

## Context menu

Problem: right-click menus that clip, list 12 flat actions, and collapse when the cursor heads for a submenu.

1. **Measure, then open.** Anchor at the cursor; no room below → flip up; no room right → mirror left. Always inside the viewport.
2. **Group by intent** with dividers (e.g. Open / Rename, Duplicate / Share, Copy link / Delete). Twelve flat actions read as noise. **Destructive action last, alone, in red.**
3. **Safe triangle for submenus** (hover intent, as Figma does): an invisible triangle from the cursor tip to the submenu edge; while the pointer stays inside it, the submenu stays open.
4. **Keyboard for power users:** arrows walk the list; letters jump (type-ahead: D → Duplicate); Esc closes one level, leaving the parent open.
5. **Touch equivalent:** a 500ms long press shows the same actions in a bottom sheet. Define the menu once and bind both triggers.

- [ ] Collision flip / mirror
- [ ] Grouped with dividers; destructive last in red
- [ ] Submenu hover-intent triangle
- [ ] Arrows, type-ahead, Esc = one level
- [ ] Long-press → bottom sheet on touch

_Source: reel [1030653972707108](https://www.facebook.com/reel/1030653972707108)_

## Modal vs bottom sheet vs side drawer

Problem: picking the wrong container hides context the user needs, or fails to stop them when it should.

1. **One question decides it:** does the user need the page while acting? → **sheet** (keeps the page visible, e.g. edit the delivery address while seeing the order). Need a full stop (e.g. delete account, irreversible)? → **modal** with a scrim.
2. **Sheets snap to three heights, nothing between:** peek ≈ 15% (summary), half ≈ 50% (form), full ≈ 92% (long content). Released between two points, spring to the nearest.
3. **Dismiss by speed, not just distance:** close when velocity exceeds a threshold (example: 1.4 px/ms) OR the drag passes 50% of the height. Distance-only feels stuck.
4. **Desktop: the sheet becomes a side drawer** with `320px ≤ width ≤ 40%` of the viewport. Under 320px the form breaks; over 40% it becomes a page and the list behind it is lost.
5. **Never stack sheets.** Navigate within the open sheet: swap its content and show a back arrow, so a single swipe still closes it.

```css
.drawer { width: clamp(320px, 30vw, 40vw); } /* 30vw preferred value (suggested) */
```
```ts
const shouldClose = velocity > 1.4 /* px/ms */ || dragDistance > sheetHeight * 0.5;
```

- [ ] Sheet when context matters, modal for hard stops
- [ ] Snap points peek / half / full only
- [ ] Velocity-or-50% dismissal
- [ ] Desktop drawer clamped 320px-40%
- [ ] No stacked sheets; replace + back arrow

_Source: reel [1111460338008332](https://www.facebook.com/reel/1111460338008332)_

## Toasts

Problem: most toasts break position, timing, stacking, dismissal or color rules.

1. **Position:** desktop bottom-right; mobile top; never center (it blocks what the user is doing).
2. **Timing by type:** info auto-dismisses at 4s; warnings hold 7s; errors stay until acknowledged. One fixed timer for everything is a bug.
3. **Stacking:** max 3 visible; new ones push old ones up with a spring (damping 20, stiffness 180).
4. **Always dismissible:** close button, swipe on mobile, hover pauses the timer. A toast you can't escape is a modal.
5. **Type = icon + left border color.** A background tint alone is not distinguishable for every user.

```ts
const DURATION = { info: 4000, warning: 7000, error: Infinity };
const spring = { type: "spring", damping: 20, stiffness: 180 };
```

- [ ] Bottom-right desktop / top mobile
- [ ] 4s / 7s / until acknowledged
- [ ] ≤ 3 visible, spring 20/180
- [ ] Close, swipe, hover-pause
- [ ] Icon + colored left border per type

_Source: reel [2149760112506033](https://www.facebook.com/reel/2149760112506033)_

## z-index and stacking contexts

Problem: a dropdown hides behind a modal and someone sprays `z-index: 9999`.

1. **z-index needs position:** it only works on `relative`, `absolute`, `fixed` or `sticky` elements (and flex/grid children); on a static element it's ignored.
2. **Each stacking context is its own universe; the parent caps the child.** A child with `z-index: 9999` inside a context of 1 still sits below a sibling context of 2.
3. **Use `isolation: isolate`** on reusable components. It creates a stacking context without `position`, which keeps internal z-index values contained.
4. **Debug visually:** Chrome DevTools Layers panel shows every stacking context in 3D. Don't guess with z-index 9000.

```css
.card { position: relative; z-index: 1; }
.component { isolation: isolate; }
```

- [ ] Every z-indexed element is positioned
- [ ] Overlays (dropdown, modal) rendered in a context that can actually win (e.g. portal to body)
- [ ] Components use `isolation: isolate`
- [ ] No magic 9999 values

_Source: reel [1723715535134023](https://www.facebook.com/reel/1723715535134023)_
