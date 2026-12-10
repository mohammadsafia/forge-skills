# Typography

Related: `hierarchy-and-balance.md` (1.5× heading rule), `color.md` (text contrast), sibling skill `forge:data-display-ux` (tables, numbers).

## Type is a system: scale, inks, weights

Problem: 11 hand-picked sizes, one gray and bold everywhere produce noise instead of hierarchy.

1. Pick one ratio, 1.25, and multiply from a 16px body: 16 → 20 → 25 → 31 → 39. Never hand-pick pixels.
2. Use 4–5 sizes per screen (11 sizes collapse to 5). Two sizes 1px apart do not read as hierarchy; they read as a mistake.
3. Body text starts at 16px on the web. Anything smaller (12–13px) is for labels and captions, never paragraphs.
4. Use three text colors (inks) before adding sizes: primary, secondary, muted (e.g. #18181B, #52525B, #A1A1AA). Color ranks items inside a line; size ranks between blocks. Note: muted text must still meet 4.5:1 for body copy (see `color.md`) — check it.
5. Use two weights: 400 for reading, 600 for scanning/what leads. When everything is bold, nothing is. Drop 300/500/700/800.
6. Line height moves opposite to size: ~1.5 body, 1.1–1.2 headings. One line-height (e.g. 1.4) everywhere is an AI tell, and big titles fall apart at 1.5.
7. Letter spacing: tighten above 24px to −0.02em; small uppercase labels (below 16px, e.g. 13px) open up to +0.05em; reading sizes stay at 0.
8. Use tabular figures for numbers in tables, prices and timers, or the column wobbles on every update.

```css
:root {
  --text-sm: 13px; --text-base: 16px; --text-lg: 20px;
  --text-xl: 25px; --text-2xl: 31px; --text-3xl: 39px;   /* 16 × 1.25ⁿ */
}
body  { font-size: var(--text-base); line-height: 1.5; font-weight: 400; }
h1,h2 { line-height: 1.1; font-weight: 600; letter-spacing: -0.02em; }
.label{ font-size: 13px; text-transform: uppercase; letter-spacing: 0.05em; }
.num  { font-variant-numeric: tabular-nums; }
```

- [ ] One ratio (1.25), 4–5 sizes on the screen
- [ ] Paragraphs ≥ 16px
- [ ] 3 text inks; color used for in-line rank
- [ ] Only weights 400 and 600
- [ ] Headings 1.1–1.2 line height, body ~1.5
- [ ] −0.02em above 24px, +0.05em on small caps labels
- [ ] `tabular-nums` on every changing/aligned number

_Source: reel [1077130178294248](https://www.facebook.com/reel/1077130178294248), reel [1351319180357576](https://www.facebook.com/reel/1351319180357576)_

## Line length (measure)

Problem: a paragraph stretched over 1,400px (140+ characters per line) makes readers lose the next line and quit.

1. Body measure: 45–75 characters, target ~65.
2. Cap the measure, not the container: put `max-width: 65ch` on the text element (`p`), not on `body`. The layout stays wide, the paragraph stays readable.
3. Scale line height with measure: raise 1.4 to 1.6 by the time lines reach 75 characters.
4. Align body text left. Justified text stretches spaces and opens rivers of white (WCAG 1.4.8).
5. Mobile: 16px side padding.

```css
.prose p { max-width: 65ch; text-align: left; }
@media (max-width: 640px) { .prose { padding-inline: 16px; } }
```

- [ ] Body measure 45–75ch (target ~65ch) on the text element
- [ ] Line height raised toward 1.6 for ~75ch lines
- [ ] No `text-align: justify` on body copy
- [ ] 16px side padding on mobile

_Source: reel [1182769501177034](https://www.facebook.com/reel/1182769501177034), reel [1077130178294248](https://www.facebook.com/reel/1077130178294248)_

## Font choice for dashboards and products

Problem: the default font stack makes a product look like a starter template before anyone reads a word.

1. Inter is the safe default (every weight, tabular figures), but so common that a dashboard reads generic.
2. Geist (Vercel) is tighter and more technical; pair with Geist Mono for IDs and code.
3. IBM Plex Sans has more character; letters stay distinct at small sizes in dense enterprise tables.
4. Manrope is rounder and friendlier; suits consumer products (budgeting, fitness).
5. Satoshi: geometric, suits marketing pages. Fontshare licence allows commercial use but not redistributing the files. (Inter, Geist, Plex, Manrope: SIL OFL.)
6. Before picking, check the numbers in your table: if digits are not tabular, columns wobble.
7. Pick a font from the product's world: a bike repair shop should not sound like a bank (e.g. Bricolage Grotesque for a sturdy, warm workshop feel).
8. Load it for real (`<link ... &display=swap>` and confirm the .woff2 returns 200 in the Network panel). Otherwise the fallback ships to visitors while your machine hides it because the font is installed locally.
9. Keep one family with two weights and build hierarchy from size and weight (e.g. 40/700, 24/700, 18/400, 14/400).

```html
<link rel="stylesheet"
  href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;700&display=swap">
```

- [ ] Font chosen for the product's domain, not left as `system-ui`/Inter by default
- [ ] Font actually loaded (network 200 on the woff2), checked in a clean browser
- [ ] One family, two weights; mono only for code/IDs
- [ ] Tabular digits available and enabled for data
- [ ] License respected (no redistributing Fontshare files)

_Source: reel [1537468401463400](https://www.facebook.com/reel/1537468401463400), reel [2039874463368972](https://www.facebook.com/reel/2039874463368972)_
