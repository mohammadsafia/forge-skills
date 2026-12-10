# Gestures and drag

File drop, board/canvas drag, swipe actions, pull-to-refresh, resizable panels and hold-to-record. Common thread: signal before the commit, a threshold you can feel, and an undo after. Timing values come from [motion-timing.md](motion-timing.md); undo toasts and error states are covered in the sibling skill `forge:ux-states-and-flows`.

## File drop and upload

Problem: a drop zone that doesn't react, a spinner that hides progress, and a failed upload that forces a restart make users distrust the upload.

1. **Drop zone answers back before the drop** with three signals: border change, glow, and a copy shift (e.g. "Drop to upload"). Show accepted types and limit in the zone (e.g. "PNG, JPG, PDF — up to 50 MB").
2. **Honest progress, not a spinner.** Show percent *and* time left (optionally speed, e.g. "57% · 8s left · 2.0 MB/s") so the user can decide to wait or walk away.
3. **Inline retry, never start over.** If an upload dies at 90%, keep the file loaded and resume from where it stopped ("Paused at 90% — file kept in memory" → "Resuming from 90%…").
4. **Preview is the receipt.** A file name alone isn't feedback: show thumbnail, type and size (e.g. `IMG_4032.jpg · 4032 × 3024 · 2.4 MB`).
5. **Independent queue.** Multiple files each get their own progress bar and own retry; one failure never blocks the others. Show an aggregate ("2 of 5 done").

```js
zone.addEventListener('dragenter', () => zone.dataset.state = 'over');   // border + glow + copy
zone.addEventListener('dragleave', () => zone.dataset.state = 'idle');
zone.addEventListener('dragover', (e) => e.preventDefault());
zone.addEventListener('drop', (e) => {
  e.preventDefault(); zone.dataset.state = 'idle';
  [...e.dataTransfer.files].forEach(f => queue.add(f)); // each file: own progress + retry
});
```

- [ ] Drag-over changes border, glow and copy
- [ ] Progress shows % and time remaining
- [ ] Failure shows inline retry that resumes; the file stays selected
- [ ] Uploaded files show thumbnail, type, size
- [ ] Each file in a batch has its own progress and retry

_Source: reel [1029052806542981](https://www.facebook.com/reel/1029052806542981)_

## Drag and drop on boards and canvases

Problem: dragging with no "I'm holding this" signal feels stuck, and dropping with no preview is a blind drop.

1. **Pick-up: three signals at once** — cursor changes (`grab` → `grabbing`), the card lifts (shadow/scale), and the background fades.
2. **Drop zones speak first.** Hovering *between items* shows an insertion line; hovering a *whole column/zone* fills it with a highlight. No preview = blind drop.
3. **Snap vs free.** Structured lists (Kanban, Trello-style) snap to columns/slots; canvases (Figma) drop anywhere. Choose by content type — the wrong one makes users fight the UI.
4. **Undo every move.** After the drop, a toast ("Moved to Done · Undo") gives **5 seconds** to take it back.

```css
.card[data-dragging] { cursor: grabbing; box-shadow: var(--shadow-lg); transform: scale(1.02); } /* (suggested) scale */
.board:has([data-dragging]) .card:not([data-dragging]) { opacity: .6; } /* background fades (suggested value) */
.drop-line { height: 2px; background: var(--accent); }  /* between items */
.column[data-over="true"] { background: var(--accent-subtle); } /* whole zone */
```

- [ ] Cursor, lift and background fade all change on pick-up
- [ ] Insertion line between items, fill highlight on whole zones
- [ ] Snap for lists/boards, free placement only for canvases
- [ ] Every drop offers a 5s undo toast

_Source: reel [860578686523731](https://www.facebook.com/reel/860578686523731)_

## Swipe actions on list rows

Problem: swipe gestures misfire, delete the wrong thing, or are never discovered.

1. **Two thresholds per swipe.** A short pull *reveals* the action buttons (nothing fires). Pulling past the *commit line* fires the action on release.
2. **Rubber-band resistance** under the finger until the commit point; at the commit point the icon pops, the resistance drops away, and a haptic tick fires.
3. **Direction is a language.** Swipe right = safe (archive, mark read). Swipe left = destructive (delete, in red). Never swap the sides — muscle memory has no undo.
4. **Teach once.** On first launch, peek the first row: buttons half revealed, then settle back. One hint; from launch 2 onward show nothing.
5. **Full swipe = one motion, no dialog** — only because there is a safety net: an undo toast with **5 seconds** of grace.

- [ ] Reveal threshold and commit threshold are distinct
- [ ] Resistance before commit; icon pop + haptic at commit
- [ ] Right = safe, left = destructive (red) everywhere in the app
- [ ] First-launch peek hint on the first row, shown once
- [ ] Destructive full swipe has no confirm dialog but a 5s undo

_Source: reel [886778010644415](https://www.facebook.com/reel/886778010644415)_

## Pull-to-refresh

Problem: refresh fires too early, a 1:1 drag feels cheap, and a frozen list during reload feels dead.

1. **Fire only past a threshold** (e.g. 85px). Release above the line → list snaps back, no reload.
2. **Resistance.** The pull moves less than the finger — the demo shows about half (finger 220px → content 106px). A 1:1 drag feels cheap; weight sells it.
3. **Handoff.** At the threshold the stretch indicator turns into the spinner — the gesture becomes the loader.
4. **One short haptic tick at the threshold**, before the finger lifts, so the hand knows it's armed.
5. **Overshoot, then settle.** Past the threshold the rubber band overshoots and settles back; a hard stop feels broken.
6. **Keep the list alive.** Don't lock scrolling during the reload; new items land in place.

```js
const THRESHOLD = 85;            // px
const RESIST = 0.5;              // content moves ~half the finger distance
const offset = Math.max(0, fingerDy) * RESIST;
if (offset >= THRESHOLD && !armed) { armed = true; navigator.vibrate?.(10); } // (suggested) tick length
// on release: armed ? startRefresh() /* list stays scrollable */ : snapBack();
```

- [ ] Nothing fires below the threshold
- [ ] Pull has resistance (not 1:1)
- [ ] Indicator hands off to spinner at threshold, with a haptic tick
- [ ] Release animates with overshoot-and-settle
- [ ] List remains scrollable while refreshing

_Source: reel [2286226512205780](https://www.facebook.com/reel/2286226512205780)_

## Resizable panels (split views)

Problem: a 1px divider that's hard to grab, panels that collapse into unreopenable slivers, and drags that freeze over iframes.

1. **Hit area ≠ visual.** Visible divider 1px; grab target **12px**.
2. **Clamp between min and max** (e.g. 240px–640px) so no panel gets stuck too small to grab again.
3. **Snap closed near the edge**, never leave a sliver (a 44px sliver reads as broken). Commit to open or shut.
4. **Overlay during drag.** Drop an invisible full-page overlay while dragging; otherwise an iframe or text selection eats the pointer and the panel freezes mid-drag. Pointer capture on the handle does the same job for most cases.
5. **Lock the cursor on `body`**, not only the handle, so it doesn't flicker when the pointer drifts off by a pixel.
6. **Persist the width** across reloads (e.g. `localStorage`).

```css
.divider { position: relative; width: 1px; background: var(--border); }
.divider::before { content: ""; position: absolute; inset: 0 -6px; cursor: col-resize; } /* 12px grab */
body.resizing { cursor: col-resize; user-select: none; }
.drag-overlay { position: fixed; inset: 0; z-index: 9999; cursor: col-resize; }
```

```js
const MIN = 240, MAX = 640, SNAP = 120; // SNAP threshold (suggested)
const saved = +localStorage.getItem('panelW') || 340;
panel.style.width = saved + 'px';

handle.addEventListener('pointerdown', (e) => {
  handle.setPointerCapture(e.pointerId);         // keep events even off the handle
  const overlay = Object.assign(document.createElement('div'), { className: 'drag-overlay' });
  document.body.append(overlay);                  // shields iframes
  document.body.classList.add('resizing');        // cursor locked on body
  const startX = e.clientX, startW = panel.offsetWidth;

  const move = (ev) => {
    const raw = startW + (ev.clientX - startX);
    const w = raw < SNAP ? 0 : Math.min(MAX, Math.max(MIN, raw)); // snap closed or clamp
    panel.style.width = w + 'px';
  };
  const up = () => {
    handle.removeEventListener('pointermove', move);
    overlay.remove(); document.body.classList.remove('resizing');
    localStorage.setItem('panelW', panel.offsetWidth);
  };
  handle.addEventListener('pointermove', move);
  handle.addEventListener('pointerup', up, { once: true });
});
```

- [ ] Divider hit area is 12px even though the line is 1px
- [ ] Width clamped to min/max
- [ ] Near-edge drags snap fully closed, no slivers
- [ ] Overlay and/or pointer capture prevent iframe/selection stealing the drag
- [ ] `col-resize` cursor is set on `body` during drag
- [ ] Width restored after reload

_Source: reel [881135991496149](https://www.facebook.com/reel/881135991496149)_

## Voice message button (hold to record)

Problem: users can't tell the mic is live, can't cancel safely, and can't record long messages without holding the button.

1. **Press = timer + swell.** On press, a timer starts and the button grows past the thumb, so it's visible under the finger — proof it's listening before speaking.
2. **Slide left to cancel past a fixed line.** Past the line the hint becomes a trash can; release then *deletes* instead of sending ("Release: send" vs "Release: delete").
3. **Slide up to lock** for long messages: recording becomes hands-free and is ended with an explicit Stop button.
4. **Live waveform as a mic check.** It moves with the voice; if it goes flat (e.g. no sound for 2 seconds), the user sees the mic is muted before wasting a minute.
5. **Playback bubble** shows total length and the waveform; the user can drag to scrub to the part they need and change speed (e.g. 1x → 1.5x); bars fill in as playback progresses.

- [ ] Timer starts and button enlarges beyond the thumb on press
- [ ] Cancel line, trash state, and release-to-delete
- [ ] Slide-up lock with a Stop button
- [ ] Live waveform; flat-signal warning
- [ ] Playback: duration, scrubbable waveform, speed control, progress fill

_Source: reels [1411250004494603](https://www.facebook.com/reel/1411250004494603), [2184179815777851](https://www.facebook.com/reel/2184179815777851)_
