# Navigation

Covers: choosing a navigation pattern (tab bar, sidebar, hamburger, command palette, breadcrumbs), tabs, tree views, command palettes, and crowded toolbars (Hick's law).

## Choosing a navigation pattern

Problem: five nav patterns, each with one job; picking the wrong one loses users.

1. **Bottom tab bar — mobile only.** 3-5 top-level destinations, always visible, thumb-reachable. Six already feels cluttered.
2. **Sidebar — desktop only.** Use when content is hierarchical or there are more than 5 sections. Persistent and collapsible, but never hidden behind a click and **not collapsed by default** on first load (that hides the map of the app).
3. **Hamburger — mobile only, secondary content:** settings, account, billing, help, sign out. Never primary navigation. Hidden primary navigation is used far less than visible navigation, on desktop too.
4. **Command palette — power users.** Cmd/Ctrl+K, search-driven, fuzzy (Linear, Notion, Raycast). A shortcut on top of the nav, never the only way to find things; new users don't know it exists.
5. **Breadcrumbs — only when hierarchy is deeper than 2 levels** (3+). They answer "where am I?", not "where can I go?". On a flat, two-level site ("Home › Page") they are noise.

Rule of thumb: **mobile = tabs, desktop = sidebar;** everything else has a specific secondary job.

- [ ] Mobile primary nav is a 3-5 item bottom bar
- [ ] Desktop uses a visible, expanded-by-default sidebar when > 5 sections
- [ ] Hamburger contains only secondary items
- [ ] Cmd+K paired with a visible nav
- [ ] Breadcrumbs only at depth ≥ 3

_Source: reel [1274160754364058](https://www.facebook.com/reel/1274160754364058)_

## Tabs

Problem: tabs that jump, wrap, trap the keyboard, shrink badly on mobile and hard-cut content.

1. **The indicator slides, never teleports** (example timing ~280ms; spring stiffness 200, damping 22), matched to the content fade (~180ms). Slow in, fast out.
2. **Overflow:** don't wrap to a second line. Scroll horizontally with edge fades hinting at more; add chevron buttons on desktop.
3. **Keyboard:** arrow keys switch tabs, Home/End jump to the ends, Tab leaves the tab list. Give the focus ring a different color from the active state.
4. **Mobile is different:** under 5 tabs → segmented control; over 5 → a bottom sheet picker. Never just scale down the desktop tabs. Targets ≥ 44px, thumb zone first.
5. **Content never hard-cuts:** fade out 80ms, pause 80ms, fade in 80ms, and interpolate the container height to avoid layout shift. The eye reads it as one motion.

```tsx
<div role="tablist" onKeyDown={rovingFocus /* ←/→, Home, End */}>
  {tabs.map(t => <button role="tab" aria-selected={t.id === active} tabIndex={t.id === active ? 0 : -1} />)}
</div>
```

- [ ] Sliding indicator, spring-matched to content
- [ ] Horizontal scroll + edge fades (+ chevrons on desktop)
- [ ] Roving focus: arrows / Home / End
- [ ] Focus color ≠ active color
- [ ] Mobile: segmented (<5) or sheet (>5)
- [ ] Fade-pause-fade with height interpolation

_Source: reel [979499467901827](https://www.facebook.com/reel/979499467901827)_

## Tree view

Problem: four levels deep, users lose their place.

1. **Indent + guides:** each level shifts right by 16px and a thin vertical guide line drops from every open folder (8px with no guides is unreadable at depth 4).
2. **Rotate the chevron, keep the icon:** chevron rotates 90° (`transition: rotate 180ms`) to point down when open. Don't swap between two glyphs (`ChevronRight` / `ChevronDown`); the eye jumps.
3. **Arrow keys drive the whole tree:** Right opens, Left closes, Up/Down move between rows. Use `role="tree"` / `treeitem` and `aria-expanded`.
4. **Lazy children:** large folders fetch children on open, showing skeleton rows in place while the rest of the tree stays usable. Never a spinner that locks the whole panel.
5. **Spring-loaded folders:** while dragging, hovering a closed folder ~600ms opens it so the item can drop deeper without letting go.

```css
.tree-children { margin-left: 16px; border-left: 1px solid var(--guide); }
.chevron { transition: rotate 180ms; }
[aria-expanded="true"] > .chevron { rotate: 90deg; }
```

- [ ] 16px per level + guide lines
- [ ] Single rotating chevron
- [ ] Full arrow-key navigation + ARIA tree roles
- [ ] Skeleton rows on lazy load; tree not locked
- [ ] Spring-load on drag hover (~600ms)

_Source: reel [1356361676386493](https://www.facebook.com/reel/1356361676386493)_

## Command palette

Problem: palettes that do exact-match only, dump flat lists, open empty, or freeze the app.

1. **Fuzzy match the intent, not the string:** "stg" finds Settings, Storage, Staging deploy; highlight the matched letters. Exact match returns nothing.
2. **Group results:** Recent first, then Actions, then Pages. Grouping speeds up scanning.
3. **Hands off the mouse:** arrows move, Enter runs, Esc closes.
4. **Never open blank:** show recent commands as a starting point.
5. **Async commands spin inline;** the palette stays open and results load in place. Never freeze the whole screen.
6. **Nested commands:** one command can open a sub-list (Change theme › Light / Dark / System). Esc walks back one level, not all the way out.
7. Pair it with visible navigation (see "Choosing a navigation pattern").

- [ ] Fuzzy matching with highlights
- [ ] Grouped: Recent / Actions / Pages
- [ ] Arrow / Enter / Esc
- [ ] Recent items on empty query
- [ ] Inline spinner for async
- [ ] Nested levels; Esc = back one level

_Source: reel [2157566511696771](https://www.facebook.com/reel/2157566511696771)_

## Crowded toolbars (Hick's law)

Problem: the more equal choices shown, the longer people take to pick one (Hick's law); decision time grows with every doubling of options, so 12 icons feel slow before anyone taps.

1. **Keep 3-5 daily tools visible.** Decide by usage data (what people tap), not by what shipped.
2. **One accent action** (e.g. Done); keep the others neutral.
3. **A text label under every icon.** Unlabeled icons force guessing.
4. **Rare tools go behind "More"** (rotate, flip, stickers): one tap away, never in the way.
5. **Group what's left by job** (e.g. Edit, then Adjust). Short groups scan faster than a single long row.
6. **Exception, experts:** give keyboard shortcuts so they skip the menu entirely.

- [ ] ≤ 5 primary tools, chosen by usage
- [ ] Single accent action
- [ ] Every icon labeled
- [ ] Overflow "More" menu for rare tools
- [ ] Tools grouped by task
- [ ] Shortcuts for power users

_Source: reel [1479201994167960](https://www.facebook.com/reel/1479201994167960)_
