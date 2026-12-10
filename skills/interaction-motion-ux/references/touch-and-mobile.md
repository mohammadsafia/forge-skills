# Touch and mobile

Hover vs touch, and the fixes that make a desktop app survive a 375px phone. Table→card layout details also live in the sibling skill `forge:data-display-ux`; type scale in `forge:ui-visual-system`.

## Hover is dead on touch

Problem: touch browsers emulate hover on the first tap, which leaves styles stuck ("sticky hover") and makes hover-only controls unreachable.

1. **Gate hover styles with a media query instead of user-agent detection.** Use `@media (hover: hover)`; it tests the input device, so a tablet with a mouse qualifies. Never `if (isMobile) hideActions()`.
2. **Pair with `@media (pointer: coarse)`** to grow targets on touch.
3. **Give hidden content a real home on touch:** in the card (always visible, zero discovery cost), behind a swipe (one gesture), or in a bottom sheet (one tap opens every action).
4. **Hover reveals extras, never the primary action.** Extras = compare, quick view; the primary action is always visible.
5. **Tap targets ≥ 44px** (Apple HIG 44pt, Material 48dp). Pad the hit area, keep the icon small: a 20px icon + 12px padding = 44px target.

```css
.card .actions { opacity: 1; }                      /* default: visible (touch) */
@media (hover: hover) {
  .card .actions.extras { opacity: 0; transition: opacity 90ms; }  /* feedback < 100ms */
  .card:hover .actions.extras,
  .card:focus-within .actions.extras { opacity: 1; }
}
@media (pointer: coarse) {
  .icon-btn { padding: 12px; }                      /* 20px icon -> 44px target */
}
```

- [ ] No hover-only primary actions
- [ ] All `:hover` reveals are inside `@media (hover: hover)`
- [ ] No user-agent sniffing for touch behavior
- [ ] Touch targets ≥ 44px via padding, icon size unchanged

_Source: reel [1996169834388343](https://www.facebook.com/reel/1996169834388343)_

## Desktop app on a 375px phone: five fixes

Problem: a dashboard that fits the laptop breaks in five places at 375px (a 786px-wide page on a 375px screen).

1. **Tables become cards under 640px.** Six columns in 375px hides status and deadline behind a horizontal swipe. Below 640px render each row as a card (ID, status, title, due, amount).
2. **Big numbers stay on one line.** In a narrow card a large figure wraps and its `+` sign lands alone. Use `white-space: nowrap`, `tabular-nums`, and cap the size on phones (e.g. 48px wraps → ~30px max fits).
3. **Inputs are 16px on phones.** Under 16px (e.g. 14px) iOS Safari zooms the page on focus. Also set the right keyboard per field: `inputmode`, `autocomplete`, `enterkeyhint`.
4. **44px targets on touch only.** Thumbs miss 28px buttons. Apply `min-height: 44px` under `(pointer: coarse)`; mouse keeps the dense layout.
5. **Nothing under the home bar.** A `position: fixed; bottom: 0` bar slides under the home indicator and covers the last row. Pad it with `env(safe-area-inset-bottom)` and leave room below the content equal to the bar height.

```css
/* 1 */
@media (max-width: 639px) { .cr-table { display: none; } .cr-cards { display: grid; gap: 12px; } }

/* 2 */
.kpi-value { white-space: nowrap; font-variant-numeric: tabular-nums; }
@media (max-width: 639px) { .kpi-value { font-size: 30px; } } /* max ~30px on phones */

/* 3 */
@media (max-width: 639px) { input, select, textarea { font-size: 16px; } }

/* 4 */
@media (pointer: coarse) { .btn { min-height: 44px; } }

/* 5 */
.bottom-bar { position: fixed; bottom: 0; inset-inline: 0;
  padding-bottom: env(safe-area-inset-bottom); }
main { padding-bottom: calc(var(--bar-h) + env(safe-area-inset-bottom)); }
```

```html
<!-- required for env(safe-area-inset-*) to be non-zero -->
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<input inputmode="numeric" autocomplete="cc-number" enterkeyhint="next">
```

- [ ] No horizontal page scroll at 375px
- [ ] Tables switch to cards < 640px
- [ ] KPI figures `nowrap` + tabular, ≤ ~30px on phones
- [ ] All inputs ≥ 16px on phones, with correct `inputmode`/`autocomplete`/`enterkeyhint`
- [ ] Touch targets ≥ 44px under `pointer: coarse`, desktop stays dense
- [ ] Fixed bottom bars use `env(safe-area-inset-bottom)` and content has bottom room

_Source: reels [2028487064377659](https://www.facebook.com/reel/2028487064377659), [952258174225932](https://www.facebook.com/reel/952258174225932)_
