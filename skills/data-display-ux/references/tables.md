# Data tables

Structure, alignment, rows, density, pinning, empty cells, row actions and status badges.
For tables on small screens see `tables-mobile.md`; for digit/number rules see `numbers-and-real-data.md`.

## Alignment: numbers right, text left

Problem: centered amounts in proportional figures never line up, so the eye cannot compare them.

1. Right-align every numeric column (amounts, counts, durations). Left-align text columns.
2. Turn on tabular figures for numeric cells so digits share one width and decimals stack. The column should read like a receipt.
3. Never center numbers.
4. Right-align the numeric column header too, so it sits over its digits (suggested).

```css
td.num, th.num { text-align: right; font-variant-numeric: tabular-nums; }
td.text, th.text { text-align: left; }
```

- [ ] No `text-align: center` on any number column
- [ ] `tabular-nums` on every numeric cell
- [ ] Text columns left-aligned

_Source: reel [1268917731967815](https://www.facebook.com/reel/1268917731967815)_

## Row separators: one hairline, hover does the rest

Problem: zebra stripes make every other row shout for no reason and compete with the content.

1. Separate rows with a single hairline border.
2. Highlight the row under the pointer on hover (and the focused row for keyboard users).
3. Use zebra stripes only on very wide tables (e.g. 12 columns), where the eye needs help tracking across.

```css
tbody tr { border-bottom: 1px solid var(--border-subtle); }
tbody tr:hover, tbody tr:focus-within { background: var(--row-hover); }
```

- [ ] No stripes on normal-width tables
- [ ] Hairline between rows
- [ ] Hover/focus row highlight present

_Source: reel [1268917731967815](https://www.facebook.com/reel/1268917731967815)_

## Density: row height, padding and font move together

Problem: shrinking only the font leaves tall rows of empty air around tiny text; a single fixed row height suits neither ops nor review.

1. Treat row height as a design decision, not leftover padding.
2. Density is three coupled tokens: row height, cell padding, font size. Change all three at once.
3. Offer exactly three presets via one toggle. No slider (Gmail ships exactly three).
4. Density applies to tables and lists only. Never to forms: a cramped input is harder to tap and read (compare a 44px input with a 28px list row).
5. Persist the choice per user AND per view (one user may want dense invoices and a comfortable inbox).
6. Pick the default from the pointer: `pointer: coarse` (touch) starts comfortable, `pointer: fine` (mouse) starts compact, because a finger needs a taller row.
7. Dense modes suit ops / monitoring; airy modes suit review.

### Default token table

| Token | Dense | Compact | Comfortable |
|---|---|---|---|
| `--row-h` | 32px | 40px | 52px |
| `--cell-px` | 8px | 12px (suggested) | 16px |
| `--cell-font` | 13px | 14px (suggested) | 15px |
| Default when | — (opt-in, ops) | `pointer: fine` | `pointer: coarse` |

```css
:root { --row-h: 40px; --cell-px: 12px; --cell-font: 14px; }          /* compact, mouse */
@media (pointer: coarse) { :root { --row-h: 52px; --cell-px: 16px; --cell-font: 15px; } }
[data-density="dense"]       { --row-h: 32px; --cell-px: 8px;  --cell-font: 13px; }
[data-density="compact"]     { --row-h: 40px; --cell-px: 12px; --cell-font: 14px; }
[data-density="comfortable"] { --row-h: 52px; --cell-px: 16px; --cell-font: 15px; }
td { height: var(--row-h); padding-inline: var(--cell-px); font-size: var(--cell-font); }
```

Store the preference keyed by view, e.g. `density:{userId}:{viewId}` (suggested key shape).

- [ ] Height, padding and font change together
- [ ] Exactly three presets, one toggle, no slider
- [ ] Forms are excluded from density
- [ ] Choice saved per user per view
- [ ] Initial default from `(pointer: coarse)` / `(pointer: fine)`

_Source: reels [1268917731967815](https://www.facebook.com/reel/1268917731967815), [1839201624078136](https://www.facebook.com/reel/1839201624078136)_

## Sticky identity column and header

Problem: 12 columns, 6 on screen; scroll right and you lose which row you're on; scroll down and you lose the column names.

1. Pin the first (identity) column with `position: sticky; left: 0`.
2. Pin the header on vertical scroll with `position: sticky; top: 0`.
3. Context (row name + column names) never leaves the screen.

```css
thead th { position: sticky; top: 0; z-index: 2; background: var(--surface); }
td:first-child, th:first-child { position: sticky; left: 0; z-index: 1; background: var(--surface); }
thead th:first-child { z-index: 3; }
```

- [ ] Identity column sticky on horizontal scroll
- [ ] Header sticky on vertical scroll
- [ ] Sticky cells have an opaque background

_Source: reel [1268917731967815](https://www.facebook.com/reel/1268917731967815)_

## Cells: empty, long text, numbers

Problem: a blank cell is ambiguous (missing, zero or loading?), and long text wraps and blows up row height.

1. Show a dash for missing values, never a blank. Zero is shown as `0`; loading gets a loading state — keep the three distinct.
2. Keep one line per row: truncate long text with an ellipsis and show the full value in a tooltip on hover.
3. Never truncate numbers (`$12,48…` is wrong; show `$12,480.75`).
4. For truncation inside flex/grid cells and middle-truncation of file names/emails, see `numbers-and-real-data.md`.

```css
td.text { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 0; } /* inside table-layout: fixed */
```

- [ ] Missing = "—", zero = "0", loading = skeleton/spinner
- [ ] Long text truncated + `title`/tooltip with full value
- [ ] No numeric cell truncated

_Source: reel [1268917731967815](https://www.facebook.com/reel/1268917731967815)_

## Row actions and sort indicators

Problem: repeating action icons on every row adds noise (7 rows × 2 actions = 14 icons).

1. Reveal row actions on hover or keyboard focus of the row — one row, one set of actions.
2. On touch devices keep a kebab (⋮) menu per row, since there is no hover.
3. Show the sort arrow only on the actively sorted column.

```css
.row-actions { opacity: 0; }
tr:hover .row-actions, tr:focus-within .row-actions { opacity: 1; }
@media (hover: none) { .row-actions { opacity: 1; } } /* render kebab */
```

- [ ] Actions hidden until hover/focus on pointer devices
- [ ] Kebab menu on touch
- [ ] Sort arrow visible on the active column only (add `aria-sort` on it)

_Source: reel [1268917731967815](https://www.facebook.com/reel/1268917731967815)_

## Status badges

Problem: status pills are either a rainbow nobody can decode or loud solid fills nobody actually reads.

1. Four meanings, four colors: green = success, amber = warning, red = danger, gray = neutral. Adding a fifth ("info", "custom") breaks the code nobody remembers.
2. Drop the solid fill. Tint the background at 12% of the hue and use a lighter shade of the same hue for text (e.g. `bg: teal / 12%`, `color: teal-300` on dark), so a full table stays calm.
3. Give each status its own icon (Lucide `Check`, `Clock`, `X`). About 1 in 12 men can't tell red from green — shape carries the meaning, not color alone.
4. Label the state, not the action: "Paid", "Failed", "Active". Never "Pay" or "Retry" — verbs make a badge look clickable. Put actions in a real button.
5. Keep it small: 20–22px tall, 12px text. The row name (14px) is always louder than the badge.

```tsx
const tone = { success: "green", warning: "amber", danger: "red", neutral: "gray" } as const;
<span className="inline-flex h-[22px] items-center gap-1 rounded-full px-2 text-[12px]
                 bg-green-500/12 text-green-300">
  <Check className="size-3" aria-hidden /> Paid
</span>
```

- [ ] Only 4 tones in use
- [ ] Tinted 12% background, no solid fills
- [ ] Icon per status (not color alone)
- [ ] Labels are states (adjective/past participle), not verbs
- [ ] Badge 20–22px tall, 12px text, smaller than the 14px name

_Source: reel [1160961899819585](https://www.facebook.com/reel/1160961899819585)_
