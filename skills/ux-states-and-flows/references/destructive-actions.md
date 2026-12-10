# Destructive actions, undo, double submit and disabled buttons

Match friction to the cost of the mistake: reversible actions get undo, irreversible ones earn friction. Related: `saas-screens.md` (danger zones in settings/billing/members), `feedback-and-notifications.md` (undo toasts).

## Undo beats "Are you sure?"

Problem: confirmation dialogs cost everyone 3 clicks every time to protect the 1% who misclick.

1. Act instantly (1 click) and offer Undo in a toast (~5 s window: "Deleted. Undo").
2. Soft delete: remove from the screen, not the database. Set `deleted_at`, keep it in Trash for 30 days, then purge. Deletion is a state, not an event.
3. For truly irreversible actions add friction proportional to cost: type-to-confirm (GitHub: type `acme/production-api` before "I understand, delete this repository"); the button stays disabled until the text matches exactly.
4. Keep an undo stack, not just one undo: ⌘Z walks back every step in order (Figma history).
5. Delay sends: hold outgoing messages ~10 s with an Undo (Gmail). The delay is the feature (typos, wrong recipient, reply-all).

```sql
UPDATE files SET deleted_at = now() WHERE id = $1;          -- delete
DELETE FROM files WHERE deleted_at < now() - interval '30 days'; -- purge job
```

- [ ] Reversible deletes are instant + Undo toast
- [ ] Soft delete with 30-day trash
- [ ] Irreversible deletes require typing the resource name
- [ ] Multi-step undo (⌘Z) where users edit

_Source: reel [2126158401583676](https://www.facebook.com/reel/2126158401583676)_

## Danger actions are a design language

Problem: "Are you sure? Yes/No" gets clicked blind in 0.4 s, and red is spent on everything.

1. **Hold to confirm** for quick destructive actions: a ring fills over a 300 ms commitment window; release early and nothing fires. The ring replaces the dialog.
2. **Name the action** on buttons: "Delete project" / "Keep project", never "Yes" / "No". The verb is the warning. State consequences: "This permanently removes Q3 Campaign and its 84 assets for everyone on the team."
3. **Placement**: destructive buttons never sit where the primary/confirm button usually lives. Muscle memory clicks primary spots blind ("Delete draft" in the Save spot = blind deletion).
4. **Red is a budget**: reserve it for destructive actions. Red on Log out or an upsell banner weakens the warning on Delete.
5. **Danger zone**: a bordered, labeled section at the end of the page (as on GitHub). Order by severity: Transfer → Archive (reversible) → Delete (permanent).
6. **Cooldown** for account-level deletion: schedule it with a visible countdown ("Account scheduled for deletion · 14 days to cancel" + Cancel deletion).

```tsx
<Button variant="destructive" onPointerDown={startHold} onPointerUp={cancelHoldIfUnder300ms}>Hold to delete</Button>
```

- [ ] No "Yes/No/OK" labels on destructive confirms
- [ ] Destructive button not in the primary position
- [ ] Red used only for destructive actions
- [ ] Danger zone at the bottom, bordered, labeled
- [ ] Account deletion has a 14-day cancel window

_Source: reels [1052845123926917](https://www.facebook.com/reel/1052845123926917), [1522723335623999](https://www.facebook.com/reel/1522723335623999)_

## Double-submit prevention

Problem: on a slow network, extra taps on "Pay" create extra charges.

1. Disable on the first tap: one intent → one request. Extra taps never reach the server.
2. Replace the label with an in-button spinner at a fixed width (0 px layout shift).
3. Disabling the UI is not enough: guard the handler in code (`if (inFlight) return;`) and send an `Idempotency-Key` so the server returns the same charge for a repeated key.
4. Resolve visibly: on success morph the spinner into a check and hold it for a beat before moving on ("Payment confirmed → Receipt"); on error snap back and say why on/at the button ("Card declined. Try another card, nothing was charged").
5. Re-enable on the actual response (`onSettled`), never on a timer (`setTimeout(enable, 2000)` leaves the button live while the charge is still pending).

```ts
let inFlight = false;
async function pay(key: string) {
  if (inFlight) return;
  inFlight = true;
  try { await fetch("/pay", { method: "POST", headers: { "Idempotency-Key": key } }); }
  finally { inFlight = false; } // re-enable on response, not a timer
}
```

- [ ] Button disabled + width locked from first tap
- [ ] Handler guard + idempotency key
- [ ] Success check / error reason shown on the button
- [ ] Re-enabled only when the request settles

_Source: reel [1716300012818005](https://www.facebook.com/reel/1716300012818005)_

## The disabled button that explains nothing

Problem: a grey disabled submit gives no reason, drops out of the tab order, fails contrast and can't even show a tooltip.

1. Disabled buttons leave the tab order, so keyboard and screen-reader users never hear about the block.
2. Grey-on-grey labels fail WCAG AA (needs 4.5:1; example measured 1.6–1.9:1).
3. `pointer-events: none` on disabled elements means a tooltip explaining why never fires.
4. Fix: keep the button live. On click, validate, highlight the blocking fields with messages ("Pick a region", "Accept the terms"), show a count ("2 to fix") and move focus to the first one.
5. Busy is not disabled: during a request keep focus on the button, show a spinner ("Creating..."), set `aria-busy="true"`, then report the result ("Project created").
6. Exception (suggested): when an action is impossible by rule (e.g. demoting the last owner), a disabled control is acceptable only with an adjacent explanation of why and what to do.

```tsx
<button type="submit" aria-busy={pending} aria-disabled={pending}>
  {pending ? "Creating..." : "Create project"}
</button>
```

- [ ] Submit stays focusable; click reveals blockers and focuses the first
- [ ] Label contrast ≥ 4.5:1 in every state
- [ ] Loading uses `aria-busy`, keeps focus

_Source: reel [1227415986172701](https://www.facebook.com/reel/1227415986172701)_
