# AI-generated look: tells and premium references

Related: `color.md`, `surfaces.md`, `typography.md`, `icons.md`; sibling skills `forge:data-display-ux` (metrics, sparklines), `forge:interaction-motion-ux` (hover/transition timing), `forge:ui-components` (buttons).

## Landing page tells

Problem: five patterns make a landing page read as AI-made before anyone reads it.

1. Gradient-text adjective hero ("Supercharge your workflow with AI") → plain text that says what it does and for whom, outcome first ("Close the month in one afternoon." / "Bookkeeping for small teams, without the spreadsheet.").
2. The purple blob (e.g. #7C3AED → #EC4899, blur 90, behind everything) → neutral background; reserve color for the product shot and the CTA (1 accent, 0 blobs).
3. "Get started" + "Learn more" as equal buttons compete for the click → keep one primary, demote the other to an arrow text link ("See how it works →").
4. "Trusted by 10,000+ users" + five gray unknown logos → one quote with a name, a role and a result with a unit ("We closed August in three hours. It used to take a week." — Head of Finance).
5. Three feature cards with an icon in a circle and one line each (Fast, Secure, Easy) → the product itself: one screenshot with three annotations pointing at real UI.

- [ ] Headline names the outcome and audience, no gradient text
- [ ] No decorative blobs; color only on product + primary CTA
- [ ] One primary CTA; secondary is a text link
- [ ] Proof = named quote with a measurable result
- [ ] Real product screenshot replaces the icon-card row

_Source: reel [1445609737415311](https://www.facebook.com/reel/1445609737415311)_

## Dashboard tells

Problem: a dashboard with gradients, pastel tiles and equal cards is a spreadsheet with padding.

1. Purple-to-blue gradient on header, button and chart fill → one flat accent, so color means something.
2. Icon tiles in four pastel colors (blue, green, purple, orange), one per card → drop the tiles; the number is the hero.
3. Four identical metric cards (same size, weight, green badge) → one primary metric big, three secondary small. The eye lands once.
4. 16px corners and a drop shadow on everything (cards, inputs, badges, chart) → hairline borders, tighter radius on smaller parts (16 → 12 / 8 / 6), shadows reserved for overlays such as menus and popovers.
5. "Welcome back, Jordan 👋" and "+12.5% from last month" → name the period ("Revenue · Aug 1 to Aug 31, 2026", "+12.5% vs Jul"), tabular digits, a sparkline instead of a badge.

- [ ] Flat accent, no decorative gradients
- [ ] No colored icon tiles on metrics
- [ ] One primary KPI visually dominant
- [ ] Shadows only on floating layers; radius shrinks with size
- [ ] Explicit periods/comparisons; `tabular-nums`; sparklines over badges

_Source: reel [1562348875576398](https://www.facebook.com/reel/1562348875576398)_

## Pricing page tells

Problem: generated pricing pages repeat the same tier three times: same badge, same long check list, same gradient button.

1. Highlight a single recommended tier (usually the middle) and mute the rest; the top tier works as a price anchor.
2. "Most popular" on one tier only. The rest get nothing — not a smaller "Best value" badge. Silence makes the label work.
3. List what changes between tiers, not 12 repeated checks: "Everything in Starter, plus" + about 3 lines.
4. One primary button on the page: filled on the pick, outlined on the other two. No gradient buttons.
5. Annual toggle: write the saving in money ("Save $98 / year", annual $490), not "−17%". Keep the monthly price visible, struck through.

- [ ] Exactly one highlighted tier and one badge
- [ ] Tiers list differences ("Everything in X, plus")
- [ ] 1 filled + rest outlined buttons
- [ ] Savings shown in currency; monthly price struck through

_Source: reel [1361704646040572](https://www.facebook.com/reel/1361704646040572)_

## Why Linear feels expensive

1. Density reads as competence: 13px text, 32px rows, letter spacing −0.01em; twice the issues on one screen, no scroll.
2. No shadows: 1px border at 8% white (`rgba(255,255,255,.08)`). Three background steps create the depth. On hover, move one step (surface1 → surface2) instead of raising the element.
3. One accent (indigo), limited to row selection and the primary button. Show status with icons instead of colored pills; keep the rest gray.
4. Every action shows its shortcut (C creates, Cmd+K searches). Hover feedback in 80ms, transitions under 150ms, no bounce or overshoot (see `forge:interaction-motion-ux`).
5. 4px grid, 16px icons aligned to the text's center line; left-align labels, right-align numbers, avoid centered columns.

- [ ] Dense type/rows (13px / 32px) where the data warrants it
- [ ] Depth via surface steps + 8% hairlines, not shadows
- [ ] Single brand color; status via icons
- [ ] Shortcuts visible; 80ms hover, ≤150ms transitions
- [ ] 4px grid; labels left, numbers right

_Source: reel [882296604820252](https://www.facebook.com/reel/882296604820252)_

## Why Vercel's dashboard feels expensive

1. Status is a small dot plus one word (Ready, Building, Error). Cards are never color-filled, which keeps a long project list calm.
2. Each card says what shipped last: commit message, branch, time — not a vanity chart ("12.4k views this week").
3. One solid button per screen ("Add New…"); every other control is ghost.
4. Limit monospace to copyable strings (domain, commit hash) and set the rest in the sans family.
5. Actions (Visit, Logs, Settings) wait in one menu per card, so 20 cards never become a wall of icons (0 icon rows).

- [ ] Status = dot + word, no filled colored cards
- [ ] Cards show latest meaningful change, not vanity metrics
- [ ] One solid primary per screen, rest ghost
- [ ] Mono only for copyable strings
- [ ] Per-card actions collapsed into a menu

_Source: reel [29121657887519888](https://www.facebook.com/reel/29121657887519888)_
