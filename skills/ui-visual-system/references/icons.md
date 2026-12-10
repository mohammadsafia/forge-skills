# Icons

Related: `typography.md` (font weight to match stroke), `ai-look-tells.md`, sibling skill `forge:ui-components`.

## Icon libraries and one-set-one-stroke

Problem: the default icon set is why your app looks like every other app (three apps, same five icons).

1. Lucide (ISC, 1,500+ icons, 2px stroke) is the shadcn/ui default — that is why it reads as generic.
2. Phosphor (MIT) ships one family in 6 weights: e.g. regular for product UI, duotone for marketing pages.
3. Heroicons (MIT, Tailwind team, ~300 icons): outline 24, solid 24, mini 20. Small and very clean.
4. Tabler (MIT, 5,000+ icons) is the widest; pick it when you need an obscure icon (e.g. a forklift).
5. Iconoir (MIT) draws a lighter, editorial line; suits calm interfaces like a notes or reading app.
6. Use one set per product. Mixing 3 sets is visible.
7. Match the icon stroke to the font weight so icons and labels share one visual weight (e.g. stroke 1.5 with font-weight 500).
8. Size icons to the text and center them on it (Linear: 16px icons centered on the text line — see `ai-look-tells.md`).

```tsx
import { Inbox } from "lucide-react";
<Inbox size={16} strokeWidth={1.5} aria-hidden />  {/* label at font-weight 500 */}
```

- [ ] One icon library across the product
- [ ] One stroke width, matched to label weight
- [ ] Library chosen deliberately (not just the framework default)
- [ ] Icons sized/centered to their text line

_Source: reel [1144657391310960](https://www.facebook.com/reel/1144657391310960)_
