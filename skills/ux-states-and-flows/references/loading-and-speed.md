# Loading and perceived speed

Pick one loading pattern per context, never one for everything. Related: `empty-error-success.md` (what the screen becomes after loading), sibling skill `forge:interaction-motion-ux` (shimmer/shake motion).

## Loading is a system: pick the pattern by wait type

Problem: skeletons (or spinners) used everywhere make fast screens flash and slow ones feel broken.

1. **Under 300 ms: show nothing.** A loading flash that lasts ~200 ms reads as a bug; a slight delay is better.
2. **Skeleton** for waits above 300 ms where the content shape is predictable (cards, lists, articles).
3. **Spinner** for short waits of unknown duration, under 3 s, scoped to the thing that is busy (e.g. "Saving..." inside the Save button, then "Saved"). Never a full-page spinner ("Loading dashboard..." gives no context, no progress, no trust).
4. **Progress bar** when you know the percentage and the wait is over 3 s (uploads, installs, builds). Show percent, size done / total, speed and time remaining (e.g. `7.1 of 14.2 MB · 1.8 MB/s · 4s remaining`), end on "Complete / Uploaded".
5. **Optimistic UI** for cheap mutations that almost always succeed (likes, saves, bookmarks): render the result at 0 ms, sync behind, roll back on failure. See next sections.

```ts
// Delay the loading indicator so sub-300ms responses never flash it
const [showLoader, setShowLoader] = useState(false);
useEffect(() => {
  if (!isLoading) return setShowLoader(false);
  const t = setTimeout(() => setShowLoader(true), 300);
  return () => clearTimeout(t);
}, [isLoading]);
```

- [ ] Nothing renders a loading state for waits under 300 ms
- [ ] Skeletons only where layout is predictable and wait > 300 ms
- [ ] No full-page spinners; spinners are local and < 3 s
- [ ] Waits > 3 s with known size use a progress bar with time remaining

_Source: reel [966287759692721](https://www.facebook.com/reel/966287759692721)_

## Skeletons: show the shape, not a spinner

Problem: a spinner only says "wait" and gives the brain nothing to predict; a skeleton turns anxiety into anticipation.

1. Match the real content: circle for the avatar, short bar for the name, long lines for body text, block for images.
2. Shimmer travels left → right, in reading direction. Reversed shimmer feels broken (flip it for RTL, suggested).
3. Zero layout shift: every skeleton block occupies the exact slot the data fills (target: 0 px shift). The skeleton is 1:1 with the final layout.

```css
.skeleton { background: linear-gradient(90deg, var(--s1) 0%, var(--s2) 50%, var(--s1) 100%);
  background-size: 200% 100%; animation: shimmer 1.2s linear infinite; /* duration suggested */ }
@keyframes shimmer { from { background-position: 100% 0 } to { background-position: -100% 0 } }
```

- [ ] Skeleton shapes mirror real component geometry
- [ ] Shimmer runs left to right
- [ ] Measured layout shift on data arrival = 0 px

_Source: reels [1919519336158051](https://www.facebook.com/reel/1919519336158051), [1522318429070043](https://www.facebook.com/reel/1522318429070043)_

## Optimistic UI: update first, reconcile later

Problem: waiting for an ~800 ms round trip before anything moves makes a working app feel broken.

1. Update the screen on tap, then send the request (`setLiked(); save()`, not `await save(); setLiked()`). The change lands in one frame (~16 ms).
2. Target < 400 ms, which users perceive as instant; beyond that the wait becomes noticeable.
3. Rule: `optimistic = rarelyFails && canUndo`. OK for like, follow, save, bookmark, check, reorder.
4. Never optimistic for payments, transfers, "delete forever" or anything irreversible: show a real pending state ("Processing payment...") and wait for server truth. Money waits.
5. Mark new optimistic items as pending at `opacity: 0.6` until the server confirms, then `1`. Subtle enough to ignore, visible if it sticks.
6. Retry quietly in the background (e.g. 3 attempts) and queue taps made offline; drain the queue on reconnect. A tap never shows a spinner.
7. When retries run out, roll back out loud: revert the value (248 → 247), a short shake (300 ms) and a toast naming what failed with Retry ("Couldn't save your like."). Never roll back silently.
8. Use it only where failure is rare, and still handle the failure.

```tsx
const like = useMutation({
  mutationFn: api.like,
  onMutate: async () => { const prev = count; setCount(c => c + 1); return { prev }; },
  onError: (_e, _v, ctx) => { setCount(ctx!.prev); shake(); toast.error("Couldn't save your like.", { action: "Retry" }); },
});
```

- [ ] Optimistic only where the action rarely fails AND is undoable
- [ ] Payments/transfers/irreversible deletes show a real pending state
- [ ] Pending items at 60% opacity until confirmed
- [ ] Failure: visible rollback + toast with Retry, never silent

_Source: reels [1737522820773693](https://www.facebook.com/reel/1737522820773693), [1744678336990827](https://www.facebook.com/reel/1744678336990827), [966287759692721](https://www.facebook.com/reel/966287759692721), [1338683461665391](https://www.facebook.com/reel/1338683461665391)_

## Feeling instant without spinners (Raycast)

Problem: an empty list plus spinner while results load makes a launcher feel slow.

1. Stale first: show last results from cache immediately, then replace them row by row as fresh ones arrive. No empty list, no spinner.
2. Show background work as a thin progress line under the search field, not a spinner.
3. A bottom action bar always names the primary action and its key (Enter, ⌘K) in the same spot on every row, so shortcuts are learned without a tutorial.
4. ⌘K opens a secondary action palette for the selected row (Copy, Paste, Pin, Delete); every action lists its own shortcut so users skip the panel next time.
5. Overlays blur the context behind (not a 60% black dim) so users keep their place while the list stays readable.

- [ ] Cached results render before network results
- [ ] Busy state is a thin line, list stays on screen
- [ ] Primary action + shortcut always visible in a fixed spot
- [ ] Overlay uses blur, not heavy dim

_Source: reel [1675555607481018](https://www.facebook.com/reel/1675555607481018)_
