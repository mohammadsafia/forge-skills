# Inputs and form controls

Covers: text input and its six states, checkbox / switch / radio / segmented / dropdown choice, toggle switches, sliders, date pickers, OTP, credit-card input, color picker, star rating. For form-level flow (validation timing across a whole form, submit states) also see `forge:ux-states-and-flows`.

## Text input: six rules

Problem: the component users touch most is often the one built most cheaply.

1. **Label outside the field.** A placeholder vanishes as soon as the user types, so it is not a label. Use `<label for>`.
2. **44px tall, 16px text.** Below 16px font size, iOS Safari zooms the whole page on focus.
3. **Real focus ring:** 2px accent ring, 2px offset. Do not rely on a border shade change alone.
4. **Border at rest ≥ 3:1** against the background (WCAG 1.4.11). Example: `#3F3F46` at 1.9:1 fails; `#71717A` at 4.1:1 passes.
5. **Errors under the field, with an icon.** Wait for blur before showing the red border. Link the message with `aria-describedby`.
6. **Right `type` and `autocomplete`** (`type="email" autocomplete="email"`, `autocomplete="one-time-code"`). This selects the right keyboard and enables autofill.

```html
<label for="email">Email</label>
<input id="email" type="email" autocomplete="email"
       aria-describedby="email-error" class="field" />
<p id="email-error" class="field-error" hidden>Enter a valid email</p>
```
```css
.field { height: 44px; font-size: 16px; border: 1px solid #71717A; }
.field:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
```

- [ ] Visible `<label>`; placeholder is only an example value
- [ ] 44px height, 16px font
- [ ] 2px accent ring, 2px offset on focus
- [ ] Resting border ≥ 3:1
- [ ] Error below with icon, shown on blur, `aria-describedby`
- [ ] Correct `type` / `autocomplete` / `inputmode`

_Source: reel [2223199051874939](https://www.facebook.com/reel/2223199051874939)_

## The six input states

Problem: most apps ship two states (default, error); every missing state reads as a bug.

1. **Default:** label outside, helper text below ("We'll never share your email").
2. **Focus:** ring contrast ≥ 3:1 against the background. A soft blue glow usually fails.
3. **Error:** color shift + icon + message below, all three. Color alone fails users with color-vision deficiency. Be specific ("Email format is invalid - check the @ symbol").
4. **Success:** confirm in place with a green check inside the field ("Email available"), not a toast. Toasts steal focus and vanish too fast.
5. **Disabled:** grayscale background + `cursor: not-allowed`, not `opacity: 0.5` (that reads as loading). Keep it visible to screen readers; say why ("Account locked - contact support").
6. **Loading:** spinner inside the field and the input disabled while the async check runs ("Checking availability..."). Prevents the double-submit bug.

- [ ] All six states designed and implemented
- [ ] Error = color + icon + text
- [ ] Success shown inside the field
- [ ] Disabled uses gray fill + not-allowed cursor, no opacity hack
- [ ] Async validation shows inline spinner and blocks input

_Source: reel [26902587206039051](https://www.facebook.com/reel/26902587206039051)_

## Choosing a selection control

Problem: checkbox, switch, radio, segmented and dropdown look interchangeable, yet each signals different behavior. Decide first whether the change applies immediately or on Save.

1. **Switch acts immediately.** Never put a Save button behind switches.
2. **Checkbox waits** for Save. Don't mix switches and checkboxes in one form, or nobody knows which settings are live.
3. **Radio:** pick one of up to 5 options, all visible, no click to reveal.
4. **More than 5 options → dropdown** (radios would push the rest of the settings off screen).
5. **2-4 exclusive options that must stay visible → segmented control** (e.g. Daily / Weekly / Monthly). Every option stays one tap away.
6. **Parent checkbox has three states:** all children on = checked, none = empty, some = mixed (dash). Clicking the dash turns every child on. `indeterminate` is set via JS only (`el.indeterminate = true`), there is no HTML attribute.
7. **The row is the target.** Wrap the input in its `<label>` so tapping the text toggles it; row ≥ 44px tall. A 16px box alone gets missed.

```html
<label class="row"><input type="checkbox" /> Email digest</label>  <!-- good -->
<input type="checkbox" /> <span>Email digest</span>               <!-- bad: text not clickable -->
```

- [ ] Switches only for instant-apply settings, checkboxes only with Save
- [ ] ≤ 5 options radio, > 5 dropdown, 2-4 always-visible segmented
- [ ] Parent checkbox supports mixed state
- [ ] Label wraps control; row ≥ 44px

_Source: reel [1458518826177868](https://www.facebook.com/reel/1458518826177868)_

## Toggle switch

Problem: a switch that snaps, ignores the keyboard, or waits on the network feels fake.

1. **Proportions:** rail width = 2 × knob diameter; padding = knob radius. This makes the knob feel anchored.
2. **Morph, don't snap.** Animate four properties together: rail color (neutral → accent), knob slide (`translateX`), knob shadow (soft → glow), label crossfade (OFF → ON). 250ms, ease-out.
3. **Accessible:** Space toggles, visible focus ring, `role="switch"` with `aria-checked` so screen readers announce the change. Without these it is a fake button.
4. **Optimistic:** flip first, show a spinner inside the knob while the request runs, roll back if the server fails and say so ("Couldn't save - try again"). The user never waits for the network.

```css
.switch {
  --knob: 20px;                        /* (suggested) */
  box-sizing: content-box;
  width: calc(var(--knob) * 2);        /* rail = 2x knob */
  padding: calc(var(--knob) / 2);      /* padding = knob radius */
  background: var(--neutral);
  transition: background 250ms ease-out;
}
.switch .knob { width: var(--knob); height: var(--knob);
  transition: transform 250ms ease-out, box-shadow 250ms ease-out; }
.switch[aria-checked="true"] { background: var(--accent); }
.switch[aria-checked="true"] .knob { transform: translateX(100%); box-shadow: 0 0 8px var(--accent); } /* glow size (suggested) */
```
```tsx
<button role="switch" aria-checked={on} className="switch" onClick={toggle}>
  <span className="knob">{pending && <Spinner />}</span>
</button>
```

- [ ] Rail = 2× knob, padding = knob radius
- [ ] 4 properties morph in 250ms ease-out
- [ ] `role="switch"`, `aria-checked`, Space works, focus ring
- [ ] Optimistic flip + knob spinner + rollback with message

_Source: reel [27114469058187838](https://www.facebook.com/reel/27114469058187838)_

## Slider

Problem: a 4px track is a coin toss for a finger, and a bare track gives no sense of value.

1. **Full-row hit area.** The whole row responds to drag, not just the 4px line.
2. **Fill the track** left of the thumb; the fill length reads as the value.
3. **Snap to steps.** Most values (volume, rating, price) are discrete; nobody wants 47.3.
4. **Float the value** above the thumb while dragging, then fade it out.
5. **Range = two thumbs** with a filled band between (min and max in one control).
6. **Keyboard:** arrow keys move one step; Home/End jump to the ends. (Native `<input type="range">` or `role="slider"` with `aria-valuenow/min/max`.)

- [ ] Drag works anywhere on the row
- [ ] Filled track
- [ ] `step` set
- [ ] Value bubble while dragging
- [ ] Two thumbs for ranges
- [ ] Arrows / Home / End

_Source: reel [1468779114997918](https://www.facebook.com/reel/1468779114997918)_

## Date picker

Problem: picking the same range takes six clicks instead of one.

1. **Presets first:** Today, Yesterday, Last 7 days, Last 30 days, Last quarter, plus Custom. Presets cover most cases.
2. **Range highlight:** hover paints a preview, first click locks start, second click locks end, drag the edges to refine. Show the span ("May 5 → May 18 • 14 days").
3. **Two months side by side** so cross-month ranges need no paging; three on wide screens.
4. **Keyboard:** allow typing the date directly (MM/DD/YYYY mask); arrows move the cursor; Enter validates; Esc cancels; Page Up/Down = ±1 month; Shift + Page Up/Down = ±1 year; Home/End supported.
5. **Mobile is a full-screen sheet,** not a tiny popover: vertically scrolling calendar, today at the top, large Confirm button at the bottom, targets ≥ 44px.

- [ ] Preset list + Custom
- [ ] Hover preview, click-click, drag to refine
- [ ] 2 months (3 on wide)
- [ ] Typed input + full keyboard map
- [ ] Mobile full-screen sheet with Confirm

_Source: reel [1059078393502662](https://www.facebook.com/reel/1059078393502662)_

## OTP / one-time code input

Problem: most code inputs choke on paste and fail silently.

1. **Paste fills every box.** Strip non-digits and spaces, drop one digit per box.
2. **Auto-advance:** a digit moves focus to the next box; Backspace on an empty box jumps back.
3. **One value, not six.** Store a single string; the boxes are just slots rendering it.
4. **Mobile:** `inputmode="numeric"` for the number pad and `autocomplete="one-time-code"` so the SMS code autofills with zero taps.
5. **Throttled resend:** offer "Resend code" behind a 30s countdown ("Resend in 0:29"); re-enable at zero. Unthrottled resend gets users rate-limited (429).
6. **Instant feedback:** wrong code shakes, clears and refocuses box 1; right code locks all boxes in green ("Verified"). Never a silent fail.

```ts
const [code, setCode] = useState("");
const onPaste = (e: ClipboardEvent) =>
  setCode(e.clipboardData!.getData("text").replace(/\D/g, "").slice(0, 6));
```

- [ ] Paste anywhere fills all boxes
- [ ] Auto-advance + backspace-back
- [ ] Single string state
- [ ] `inputmode="numeric"` + `autocomplete="one-time-code"`
- [ ] 30s resend timer
- [ ] Shake/clear/refocus on error; green lock on success

_Source: reel [1028519599859018](https://www.facebook.com/reel/1028519599859018)_

## Credit-card number input

Problem: 16 raw digits are unreadable and fragile to edit.

1. **Group 4-4-4-4** as the user types.
2. **Detect the brand from the first digit** and show the logo immediately: 4 = Visa, 5 = Mastercard, 3 = Amex.
3. **Keep the caret where it was** when the formatter inserts a space; never jump it to the end.
4. **Validate on blur, not per keystroke.** Red means finished and wrong, not unfinished.
5. **Clean pasted input:** strip dashes/spaces and regroup. Never reject a value you could clean.
6. **Show formatted, store raw:** the mask is for humans, the stored value is digits only (`"4242424242424242"`).

- [ ] Live 4-digit grouping
- [ ] Brand logo from first digit
- [ ] Caret position preserved
- [ ] Error only after blur
- [ ] Paste normalized
- [ ] Raw digits in state/payload

_Source: reel [4388536218092850](https://www.facebook.com/reel/4388536218092850)_

## Color picker

Problem: hex-only pickers with no memory or contrast check ship bad colors.

1. **Offer OKLCH** (lightness, chroma, hue) alongside hex/RGB/HSL. Hex is for machines; changing one OKLCH number gives a predictable shade.
2. **Memory:** show recent swatches (last 5 picks) and saved palettes, one tap to restore.
3. **Check contrast at pick time:** a live ratio badge against the target text/background that flips from fail to pass at 3:1 / 4.5:1 (AA) / 7:1 (AAA).
4. **Preview alpha on a checkerboard, on both light and dark** backgrounds before committing; transparency looks different on each.
5. **One pick builds a scale:** generate tints and shades (e.g. 50-900, 10 tokens) from the single hue.

- [ ] OKLCH input available
- [ ] Recent (5) + saved palettes
- [ ] Live contrast badge with AA/AAA thresholds
- [ ] Alpha previewed on light and dark
- [ ] Tint/shade scale generated

_Source: reel [1349015704030919](https://www.facebook.com/reel/1349015704030919)_

## Star rating

Problem: rating widgets lie by rounding and feel dead.

1. **Hover previews** the rating before the click.
2. **Two layers:** a preview layer that follows the cursor, and a committed layer with the saved value. On mouse leave, snap back to the committed value. Mixing them makes the value flicker.
3. **Show the real fraction.** 4.4 is four full stars plus one clipped to 44%, never rounded up to five.
4. **Stagger the fill** left to right, 30ms apart. All at once feels flat.
5. **Stars to rate, a ring to summarize:** pair the discrete stars with a continuous arc/ring for the average.

```css
.star-partial { clip-path: inset(0 calc(100% - var(--fill, 44%)) 0 0); }
.star:nth-child(n) { transition-delay: calc(var(--i) * 30ms); }
```

- [ ] Hover preview separate from committed value
- [ ] Fractional average rendered with clip
- [ ] 30ms stagger
- [ ] Summary ring for aggregates

_Source: reel [2106780266928548](https://www.facebook.com/reel/2106780266928548)_
