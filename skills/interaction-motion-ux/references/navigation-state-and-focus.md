# Navigation state and focus

Scroll restoration, sticky-header offsets and keyboard focus. Broader accessibility (contrast, labels) is in the sibling skill `forge:ui-visual-system` / `forge:ui-components`.

## Scroll restoration and sticky headers

Problem: an SPA resets scroll to 0 on every route change, so "Back" dumps the user at the top instead of the post they were on.

1. **Position is state.** Save the scroll position per history entry on leave; restore it on return (e.g. `/feed → 1840` saved, `1840 → restored`). The browser did this for multi-page sites; client-side routers often don't.
2. **Offset for the sticky header.** Subtract the header height from the restored position (e.g. `scrollTo(y)` → `scrollTo(y - 88)` for an 88px header).
3. **Anchors need `scroll-margin-top`** or headings tuck under the bar (e.g. `scroll-margin-top: 96px` for the 88px header).
4. **Infinite scroll buries the footer.** Links, contact and terms in the footer become unreachable. Move them elsewhere or switch to a "Load more" button (suggested).

```js
history.scrollRestoration = 'manual';
const positions = new Map(); // key: history entry (e.g. history.state.key or location.key)

router.beforeEach((from) => positions.set(from.key, window.scrollY));
router.afterEach((to) => {
  const y = positions.get(to.key);
  window.scrollTo(0, y ?? 0); // restored y was measured under the same header, so no offset needed
});

// jumping to a specific row/element: offset by the sticky header
const HEADER = document.querySelector('.site-header').offsetHeight; // e.g. 88px
window.scrollTo(0, row.getBoundingClientRect().top + window.scrollY - HEADER);
```

```css
.site-header { position: sticky; top: 0; height: 88px; }
:target, h2[id], h3[id] { scroll-margin-top: 96px; } /* header height + breathing room */
```

- [ ] Back navigation restores the previous scroll position
- [ ] Programmatic scrolls subtract the sticky header height
- [ ] Anchor targets have `scroll-margin-top` ≥ header height
- [ ] Footer content is reachable (no infinite scroll trapping it)

_Source: reel [1862628335143062](https://www.facebook.com/reel/1862628335143062)_

## Focus states and keyboard navigation

Problem: `outline: none` makes the page invisible to keyboard users (WCAG 2.4.7 failure) and CSS reordering makes Tab jump around.

1. **Never ship `outline: none` without a replacement.** A ring needs **2px width**, a **2px offset**, and **≥ 3:1 contrast** on every background it appears on (light and dark).
2. **Use `:focus-visible`** — mouse click shows no ring, Tab shows the ring. Both audiences win.
3. **Visual order = DOM order.** Reordering with CSS (`order`, grid placement, `row-reverse`) makes Tab teleport; reorder the DOM instead.
4. **Trap focus in modals.** Tab cycles inside the dialog and wraps; Escape closes it and returns focus to the button that opened it. Native `<dialog>.showModal()` provides trap + Escape; you still restore focus.
5. **Skip link.** When ~40 links stand before content, add "Skip to main content": the first focusable element, invisible until focused.

```css
:focus { outline: none; }                 /* only acceptable WITH the rule below */
:focus-visible {
  outline: 2px solid #14B8A6;             /* must reach 3:1 against every background */
  outline-offset: 2px;
}

.skip-link { position: absolute; left: 8px; top: -100px; }
.skip-link:focus-visible { top: 8px; }
```

```html
<a class="skip-link" href="#main">Skip to main content</a>
<!-- header with many links -->
<main id="main" tabindex="-1">…</main>
```

```js
openBtn.addEventListener('click', () => dialog.showModal()); // traps focus, Esc closes
dialog.addEventListener('close', () => openBtn.focus());    // hand focus back
```

- [ ] No `outline: none` without a `:focus-visible` replacement
- [ ] Focus ring 2px, offset 2px, ≥ 3:1 contrast on light and dark
- [ ] Tab order follows visual order (no CSS-only reordering of interactive items)
- [ ] Modals trap focus, wrap, close on Esc, return focus to the trigger
- [ ] Skip link is the first focusable element and visible on focus

_Source: reel [4421962048072389](https://www.facebook.com/reel/4421962048072389)_
