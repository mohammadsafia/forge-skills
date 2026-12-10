---
name: forge:data-display-ux
description: "Rules with exact numbers for showing data — data tables (alignment, row density presets, sticky columns, empty cells, row actions), status badges, tables on mobile (cards + container query), number formatting (tabular-nums, 1K/1M, relative time, currency), honest charts, pagination, bulk selection / select all, calendar week view, kanban boards, and layouts robust to real data (long names, file names, URLs, live numbers). Use whenever building, styling or reviewing a table, data grid, list, dashboard, chart, KPI, status pill/badge, paginator, checkbox bulk-action bar, calendar, or kanban board, or when text truncation, ellipsis or overflow breaks a layout."
---

# Data display UX

Defaults and review checklists for any screen that shows data. Related skills: `forge:ui-visual-system` (color, type), `forge:ui-components` (buttons, inputs), `forge:ux-states-and-flows` (empty/loading/error, undo), `forge:interaction-motion-ux` (drag, hover motion).

## Step 1 — Read the Project First

1. Find the project's own rules: `CLAUDE.md`, design tokens (`src/index.css` or the Tailwind config), and the shared components barrel. If `kit.lock.json` exists at the repository root, read `../_shared/rsk-kit.md`.
2. Project decisions win. Where an existing token, component or recorded decision differs from a number here, keep the project's value and mention the difference. Use these numbers where the project has no rule.
3. Reuse an existing shared component before building a new one.
4. Treat the CSS, hex values and pixel sizes in the references as illustrations. In project code use theme tokens and the Tailwind scale, logical or RTL-safe directions (`start`/`end`), and `prefers-reduced-motion` for any movement.

Values marked "(suggested)" are implementation defaults rather than sourced rules.

## Step 2 — Open the Matching Reference

| Topic | Read when | File |
|---|---|---|
| Data tables + status badges | Building/reviewing any table: alignment, rows, density, sticky, cells, actions, badges | [references/tables.md](references/tables.md) |
| Tables on a phone | A table must work on a narrow screen or side panel | [references/tables-mobile.md](references/tables-mobile.md) |
| Numbers + real data | Formatting numbers/time/currency; truncation, long names, URLs, live values | [references/numbers-and-real-data.md](references/numbers-and-real-data.md) |
| Charts | Any chart, dashboard graph, sparkline set | [references/charts.md](references/charts.md) |
| Pagination + bulk selection | Paginated lists, select all, bulk delete/archive | [references/lists-pagination-selection.md](references/lists-pagination-selection.md) |
| Kanban + week calendar | Drag-and-drop boards, calendar week/day grids | [references/boards-and-calendars.md](references/boards-and-calendars.md) |

## Step 3 — Apply the Rules

### Tables
- Numbers right-aligned + `font-variant-numeric: tabular-nums`; text left; never center numbers.
- One hairline between rows + hover/focus highlight. Zebra stripes only on very wide (~12-column) tables.
- Sticky identity column (`position: sticky; left: 0`) and sticky header (`top: 0`).
- Missing value = dash "—" (never blank; keep missing vs 0 vs loading distinct).
- Text: one line, truncate with ellipsis + tooltip. Numbers never truncate.
- Row actions revealed on hover/focus; touch gets a kebab. Sort arrow only on the active column.

### Density (row height + padding + font move together)
- Exactly 3 presets, one toggle, no slider (Gmail). Tables and lists only — never forms.
- Save per user AND per view. Default: `pointer: coarse` → comfortable, `pointer: fine` → compact.
- Default tokens (row / inline padding / font): dense 32px / 8px / 13px · compact 40px / 12px / 14px · comfortable 52px / 16px / 15px.

### Status badges
- 4 tones only: green success, amber warning, red danger, gray neutral.
- Background = hue at 12%, text = lighter shade of the hue; no solid fills.
- One icon per status (Lucide Check / Clock / X) — ~1 in 12 men can't tell red from green.
- Label the state ("Paid", "Failed"), never a verb ("Pay", "Retry") — verbs look like buttons.
- 20–22px tall, 12px text; the 14px row name is always louder.

### Tables on mobile
- Don't shrink; restructure. Rank columns by identity / value / state; drop the ID.
- 2 lines per row, no horizontal scroll: name left + amount right, status + date below.
- Amount always top-right, tabular. Label ambiguous values ("Due Mar 04"); sort becomes a control.
- Hidden fields: tap → expand in place (1–2 fields) or bottom sheet (full record); never a new page.
- `@container (max-width: 700px)` → cards (6 columns need 700px); works in a 400px side panel too.

### Numbers and real data
- 1K / 1M / 1B (3,400,000 → 3.4M), exact value on hover.
- Relative time under 24h ("2h ago"), absolute date after.
- Currency symbol out of the number column; align decimals, not `$`.
- `min-width: 0` on flex children that must shrink, or the ellipsis never fires.
- Truncate file names / emails / paths in the middle (keep extension / domain).
- `overflow-wrap: anywhere` for URLs/tokens/IDs (not `word-break: break-all`).
- `tabular-nums` on anything live. Test with empty, 1-char, 40-char+emoji fixtures.

### Charts
- Bars start at 0, no exceptions; line charts may skip zero only if labelled.
- Bars compare, lines show time; no pie past 5 slices.
- Max 5 series per chart; beyond → sortable table or small multiples.
- Color encodes: categorical / sequential / diverging. One accent, rest gray.
- No 3D, shadows, heavy grids (Tufte data-ink). Direct labels at line ends, no legend.
- Aim slopes near 45°. Annotate spikes on the chart ("Launch day, Product Hunt").

### Pagination
- Cursor (`?after=id`), not `OFFSET` — offsets duplicate rows when data is inserted.
- Numbered = jump, Load more = control, Infinite = feeds.
- ~7 page cells: first … current … last; first and last always reachable.
- Restore scroll on Back; page/cursor in the URL (`?page=500`).

### Bulk selection
- Header checkbox tri-state (checked / empty / partial dash); clicking partial selects all.
- "Select all 247 matching" — name the number, update live with filters.
- Shift+click range. Selection = set of IDs in app state; survives paging.
- Destructive bulk: "Delete 247" → run → Undo toast for 10 s. No confirm modal.

### Kanban
- Drag preview: scale 1.03, +8px shadow, 3° tilt (Trello).
- Placeholder = exact card height (no thin line → no jumps).
- WIP `3 / 4` on column header; color at limit; refuse the 5th card.
- Collapse columns instead of horizontal scroll. Swimlanes in one board, not separate boards.

### Calendar week view
- 7 columns × 24 one-hour rows; hour labels on the line; red now-line; open scrolled to now.
- Calendar color = 3px left stripe + 10% fill (title 11.4:1 vs 1.9:1 on solid amber).
- Overlaps side by side: 1/2, 1/3 width; never stacked or "+1 more".
- 60px per hour; 15 min keeps a 1-line clipped title; shorter → bar with hover title.
- Drag-create snaps to 15 min; move by body, resize by bottom edge only; label updates live.
- All-day events in a pinned row above the grid.

## Step 4 — Build or Review

**While building**
- Use the numbers above as defaults/tokens: density tokens, badge size (22px / 12px), 12% tints, 60px/hour, 700px container breakpoint, 10 s undo, 15-min snap.
- Start every table with: numeric columns right + tabular, sticky header + first column, dash for missing, hover-revealed actions, 3-preset density keyed per view.
- Run the real-data fixtures (empty, 1 char, 40 chars + emoji, long URL) before calling a list/card done.
- For empty/loading/error states and undo toasts follow `forge:ux-states-and-flows`; for badge colors/contrast follow `forge:ui-visual-system`.

**While reviewing**
- Open the matching reference file and run its `- [ ]` checklists.
- Report each violation as: `location — current value — rule-compliant value`, e.g.
  - `InvoiceTable.tsx:42 amount cell — text-align: center, proportional digits — text-align: right; tabular-nums`
  - `StatusBadge — solid red fill, 28px, "Retry" — red 12% tint + X icon, 22px/12px, "Failed"`
  - `RevenueChart — y-axis starts at 90 — start at 0`
  - `BulkBar — "Are you sure?" modal — run "Delete 247", Undo toast 10 s`
- Group findings by topic (tables, numbers, charts, pagination, selection, boards/calendar) and lead with ones that mislead users (truncated axes, lost selection, duplicate pages) before cosmetic ones.

## Checklist

- [ ] Numbers are end-aligned with `tabular-nums`; text is start-aligned
- [ ] Density changes row height, padding and font together, and is saved per user and view
- [ ] Status is readable without color
- [ ] The table restructures on narrow containers instead of scrolling sideways
- [ ] Bars start at zero, and every chart has direct labels or a clear legend
- [ ] Selection survives paging, and page state lives in the URL
- [ ] Long names, URLs and empty values were tested, including Arabic text
