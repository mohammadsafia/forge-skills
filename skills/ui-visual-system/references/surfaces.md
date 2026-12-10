# Surfaces: dividers, radius, shadows, cards

Related: `color.md` (dark-mode elevation), `spacing-and-layout.md`, sibling skills `forge:ui-components` (card/input components), `forge:data-display-ux` (tables).

## Dividers vs space

Problem: a dozen borders turn a clean settings panel into a spreadsheet.

1. Replace the line between groups with space: a 24px gap separates better than 8px + a 1px line. Close rows read as one group.
2. Swap a border for a background shift: group on zinc-900 over zinc-950 instead of drawing lines.
3. One divider per level: combining a card border with row underlines doubles the last edge, so use only one of them.
4. When a line must stay, drop it to 6–8% opacity (`rgba(255,255,255,0.08)`, not 1.00 or 0.13). It guides instead of shouting.
5. Inset row dividers to the text start (e.g. 56px) so the icon column stays unbroken.
6. Data tables: keep horizontal lines, drop vertical ones; aligned columns separate themselves.
7. Save borders for state (focus, selection). They mean something because nothing else has one.
8. Edge case: inputs stay bordered, because a borderless field is mistaken for text. Use ≥3:1 contrast (1.2:1 fails) rather than the 8% hairline.

- [ ] Groups separated by ≥24px space or a surface shift, not lines
- [ ] Max one divider per nesting level
- [ ] Remaining lines at 6–8% opacity, inset to the text
- [ ] Tables have no vertical rules
- [ ] Borders reserved for focus/selection — and inputs (≥3:1)

_Source: reel [1924519028576114](https://www.facebook.com/reel/1924519028576114)_

## Border radius system

Problem: every corner is rounded and it still looks off, because one radius everywhere is not a system.

1. Nested corners: inner = outer − padding (card 12, padding 8 → inner 4). Same radius inside and out makes the inner corner bulge; concentric corners share one center.
2. Radius follows size, one scale for every element: sm 4 (chip, badge), md 8 (button, input), lg 12 (card), xl 16 (modal, sheet). Not `border-radius: 8px` on everything.
3. Full radius (9999) is a shape, not a number: only for things that fit on one line (chips, avatars, toggles). Multi-line elements like cards get a real number.
4. Round only the corners that have space around them; square off any that touch a screen edge: a sidebar flush left, a toast or sheet docked to the bottom → `border-radius: 16px 16px 0 0`.
5. A selection ring drawn as its own box 2px outside: flip the formula, outer = inner + gap (card 8 → ring 10). Inheriting 8 makes the corners pinch.
6. Edge-to-edge image in a rounded card: let the card clip it (`overflow: hidden`), or its square corners poke through. Inset image: subtract the padding (same rule as #1).

```css
:root { --r-sm: 4px; --r-md: 8px; --r-lg: 12px; --r-xl: 16px; --r-full: 9999px; }
.card { border-radius: var(--r-lg); padding: 8px; overflow: hidden; }
.card > .inner { border-radius: calc(var(--r-lg) - 8px); }          /* 4 */
.card:focus-visible { outline: 2px solid var(--primary); outline-offset: 2px; } /* ring ≈ 10 */
.sheet { border-radius: var(--r-xl) var(--r-xl) 0 0; }
```

- [ ] Inner radius = outer − padding
- [ ] Radius scales with element size (4/8/12/16)
- [ ] 9999 only on single-line shapes
- [ ] Flush edges have 0 radius
- [ ] Rings use outer = inner + gap
- [ ] Cards clip edge-to-edge media

_Source: reel [1620756073024890](https://www.facebook.com/reel/1620756073024890), reel [1759668412405830](https://www.facebook.com/reel/1759668412405830)_

## Layered shadows and elevation

Problem: one black shadow at 25% (`0 4px 20px rgba(0,0,0,.25)`) makes cards look dirty.

1. Stack two shadows: a tight contact shadow (0 1px 2px) and a wide lift shadow (0 8px 24px).
2. Tint, don't blacken: use the background hue (e.g. zinc-900 rgb 24 24 27) at ~8%.
3. Light comes from above: positive Y, zero X, on every shadow in the app, so nothing is lit by two suns.
4. Elevation is a scale: map card, dropdown and modal to shadow-1/2/3 and allow no one-off values. Two levels (resting, floating) is the minimum.
5. Dark mode: shadows are barely visible. Show elevation through a lighter surface (e.g. #18181B) and a 1px top border (`rgba(255,255,255,.1)`).

```css
:root {
  --shadow-1: 0 1px 2px rgba(24,24,27,.08), 0 8px 24px rgba(24,24,27,.08);
}
[data-theme="dark"] .card { box-shadow: none; background: #18181B;
  border-top: 1px solid rgba(255,255,255,.1); }
```

- [ ] Two-layer shadows, tinted ~8%, never black 25%
- [ ] X offset 0, Y positive everywhere
- [ ] Only shadow tokens (card/dropdown/modal), no ad-hoc values
- [ ] Dark mode uses lighter surfaces + top hairline instead of shadows

_Source: reel [1691264189015320](https://www.facebook.com/reel/1691264189015320), reel [1759668412405830](https://www.facebook.com/reel/1759668412405830)_

## Cards are a system

Problem: cards for everything is an AI tell; border, shadow and flat are mixed at random.

1. A card represents a single entity with a single destination. A form section (profile, notifications, billing) is not a card — 3 sections, not 3 cards.
2. The background picks the treatment: on white (#FFFFFF) → border; on tinted (#F4F4F5) → shadow; inside a panel (#FAFAFA) → flat. A shadow on white barely reads; border + shadow is a double outline.
3. A clickable card is clickable everywhere: one action, whole surface; hover lifts the whole card. Two buttons inside means it is a panel, not a card — put the rest in a menu.
4. Never nest cards. Flatten the inner one and let dividers do the grouping (avoid 24 + 24 + 24 padding stacks).
5. Media keeps one aspect ratio across the grid (16:9 on every card), cropped not stretched (`object-fit: cover`). One tall image breaks the row.
6. Dark mode: replace shadows with a border one step lighter than the surface (e.g. `rgba(255,255,255,.10)`), and express elevation with surface tint (surface 0 #09090B → surface 1 → surface 2).

- [ ] Every card = one entity with one destination
- [ ] Treatment matches background (white→border, tinted→shadow, panel→flat)
- [ ] Whole card is the hit area; no 2 buttons inside
- [ ] No cards inside cards
- [ ] One media ratio (16:9), cropped
- [ ] Dark mode: border + tint, 0 shadow

_Source: reel [1638166994563234](https://www.facebook.com/reel/1638166994563234)_
