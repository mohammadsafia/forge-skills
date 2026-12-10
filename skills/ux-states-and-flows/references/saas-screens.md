# Common SaaS screens

Settings, billing, members, share dialog, checkout and a money-send flow. Related: `destructive-actions.md`, `forms-and-validation.md`, sibling skill `forge:data-display-ux` (tables).

## Settings page

Problem: 40 settings in one list, with "delete everything" sitting quietly at the bottom.

1. **Apply model follows blast radius**: low-stakes toggles (dark mode, compact density, sounds) apply instantly with a "Saved" tick; identity fields (email, name) are explicit with a sticky save bar ("You have unsaved changes" · Cancel · Save).
2. **Group by task, not by table**: name sections after what users come to do (Stripe: Payments, Billing, Team) and collapse Advanced.
3. **Searchable**: one input finds any setting; highlight the match, show its path ("Workspace › Email › Digest"), "39 settings hidden", Enter jumps to it.
4. **Modified state per setting**: changed settings show a dot/colored bar and a "Back to default" reset (VS Code marks every override). Undo one setting without resetting everything.
5. **Quarantine the destructive**: Danger Zone with red border, pinned last. Order: Export data → Transfer ownership (owner only) → Delete. Delete requires typing the workspace name; the button stays dead until it matches (counter "13/14 → 14/14").

- [ ] Instant vs explicit save chosen per field
- [ ] Settings grouped by task, advanced collapsed
- [ ] Settings search with path + highlight
- [ ] Modified indicator + per-setting reset
- [ ] Danger zone last, bordered, type-to-confirm

_Source: reel [1522723335623999](https://www.facebook.com/reel/1522723335623999)_

## Billing page: five zones

Problem: users come to billing for one number and find it mid-page.

1. **Next charge first**: amount + date + card ("$240.00 · Nov 14, 2026 · Visa •••• 4242") at the top, above the plan name.
2. **Warn before the card fails**: if the saved card expires before the next charge, show a warning beside it ("Your card expires before your Dec 14 charge" + Update card), instead of a "Payment failed" email after.
3. **Invoice rows, five facts**: date first, then amount, status pill (Paid/Refunded), download icon; invoice ID moves to the end. Users scan by date. Show the upcoming invoice.
4. **Prorated preview above Confirm** on plan change: "Due today: $63.33 · Then $360.00/month from Nov 14". No surprise on the next invoice.
5. **Cancel is a plain text link** at the bottom: easy to find, not a red alarm, not 3 menus deep. The confirm says what stays: "Your plan stays active until Nov 14. Invoices stay downloadable. You can resume any time." with "Keep plan".

- [ ] Next charge amount/date is the first thing on the page
- [ ] Card-expiry warning before next charge date
- [ ] Invoice table: date, amount, status, download, ID last
- [ ] Proration shown before confirm
- [ ] Cancel = plain link, honest consequences

_Source: reel [1847944009718376](https://www.facebook.com/reel/1847944009718376)_

## Members page: seven fixes

Problem: dead invites with no Resend, seat limits discovered too late, risky Remove buttons on every row.

1. **Pending invites get their own section** with age ("Invited 6 days ago") and Resend. Keep them out of the members table, where they read as active members.
2. **Seat count next to Invite** ("8 of 10 seats"); at the limit say "Seat limit reached" before users hit it.
3. **One line per role** in the role dropdown: Admin "Billing, members, delete workspace"; Member "Members and settings, no billing"; third role "Projects only". Answer who sees billing and who can delete.
4. **Relative last active** ("2 hours ago", "3 months ago") instead of ISO dates; makes unused paid seats visible.
5. **Remove lives in the row menu**, never a button per row. The confirm says what happens to their work: "Remove Owen Tak? Their 12 projects move to you." → "Remove and transfer".
6. **Invites expire** (7 days is common); the row shows "Expires in 5 days" / "Expired", so old links can't let strangers in.
7. **The last owner can't be demoted** (`owner_count >= 1`): disable that control with a reason ("You're the only owner. Transfer ownership first.") and a Transfer ownership action.

- [ ] Separate pending section with Resend + expiry
- [ ] Seats shown beside Invite
- [ ] Role descriptions in dropdown
- [ ] Remove in overflow menu, confirm names data consequence
- [ ] Last-owner guard with explanation

_Source: reel [2041545073199139](https://www.facebook.com/reel/2041545073199139)_

## Share dialog

Problem: one toggle made a document public and nobody noticed; a share dialog is a security screen dressed as a form.

1. **Two sections**: "People with access" on top, "General access" (link) below. Never one mixed list.
2. **A role for every person**: Viewer / Commenter / Editor dropdown per row; the owner row is locked so nobody removes the last owner.
3. **Copy link is the primary button**: pasting a link is the most common way to share. Confirm with "Link copied".
4. **Pending is its own state**: dashed avatar, "Pending · Invite sent 2 days ago", Resend. Never a fake member row.
5. **Public link says so**: for "Anyone with the link", use the amber warning tone and spell out the audience ("Anyone on the internet with this link can view"). Restricted state reads "Only invited people can open".

- [ ] Invited people and link access separated
- [ ] Per-person role; owner locked
- [ ] Copy link = primary
- [ ] Pending invites visually distinct with Resend
- [ ] Public access shown in warning color with explicit audience

_Source: reel [3033833403633748](https://www.facebook.com/reel/3033833403633748)_

## Checkout that feels safe (Stripe Checkout)

Problem: totals that change at the end and forms that shout while typing make checkout feel risky.

1. **Order summary stays visible** beside the form (`position: sticky`); the Pay button amount equals the order total ("Pay $148.00").
2. **Recognize the card on the first digit**: show the brand logo in the field (4 → Visa, 3 → Amex) before any validation.
3. **Errors on blur**: no red mid-number; flag "Your card number is incomplete." only after leaving the field.
4. **Wallets first**: Apple Pay / Google Pay above every card field ("Or pay with card" below). The fastest path (1 tap vs 6 fields) is the default.
5. **One column, labels above fields**: eyes move straight down (1 line vs 4–7 eye jumps); labels stay visible while typing. Add reassurance lines ("Card details are encrypted", "Free returns within 30 days").

- [ ] Sticky summary; button amount = total
- [ ] Card brand detected on input
- [ ] Validation on blur
- [ ] Wallet buttons above card form
- [ ] Single column, top labels

_Source: reel [2083206399748282](https://www.facebook.com/reel/2083206399748282)_

## Banking / money-send flow (Revolut)

Problem: a money app that hides the balance and unsigned rows feels unsafe.

1. **Balance is the anchor**: the largest text on the home screen (type scale: balance 56 pt, merchant 17 pt, date 13 pt).
2. **Signed rows**: every transaction says who, how much and which way (`- €4.20`, `+ €19.99`). No sign + no name = "paid or refunded?".
3. **Review screen before money moves**: who, how much, fee (€0.00), when it arrives, balance after; the button repeats the amount ("Send €120.00"). A wrong name is caught here, not after.
4. **Visible status**: Sent → Processing/Pending → Completed with timestamps, and the balance update ("-€120.00 left your account").
5. **One-tap freeze on the card screen**: 1 tap to freeze, 1 to undo; not 4 screens deep in Settings › Security › Cards.

- [ ] Balance largest element
- [ ] +/- and counterparty on every row
- [ ] Review step with fee, arrival, balance-after
- [ ] Pending → completed status visible
- [ ] Freeze toggle on the card itself

_Source: reel [1132184059605167](https://www.facebook.com/reel/1132184059605167) (no narration; rules from on-screen text)_
