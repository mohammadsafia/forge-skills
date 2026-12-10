# Numbers and real data

Number formatting, and making layouts survive real names, file names, URLs and live values.

## Tabular figures and alignment

Problem: default proportional digits each have their own width (1 is narrow, 0/8 are wide), so columns wobble and live numbers twitch.

1. Turn on tabular figures (`font-variant-numeric: tabular-nums`, OpenType `tnum`) on every number that sits in a column or updates live. Decimals then fall into a straight line.
2. Right-align numbers, left-align text. The eye compares magnitude straight down the last digit.
3. Live metrics (active users, req/min, latency) must use `tabular-nums` so each update doesn't nudge the layout. Digits should never move.

```css
.num, .metric { font-variant-numeric: tabular-nums; }
.num { text-align: right; }
```

- [ ] `tabular-nums` on table numbers, KPIs, counters, timers
- [ ] Number columns right-aligned

_Source: reels [28747148424888259](https://www.facebook.com/reel/28747148424888259), [1051915977228458](https://www.facebook.com/reel/1051915977228458)_

## Abbreviation, relative time, currency

1. **Abbreviate big values:** 1,000 → 1K, 1,000,000 → 1M, 1,000,000,000 → 1B (3,400,000 → 3.4M). Compact by default, exact value on hover.
2. **Relative time for recent, absolute for old:** use "2h ago" under 24 hours; switch to an absolute date ("Mar 3") for anything older. A bare "14:32" means little; "2h ago" means everything.
3. **Currency:** keep the symbol out of the number column (put it in the header or pin it at a fixed position) and align the decimals, not the dollar signs. A `$` glued to each number breaks decimal alignment.

```ts
const compact = new Intl.NumberFormat("en", { notation: "compact", maximumFractionDigits: 1 });
// <span title={full.format(v)}>{compact.format(v)}</span>
const rtf = new Intl.RelativeTimeFormat("en", { numeric: "auto" });
const label = Date.now() - t < 864e5 ? relative(t) : absoluteDate(t); // 24h boundary
```

- [ ] Large numbers compact, exact on hover (`title` / tooltip)
- [ ] Relative time only under 24h
- [ ] Currency symbol not repeated per row in a column; decimals aligned

_Source: reel [28747148424888259](https://www.facebook.com/reel/28747148424888259)_

## Layouts that survive real data

Problem: test data is 10 characters long; one 30-character real name, file name or URL breaks the card.

1. **`min-width: 0` on the flex child that should shrink.** Flex children default to `min-width: auto` and refuse to shrink below their text, so the ellipsis never fires and a long name pushes the button off the card.
2. **Truncate the middle, not the end, for file names, emails and paths.** The end carries the answer: a file name is its extension, an email is its domain (`quarterly_rep…nal_v3.pdf`, `bartholomew.v…@northwind.io`).
3. **`tabular-nums` on anything that updates live** (see above).
4. **`overflow-wrap: anywhere` for URLs, tokens and IDs.** Browsers never break inside a word, so a space-less URL stretches the container. Don't use `word-break: break-all` — it chops normal words in half too; `anywhere` only breaks when there is no other option.
5. **Test with three fixtures before shipping:** empty, 1 character, and 40 characters plus an emoji.

```css
.row { display: flex; gap: 8px; }
.name { min-width: 0; overflow: hidden; white-space: nowrap; text-overflow: ellipsis; }
.message { overflow-wrap: anywhere; }
```

```tsx
// Middle truncation: keep head and tail (split counts are a suggested starting point)
function middle(s: string, head = 14, tail = 10) {
  return s.length <= head + tail + 1 ? s : `${s.slice(0, head)}…${s.slice(-tail)}`;
}
```

- [ ] Shrinking flex/grid children have `min-width: 0`
- [ ] File names / emails / paths truncated in the middle, full value on hover
- [ ] Long unbroken strings use `overflow-wrap: anywhere`, not `break-all`
- [ ] UI checked with empty, 1-char, and 40-char+emoji fixtures

_Source: reel [1051915977228458](https://www.facebook.com/reel/1051915977228458)_
