# Feedback, notifications, permissions and autosave

Related: `empty-error-success.md` (error surfaces), `destructive-actions.md` (undo toast).

## Notification surfaces by severity

Problem: the wrong surface gets zero attention; three stacked modals make users bail.

1. Same content, four volumes; severity picks the surface:
   - **Toast** (corner) → low, transient: "New message: Sarah Chen sent you a file."
   - **Banner** (full top) → system-wide state: "Server v2.4 degraded. Latency above 2s. Investigating."
   - **Modal** (blocks everything) → requires a decision: "Card declined. Card ending 4242. Use another?"
   - **Badge** (sits quietly) → pending count: "3 unread comments".
2. Lifecycle is part of the contract:
   - Toast auto-dismisses after 4 s; add Undo for destructive actions.
   - Banner stays until the user clicks ×.
   - Modal demands a choice before anything else moves.
   - Badge waits until cleared.
3. Stacking: multiple toasts stack with breathing room; never stack modals (3 modals = train wreck).
4. Mix surfaces by severity, never by habit.

```ts
type Severity = "info" | "system" | "blocking" | "count";
const surface: Record<Severity, "toast" | "banner" | "modal" | "badge"> =
  { info: "toast", system: "banner", blocking: "modal", count: "badge" };
```

- [ ] Each notification mapped to a severity → surface
- [ ] Toasts 4 s; destructive ones include Undo
- [ ] Banners dismissable only by user; never more than one modal at a time

_Source: reels [2282515145835327](https://www.facebook.com/reel/2282515145835327), [1011539707965282](https://www.facebook.com/reel/1011539707965282)_

## Permission prompts

Problem: asking for notifications on first launch gets "Don't Allow", and on iOS a system-dialog "no" means the app can never ask again (Android 11+: two denials = no more prompts).

1. **Timing**: ask right after the action that needs it (after "Save reminder", not on the welcome screen).
2. **Pre-permission card first**: show your own card before the system dialog; a "Not now" there costs nothing and keeps the system prompt available.
3. **Say the gain**: "Get a reminder at 8 pm. Drink water, every evening." beats "We'd like to send you notifications. Stay up to date."
4. **No dead end when denied**: keep the feature toggle visible but disabled with "Notifications are off. You won't get reminders." and an "Open Settings ›" link (1 tap to the OS settings).
5. **One request at a time, just in time**: never 3 prompts at launch. Camera permission waits until the user taps Scan, with the reason ("To scan your medication box").

- [ ] No permission prompt on first launch
- [ ] Custom soft-ask card precedes each system dialog
- [ ] Copy names the concrete benefit
- [ ] Denied state links to Settings
- [ ] Each permission requested alone, at point of use

_Source: reel [1106572468837831](https://www.facebook.com/reel/1106572468837831)_

## Autosave is a system

Problem: a "Saved" pill that lies (Wi-Fi died, 3 edits never left the tab) destroys trust.

1. **Debounce**: don't save per keystroke. Start a timer when typing pauses, reset on each key; after 800 ms of silence do one write (6 keystrokes → 1 write).
2. **Status pill is a state machine**: Typing → Saving → Saved, plus Offline and Error ("Couldn't save"). Never show Saved before the write is confirmed. Show "Last sync 12:04 · up to date".
3. **Offline queue**: store edits locally and show the pending count ("3 changes pending"). On reconnect, replay them oldest first ("Synced 2/4").
4. **Conflicts**: two tabs, one document. Last-write-wins silently erases someone's hour. Merge changes or warn; never overwrite in silence.
5. **Navigation guard**: if unsaved changes exist on close, block with the browser's leave dialog. One ugly dialog beats an afternoon retyped.

```ts
const save = debounce((doc) => api.patch(`/docs/${id}`, doc), 800);
window.addEventListener("beforeunload", (e) => { if (pending.length) e.preventDefault(); });
type SaveState = "typing" | "saving" | "saved" | "offline" | "error";
```

- [ ] 800 ms debounce, single write
- [ ] Pill reflects true state incl. offline and error
- [ ] Offline edits queued and drained oldest-first
- [ ] Concurrent edits merged or warned
- [ ] `beforeunload` guard while unsaved

_Source: reel [1846879053403558](https://www.facebook.com/reel/1846879053403558)_
