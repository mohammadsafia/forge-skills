---
name: forge:ux-states-and-flows
description: "Screen states and user flows - loading (skeleton, spinner, progress, optimistic UI), empty, error, success, offline and partial states; toasts, banners, modals and badges by severity; form validation timing, wizards, password fields; delete/undo/danger zones, double-submit, disabled buttons; autosave, permission prompts, onboarding/first run, microcopy; and common SaaS screens (settings, billing, members, share dialog, checkout, banking send flow) plus UX psychology (serial position, peak-end, Zeigarnik, no fake discounts). Use whenever building, speccing or reviewing any screen, form, flow, modal, toast, empty state, loading state, error message, delete button, settings/billing/members page, checkout or onboarding, even if the user only says 'build this page' or 'review this UI'."
---

# UX states and flows

Every screen is a set of states and every action is a flow. Spec them all before writing code. Sibling skills: `forge:ui-visual-system` (tokens, color, type), `forge:ui-components` (component anatomy), `forge:data-display-ux` (tables, charts), `forge:interaction-motion-ux` (motion, gestures).

## Step 1 — Read the Project First

1. Find the project's own rules: `CLAUDE.md`, design tokens (`src/index.css` or the Tailwind config), and the shared components barrel. If `kit.lock.json` exists at the repository root, read `../_shared/rsk-kit.md`.
2. Project decisions win. Where an existing token, component or recorded decision differs from a number here, keep the project's value and mention the difference. Use these numbers where the project has no rule.
3. Reuse an existing shared component before building a new one.
4. Treat the CSS, hex values and pixel sizes in the references as illustrations. In project code use theme tokens and the Tailwind scale, logical or RTL-safe directions (`start`/`end`), and `prefers-reduced-motion` for any movement.

Values marked "(suggested)" are implementation defaults rather than sourced rules.

## Step 2 — Open the Matching Reference

| Topic | Read when | File |
|---|---|---|
| Loading and speed | Choosing skeleton vs spinner vs progress, optimistic updates, "feels slow" | [references/loading-and-speed.md](references/loading-and-speed.md) |
| Empty, error, success | Any data screen, error handling, done screens, state specs | [references/empty-error-success.md](references/empty-error-success.md) |
| Forms and validation | Signup, any form, wizards, passwords, submit round trip | [references/forms-and-validation.md](references/forms-and-validation.md) |
| Destructive actions | Delete, undo, danger zone, double submit, disabled buttons | [references/destructive-actions.md](references/destructive-actions.md) |
| Feedback and notifications | Toast/banner/modal/badge, permission prompts, autosave | [references/feedback-and-notifications.md](references/feedback-and-notifications.md) |
| Onboarding | First run, tours, checklists, blank documents | [references/onboarding.md](references/onboarding.md) |
| SaaS screens | Settings, billing, members, share dialog, checkout, money transfer | [references/saas-screens.md](references/saas-screens.md) |
| Microcopy | Button labels, error text, empty-state copy, tone | [references/microcopy.md](references/microcopy.md) |
| Psychology | Ordering content, flow endings, progress, promos/discounts | [references/psychology.md](references/psychology.md) |

## State completeness checklist (every screen spec)

Every screen spec must list each of these, or say explicitly why it can't occur:

- [ ] **Loading**: nothing < 300 ms; skeleton (known shape, 1:1 with final layout) > 300 ms; local spinner < 3 s; progress bar > 3 s with known %.
- [ ] **Empty, 4 kinds**: first run, no results, filtered out, error. Each: icon + human copy + one primary action.
- [ ] **Error**: typed (validation / network / permission / server), on the matching surface, with a recovery action.
- [ ] **Success**: specific (what · who · when · amount), a next action + a way back; toast if reversible, page if money.
- [ ] **Offline**: queued edits with a pending count, honest status, drain oldest-first on reconnect.
- [ ] **Partial**: some data loaded / some failed, or some items synced; show what's there plus what's missing.
- [ ] **Disabled / busy**: never an unexplained grey button; busy = `aria-busy`, focus kept, width locked.

Also ask first: who uses this screen, and what's the worst mistake they could make? Put friction exactly there.

## Step 3 — Apply the Rules

**Loading and speed**
- < 300 ms: show nothing. Skeleton > 300 ms when shape known. Spinner < 3 s, unknown duration, never full page. Progress > 3 s with %, MB, speed, time left.
- Skeleton: circle = avatar, short bar = name, long lines = text; shimmer left → right; 0 px layout shift.
- < 400 ms reads as instant. Optimistic only if `rarelyFails && canUndo` (like, save, check, reorder). Never for payments, transfers, permanent deletes: show real pending.
- Optimistic pending items at `opacity: 0.6`; retry quietly (e.g. 3×), queue offline taps; on final failure roll back visibly (300 ms shake + toast with Retry). Never silent.
- Feel instant: show cached results first, refresh row by row, thin progress line instead of spinner (Raycast).

**Empty / error / success**
- Error type → surface: validation inline, network toast/non-blocking, permission gated, server full surface. Severity → inline < toast < modal; modals last resort.
- Every error has an exit (Retry → escalate → Contact support) and human copy ("Lost connection. Reconnecting in 5 seconds...").
- Empty: illustration, human tone, one forward CTA (not "Refresh"); teach the feature.
- Success: specific; 1 primary next + 1 way back; toast ~4 s with Undo for reversible, persistent receipt page for money; one open loop (Notify me when paid); confetti only for milestones.

**Forms**
- Labels above or floating; never placeholder-only. Validate on blur, then live after first error; clear instantly; confirm valid fields.
- Reserve error space so submit never moves; error summary on submit links to and focuses fields.
- Style `:autofill`. Codes/zips/OTP: `inputmode="numeric"`, never `type="number"`.
- Wizards: ~3 fields per step, steps by context (Personal → Shipping → Payment → Review), one progress indicator, block Next when invalid, persist on every step (Back + refresh keep data).
- Passwords: length > symbols, live checklist + strength meter, eye toggle, allow paste, support suggested passwords.
- Server re-validates everything and recomputes totals; DB writes are transactional; UI shows server truth for payments.

**Destructive actions**
- Reversible: act in 1 click + Undo toast (~5 s); soft delete with 30-day trash. Undo stack (⌘Z). Delayed send ~10 s (Gmail).
- Irreversible: type-to-confirm the name (GitHub); hold-to-confirm 300 ms ring; account deletion with 14-day cancel window.
- Labels are verbs ("Delete project" / "Keep project"), never Yes/No. Destructive button never in the primary spot. Red only for destruction. Danger zone bordered, labeled, last on page.
- Double submit: disable on first tap, spinner inside button with locked width, `if (inFlight) return` + `Idempotency-Key`, re-enable on response not a timer, end on check or reason.
- Don't ship unexplained disabled submits (out of tab order, fail 4.5:1, tooltips can't fire). Keep live, validate on click, highlight blockers, focus first.

**Feedback and notifications**
- Toast (transient, 4 s, Undo if destructive) · Banner (system state, until ×) · Modal (needs a decision, one at a time) · Badge (count, until cleared). Severity picks the surface, never habit.
- Permissions: never on first launch; ask right after the action that needs it; own soft-ask card first (iOS denial is permanent; Android 11+ two denials); say the gain ("reminder at 8 pm"); denied state links to Settings; one prompt at a time.
- Autosave: 800 ms debounce; pill states typing / saving / saved / offline / error and never lies; offline queue with count; merge or warn on conflicts; `beforeunload` guard.

**Onboarding**
- Max 1 question before the app; open on a checklist with 1 of 3 done; empty state with one button; 1 coach mark near the thumb (> 3 tips nobody reads); Skip in a fixed corner; resume where they stopped.
- Blank docs (Notion): focus title on open, no Create dialog, chrome on hover, pale placeholder teaching "/", starters vanish on first key.

**SaaS screens**
- Settings: toggles instant, identity explicit with save bar; group by task; search with path; per-setting modified dot + reset; danger zone last with type-to-confirm.
- Billing: next charge (amount + date + card) first; card-expiry warning before charge; invoice rows date → amount → status → download → ID; prorated "due today" above Confirm; cancel = plain link at bottom.
- Members: pending invites own section with age + Resend; "8 of 10 seats" beside Invite; one-line role descriptions; relative last active; Remove in row menu with data-transfer consequence; invites expire (7 days); last owner can't be demoted (say why).
- Share dialog: people vs general access sections; role per person, owner locked; Copy link primary; pending distinct; public link amber + "Anyone on the internet with this link can view".
- Checkout (Stripe): sticky summary, button amount = total, card brand on digit 1, errors on blur, wallets above card fields, one column, labels on top.
- Money send (Revolut): balance largest (56/17/13 pt scale), signed rows, review screen (who, amount, fee, arrival, balance after), pending → completed status, one-tap card freeze.

**Microcopy**
- Button = promise ("Create my free account"). Errors name the fix ("That email's taken — want to log in?"). Write like a person, never "Operation failed" or raw codes.

**Psychology**
- Serial position: strongest at the edges (logo first, CTA last; USP first, proof last), filler in the middle.
- Peak-end: design one peak and polish the ending (a final error outweighs a smooth flow).
- Zeigarnik: leave progress open (60–80%) for outcomes users want, not chores.
- Never ship fake discounts: EU "was" price = lowest of last 30 days; no resetting timers; no fake "Only 3 left"; no recurring "expires tonight".

## Step 4 — Build or Review

**While building**
1. Answer intent: who uses this, what's their main task, what's the worst mistake. Make the main task primary; put friction on the worst mistake.
2. Write the state list from the completeness checklist above before writing components; implement each as a real branch (`status: "loading" | "empty" | "error" | "success" | "offline" | "partial"`).
3. Use the numbers above as defaults: 300 ms loader delay, 400 ms instant budget, 4 s toast, ~5 s undo, 800 ms autosave debounce, 30-day trash, 14-day account cooldown, 7-day invite expiry, 4.5:1 label contrast.
4. Pick each action's model: optimistic vs pending, instant vs explicit save, undo vs typed confirmation.
5. Open the matching reference file for snippets (debounce, idempotency guard, `:autofill`, `inputmode`, soft delete).

**While reviewing**
1. Run the state completeness checklist on every screen, then the `- [ ]` checklists in the relevant reference files.
2. Report each violation as: **location — current value — rule-compliant value**, e.g.
   - `UsersTable.tsx:42 — Delete button on every row, 1 click, no confirm — move to row menu, type-to-confirm name`
   - `Signup email field — validates on keystroke — validate on blur, live only after first error`
   - `Dashboard — full-page spinner on load — skeleton matching card layout, hidden for < 300 ms`
3. Rank by severity: data loss / money / security first (double charge, silent overwrite, public link), then dead ends (no recovery, no empty CTA), then polish.

## Checklist

- [ ] Every item of the state completeness checklist is covered or ruled out with a reason
- [ ] Payments, transfers and permanent deletes are never optimistic
- [ ] Every error and empty state offers a next action
- [ ] Validation starts on blur, and errors do not move the submit button
- [ ] Reversible actions offer Undo; irreversible ones need typed confirmation
- [ ] Submit is guarded against double requests
- [ ] Copy is added to every locale file
