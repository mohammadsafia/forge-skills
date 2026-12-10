# Editing and collaboration

Inline editing, chat threads and multiplayer presence. Optimistic-UI error handling overlaps with the sibling skill `forge:ux-states-and-flows`.

## Inline editing

Problem: editable text gives no hint it's editable, jumps when it turns into an input, and loses or saves edits unpredictably on blur.

1. **Whisper the affordance.** Pencil icon on hover + a soft background tint. Without a signal users file tickets to change a title.
2. **Zero layout shift on swap.** The input keeps the same font, size, line-height and padding as the text; make its border transparent (a visible 2px border = +3px jump; target 46px = 46px, CLS 0.000).
3. **Keyboard: Enter commits, Escape cancels.** Universally agreed.
4. **Pick one blur rule and never break it.** Notion saves on click-away; spreadsheets discard. Either is fine — mixing is not.
5. **Save optimistically.** Update the text immediately while the request is in flight. On server failure: roll back, keep the draft, and say why.
6. **Match edit mode to the cost of a typo.** Airtable-style "every cell editable" = 1 click, 1 write, typos ship instantly. Use explicit edit mode (click Edit first) where mistakes are expensive (e.g. invoice amounts).

```css
.inline-edit, .inline-edit input {
  font: inherit; line-height: inherit; padding: 4px 6px; /* (suggested) — same on both */
  border: 2px solid transparent; border-radius: 6px; margin: 0;
}
.inline-edit:hover { background: var(--surface-hover); }
.inline-edit input:focus-visible { border-color: var(--accent); outline: none; }
```

```js
input.addEventListener('keydown', (e) => {
  if (e.key === 'Enter') commit();
  if (e.key === 'Escape') cancel();
});
input.addEventListener('blur', BLUR_SAVES ? commit : cancel); // one rule, app-wide
async function commit() {
  const prev = title; title = input.value; render();             // optimistic
  try { await api.patch(`/docs/${id}`, { title }); }
  catch (err) { title = prev; draft = input.value; showError(err); render(); } // rollback, keep draft, say why
}
```

- [ ] Hover shows pencil + tint
- [ ] Text↔input swap moves 0px
- [ ] Enter commits, Esc cancels
- [ ] One documented blur behavior across the app
- [ ] Optimistic update with rollback, draft kept, reason shown
- [ ] High-cost fields use explicit edit mode

_Source: reel [4439326552949174](https://www.facebook.com/reel/4439326552949174)_

## Chat UI: six decisions

Problem: a chat thread full of repeated avatars, timestamps and spinners is twice as long and noisy as it needs to be.

1. **Group by sender.** Same sender within **2 minutes** = one group, one avatar. **4px** gap inside a group, **16px** between groups.
2. **Timestamps on demand.** Replace per-bubble times with day dividers (TODAY / YESTERDAY) and reveal the exact time on hover.
3. **Optimistic send.** On Enter the bubble appears immediately; the "sent" state fades in after. Failure shows a red inline retry on the message. Never a spinner between users and their own words.
4. **Don't jump while reading.** New messages don't move the list (0px shift); a pill counts them ("3 new messages"), tap to slide to the bottom. Auto-anchor to bottom only if the user is already there.
5. **Typing indicator in the flow** where the next message will land: three dots with the avatar attached. It leaves without moving anything else.
6. **Composer** grows up to **5 lines**, then scrolls internally. Enter sends, Shift+Enter inserts a newline. Attachments preview *above* the text.

```css
.msg-group { display: flex; flex-direction: column; gap: 4px; }
.thread { display: flex; flex-direction: column; gap: 16px; overflow-anchor: auto; }
.composer textarea { field-sizing: content; max-height: calc(5lh + 16px); overflow-y: auto; } /* 5 lines then scroll */
```

```js
const nearBottom = () => list.scrollHeight - list.scrollTop - list.clientHeight < 40; // (suggested) tolerance
onMessage((m) => { const stick = nearBottom(); append(m); stick ? scrollToBottom() : pill.increment(); });
composer.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' && !e.shiftKey && !e.isComposing) { e.preventDefault(); send(); }
});
```

- [ ] Sender grouping window 2 min; 4px inside / 16px between groups
- [ ] Day dividers; exact time only on hover
- [ ] Message appears instantly; inline red retry on failure; no send spinners
- [ ] No scroll jump; "N new" pill when not at bottom
- [ ] Typing indicator inline with avatar, no layout shift when it leaves
- [ ] Composer max 5 lines; Enter sends, Shift+Enter newline; attachments above

_Source: reel [971313432660880](https://www.facebook.com/reel/971313432660880)_

## Multiplayer presence

Problem: remote cursors teleport, collaborators are hard to tell apart, and two people editing the same object corrupt it.

1. **Interpolate cursors.** The server sends ~10 positions/second; the screen draws 60fps. Interpolate between samples so cursors glide instead of teleporting.
2. **Stable color per user, hashed from their ID** so it stays the same across sessions.
3. **Stacked avatars** show who's here before anyone speaks: three faces, then a `+5` counter.
4. **Lock on grab.** When someone grabs an object it glows in their color and is locked ("Sarah is editing"). Prevent the conflict instead of merging it.
5. **Follow mode.** Clicking an avatar makes your viewport follow theirs — pans and zooms live. A design review without screen share.

```js
// color from id: stable across sessions
const colorFor = (id) => `hsl(${[...id].reduce((h, c) => (h * 31 + c.charCodeAt(0)) >>> 0, 0) % 360} 70% 50%)`;

// interpolate 10Hz samples on a 60fps loop
function tick() {
  for (const c of cursors.values()) {
    c.x += (c.targetX - c.x) * 0.25; c.y += (c.targetY - c.y) * 0.25; // (suggested) easing factor
    c.el.style.transform = `translate(${c.x}px, ${c.y}px)`;
  }
  requestAnimationFrame(tick);
}
```

- [ ] Remote cursors are interpolated, not set directly
- [ ] User color derived from ID hash
- [ ] Avatar stack shows 3 + overflow count
- [ ] Grabbed objects lock and show the owner's color
- [ ] Clicking an avatar follows that user's viewport

_Source: reel [1562882515556734](https://www.facebook.com/reel/1562882515556734)_
