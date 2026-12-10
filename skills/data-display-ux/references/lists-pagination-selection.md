# Pagination and bulk selection

## Pagination

Problem: offset pagination drifts. A row inserted at the top pushes every later page by one, so items repeat.

1. **Use cursors, not offsets.** Paginate by "after this ID" (`WHERE id < :lastId`, `?after=cursor_abc123`) instead of `OFFSET 500 LIMIT 10`. The list stays stable while data changes.
2. **Pick the pattern for the job:**
   - Numbered pages — for jumping to any page.
   - Load more — the user stays in control.
   - Infinite scroll — for feeds.
3. **Never render every page link.** Show about 7 cells: first, gap (…), current pages, gap, last. Always keep first and last reachable.
4. **Restore scroll on Back.** Returning from a detail page lands on the row the user left, not at the top.
5. **Put the page in the URL** (`/users?page=500`). Refresh keeps the page and the link is shareable. State lives in the address bar.

```ts
// First … current±1 … last  (≈7 cells)
function pages(cur: number, last: number) {
  const set = new Set([1, cur - 1, cur, cur + 1, last].filter(p => p >= 1 && p <= last));
  const out: (number | "…")[] = [];
  [...set].sort((a, b) => a - b).forEach((p, i, a) => { if (i && p - a[i - 1] > 1) out.push("…"); out.push(p); });
  return out;
}
```

- [ ] Cursor-based API for mutable lists
- [ ] Pattern chosen by job (numbered / load more / infinite)
- [ ] ~7 page cells with first + last always visible
- [ ] Scroll position restored on Back
- [ ] `?page=` (or cursor) in the URL

_Source: reel [4488595424803425](https://www.facebook.com/reel/4488595424803425)_

## Bulk actions and select all

Problem: users lose track of what they selected, "select all" silently means 6 visible rows (or 247 hidden ones), and selection dies on page change.

1. **Tri-state header checkbox:** checked (every row), empty (none), partial/indeterminate dash (some). The partial state is not optional. Clicking a partial box selects everything — never clears it.
2. **Name the number.** "Select all" grabs the rows on screen (e.g. 6). Then offer "Select all 247 matching" — never a bare "all". When a filter changes the match count, the label updates live (e.g. Plan: Pro → 97).
3. **Shift+click selects a range** — every desktop user expects it.
4. **Selection lives in app state** (a set of row IDs), not in the visible rows, so it survives page changes.
5. **Destructive bulk actions: undo, not confirm.** Echo the count in the button ("Delete 247"), run it immediately, then offer Undo for 10 seconds. A "Are you sure?" modal is friction without recovery; reversible beats careful.

```tsx
const [selected, setSelected] = useState<Set<string>>(new Set());
const all = visible.every(r => selected.has(r.id));
const some = !all && visible.some(r => selected.has(r.id));
<input type="checkbox" checked={all} ref={el => el && (el.indeterminate = some)}
       aria-checked={some ? "mixed" : all}
       onChange={() => selectAllVisible()} /* partial → select all */ />
{all && total > visible.length && <button>Select all {total} matching</button>}
<button>Delete {selected.size}</button>
// after delete: toast "247 members deleted · Undo" for 10 s
```

- [ ] Header checkbox has an indeterminate state; partial click selects all
- [ ] "Select all N matching" with live N
- [ ] Shift+click range selection
- [ ] Selected IDs persist across pages
- [ ] Bulk delete shows the count, runs, offers 10 s undo (no confirm modal)

_Source: reel [1481497547331280](https://www.facebook.com/reel/1481497547331280)_
