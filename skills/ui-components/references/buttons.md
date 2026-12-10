# Buttons

## Six rules for a button

Problem: most buttons ship with a tiny hit area, a vague label, competing primaries, a jumpy loading state and no focus ring.

Anatomy: shadow (depth), fill (color), border (edge), label (the action), focus ring (keyboard).

1. **Tap target ≥ 44px tall**, even when the visible button is smaller (e.g. a 32px visual inside a 44px hit area).
2. **The label names the action.** "Create workspace", not "Submit".
3. **One primary per screen.** Secondary actions like Cancel go ghost so the eye knows where to land.
4. **Loading keeps its width.** Swap the label for a spinner at the same width and ignore further clicks until the request resolves (one request sent, second click ignored).
5. **Focus is always visible** for keyboard users. Never ship `outline: none` without a replacement.
6. **A disabled button says why** ("Name your workspace first"). Full disabled-state rules live in the sibling skill `forge:ux-states-and-flows`.

```tsx
<button
  type="submit"
  className="relative min-h-11 px-4 focus-visible:outline-2 focus-visible:outline-offset-2"
  style={{ minWidth: width /* lock width measured before loading */ }}
  aria-busy={loading}
  onClick={() => { if (loading) return; submit(); }}
>
  {loading ? <Spinner aria-label="Creating workspace" /> : "Create workspace"}
</button>
```

```css
/* Extend the hit area beyond a small visual button */
.btn-sm { position: relative; height: 32px; }
.btn-sm::after { content: ""; position: absolute; inset: -6px 0; } /* 32 + 12 = 44px */
```

- [ ] Hit area ≥ 44px tall
- [ ] Label is a verb + object, not "Submit"/"OK"
- [ ] Exactly one primary; Cancel is ghost
- [ ] Loading: same width, spinner, double clicks ignored
- [ ] `:focus-visible` ring present; no bare `outline: none`
- [ ] Disabled state explains what unlocks it (see `forge:ux-states-and-flows`)

_Source: reel [1139380479074325](https://www.facebook.com/reel/1139380479074325)_
