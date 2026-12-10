# Search

Covers: the search bar as a system (placeholder, recent, autocomplete, keyboard, zero results) and the mobile search flow modeled on Airbnb. For in-app command search, see the command palette in `navigation.md`.

## Search is a system (five parts)

Problem: most apps ship a bare input and skip the parts that make search work.

1. **Placeholder is onboarding:** say what, how and scope. "Search by name, SKU, or brand", not "Search". Other examples: "Find a city, address, or POI", "Search 12,000 products".
2. **The empty state isn't empty:** on focus, show recent searches; one tap fills the bar (example data: ~0.3s to reuse vs ~2.4s to type).
3. **Autocomplete ranks by clicks/popularity, not alphabet;** each suggestion carries a category badge (scope); 3 good results beat 10.
4. **Keyboard:** arrows navigate, Enter selects, Esc closes; keep a visible 2px focus ring (WCAG 2.4.7). No mouse traps.
5. **Zero results are never a dead end:** suggest alternatives, popular searches, a full category to browse, or recently visited items (example data: recovery rose from 4% to 23% with suggestions).

- [ ] Specific placeholder copy
- [ ] Recent searches on focus
- [ ] Popularity-ranked, ≤ 3-ish suggestions with category badges
- [ ] Arrow / Enter / Esc + visible focus ring
- [ ] Zero-results recovery suggestions

_Source: reel [1487183219540241](https://www.facebook.com/reel/1487183219540241)_

## Mobile search flow (Airbnb pattern)

Problem: a long inline search form on mobile feels heavy; Airbnb's feels effortless because of five decisions.

1. **Tap the search pill → full-screen sheet.** One screen, one task; nothing competes for the thumb.
2. **One step at a time:** Where, then When, then Who. Each finished step folds into a single tappable summary line ("12-15 Nov", "2 guests").
3. **The result count lives on the button** ("Show 312 places") and updates live as filters change, so users see what's left before committing.
4. **Map / List toggle is one floating pill near the bottom**, in the thumb zone; the thumb never travels to the top.
5. **Before typing, show recent searches and nearby places** so most searches start with one tap and zero keystrokes.

- [ ] Search opens as a full-screen sheet
- [ ] Stepwise where/when/who with folded summaries
- [ ] Live count on the primary button
- [ ] Bottom floating map/list pill
- [ ] Recent + nearby suggestions in the empty state

_Source: reel [2033483404036598](https://www.facebook.com/reel/2033483404036598)_
