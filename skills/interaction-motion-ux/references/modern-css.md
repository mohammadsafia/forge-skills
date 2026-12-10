# Modern CSS: `:has()` instead of JavaScript state

`:has()` is the parent selector: CSS can now look *up* the tree, not only down and forward. Supported in every major browser since 2023 (Chrome 105, Safari 15.4, Firefox 121, Edge 105). Use it to delete `useState`/`onChange` plumbing that only exists to style things. View transitions live in [motion-timing.md](motion-timing.md).

## Five `:has()` selectors that replace JavaScript

Problem: UI state the browser already knows (checked, invalid, present, count, open) gets duplicated into React state and change handlers.

1. **Parent reacts to its child — selectable cards.** `.plan:has(:checked)` styles the whole plan card when its radio is checked. Zero lines of JavaScript.
2. **Field-level validation.** `.field:has(:user-invalid)` turns border, label and icon to the error state together — no `onChange`, no `useState` error flag. `:user-invalid` only fires after the user interacts, so pristine fields stay calm.
3. **Form-level validation.** `form:has(:user-invalid) button` dims/disables the submit (Pay) button while any field is invalid.
4. **Layout follows the DOM.** `.app:has(aside)` adds a grid column when a sidebar is rendered and collapses when it's removed. State lives in the DOM, not a boolean prop.
5. **Quantity query.** `.plans:has(> :nth-child(n + 5))` switches to a compact density once a fifth child appears (4 children = wide, 5 = compact). Replaces `items.length > 4 ? 'compact' : 'wide'`.
6. **Document reacts to a modal.** `body:has(dialog[open])` locks scroll and dims the app behind. The dialog does nothing itself; closing it restores everything — no cleanup effect.

```css
/* 01 parent: selectable card */
.plan:has(:checked) { border-color: var(--accent); }

/* 02 field validation */
.field:has(:user-invalid) { border-color: var(--error); }
.field:has(:user-invalid) .label,
.field:has(:user-invalid) .icon { color: var(--error); }

/* 03 form validation gates the submit */
form:has(:user-invalid) button[type="submit"] { opacity: .4; pointer-events: none; }

/* 04 layout follows the DOM */
.app { display: grid; grid-template-columns: 1fr; }
.app:has(aside) { grid-template-columns: 280px 1fr; }

/* 05 quantity query */
.plans { --density: wide; }
.plans:has(> :nth-child(n + 5)) { --density: compact; }

/* 06 modal open: lock scroll, dim the page */
body:has(dialog[open]) { overflow: hidden; }
body:has(dialog[open]) .app { opacity: .5; } /* (suggested) dim value */
```

- [ ] No React/JS state exists solely to style a parent from a child's `:checked` / `:invalid` / presence
- [ ] Validation styling uses `:user-invalid` (not `:invalid`) so untouched fields don't show errors
- [ ] Optional regions (sidebar, aside) drive layout through `:has()`, not a prop
- [ ] Density changes by child count use a quantity query
- [ ] Scroll-lock for modals is `body:has(dialog[open])`, with no manual cleanup

_Source: reel [1723838365576036](https://www.facebook.com/reel/1723838365576036)_
