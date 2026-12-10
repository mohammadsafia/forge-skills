# Design tokens and system consistency

Related: all other references supply the token values; sibling skill `forge:ui-components` consumes them.

## Five tokens, one screen

Problem: values typed by hand (`padding: 13px`, `color: var(--teal-500)`) turn a wireframe into drift.

1. Every value on the screen comes from a token, never typed by hand (`padding: var(--space-4)`, not `13px`).
2. Name color tokens after their role, never their hue: background, surface, text, muted, primary (`var(--primary)`, not `var(--teal-500)`).
3. Spacing: every gap is a multiple of 4 — 4, 8, 16, 24.
4. Type: define four sizes and reject any other value.
5. Radius: nested corners follow one rule, outer = inner + padding.
6. Shadows: a small level for cards and a large one for toasts, menus and modals.
7. Swap the color roles and you get light/dark mode for free.

```css
:root {
  --color-bg: #FFFFFF; --color-surface: #F4F4F5; --color-text: #18181B;
  --color-muted: #52525B; --color-primary: #2563EB;
  --space-1: 4px; --space-2: 8px; --space-4: 16px; --space-6: 24px;
  --shadow-sm: 0 1px 2px rgba(24,24,27,.08), 0 8px 24px rgba(24,24,27,.08);
}
[data-theme="dark"] { --color-bg: #0B0D10; --color-surface: #13161B; --color-text: rgb(255 255 255 / .87); }
```
(Hex values above are examples taken from other sections of this skill; use the project's own.)

- [ ] No raw px/hex in components — only tokens
- [ ] Color tokens named by role
- [ ] Spacing on 4, ≤ 4–5 type sizes, radius rule, 2 shadow levels
- [ ] Theme switch = swapping role values only

_Source: reel [1759668412405830](https://www.facebook.com/reel/1759668412405830)_

## One root design file; extract, never invent silently

Problem: three generated screens ship three blues (#2563EB, #4F7FE8, #3B82F6) and three button styles; nothing carries between generations, so the product stops looking like one product.

1. Keep one design file at the project root (e.g. `DESIGN.md`) holding tokens, component variants and voice. Every later task reads it first.
2. Rule zero: before inventing anything, read what the project already encodes — `tailwind.config.ts`, `:root` CSS custom properties, `tokens.json` / `theme.ts`, then the most reused component (often `Button`). If those decisions exist, the system already exists.
3. Extract, don't invent (e.g. 11 tokens extracted, 0 invented). Ask only about the gaps.
4. Give each token a one-line reason for existing.
5. After that, a value outside the system is either (a) replaced by the closest token and flagged, or (b) an approved extension written into the file with its reason. Silent invention is how drift starts.
6. Coherence is not distinctiveness: make one explicit decision per axis before styling — type (where the contrast lives), color (one signature color, calibrated neutrals), space (compression, then release), finish (borders or shadows or flat planes, not all three).

- [ ] Root design file exists and is read before styling
- [ ] Tokens extracted from existing config/CSS vars/most-used component first
- [ ] Each token has a reason
- [ ] Off-system values replaced by nearest token or documented as an extension
- [ ] One finish chosen (borders / shadows / flat), not all three

_Source: reel [895404883181820](https://www.facebook.com/reel/895404883181820)_
