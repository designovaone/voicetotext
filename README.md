# VoiceText

As a non-native English speaker with a German accent, I've always struggled with voice-to-text recognition. Recently I tried a Mac/iPhone tool that used Gemini for transcription and Haiku for text cleanup through a BYOK key — it worked remarkably well. Over the 90 days I could use it on my iPhone, I paid pennies for near-perfect voice-to-text conversion.

What I especially liked was routing both models through a single API key via OpenRouter. When that tool's TestFlight window expired and I couldn't find a replacement that combined these models behind one provider, I decided to build my own.

Happy talking.

## How it works

```
Browser / iPhone PWA  (MediaRecorder)
    │  audio/webm (Opus) if the browser supports it, otherwise audio/mp4
    ▼
POST  /api/transcribe              new note
PATCH /api/transcriptions/[id]     "Continue": append to an existing note
    │  checks the session cookie (passphrase login, 90-day rolling session)
    │  audio → base64, no server-side conversion
    ▼
OpenRouter  (one API key)
    ├─ 1. google/gemini-3.6-flash, reasoning low   → raw transcript
    └─ 2. anthropic/claude-haiku-4.5                → cleaned-up text
    │
    ▼
Neon Postgres  (transcriptions table: insert, or append and bump segments)
    │
    ▼
Browser shows the note and copies it to the clipboard
```

No server-side audio conversion: Gemini accepts `webm`, `mp4`/`m4a`, `aac`, `wav` and `mp3` directly through OpenRouter's `input_audio` content type.

### Model choice (updated 2026-12-08)

In December 2026, OpenRouter retired `google/gemini-2.5-flash`. Every recording failed with a 404 until the app moved to a new model. I compared 13 audio models available on OpenRouter, using English clips read by German voices, sent as m4a. `google/gemini-3.6-flash` with low reasoning had the fewest errors (0.7% of words wrong, versus 1.1% for `gemini-3.5-flash`). At about 0.8¢ per 2.5-minute note, it costs about the same as the old 2.5 Flash. Newer Gemini 3.7/3.8 Flash randomly blocked harmless audio as "unsafe". The lite models misheard too many words, and the OpenAI, Mistral and Meta audio models can't read m4a without conversion.

## Features

- Record up to 10 minutes per segment, or use **Continue** to append another recording to an existing entry.
- Auto-copy transcribed text to clipboard on completion.
- Single-user passphrase login with a pre-filled username (so iPhone AutoFill keeps it apart from other apps), HMAC-signed cookie, 90-day rolling session.
- Installable as a PWA on iPhone Home Screen.

## Stack

- Next.js 16 (App Router) on Vercel
- Neon Postgres via `@neondatabase/serverless`
- OpenRouter (`google/gemini-3.6-flash` + `anthropic/claude-haiku-4.5`)
- Tailwind v4

## Local development

```bash
npm install
npm run dev
```

Requires `.env.local`:

```env
NEON_DATABASE_URL=postgresql://...
UNLOCK_PHRASE=your-passphrase
OPENROUTER_API_KEY=sk-or-v1-...
```

Apply the schema once:

```bash
psql "$NEON_DATABASE_URL" -f schema.sql
```

## iPhone / mobile testing

`getUserMedia` requires HTTPS in Safari (localhost is exempt). For testing over Wi-Fi, deploy to a Vercel preview — `vercel` CLI handles certs automatically.

## API

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/unlock` | `{phrase}` → sets `vt_session` cookie |
| `POST` | `/api/transcribe` | multipart (`audio`, `mimeType`) → new entry |
| `PATCH` | `/api/transcriptions/[id]` | multipart → append segment |
| `GET` | `/api/transcriptions` | list all, newest first |
| `DELETE` | `/api/transcriptions/[id]` | delete one |
| `DELETE` | `/api/transcriptions` | delete all |
| `GET` | `/api/health` | health check |

## Deploy

```bash
vercel            # preview
vercel --prod     # production
```

Env vars are set in the Vercel project dashboard (Development / Preview / Production).

## Cost

Verified via spike: ~$0.0003 per short dictation (transcribe + cleanup). A $5/month OpenRouter cap is ample headroom for personal use.

## License

MIT — see `LICENSE`.
