# Empty, error and success states (and state completeness)

Every screen has more states than the happy path. Related: `loading-and-speed.md`, `feedback-and-notifications.md` (surface choice), `microcopy.md`.

## Spec every state before code

Problem: generated UIs are "database-shaped": every schema column, Delete next to Edit on every row, no empty or loading state.

1. Start from intent, not the schema: ask who uses the page day to day and what the worst mistake they could make is. Design against that mistake (e.g. support team deleting the wrong account → delete behind typed confirmation).
2. Make the user's main task the primary action (e.g. Search on an admin users page); cut columns to what the task needs (5 columns, not 12).
3. Spec all states before writing code: **loading, empty, error, success, offline, partial**. Add disabled/busy for controls (see `destructive-actions.md`).
4. The loading skeleton matches the final layout 1:1.

- [ ] Intent questions answered (who, worst mistake)
- [ ] Loading / empty / error / success / offline / partial each designed
- [ ] Destructive row actions moved behind friction, not inline

_Source: reel [1522318429070043](https://www.facebook.com/reel/1522318429070043)_

## Error states: type, surface, exit, copy, prevention

Problem: one generic "An error occurred. [OK]" modal for every failure, with no way forward.

1. Type the error first; each type has its own pattern:
   - **Validation** → small, inline, specific ("Email is invalid" under the field).
   - **Network** → non-blocking, transient ("No connection. Reconnecting...").
   - **Permission** → gated, requires action ("You don't have access." + Sign in).
   - **Server** → full surface, blocking ("Something broke on our end." + Try again).
   Never show a 500 modal for a typo.
2. Every error needs an exit: Retry → Refresh/escalate → Contact support. Explain what happened ("Network timed out after 30s."). A dead end is the worst thing you can ship.
3. Match surface to severity: recoverable → inline, transient → toast, blocking → modal as a last resort (e.g. "Delete account? This can't be undone.").
4. Copy for humans: replace "An error occurred" / "Code: 0x80004005" with "Lost connection. Reconnecting in 5 seconds...".
5. Prevent rather than catch: live inline validation (requirements ticking as you type) stops many errors before submit. Disable progress until valid only if you also explain why (see `destructive-actions.md` → disabled buttons).

- [ ] Error mapped to a type and the matching surface
- [ ] At least one recovery action on every error
- [ ] Copy says what happened and what happens next; no codes alone
- [ ] Modals reserved for blocking/high-severity cases

_Source: reel [1011539707965282](https://www.facebook.com/reel/1011539707965282)_

## Empty states: four kinds, each with one action

Problem: a blank screen or "No data" looks like a bug and wastes the best onboarding moment.

1. Never a void: add one small illustration or icon. A blank screen tells users nothing is wrong.
2. Human tone: "Looks quiet in here" not "Result set empty" / "ERROR 404".
3. One primary CTA that is the next step the user would take, not "Try refreshing" (e.g. "+ Create project", optional secondary "or import from file").
4. Design the four kinds separately:
   - **First run** → welcome + setup ("Let's set up your workspace in under a minute." / Start).
   - **No results** → "No matches found. Try different keywords or check your spelling." / Clear search.
   - **Filtered out** → "You have 42 items but filters are hiding them all." / Reset filters.
   - **Error** → "We couldn't load your data. Try again in a moment." / Retry.
5. Use the empty state to teach: show what an item looks like ("This is how a task looks"), a drop zone ("Drag files here to start").

```tsx
type EmptyKind = "first-run" | "no-results" | "filtered" | "error";
```

- [ ] Icon/illustration present
- [ ] Exactly one primary action that moves the user forward
- [ ] First-run, no-results, filtered and error variants all exist
- [ ] Copy explains what will appear here

_Source: reels [1626204088711096](https://www.facebook.com/reel/1626204088711096), [1496755651597876](https://www.facebook.com/reel/1496755651597876), [1142253738803098](https://www.facebook.com/reel/1142253738803098)_

## Success states: say what happened, offer what's next

Problem: "Success! [OK]" with a checkmark is a dead end where users close the tab.

1. Say what happened with specifics: what · who · when · how much ("Invoice sent to Northwind Labs · €2,400 · due Oct 12 · INV-2051 · sent just now"). Vague success feels like "maybe".
2. Always offer the next action: 1 primary next step + 1 way back (View invoice, Send another, ← Back to invoices). A checkmark with no button is a dead end.
3. Dismissal follows stakes: reversible/low-stakes → toast (gone after ~4 s, with Undo); money → a page that stays, with receipt details, "Receipt sent to …" and Download PDF. Nobody screenshots a toast.
4. Leave one open loop: Notify me when paid, Track payment, Share report, Invite teammates. A thread to pull brings people back.
5. Celebration scales with rarity: confetti only for milestones (first invoice paid), one burst, never on every save. Constant joy is noise.

- [ ] Success copy includes object, recipient/target, amount/time
- [ ] At least one next action and one way back
- [ ] Toast for reversible, persistent page for payments
- [ ] Celebration reserved for first/milestone events

_Source: reel [1386079209898048](https://www.facebook.com/reel/1386079209898048)_
