---
name: forge:ui-visual-system
description: "Numeric rules for the visual layer of web/app UI — spacing scale, hierarchy and contrast, visual balance, typography (type scale, line length, font choice), color (60-30-10, WCAG contrast, dark mode, OKLCH gradients), borders/dividers, border radius, shadows/elevation, cards, icon sets, design tokens and design-system consistency, plus the 'AI-generated look' tells on landing pages, dashboards and pricing pages and what makes Linear/Vercel feel premium. Use whenever building, styling, restyling or reviewing any screen, component, landing page, dashboard, pricing page, settings page or design system — or when the user says 'looks cheap', 'looks AI-made', 'make it look premium', 'fix the spacing/typography/colors/dark mode/shadows', 'design tokens', or 'polish the UI'."
---

# UI visual system

Defaults and audit rules for how a screen looks: every rule carries a number. Pair with sibling skills `forge:ui-components`, `forge:ux-states-and-flows`, `forge:data-display-ux`, `forge:interaction-motion-ux`.

## Step 1 — Read the Project First

1. Find the project's own rules: `CLAUDE.md`, design tokens (`src/index.css` or the Tailwind config), and the shared components barrel. If `kit.lock.json` exists at the repository root, read `../_shared/rsk-kit.md`.
2. Project decisions win. Where an existing token, component or recorded decision differs from a number here, keep the project's value and mention the difference. Use these numbers where the project has no rule.
3. Reuse an existing shared component before building a new one.
4. Treat the CSS, hex values and pixel sizes in the references as illustrations. In project code use theme tokens and the Tailwind scale, logical or RTL-safe directions (`start`/`end`), and `prefers-reduced-motion` for any movement.

Values marked "(suggested)" are implementation defaults rather than sourced rules.

## Step 2 — Open the Matching Reference

| Topic | Read when | File |
|---|---|---|
| Spacing scale, grouping, golden ratio | Setting gaps/padding, layout splits | [references/spacing-and-layout.md](references/spacing-and-layout.md) |
| Contrast in numbers, visual balance | Something looks "almost right", lopsided or top-heavy | [references/hierarchy-and-balance.md](references/hierarchy-and-balance.md) |
| Type scale, line length, font choice | Any text styling, picking/loading a font | [references/typography.md](references/typography.md) |
| 60-30-10, WCAG, dark mode, gradients | Choosing colors, grays, themes, gradients | [references/color.md](references/color.md) |
| Dividers, radius, shadows, cards | Borders, corners, elevation, card layouts | [references/surfaces.md](references/surfaces.md) |
| Icon libraries | Choosing or mixing icons | [references/icons.md](references/icons.md) |
| Tokens, one design file | Starting a system, preventing drift | [references/tokens-and-consistency.md](references/tokens-and-consistency.md) |
| AI-look tells, Linear, Vercel | Landing/dashboard/pricing pages, "make it premium" | [references/ai-look-tells.md](references/ai-look-tells.md) |

## Step 3 — Apply the Rules

**Spacing**
- One scale: 4, 8, 16, 24, 32, 48. No 13/15/19. Edges land on the 8px grid.
- Inside group < between groups: label→field 8px, section→section 32px.
- 3 values per screen: tight 8, default 16, section 32.
- Padding follows type: 16px label → 8–12px padding; 48px title → 32px air.
- Golden-ratio alternative (don't mix): 8, 13, 21, 34, 55; layout 61.8/38.2 (content / actions); type 16/26/42/68.

**Hierarchy and balance**
- Same or very different (Robin Williams, 1994): <10% difference reads as an error.
- Heading ≥ 1.5× body (24/16, never 18/16). Grays: equal or ≥15 L apart. Gaps: equal or 2× (12/24, never 12/14).
- 3–4 levels per property, nothing in between.
- Weight = size, darkness, saturation, distance from center (Arnheim, 1954). Small bright accent balances a gray block 3–4× its size; 2× distance needs ½ weight.
- No half > ~60% of dark mass; more mass low (≈40 top / 60 bottom).

**Typography**
- Ratio 1.25 from 16: 16/20/25/31/39; 4–5 sizes per screen; paragraphs ≥16px (12–13 only for labels).
- 3 inks (primary/secondary/muted), 2 weights (400 read, 600 scan).
- Line height: body ~1.5, headings 1.1–1.2; never one value everywhere.
- Tracking: −0.02em above 24px; +0.05em on small uppercase labels; 0 at reading sizes.
- Measure 45–75ch (≈65), `max-width: 65ch` on the text, not the page; 75ch → line-height 1.6; left-aligned; 16px mobile side padding.
- `font-variant-numeric: tabular-nums` on tables, prices, timers.
- Font from the product's world; load it for real (`display=swap`, woff2 200); one family, two weights. Inter = generic default; Geist(+Mono) technical; IBM Plex Sans dense tables; Manrope friendly; Satoshi premium landing (Fontshare, no redistribution).

**Color**
- 60% neutral / 30% secondary / 10% accent; accent on ≤3 elements, for the one action; tint grays ~4% toward accent hue; blur test shows 3 zones.
- Contrast: body + placeholders 4.5:1; large text (24px or 19px bold) 3:1; icons + input borders 3:1; solid grays not alpha black; scrim on images, measured on the brightest spot. Disabled + logos exempt.
- Dark mode: near-black base (#0B0D10), lighter = higher (#13161B → #1A1E25 → #222730), text 87/60/38% white, accent lightened + desaturated (same hue), hairlines 1px white 8%, photos `brightness(.9)`, illustrations redrawn.
- Gradients: `linear-gradient(in oklch, …)` (Chrome 111, Safari 16.2, Firefox 127); middle stop for far hues; grain on big dark gradients; stops close in lightness behind text.

**Surfaces**
- Prefer 24px space or a surface shift (zinc-900 on zinc-950) over lines; one divider per level; leftover lines 6–8% opacity, inset to the text; tables horizontal lines only; borders = focus/selection state; inputs keep a ≥3:1 border.
- Radius scale sm 4 / md 8 / lg 12 / xl 16 by element size; nested inner = outer − padding (12 − 8 = 4); ring outer = inner + gap (8 → 10); 9999 only for one-line shapes; 0 on edges that touch the screen edge; card clips edge-to-edge media.
- Shadows: two layers `0 1px 2px` + `0 8px 24px`, tinted ~8% (not black 25%); X 0, Y positive; tokens per level (card/dropdown/modal), min 2 levels; dark mode → lighter surface + 1px top border.
- Cards: one entity, one destination; white → border, tinted → shadow, panel → flat; whole card clickable, never 2 buttons; never nest; one media ratio (16:9, cropped); dark → border + tint, no shadow.

**Icons**
- One set per product; stroke matched to label weight (e.g. 1.5 with 500). Lucide (shadcn default, 2px) reads generic; Phosphor 6 weights; Heroicons ~300; Tabler 5,000+; Iconoir editorial.

**Tokens and consistency**
- Every value from a token; colors named by role (background, surface, text, muted, primary); spacing ×4; 4 type sizes; radius rule; 2 shadow levels.
- One root design file; extract from Tailwind config, `:root` vars, token files, most-reused component before inventing; each token has a reason; off-system values → nearest token or documented extension. Pick one finish: borders, shadows or flat.

**AI-look tells**
- Landing: no gradient-text adjective hero, no purple blob, one primary CTA + text link, one named quote with a unit, real screenshot instead of icon-card row.
- Dashboard: one flat accent, no pastel icon tiles, one big KPI + smaller ones, shadow only on floating layers, named periods + tabular digits + sparkline.
- Pricing: one highlighted tier, one badge, list differences, 1 filled + outlined buttons, savings in money with struck-through monthly price.
- Linear: 13px text / 32px rows / −0.01em; 8% hairlines, no shadows; one color; shortcuts, 80ms hover, ≤150ms; 4px grid, numbers right.
- Vercel: status dot + word; card shows last commit/branch/time; one solid button; mono only for copyable strings; actions in a menu.

## Step 4 — Build or Review

**While building:** read the project's existing tokens first (Tailwind config, CSS variables, theme files, most-used component); fill gaps with the values above as defaults, expressed as tokens, never raw values. Pick one finish, one accent, one font family, one icon set before writing styled markup.

**While reviewing:** run the audit checklist below (and the per-section checklists in the references). Report each violation as:
`location — current value — rule-compliant value` (e.g. `Card.tsx:24 — gap 14px — 16px (spacing scale)`; `.muted — #A1A1AA on #FFF ≈ 2.6:1 — darker gray ≥4.5:1`).

## Checklist

- [ ] **Spacing:** all gaps on 4/8 scale; ≤3 gap values per screen; group gap < section gap; edges on 8px grid
- [ ] **Hierarchy:** no near-miss values (<10%); heading ≥1.5× body; grays equal or ≥15 L apart; gaps equal or 2×; ≤4 levels per property
- [ ] **Balance:** no half >~60% dark mass; lower half heavier; accent used as counterweight
- [ ] **Type scale:** one ratio (1.25), 4–5 sizes; body ≥16px; 2 weights; 3 inks
- [ ] **Leading/tracking:** body ~1.5, headings 1.1–1.2; −0.02em >24px; +0.05em small caps
- [ ] **Measure:** 45–75ch on text elements; left-aligned; 16px mobile padding
- [ ] **Numbers:** `tabular-nums` on tables, prices, timers, metrics
- [ ] **Fonts:** domain-appropriate family, actually loaded, one family, mono only for code/IDs
- [ ] **Color split:** 60/30/10; accent ≤3 elements; tinted neutrals; blur test passes
- [ ] **Contrast:** text/placeholder 4.5:1; large text, icons, input borders 3:1; scrims on images
- [ ] **Dark mode:** near-black base; lighter = higher; 87/60/38 text; calmed accent; 8% alpha hairlines; dimmed photos
- [ ] **Gradients:** `in oklch`; middle stop for far hues; grain on large dark ones; readable text
- [ ] **Dividers:** space/surface shift first; 1 divider per level; 6–8% lines inset; no vertical table rules; borders = state; inputs bordered ≥3:1
- [ ] **Radius:** size-based scale; inner = outer − padding; ring = inner + gap; pills only one-line; 0 at screen edges
- [ ] **Shadows:** 2-layer, tinted ~8%, Y-only; elevation tokens only; none in dark mode
- [ ] **Cards:** one entity each; treatment matches background; single action; no nesting; one media ratio
- [ ] **Icons:** one set; stroke matches label weight
- [ ] **Tokens:** no raw hex/px in components; role-named colors; root design file read and respected; no silent new values
- [ ] **AI tells:** no gradient text, blobs, equal twin CTAs, unverifiable logo walls, icon-circle feature rows, pastel KPI tiles, equal KPI cards, shadow-on-everything, "Welcome back 👋", badge-on-every-tier, 12-check tier lists, gradient buttons, % savings
- [ ] **Premium:** single accent; status as icon/dot + word; one solid button per screen; actions in menus; labels left, numbers right
