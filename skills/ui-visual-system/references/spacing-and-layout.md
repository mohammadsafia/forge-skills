# Spacing and layout

Related: `tokens-and-consistency.md` (spacing token), `surfaces.md` (dividers vs space), sibling skill `forge:ui-components`.

## One spacing scale, grouped by proximity

Problem: gaps of 13px, 15px and 19px on one screen read as cheap, even when nobody can say why.

1. Pick every gap from one scale: 4, 8, 16, 24, 32, 48. Never 13, 15, 19, 22.
2. Snap to 8 (4 for fine detail). Every value is a multiple of 4.
3. Keep intra-group gaps smaller than inter-group gaps: label→field 8px, section→section 32px. Proximity then does the grouping, no divider needed.
4. Use three spacing values per screen: tight 8, default 16, section 32. Every extra invented gap looks like a mistake.
5. Padding follows the type size: a 16px label gets 8–12px of padding; a 48px title gets 32px of air.
6. Verify with an 8px grid overlay: every edge lands on a line (`y % 8 === 0`; y 221 fails with remainder 5, y 224 passes).

```css
:root {
  --space-1: 4px;  --space-2: 8px;  --space-4: 16px;
  --space-6: 24px; --space-8: 32px; --space-12: 48px;
}
.field   { display: grid; gap: var(--space-2); }   /* label -> input: 8 */
.section + .section { margin-top: var(--space-8); } /* section: 32 */
```

- [ ] Every margin/padding/gap is a scale value (no 13/15/19)
- [ ] Inner group gap < between-group gap (8 vs 32)
- [ ] At most 3 distinct gap values per screen (8/16/32)
- [ ] Padding scales with the text size it wraps
- [ ] Edges land on the 8px grid

_Source: reel [1324677346454502](https://www.facebook.com/reel/1324677346454502), reel [1759668412405830](https://www.facebook.com/reel/1759668412405830)_

## Golden ratio (alternative scale)

Problem: hand-picked padding and font sizes have no rhythm.

Use this as an alternative to the 4/8 scale and the 1.25 type ratio, not mixed with them.

1. Spacing: start at 8 and multiply by 1.618 → 8, 13, 21, 34, 55.
2. Layout: use a 61.8% / 38.2% split with content in the wider column and actions in the narrower one (e.g. 494px / 306px on an 800px frame).
3. Type: multiply each step by 1.618 → body 16, subheading 26, heading 42, display 68.

- [ ] If golden ratio is chosen, every gap and size comes from 8/13/21/34/55 and 16/26/42/68
- [ ] Content column ≈ 61.8%, action/aside column ≈ 38.2%
- [ ] Not mixed with a second scale on the same screen

_Source: reel [1242263874610523](https://www.facebook.com/reel/1242263874610523)_
