# Charco Call Assistant

An AI voice assistant that answers Miller's phone calls — greeting the caller in polished English, understanding English and Hinglish speech, answering FAQs, taking a message and saving a summary — and that also takes spoken commands from Miller himself and can place outbound enquiry calls.

Live: https://call-assistant-umber.vercel.app

## The Problem

When Miller cannot answer his phone, callers get nothing — no greeting, no information and no way to leave a message that is actually recorded. At the same time, the things he wants to remember or get done often come to him when he is away from a keyboard, with no quick way to capture them.

## Why I Built It

I built Charco so a missed call still gets a helpful answer: the caller is greeted, their question is answered or their message is taken and saved, and Miller can also call the same number to dictate a command — turning the assistant number into a personal command line he can use by phone.

## How It Works

Charco is one Express app. When a call comes in, Twilio bridges the call and posts each step to the app's voice webhooks, and the app replies with TwiML using Polly voices (`hi-IN` / `en-IN`). The dialogue manager in `lib/dialogue.js` matches the caller's words against FAQ intents in plain JavaScript, captures their name, answers or takes a message, and saves a call summary (caller, time, purpose, message and transcript) in `data/calls.json`. Every call is capped at 60 seconds and normally wraps up in 20–30 seconds: greeting, name, purpose, one answer or message, then wrap-up, with a server-side wrap-up at the 45-second mark. When Miller himself calls, the number is recognised and the call switches to Command mode: he dictates one command in Hinglish, it is saved to `data/commands.json` with status `new`, and Charco speaks a confirmation. Commands can be listed with `GET /api/commands` and marked done with `POST /api/commands/:id/done`. Charco can also place an outbound enquiry call that speaks a given script and records the reply. A browser demo at `public/test-call.html` runs the same conversation flow entirely in the browser (Web Speech API) with an Answering mode / Command mode toggle, so the flow can be tried with a microphone or typed replies and no accounts.

## Technologies Used

- Node.js and Express (`server.js`)
- Twilio for telephony, with TwiML and Polly voices (`hi-IN` / `en-IN`)
- Plain JavaScript for the dialogue manager — no external AI or LLM key is needed
- Web Speech API for the browser test-call demo
- JSON files for storage (`data/calls.json` for call summaries, `data/commands.json` for commands)
- Vercel for hosting, with `api/index.js` as the serverless entry point

## Architecture

`server.js` is one Express app: static pages, Twilio voice webhooks under `/voice/*` and a JSON API under `/api/*`. Telephony is Twilio: it bridges the phone call and posts each step to the webhooks, and the app replies with TwiML. `lib/dialogue.js` is the plain-JS dialogue manager (FAQ intent matching and name capture), and `lib/store.js` handles the JSON-file storage. `public/test-call.html` is the browser demo of the same flow. Configuration lives in `config.js` and `.env` (`TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`, `PUBLIC_BASE_URL`). On Vercel the data files are ephemeral, so call summaries and commands do not persist permanently there; the project is intended to be backed by a real database if persistence matters.

## How to Run It

```bash
cd call-assistant
npm install
cp .env.example .env   # keys can stay empty for demo mode (on Windows Command Prompt, use: copy .env.example .env)
npm start               # http://localhost:3000
```

Then open http://localhost:3000/test-call.html and tap Start Call. To let Twilio reach a local server during testing, expose it with a tunnel, for example `ngrok http 3000`. To deploy on Vercel, import the repository, set `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER` and `PUBLIC_BASE_URL` in the project settings, then redeploy; without keys, all `/voice/*` webhooks still return valid TwiML and `POST /api/outbound-call` returns a clear `503 telephony_not_configured` response instead of crashing.

## Limitations

- Every call is capped at 60 seconds, so long conversations are not possible.
- The dialogue manager matches FAQs with plain JavaScript intent matching, not a language model, so it can only answer the questions it has been given.
- On Vercel, call summaries and commands are stored in JSON files that do not persist permanently.
- The browser demo needs Chrome or Edge for microphone input.

## What I'd Improve Next

- Back the call log and command inbox with a real database so they persist on Vercel.
- Add an LLM-based dialogue layer as an optional enhancement, keeping the plain-JS manager as the fallback.
- Add WhatsApp notifications for new call summaries and commands.
- Add more FAQ intents and a way to edit them without changing code.

## Engineering Decisions

- **Plain-JS intent matching over an LLM:** the dialogue manager needs no external AI key, so the assistant works with zero accounts and zero cost, and its answers are predictable.
- **A 60-second call cap over open-ended calls:** short calls keep the experience focused and the cost bounded, with a server-side wrap-up at 45 seconds so a call never overruns.
- **One Express app over separate services:** static pages, voice webhooks and the JSON API live in a single `server.js`, so the whole assistant deploys as one unit on Vercel.
- **JSON-file storage over a database for the first version:** call summaries and commands are simple records, so plain files are enough to get the product working — with the known trade-off that they are ephemeral on Vercel.
- **A browser demo of the same flow over phone-only testing:** `test-call.html` runs the conversation in the browser with the Web Speech API, so the flow can be tested today with no Twilio account.
