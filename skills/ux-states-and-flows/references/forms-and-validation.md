# Forms and validation

Related: `microcopy.md` (labels, button text), `destructive-actions.md` (double submit, disabled buttons), `saas-screens.md` (Stripe checkout).

## Validation timing: late to scold, early to praise

Problem: on-submit validation makes people fill 10 fields blind; on-keystroke validation yells "Invalid email" at the first letter.

1. Don't validate only on submit (everything turns red at once and users hunt upward).
2. Don't validate on every keystroke before the first error (correct but cruel).
3. Run the first validation on blur.
4. Once a field has an error, switch that field to live (per keystroke) validation and clear the error the instant it's fixed. Don't make them submit again.
5. Confirm valid fields ("Looks good" / green check). Silence after effort feels like judgment.

```ts
const mode = fieldHasError ? "onChange" : "onBlur";
// react-hook-form equivalent: useForm({ mode: "onTouched", reValidateMode: "onChange" })
```

- [ ] No error shown while the user is still typing a fresh field
- [ ] Errors appear on blur, clear on the fixing keystroke
- [ ] Valid fields get positive confirmation

_Source: reels [1944524912916993](https://www.facebook.com/reel/1944524912916993), [1440498064725043](https://www.facebook.com/reel/1440498064725043), [2083206399748282](https://www.facebook.com/reel/2083206399748282)_

## Five signup form mistakes

Problem: placeholder labels, early errors, jumping submit, unstyled autofill and `type="number"` codes break most signups.

1. **Placeholder is not a label.** Use a persistent label, either above the field or floating on focus.
2. **Timing**: on blur, then live after the first error (see above).
3. **Submit never moves.** Reserve space under each field for its error message so errors don't push the button down (errors pushed it 90 px in the example). On submit, show a summary at the top ("2 problems") that links to and focuses each broken field.
4. **Autofill is a state.** Chrome paints autofilled fields pale blue, a bright block on dark forms. Style `:autofill` to match your surface with readable text.
5. **Codes are not numbers.** `type="number"` adds spinners, accepts `e` ("4e2"), changes on scroll and drops leading zeros. Use `inputmode="numeric"` (+ `pattern="[0-9]*"`) so the phone shows a keypad and the value stays a string.

```css
input:autofill {
  box-shadow: inset 4px 0 0 var(--accent), inset 0 0 0 40px var(--surface-2);
  -webkit-text-fill-color: var(--text);
}
```
```html
<label for="code">Verification code</label>
<input id="code" inputmode="numeric" pattern="[0-9]*" autocomplete="one-time-code" />
```

- [ ] Every field has a persistent visible label
- [ ] Error slots reserved; submit button y-position constant
- [ ] Submit-time error summary links to fields and moves focus
- [ ] `:autofill` styled
- [ ] Postal codes, OTPs, card numbers use `inputmode`, not `type="number"`

_Source: reel [1440498064725043](https://www.facebook.com/reel/1440498064725043)_

## Multi-step forms (wizards)

Problem: 12 fields in one wall cause scroll fatigue and abandonment.

1. Chunk: ~3 fields read without effort; 12 in a row trigger fatigue. Split into steps (e.g. 4 steps × 3 fields).
2. Show progress with ONE pattern: linear bar, numbered dots, or step labels ("Step 2 of 4"). Users need to feel the end is close.
3. Group by context, not by count: Personal → Shipping → Payment → Review. Avoid splits with no shared topic.
4. Validate inside the step; block Next while invalid. An email error from step 1 must never surface on step 4.
5. Persist state on every step change (e.g. `localStorage.wizardState = {step, fields}`); Back preserves data; refresh keeps data. Lose the form once, lose the user.

- [ ] Steps grouped by meaning, ~3 fields each
- [ ] One progress indicator with "Step n of N"
- [ ] Next blocked with inline error when step invalid
- [ ] Back and refresh preserve all entered values

_Source: reel [1532385908524073](https://www.facebook.com/reel/1532385908524073)_

## Password creation

Problem: complexity checkboxes produce "P@ssword!" (passes every rule, cracks in hours) and rules revealed after submit cause rage.

1. Strength is entropy, not checkboxes; length beats symbols ("wrong-mango-battery-sky", 23 chars, zero symbols ≫ "P@ssword!").
2. Show the requirement checklist while typing; each item ticks live, all green before they reach the button. Never reveal rules after submit.
3. Use a growing strength meter (Weak → Fair → Almost → Strong) that coaches in real time.
4. Provide a show/hide (eye) toggle; masked dots cause typos.
5. Never block paste; it breaks password managers.
6. Strongest pattern: let the platform suggest a password (built into iOS, Android, browsers): generated, unique, saved, zero typing. Use `autocomplete="new-password"` so suggestions appear.

```html
<input type="password" autocomplete="new-password" aria-describedby="pw-rules" />
```

- [ ] Live checklist + strength meter
- [ ] Eye toggle present
- [ ] Paste allowed; `autocomplete="new-password"` set

_Source: reel [1652926899128548](https://www.facebook.com/reel/1652926899128548)_

## What happens behind a submit

Problem: front-end validation is treated as security, and payment UIs guess instead of waiting for truth.

1. Browser validates first: instant feedback with 0 network calls is a front-end job.
2. Request leaves with payload, headers and an auth token.
3. Backend re-validates everything (schema, types, token signature) and recomputes totals from the catalog, never from the client. Client input is never trusted; forged requests get rejected (403).
4. Business logic runs (stock, price, payment charge).
5. Database writes in one transaction: all of it or none (rollback on failure).
6. The response returns and the UI repaints with server truth (`"status": "confirmed"`, Order ID), not a guess. Cheap actions repaint now; payments wait for the server.

- [ ] Every client-side rule is duplicated server-side
- [ ] Totals computed on the server
- [ ] Multi-row writes are transactional
- [ ] Payment success UI rendered only from the server response

_Source: reel [1338683461665391](https://www.facebook.com/reel/1338683461665391)_
