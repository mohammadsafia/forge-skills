# UX psychology for flows (and dark patterns to never ship)

Related: `onboarding.md`, `empty-error-success.md` (peaks at success). For choice-count rules (Hick's law: keep 3–5 everyday tools visible, rare ones behind More) see sibling skill `forge:ui-components` › `references/navigation.md`.

## Serial position effect

Problem: key items placed in the middle of a list, page or flow are forgotten.

1. People recall the first (primacy) and last (recency) items of a list best, and the middle ones worst.
2. Navbar: logo first, conversion CTA last ("Start free"); weakest links in the middle (example recall: logo 76%, CTA 89%, middle 12%).
3. Landing page: lead with the strongest unique value prop ("Ship code 10× faster."), end with the strongest proof (testimonial, logo wall, case study). The middle (how it works, FAQ, comparison) is the skip zone; don't bury the gold there.
4. Onboarding slides: slide 1 hooks, slide N pays off ("You're set"); filler in the middle.

- [ ] Most important nav item at an edge
- [ ] Strongest claim first, strongest proof last
- [ ] Nothing critical only in middle positions

_Source: reel [1159162060607416](https://www.facebook.com/reel/1159162060607416)_

## Peak-end rule

Problem: a flow that works 99% of the time is remembered by its worst ending.

1. People don't average experiences; they remember the peak and the end.
2. Same 60 s checkout, cold ending ("Order placed.") vs joyful ending ("You're all set!" + delivery date + confirmation) is remembered more favorably.
3. Design one intentional peak (e.g. a surprise free express shipping upgrade at Pay). One delight beats five neutral interactions.
4. It cuts both ways: a perfect onboarding ending in "Payment failed" is remembered as the error (85 → 22 / 100). Polish the end first.

- [ ] Final screen of each key flow designed deliberately
- [ ] One planned peak per flow
- [ ] Failure at the last step has a recovery path (see error states)

_Source: reel [1458686142145780](https://www.facebook.com/reel/1458686142145780)_

## Zeigarnik effect

Problem: 100%-complete checklists are forgotten; open loops pull users back.

1. Unfinished tasks hold more weight in memory (on-screen: incomplete ≈ 2× memory weight).
2. In onboarding, leave one box unchecked: a 60–80% complete checklist nags users back; a closed one is forgotten.
3. Progress prompts as triggers: "Your profile is 80% done. Add 3 more skills → Reach 100% to unlock recommendations."
4. Only for outcomes the user already wants (course progress toward a certificate), never chores they don't care about (newsletter signup). Otherwise it's noise.

- [ ] Progress indicator on multi-step setup
- [ ] Open loops tied to user-desired outcomes only

_Source: reel [1402071608435107](https://www.facebook.com/reel/1402071608435107) (no narration; rules from on-screen text)_

## Dark patterns: fake urgency and fake discounts (never ship)

Problem: manufactured discounts and urgency destroy trust, and several are illegal in the EU.

Never ship these:
1. **Fake reference price**: raising the price a week before a sale so the struck-through number was never real. In the EU the "was" price must be the lowest price of the last 30 days; display that.
2. **Resetting countdown**: a timer that restarts at 10:00 on reload and never reaches zero, to stop comparison shopping. EU law bans this. Only show timers for real deadlines.
3. **Recurring "expires tonight" code**: the same code and banner returning the next morning.
4. **Fake scarcity**: "Only 3 left" shown to every visitor all week. Show stock counts only if they're real and drop when people buy (12 → 9 → 8).

- [ ] Struck-through price = lowest price of the previous 30 days
- [ ] Countdowns tied to a real server-side end time
- [ ] Stock badges read live inventory

_Source: reel [3021015151605273](https://www.facebook.com/reel/3021015151605273)_
