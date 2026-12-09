# 2026-12-08 — Fix: transcription failing (Gemini 2.5 Flash retired)

## Goal
Every upload in the live app showed an error toast right after sending a recording. At first this looked like OpenRouter credit, but the account still had credit. Find the cause and fix it.

## Done
- **Found the cause.** OpenRouter removed `google/gemini-2.5-flash`. Every call now returns:
  `404 — google/gemini-2.5-flash is no longer available on OpenRouter: no provider serves this model anymore.`
  Credit and the API key were both fine. Checked through OpenRouter's free `/api/v1/key` endpoint.
- **Tested replacements** with a short English clip read by macOS `say -v Anna` (a German voice, so it has a German accent), sent as m4a through `input_audio`:
  | Model | Result |
  |---|---|
  | `google/gemini-3.5-flash` | Exact transcript ✅ |
  | `google/gemini-3.5-flash-lite` | "We would like…" instead of "I would like…" ❌ |
  | `google/gemini-3.8-flash` | Returned `content: null` (probably spent its output on reasoning) ❌ |
- **`lib/openrouter.ts`**: `TRANSCRIBE_MODEL` changed to `google/gemini-3.5-flash`. Committed `0e118c0`, pushed to `main`, and Vercel deployed it to production automatically.
- **Checked the live app end to end**: unlocked, sent the test clip to `/api/transcribe` (200, correct cleaned text), then deleted the test entry.
- **Docs**: `README.md` and `plan/implementation-plan.md` now name the new model.

## Decisions
**`gemini-3.5-flash` over the cheaper `-lite`.** Accuracy with a German accent is the main goal of the app. Lite already got a word wrong on a clean, synthetic clip.

**The cost increase is fine.** Audio input costs about $3 per million tokens, compared with about $1 per million on 2.5 Flash. That works out to roughly half a cent per minute of audio. For personal use that's tiny.

**Left the Haiku cleanup model alone.** `anthropic/claude-haiku-4.5` still exists on OpenRouter and works. `claude-haiku-5.5` is also available if we want to try it later.

## Blockers / Open issues
- **Errors don't reach the Vercel logs.** `/api/transcribe` catches the error and returns it as JSON, but never calls `console.error`. Vercel runtime logs were empty, and Hobby only keeps logs for 1 hour. The real error only appeared when we called OpenRouter directly.
- **OpenRouter retires models without warning.** This will happen again. Nothing in the app checks that the models still exist.
- **The test clip was synthetic.** A TTS voice with a German accent isn't real speech. The user confirmed on iPhone that the app works again, but there's still no proper comparison against Ottex.

## Next steps
1. Add `console.error` in the catch blocks of `/api/transcribe` and `PATCH /api/transcriptions/[id]`, so failures show in the Vercel logs.
2. Optional: make `/api/health` check that both model IDs are still listed at `https://openrouter.ai/api/v1/models` (that endpoint is free and needs no key).
3. German-accent quality check against the Ottex baseline, using real speech (carried over).
4. Chrome webm support on `gemini-3.6-flash` (carried over).
5. Rate limiting to protect against runaway cost (carried over).
6. Review `plan/v2-multi-user.md`, then commit or discard it (carried over).

## Follow-up: cost and reasoning effort
- Measured cost of a typical 2.5-minute note (scaled from a 108-second clip): ~3.5¢ on `gemini-3.5-flash` with default reasoning, plus Haiku cleanup. The old 2.5 Flash cost about 1¢ (estimated from Google's old price list, since the model is gone).
- About two-thirds of the 3.5 cost is reasoning tokens. OpenRouter refuses to turn reasoning off for this model ("Reasoning is mandatory").
- Tested each reasoning effort once: `minimal` ~1.8¢ but more accent errors; `low` ~2.8¢ and the most accurate of the three; the default ~3.5¢.
- **Decision:** `reasoning: { effort: 'low' }` on the transcription call. Commit `b9234d8`, deployed to production.

## Follow-up: comparing other OpenRouter audio models
Test setup: two English clips of about 108 seconds each, read by macOS German voices (Anna, Eddy). They were sent as m4a, the format the iPhone records, with the same prompt the app uses. Accuracy is word error rate (WER) against the source text. The clean re-run was sequential, with 4 runs per model.

| Model | Avg WER | Cost per 108 s | Speed | Notes |
|---|---|---|---|---|
| `gemini-3.6-flash` (reasoning low) | 0.7% | $0.0036 | 2.9 s | Best accuracy, 1/3 the cost of 3.5 |
| `gemini-3.5-flash` (reasoning low, live) | 1.1% | $0.0109 | 2.3 s | |
| `gemini-3.6-flash` (default reasoning) | 1.1% | $0.0069 | 5.7 s | |
| `gemini-3.7-flash` / `3.8-flash` | ~1.7% | $0.0032 | ~4 s | Half the runs failed with 403 "Gemini blocked the request: SAFETY" on harmless audio. Unusable |
| `qwen3.8-omni-flash` | 12.4% | $0.0006 | 17 s | Sometimes writes the accent phonetically ("ze nu verzion") |
| `gemini-3.x-flash-lite`, `2.5-flash-lite` | 2–7% | ~$0.0015 | ~3 s | Too many misheard words |
| `gpt-audio-mini`, `voxtral-small`, `muse-ember` | — | — | — | Reject m4a. Would need server-side audio conversion |
| `mimo-v2.6-flash` | 21–32% | — | — | Adds scene descriptions, writes "ze" |

Caveat: these are synthetic voices, not real speech with an accent.

Side finding: sending 8 requests in parallel triggered `402 would exceed your available credits given your current in-flight requests`. OpenRouter holds back the maximum possible cost of every in-flight request. Single-user use is not affected.

**Decision:** switched to `google/gemini-3.6-flash` with reasoning low. Commit `158d096`, deployed to production. The user confirmed earlier that 3.5 also handled German sentences well.

## Follow-up: login AutoFill
- iPhone AutoFill mixed up passwords between several `*.vercel.app` apps, because each login had only a password field. Added a pre-filled username field ("voicetext").
- Sessions were only 24 hours. They are now 90 days and renew on each app open. Commit `a31c202`, deployed and checked live (cookie `Max-Age=7776000`, renewed on `GET /api/transcriptions`).
- Added a global rule to the user-level Claude instructions: Vercel apps always get username + password logins, and older apps get updated whenever they are next touched.

## Wrap-up (2026-12-09)
- **README** now has a short "Model choice" section that explains the switch and why 3.6 Flash won (`62ec10e`).
- **Docs committed**: README, implementation plan, and both session summaries (`e69206d`).
- **Deployment**: `main` is on `62ec10e`. Production is https://voicetotext-navy.vercel.app and redeploys automatically on push. No Vercel environment variables were added or changed this session.
- **Final setup**: `google/gemini-3.6-flash` with reasoning low, then `anthropic/claude-haiku-4.5` for cleanup. About 0.8¢ per 2.5-minute note. The user confirmed it works well in German and English.
- **Next steps** are unchanged from the list above, with item 4 now meaning 3.6 Flash.
