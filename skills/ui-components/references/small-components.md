# Small components

Covers: avatars, notification badges, filter chips, copy-to-clipboard buttons, AI chat inputs.

## Avatar

Problem: when the photo fails, the avatar breaks.

1. **Fallback chain:** image → initials → generic icon. Never a broken-image square.
2. **Deterministic color from the name:** hash the name and index into a fixed palette (e.g. `hash % 6`). Same person, same color on every screen. No random colors.
3. **Two initials by default** (first + last name). Drop to one letter only at tiny sizes (≈16px). "JD" reads as a person; a lone "J" reads as a bug.
4. **Groups overlap and cap:** show a fixed number (e.g. 4) and spill the rest into "+3".
5. **Presence lives on the ring** around the avatar (green online, amber away, grey offline), never as a second badge.
6. **Three sizes, then stop:** 24px lists, 32px headers, 40px profiles.

```ts
const hash = (s: string) => [...s].reduce((h, c) => (h * 31 + c.charCodeAt(0)) >>> 0, 0);
const color = PALETTE[hash(name) % PALETTE.length];
const initials = size <= 16 ? first[0] : first[0] + last[0];
```

- [ ] img → initials → icon fallback
- [ ] Name-hashed color
- [ ] 2 initials (1 only when tiny)
- [ ] Capped stack with +N
- [ ] Status on the ring
- [ ] Only 24 / 32 / 40 sizes

_Source: reel [1769259328059594](https://www.facebook.com/reel/1769259328059594)_

## Notification badge

Problem: the red dot is a system, and most apps treat it as decoration.

1. **Cap the count at 99+** so width stays bounded and the layout holds.
2. **Pin to the top corner** of the icon and grow leftward; the icon never moves, whether 1 digit or 3.
3. **Count ≠ status.** Red = act now (a number you clear); green = online (a state). Different objects, different rules.
4. **Dot or number, never both** on the same item. Use a dot for "changed" and a number for quantity.
5. **Clear on open.** A badge that lingers after the user looks trains people to ignore all badges.
6. **Count up, never blink:** increments roll up (5 → 6 → 7); never flash to 0 and back, which reads as a bug.
7. **Badge only what needs a decision.** Overuse makes badges meaningless.

```tsx
const label = count > 99 ? "99+" : String(count);
<span className="relative"><Icon /><span className="absolute top-0 right-0 translate-x-1/2 -translate-y-1/2">{label}</span></span>
```

- [ ] 99+ cap
- [ ] Anchored to corner; icon does not shift
- [ ] Count and status visually distinct
- [ ] One signal per row
- [ ] Clears when the view opens
- [ ] Animated roll-up, no reset flash
- [ ] Only decision-worthy items badged

_Source: reel [1738722907177807](https://www.facebook.com/reel/1738722907177807)_

## Filter chips

Problem: filters that don't show state, don't answer taps, and trap users.

1. **Three states:** idle (surface + border), active (accent fill + check), disabled (dimmed, no results behind it). Active must be clearly distinct from idle.
2. **Logic: OR within a group, AND across groups.** More chips in one group widen results; a new group narrows them.
3. **Every tap answers:** refresh the result count immediately on toggle; a silent chip gets tapped again.
4. **One "Clear all", always**, paired with the active count ("Clear all · 4 filters") so users know what it wipes.
5. **One scrolling row on phones** with an edge fade hinting at more. Wrapping 10 chips into a wall buries the results.
6. **Pin active filters on top** of the results so users see why the list shrank.

- [ ] Idle / active / disabled distinct
- [ ] OR within, AND across
- [ ] Live result count
- [ ] Clear all with count
- [ ] Single horizontal row + edge fade on mobile
- [ ] Active filters pinned above results

_Source: reel [1898356567528601](https://www.facebook.com/reel/1898356567528601)_

## Copy-to-clipboard

Problem: a check mark appears but nothing was copied, or nothing signals at all.

1. **Swap to a check icon immediately on copy**, without a spinner.
2. **Hold ~2s, then fade back** to the copy icon. Stuck forever, the next copy gives no signal.
3. **Copy the raw value,** not the formatted span (line breaks, zero-width characters break terminals).
4. **Announce it:** "Copied to clipboard" via an `aria-live="polite"` region; an icon swap is silent to screen readers.
5. **Fall back on insecure origins:** `navigator.clipboard` throws `NotAllowedError` outside secure contexts; catch and fall back to `document.execCommand('copy')`. A button that claims success without copying lies.

```ts
async function copy(raw: string) {
  try { await navigator.clipboard.writeText(raw); }
  catch { fallbackExecCommandCopy(raw); }
  setCopied(true); announce("Copied to clipboard");
  setTimeout(() => setCopied(false), 2000);
}
```

- [ ] Instant icon flip
- [ ] Reset after ~2s
- [ ] Raw value copied
- [ ] Live-region announcement
- [ ] execCommand fallback

_Source: reel [1087480894228525](https://www.facebook.com/reel/1087480894228525)_

## AI chat input

Problem: a premium AI input is defined by its states, not its resting look.

1. **Quiet at rest;** on focus a soft focus ring appears, the border doesn't jump/swap.
2. **Send wakes up with content:** disabled/muted until at least one character is typed.
3. **Grows upward with the text;** the toolbar (model picker, attach, search) stays fixed in place.
4. **Attachments upload in place** as chips with progress ("Uploading 83%"), no modal.
5. **Send becomes Stop** while the response streams.

- [ ] Focus ring, no border swap
- [ ] Send disabled when empty
- [ ] Auto-grow upward, toolbar anchored
- [ ] Inline upload chips with progress
- [ ] Send ↔ Stop during generation

_Source: reel [948658184599694](https://www.facebook.com/reel/948658184599694)_
