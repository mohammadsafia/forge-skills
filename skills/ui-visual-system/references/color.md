# Color, contrast, dark mode, gradients

Related: `surfaces.md` (dark-mode elevation, hairlines), `tokens-and-consistency.md` (color roles), sibling skill `forge:ui-components`.

## 60-30-10 and the accent budget

Problem: two colors match, then a third shows up at the same weight and the screen looks cheap.

1. Split 60% neutral (background), 30% secondary (cards, sidebar), 10% accent.
2. Spend the 10% on the screen's main action.
3. If a third color has the same weight as the other two, shrink it to 10% or drop it.
4. Count the accent: on more than 3 elements per screen, nothing stands out anymore.
5. Tint your grays: mix about 4% of the accent hue into the neutral (e.g. #18181B → #16201F with 4% teal) to give the neutrals a deliberate temperature.
6. Blur test: a blurred screenshot should resolve into three zones (60/30/10) with no scattered accents.

- [ ] Neutral ≈ 60%, secondary ≈ 30%, accent ≈ 10%
- [ ] Accent on ≤ 3 elements, reserved for the primary action
- [ ] No third color at equal weight
- [ ] Neutrals tinted ~4% toward the accent hue
- [ ] Blurred screenshot shows 3 zones

_Source: reel [2353636352127882](https://www.facebook.com/reel/2353636352127882)_

## WCAG contrast numbers

Problem: gray text that passes the eye test on your monitor fails the checker and disappears on a phone in the sun. Light gray on white is about 2:1.

1. Contrast runs from 1:1 to 21:1. Two numbers fix it: 4.5 and 3.
2. Body text: 4.5:1. Trust the contrast checker over your eyes (4.2:1 fails).
3. Large text (24px, or 19px bold): 3:1.
4. Icons and input borders: 3:1, or the search field disappears.
5. Placeholder text is still text: 4.5:1.
6. Define solid grays per theme; semi-transparent black gives a different ratio on each surface.
7. Text on images/artwork needs a dark scrim; measure the ratio on the brightest spot.
8. Exempt: disabled buttons and logos.

- [ ] Body and placeholder text ≥ 4.5:1
- [ ] Large text (≥24px or ≥19px bold) ≥ 3:1
- [ ] Icons and input borders ≥ 3:1
- [ ] Text grays are solid values, not alpha black
- [ ] Text over images has a scrim, checked at the brightest point

_Source: reel [2283206582537317](https://www.facebook.com/reel/2283206582537317)_

## Dark mode

Problem: black background plus white text is a terminal, not dark mode — zero depth, vibrating text, glowing brand color.

1. Start near black, not #000. Pure black saves OLED battery but nothing can sit lower, so every surface fights for one plane. Example: page #0B0D10 (L 5%).
2. Lightness is elevation: the higher the surface, the lighter. Example: page #0B0D10 → card #13161B (L 9%) → chip/menu #1A1E25 (L 12%) → modal #222730. Shadows (black on black) are invisible.
3. Never pure white text. Three tiers from one color with alpha: primary 87%, secondary 60%, disabled 38% (`rgb(255 255 255 / .87)`).
4. Calm the accent: saturated color glows past its edges. Keep the hue, lighten and desaturate (e.g. #2563EB S 85% → #7FA6E8 S 45%, H 218 locked).
5. Edges get a 1px hairline of white at 8% alpha, not a fixed gray like #2A2A2A. Alpha adapts as the surface lightens; hex doesn't.
6. Dim photos to 90% brightness (`filter: brightness(.9)`). Illustrations get a redrawn dark variant, not a filter.

```css
[data-theme="dark"] {
  --bg: #0B0D10; --surface-1: #13161B; --surface-2: #1A1E25; --surface-3: #222730;
  --text: rgb(255 255 255 / .87); --text-2: rgb(255 255 255 / .60); --text-3: rgb(255 255 255 / .38);
  --hairline: 1px solid rgb(255 255 255 / .08);
  --primary: #7FA6E8;
}
[data-theme="dark"] img.photo { filter: brightness(.9); }
```

- [ ] Base is near black, not #000
- [ ] Each elevation step is lighter; no reliance on shadows
- [ ] Text uses 87/60/38% white, never #FFF
- [ ] Accent lightened and desaturated, same hue
- [ ] Borders are 8% white alpha
- [ ] Photos dimmed to .9; illustrations have dark variants

_Source: reel [4527950214187522](https://www.facebook.com/reel/4527950214187522)_

## Gradients in OKLCH

Problem: blue to yellow turns muddy gray in the middle because CSS mixes hex colors in sRGB — a straight line through the RGB cube passes the gray center and keeps only ~18% of its color halfway (#2563EB → #FACC15 mid ≈ #909880).

1. Interpolate in OKLCH: one clause, same two colors. The path curves around gray (through teal, ≈ #00C49E). Supported in Chrome 111, Safari 16.2, Firefox 127.
2. Add a middle stop: choose the in-between color yourself instead of letting the math pick it.
3. Route far hues: opposite hues (e.g. 168° apart) go gray on a straight path; use OKLCH plus a middle stop. Neighbouring hues (e.g. 55° apart) blend fine.
4. Add grain: subtle noise over large dark gradients masks 8-bit banding.
5. Under text, choose stops of similar lightness (white text at 1.2:1 on the light end fails; target the 4.5:1 rule).

```css
.hero { background: linear-gradient(in oklch 90deg, #2563EB, #FACC15); }
.hero--routed { background: linear-gradient(in oklch 90deg, #2563EB, #00C49E, #FACC15); }
```

- [ ] Gradients use `in oklch`
- [ ] Far-apart hues have an explicit middle stop
- [ ] Large dark gradients have a grain/noise layer
- [ ] Text-bearing gradients keep stops close in lightness and pass contrast

_Source: reel [3098767127139718](https://www.facebook.com/reel/3098767127139718), reel [1845608279968056](https://www.facebook.com/reel/1845608279968056)_
