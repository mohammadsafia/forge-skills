# Kanban boards and calendar week view

## Kanban board

Problem: one drag hides five decisions; get them wrong and cards jump, columns overflow and the board stops being trusted.

1. **The drag preview lifts:** scale 1.03, +8px shadow, 3° tilt (Trello tilts the same way). A flat dragged card reads as "not grabbed"; the tilt says it's in your hand.
2. **Placeholder = card height.** Reserve a slot as tall as the dragged card (e.g. 96px), so the column shifts once on hover and not again on drop. A thin insertion line causes a layout shift on drop.
3. **WIP limit on the column header** ("In progress 3 / 4"). Color the header when the limit is hit (4 / 4) and refuse the 5th card with a message ("WIP limit reached — finish one first"). The board says stop before the manager does.
4. **Collapse columns, don't scroll sideways.** Collapse low-attention columns (e.g. "Done · 42", "Staging · 1") into narrow labelled strips so all 7 columns fit with 0 horizontal scroll.
5. **Swimlanes, not separate boards.** Split teams/platforms (Web, Mobile) as lanes inside one board — one board, N lanes — instead of two boards with two truths.

```css
.card.dragging { transform: scale(1.03) rotate(3deg); box-shadow: 0 8px 24px rgb(0 0 0 / .2); } /* blur + opacity suggested */
.placeholder { height: var(--drag-h); } /* set from the dragged card's measured height */
.column[data-wip="full"] .column-header { color: var(--warning); }
```

- [ ] Drag preview: scale 1.03, 8px shadow, 3° tilt
- [ ] Placeholder height equals dragged card height; no line indicator
- [ ] WIP count `n / limit` in header, color on hit, over-limit drop refused
- [ ] Columns collapse instead of horizontal scroll
- [ ] Teams as swimlanes within one board

_Source: reel [1114841577734481](https://www.facebook.com/reel/1114841577734481) (narration covers 1–3; 4–5 from on-screen text)_

## Calendar week view

Problem: a week with 40 events turns into overlaps, rainbows and hidden "+1 more" chips.

1. **Grid:** 7 columns, 24 rows, one hour per row. Put hour labels on the line, not inside the cell.
2. **Now:** a red line marks the current time. On open, scroll to now (e.g. 8:00), not to midnight.
3. **Color per calendar as a stripe, not a fill:** use a 3px left stripe over a 10% tint, which keeps titles legible for any hue (example: white on solid amber is 1.9:1; stripe + 10% tint reads at 11.4:1). Full fills turn a busy week into a rainbow.
4. **Overlaps go side by side:** two events in the same hour get 1/2 width each; three get 1/3. Never stack them and never hide one behind "+1 more".
5. **Height is duration:** 60px per hour (2h = 120px). A 15-minute event still gets its title on a single clipped line; anything shorter (e.g. 5 min) becomes a thin bar with the title on hover.
6. **Drag to create:** drag an empty area to create an event, in 15-minute steps. The body moves it and only the bottom edge resizes it. Keep the time label live during the drag.
7. **All-day events live in a pinned row above the grid**; do not draw them as 00:00–24:00 blocks. The grid scrolls under the pinned row.

```css
.week { display: grid; grid-template-columns: auto repeat(7, 1fr); }
.hour { height: 60px; }
.event { border-left: 3px solid var(--cal); background: color-mix(in srgb, var(--cal) 10%, transparent);
         top: calc(var(--start-min) * 1px); height: calc(var(--dur-min) * 1px);
         left: calc(var(--col) * 100% / var(--cols)); width: calc(100% / var(--cols)); }
.event .title { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
```

- [ ] 7×24 grid, labels on the hour line
- [ ] Now-line visible; initial scroll to now
- [ ] 3px stripe + 10% tint, titles readable
- [ ] Overlaps split width (1/2, 1/3), no "+N more"
- [ ] 60px/hour; ≥15 min shows a 1-line title; shorter = hover bar
- [ ] Drag-create snaps to 15 min; resize from bottom edge only; label updates live
- [ ] All-day events in a pinned row

_Source: reel [1438584748132985](https://www.facebook.com/reel/1438584748132985)_
