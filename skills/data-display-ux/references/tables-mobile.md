# Tables on a phone

Problem: a 6-column table shrunk to fit a phone (e.g. 15px text plus horizontal scroll) is unreadable. Restructure it instead of shrinking it.

## Six moves to restructure a table into cards

1. **Rank by use, not position.** Only about 3 of 6 columns fit on one line. Choose them by role — identity, value, state — not by keeping the leftmost ones. The ID column goes first; nobody reads it on a phone.
2. **Stack, don't scroll.** Horizontal scroll hides half the row. Use two lines per row: name left + amount right on line 1, status + due date on line 2. The row reads as one thumb-sized unit.
3. **One slot for the amount.** Cards kill comparison when amounts drift under names. Put the amount in the same slot on every card (top right), with `tabular-nums`, so the list is still a column of numbers.
4. **Label the ambiguous.** Cards have no header row. A bare "Mar 04" means nothing; write "Due Mar 04". A dollar amount needs no label. Sorting moves from the header into a control (e.g. "Sort · Due date").
5. **Hidden isn't deleted.** Tapping the row reveals the dropped fields (invoice ID, notes, actions). For one or two fields, expand in place; for the full record, use a bottom sheet. Never navigate to a new page just to glance.
6. **The table owns the breakpoint.** The breakpoint is the table's width, not the screen's. Six columns need 700px; below that, render cards. Use one container query, so the same table in a 400px desktop side panel also turns into cards.

```css
.table-wrap { container-type: inline-size; }
@container (max-width: 700px) {
  table, thead { display: none; }      /* or render the card list variant */
  .card-list { display: grid; }
}
.card { display: grid; grid-template-columns: 1fr auto; row-gap: 4px; }
.card .amount { grid-column: 2; grid-row: 1; text-align: right; font-variant-numeric: tabular-nums; }
.card .meta   { grid-column: 1 / -1; } /* status · Due Mar 04 */
```

- [ ] Columns ranked by identity / value / state; ID dropped on phone
- [ ] No horizontal scroll; 2 lines per row
- [ ] Amount in a fixed top-right slot, tabular figures
- [ ] Dates labelled ("Due …"); sort is a separate control
- [ ] Hidden fields reachable: expand in place or bottom sheet, never a new page
- [ ] `@container (max-width: 700px)`, not a viewport media query

_Source: reel [1074809841592221](https://www.facebook.com/reel/1074809841592221)_
