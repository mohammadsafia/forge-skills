# Onboarding and first run

Build the first run into the product instead of a tour. Related: `empty-error-success.md` (first-run empty state), `psychology.md` (Zeigarnik checklist, serial position for onboarding slides), `feedback-and-notifications.md` (permission timing).

## First run instead of tours

Problem: 3-screen welcome tours get skipped unread ("3 screens · 0 read").

1. **One question, then the app.** Ask a single question that personalizes value ("What are you saving for? A trip / Rent / Emergency fund", "You can change it later."). Every extra question (role, company size, how did you hear) costs activation before users see value.
2. **Open on a checklist with 1 already done** ("1 of 3 · about 2 min": Create account ✓, Add your first budget, Set a savings goal). Already started → they continue.
3. **Empty state with one button**, not a blank list ("Budgets show up here. Plan a trip, rent or a rainy day fund." + "Create your first budget").
4. **One coach mark, near the thumb** ("Add an expense here" / Got it). Past three tips nobody reads ("5 tips · 0 read").
5. **Skip in the same corner on every step**, and resume: when users return, the checklist remembers where they stopped.

- [ ] ≤ 1 question before the main screen
- [ ] Checklist starts with one item already complete
- [ ] Empty states have a single primary action
- [ ] ≤ 1 coach mark at a time, in the thumb zone; never more than 3 total
- [ ] Skip position fixed; progress persisted

_Source: reel [1142253738803098](https://www.facebook.com/reel/1142253738803098)_

## Blank page that never feels empty (Notion)

Problem: a "Create document → Name → Create" dialog puts friction between the user and their first word.

1. **Focus on open**: the cursor starts in the title; 0 clicks to type. No Create dialog.
2. **Chrome waits for hover**: icon, cover and comment controls stay hidden until the title is hovered.
3. **Placeholder teaches the shortcut**: one grey line ("Press '/' for commands"); pressing `/` opens a menu of every block type. The hint is the tutorial.
4. **Placeholder contrast**: pale enough to never look like filled content; disappears on the first keystroke.
5. **Starting points**: a few starters under the cursor (table, board, list, template) that vanish on the first key, so the page stays clean.

```tsx
<h1 contentEditable autoFocus data-placeholder="Untitled" />
<p data-placeholder="Press '/' for commands" className="empty:before:content-[attr(data-placeholder)] empty:before:text-muted" />
```

- [ ] Title autofocused on create
- [ ] Secondary page actions hover-revealed
- [ ] Placeholder hint visibly lighter than body text, removed on input
- [ ] Starter templates disappear once typing starts

_Source: reel [1099521116193098](https://www.facebook.com/reel/1099521116193098)_
