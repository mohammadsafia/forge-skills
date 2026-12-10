# Motion timing and view transitions

Durations for every animation you ship, plus the CSS View Transitions patterns that replace most animation-library work. For the `:has()`-based patterns see [modern-css.md](modern-css.md).

## Animation timing numbers

Problem: animations that are too fast read as broken, too slow read as heavy, and identical in/out timing makes the UI feel sluggish.

1. **Entrances: 200–300ms.** Page transitions, modals, panels. Under 200ms looks broken (50ms demo = "too fast"); 700ms = "too slow". 250ms is a good default.
2. **Exits are faster than entrances: 150–200ms.** The decision is already made by then. Pair them: in 250ms / out 150ms (correct) — not in 250 / out 250 (wrong).
3. **Feedback: under 100ms.** Button press, hover, toggle. 200ms already reads as laggy.
4. **Attention: 500–800ms with bounce.** Errors, notifications, the "wiggle"/shake. A smooth fade here is boring; bounce + shake catches the eye. Slow enough to notice, fast enough not to annoy.
5. **List stagger: 50ms per item.** Not 30ms (blurs together), not 100ms (drags).

| Kind | Duration | Examples |
|---|---|---|
| Feedback | < 100ms | press, hover, toggle |
| Exit | 150–200ms | close modal, dismiss panel |
| Entrance | 200–300ms | open modal, page transition, panel |
| Attention | 500–800ms + bounce | error shake, notification |
| Stagger | 50ms / item | list reveal |

```css
:root {
  --dur-feedback: 90ms;   /* (suggested) any value < 100ms */
  --dur-exit: 150ms;
  --dur-enter: 250ms;
  --dur-attention: 600ms; /* within 500–800ms, use a bounce/overshoot curve */
  --stagger: 50ms;
}
.modal[data-state="open"]   { animation: modal-in  var(--dur-enter) both; }
.modal[data-state="closing"] { animation: modal-out var(--dur-exit) both; }
.list > li { animation: fade-up var(--dur-enter) both; animation-delay: calc(var(--i) * var(--stagger)); }
.field--error { animation: shake var(--dur-attention); }
```

- [ ] Every entrance is 200–300ms
- [ ] Every exit is shorter than its entrance (150–200ms)
- [ ] Press/hover/toggle feedback is < 100ms
- [ ] Error/notification attention motion is 500–800ms with bounce
- [ ] Lists stagger at 50ms per item

_Source: reel [899027719817805](https://www.facebook.com/reel/899027719817805)_

## View transitions: five morphs with one CSS property

Problem: cards that "become" pages, list reorders and modals pop in from nowhere unless you pull in an animation library — the browser can morph them natively.

1. **Card → page.** Give the card image and the page header the *same* `view-transition-name`. The browser then morphs size, position and radius between the two.
2. **SPA: wrap the DOM update** in one `document.startViewTransition(() => update())` call.
3. **List reorder / sort / filter / delete.** Give *every* item its own unique name (e.g. via a CSS variable per item). Each row slides to its new spot with zero animation code.
4. **Names must be unique.** Two elements with the same name at once → the whole transition is skipped (`InvalidStateError: duplicate name`).
5. **Theme toggle that spreads.** The page itself is captured as `root`. Animate a `clip-path: circle()` on `::view-transition-new(root)` from the clicked button's coordinates (e.g. 600ms).
6. **Modal born from its button.** The button holds the name; on open, move the name from the button to the dialog inside the transition callback. The dialog then grows out of its trigger.
7. **Cross-document (MPA).** Add `@view-transition { navigation: auto; }` to both pages — same morph, no framework.
8. **Progressive enhancement.** Browsers without support swap instantly. Always feature-detect `document.startViewTransition`.

```css
/* 1. card -> page: same name on both states */
.card img, .page-header { view-transition-name: hero; }

/* 3. every item, its own name */
li { view-transition-name: var(--trip); }   /* <li style="--trip: trip-1"> */

/* 5. theme reveal from the click point */
::view-transition-new(root) { animation: reveal 600ms; }
::view-transition-old(root) { animation: none; }
@keyframes reveal {
  from { clip-path: circle(0 at var(--x) var(--y)); }
  to   { clip-path: circle(150% at var(--x) var(--y)); } /* (suggested) end radius */
}

/* 7. cross-document, put on BOTH pages */
@view-transition { navigation: auto; }
```

```js
// 2. SPA: one call wraps the DOM update
function go(update) {
  if (!document.startViewTransition) return update(); // instant swap fallback
  document.startViewTransition(update);
}

// 5. theme toggle from the clicked button
toggle.addEventListener('click', (e) => {
  document.documentElement.style.setProperty('--x', `${e.clientX}px`);
  document.documentElement.style.setProperty('--y', `${e.clientY}px`);
  go(() => document.documentElement.classList.toggle('dark'));
});

// 6. modal grows from its button: hand the name over
btn.style.viewTransitionName = 'share';
document.startViewTransition(() => {
  btn.style.viewTransitionName = 'none';
  dialog.style.viewTransitionName = 'share';
  dialog.showModal();
});
```

- [ ] Shared element uses the same `view-transition-name` in both states, and only one element holds it at a time
- [ ] Reorderable lists give each item a unique name
- [ ] SPA updates are wrapped in `startViewTransition`, with a feature-detect fallback
- [ ] Modals open from their trigger, not from nowhere
- [ ] MPA pages both opt in with `@view-transition { navigation: auto; }`
- [ ] Transition durations still follow the timing table above

_Source: reel [1617431583257999](https://www.facebook.com/reel/1617431583257999)_
