# 2026-04-21 — Cancel-during-recording feature

## Goal
Add a way to abort an in-progress recording so the audio is never uploaded, converted, or transcribed. Previously the only option while recording was to tap stop, which would always send to `/api/transcribe`.

## Done
- **`components/RecordButton.tsx`**
  - New optional `onCancel?: () => void` prop.
  - `cancelledRef` ref guards the async `recorder.onstop` callback — when set, `onstop` clears chunks, tears down stream/timer, resets to idle, and returns *before* calling `onRecorded`. No network call.
  - `cancel()` function: flips the ref and calls `recorder.stop()` to let the normal stop lifecycle run (ensures MediaRecorder state transitions cleanly across Safari/Chrome).
  - `useEffect` listens for `Escape` key while `status === 'recording'`.
  - Layout restructured: big red button now lives inside `flex items-center gap-6`. A 48pt outlined X button is rendered to its left only while recording.
- **`components/MainShell.tsx`** — passes `onCancel={() => showToast('Recording discarded')}`.
- Committed `a928f67`, pushed to `origin/main`.

## Decisions

**Option B (horizontal X left of stop) over Option A (stacked "Cancel" text button above stop).**
Reason: on one-handed iPhone use the stacked placement puts the new target in the thumb's vertical travel path to the big stop button — measurable mis-tap risk. Horizontal placement puts it orthogonal to the approach axis, and the 24pt `gap-6` plus visually subordinate styling (48pt, outlined, neutral zinc) make the stop button unmistakably primary. Also keeps the footer compact on small iPhone screens.

**No confirmation dialog.** The feature exists to quickly drop a half-formed thought. A `confirm()` defeats the point. Mis-taps are recoverable by tapping record again. The "Recording discarded" toast provides enough feedback to notice an accidental cancel.

**Escape key binding (desktop).** Mac-mini usage is secondary but the user-cost is ~3 lines; keyboard-equipped iPad users benefit automatically; iPhone unaffected. Cheap win.

**Auto-stop at the 10-minute limit still transcribes (not cancels).** The interval timer's `stop()` path was left untouched — hitting the recording cap should save the work, not discard it. Only the explicit user action (X button or Escape) sets `cancelledRef`.

## Blockers / Open issues
- **Can't fully auto-verify from CLI.** `MediaRecorder` + mic permission need a real browser session. Dev server compiled clean and page returned 200, but the three scenarios (cancel skips upload; Escape triggers cancel; normal stop still transcribes) were user-verified on iPhone. User confirmed "works, great."
- **Mic permission race** not tested: if user taps X before `getUserMedia` resolves, nothing breaks (no recorder yet, status still transitioning), but the UX has no in-flight indicator. Low priority.
- **Untracked file** `plan/v2-multi-user.md` exists in the working tree — not part of this session, not yet reviewed.

## Next steps (carried over)
1. Production deploy (`vercel --prod`) + iPhone PWA install test.
2. German-accent quality check against Ottex baseline — still the primary success metric.
3. Chrome webm format support on Gemini via OpenRouter (only mp4/m4a verified so far).
4. Decide domain (`voicetext.coffeit.com`?).
5. Rate limiting for cost-blast protection.
6. Review `plan/v2-multi-user.md` and decide whether to commit or discard.
