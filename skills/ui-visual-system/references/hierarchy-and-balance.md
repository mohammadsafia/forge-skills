# Hierarchy, contrast in numbers, and visual balance

Related: `typography.md` (type scale), `spacing-and-layout.md`, `color.md` (accent as counterweight).

## Same, or very different

Problem: two values that are almost the same (100 vs 104, 16 vs 18 px, 12 vs 14 px gaps) look like a mistake, not a decision.

1. Make values either equal or clearly different (Robin Williams' contrast principle, 1994). Gaps below ~10% look accidental.
2. A heading is at least 1.5× its body: 24 over 16 (= 1.5×), never 18 over 16.
3. Two grays are either identical or at least 15 points of lightness (L) apart. L 14% next to L 17% looks like a printing fault; L 14% vs L 29% reads as intentional.
4. Two gaps are either equal or one is twice the other: 12 / 24 (2×), never 12 next to 14.
5. Give each property 3 or 4 clearly distinct levels (e.g. text S 14, M 18, L 28) and nothing in between. Seven sizes like 13/14/15/16/17/18/20 collapse into noise.

- [ ] No pair of sizes/values differs by less than ~10% unless identical
- [ ] Heading/body ratio ≥ 1.5
- [ ] Neighbouring grays: same L or ≥ 15 L apart
- [ ] Neighbouring gaps: equal or 2×
- [ ] ≤ 4 levels per property (size, weight, gray, gap)

_Source: reel [1327478219524494](https://www.facebook.com/reel/1327478219524494)_

## Visual balance

Problem: everything heavy sits on one side and the screen tips over.

1. Size, darkness, saturation and off-center position all add visual weight (Rudolf Arnheim, 1954). Compare total weight per side, not how many items it has.
2. A small bright accent balances a gray block 3–4× its size. Use the accent as the counterweight.
3. It works like a lever (weight × distance): an element 2× farther from the center needs half the weight (2 × 1 = 1 × 2).
4. Fold the screen in two: neither half carries more than about 60% of the dark mass (78/22 fails; 56/44 passes).
5. Put more mass in the lower half: ~40% top / 60% bottom reads grounded; 75% top / 25% bottom reads top-heavy.

- [ ] Left/right and top/bottom halves each ≤ ~60% of dark mass
- [ ] Lower half carries more weight than the upper half
- [ ] Heavy gray blocks are counterweighted by one small saturated accent
- [ ] Off-center heavy elements are offset by lighter elements farther out

_Source: reel [2400142260792703](https://www.facebook.com/reel/2400142260792703)_
