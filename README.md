# Todoist Jotter

Open the app and it starts recording. Tap when you're done. Your note is transcribed, split into
one or more tasks, each task gets a priority, a due date (if you mentioned timing) and the best-matching
Todoist project, and the tasks are created. An Undo button removes the batch if it got something wrong.
You can also type a note instead of speaking.

It's a small web app (installable to your phone's home screen) with a tiny Node server that holds your keys.
No dependencies to install.

## 1. Get your keys (you fill these in yourself, never paste them in chat)

| Variable | Where to get it |
|---|---|
| `TODOIST_API_TOKEN` | Todoist > Settings > Integrations > Developer > API token |
| `LLM_API_KEY` | Free Groq key: https://console.groq.com/keys (covers transcription and the AI step) |
| `APP_PASSCODE` | Make one up. The app asks for it once per device. |

## 2. Run it locally (to try it on your computer)

```bash
cp .env.example .env     # then edit .env and fill in the three values above
node server.js           # needs Node 18+
```

Open http://localhost:3000. Browsers allow the microphone on localhost; on a phone you need HTTPS, so deploy it.

## 3. Deploy to Vercel (so it works on your phone)

1. On vercel.com: **Add New > Project**, import `todoist-input` from GitHub.
2. Leave Framework Preset as **Other** and the build settings as they are (`vercel.json` handles them).
3. Under **Environment Variables**, add `TODOIST_API_TOKEN`, `LLM_API_KEY` and `APP_PASSCODE`
   (plus any other values from `.env.example` you changed). Click **Deploy**.
4. Open the `https://….vercel.app` URL on your phone, enter the passcode, then
   **Add to Home Screen** (Safari share menu on iPhone, ⋮ menu in Chrome on Android).

After that, every push to `main` redeploys automatically. If you change an environment variable, redeploy
from the Vercel dashboard (Deployments > ⋯ > Redeploy) for it to take effect.

How it maps onto Vercel: `public/` is served as static files and `api/*.js` become serverless functions
that reuse the code in `server.js`. Vercel caps uploads at 4.5 MB, so the app records at a low bitrate,
which allows roughly 15 minutes per note.

Any other Node host works too (Render, Railway, Fly.io): start command `node server.js`.

### Launching it fast on Android (Pixel)

- Install it from Chrome's ⋮ menu > **Install app** (not just "Add to Home screen"), so it becomes a real app.
- **Voice:** "Hey Google, open Jotter".
- **Volume button:** a button-remapping app such as Button Mapper can map a long-press of volume down to "Open app > Jotter".
- **Long-press the icon** for "Record" and "Type" shortcuts, which can be dragged onto the home screen.
- Opening it, or switching back to it, always starts a fresh recording.

## Message it on Telegram (free, works with Android Auto)

A Telegram bot is a free way to send the jotter notes by message. Each message becomes Todoist tasks and the bot
replies with what it added. In the car, Android Auto reads the bot's replies aloud and lets you answer by voice, and
you can try **"Hey Google, send a Telegram message to Jotter"**. Whether Assistant finds a bot by name varies by
phone, so test it parked; replying to the bot's last message by voice works either way.

1. **Create the bot.** In Telegram, message **@BotFather**, send `/newbot`, name it `Jotter`, and pick a username
   ending in `bot`. BotFather gives you a bot token. Keep it private; you only use it in step 3.
2. **Add environment variables in Vercel**, then redeploy:
   - `TELEGRAM_WEBHOOK_SECRET`: a long random string you make up (letters, digits, `_` and `-`).
   - `JOTTER_TIMEZONE`: your timezone, e.g. `Asia/Kolkata`.
3. **Connect the bot to the jotter.** Open this URL in your browser, with your values filled in:
   `https://api.telegram.org/bot<BOT_TOKEN>/setWebhook?url=https://<your-app>.vercel.app/api/telegram&secret_token=<TELEGRAM_WEBHOOK_SECRET>&allowed_updates=["message"]`
   It should say `"Webhook was set"`.
4. **Lock it to you.** Message your bot anything. Because no one is allowed yet, it replies with your Telegram user id
   and adds nothing. Put that number in `TELEGRAM_ALLOWED_USERS` in Vercel and redeploy. From then on it only
   accepts your messages and ignores everyone else silently.
5. Send it "call the dentist friday". It replies `Added: Call the dentist (Home, Fri)`.

Security: `/api/telegram` checks the secret Telegram sends with every request, plus your user id.

## Text it a task by SMS (paid, via Twilio)

Give the jotter its own phone number. Every text you send it becomes Todoist tasks, and it texts back what
it added. In the car with Android Auto, just say **"Hey Google, text Jotter buy milk tomorrow"**.

You set this up yourself in Twilio and Vercel. Never paste the auth token in chat.

1. **Get a number.** Sign up at twilio.com, then **Phone Numbers > Manage > Buy a number** and pick one with
   SMS. A US local number is about $1.15/month plus about $0.008 per text in and out.
2. **US numbers: register for sending.** US carriers block texts *from* unregistered numbers, so the confirmation
   reply needs an A2P 10DLC registration. For personal use pick **Sole Proprietor** under
   **Messaging > Regulatory Compliance** (a one-time fee and a few days' review). Until it's approved, tasks still get
   added from your texts; you just won't get the reply. You can set `SMS_REPLY=false` to skip replies entirely.
3. **Point the number at the jotter.** On the number's page, under **Messaging Configuration > A message comes in**,
   choose **Webhook**, enter `https://<your-app>.vercel.app/api/sms`, method **HTTP POST**, and save.
4. **Add environment variables in Vercel** (Settings > Environment Variables), then redeploy:
   - `TWILIO_AUTH_TOKEN`: Twilio Console > Account Info > Auth Token.
   - `SMS_ALLOWED_FROM`: your mobile number in `+countrycode` format, e.g. `+15551234567`. Texts from any other
     number are ignored with no reply.
   - `JOTTER_TIMEZONE`: your timezone, e.g. `America/New_York`, so "tomorrow 5pm" means your tomorrow.
5. **Save the number as a contact named "Jotter"** on your phone, so Google Assistant can find it by name.
6. Text it "call the dentist friday". You should get back something like
   `Added: Call the dentist (Home, Fri)`.

Security: `/api/sms` doesn't use the app passcode (Twilio can't send it). Instead it checks Twilio's signature
on every request using your auth token, and only accepts texts from `SMS_ALLOWED_FROM`. If you use a custom domain
and see 403 errors in Twilio's logs, set `TWILIO_WEBHOOK_URL` to the exact URL you entered in Twilio.
Twilio waits 15 seconds for a reply; the AI step usually takes a few, and the task is still created if it runs over.

## 4. Switching the AI model

The AI step talks to any OpenAI-compatible API, so switching is just three env vars:

```
LLM_BASE_URL=https://open.bigmodel.cn/api/paas/v4   # Zhipu GLM
LLM_MODEL=glm-4.5-flash
LLM_API_KEY=<your Zhipu key>
```

See `.env.example` for Kimi (Moonshot), OpenRouter free models and local Ollama. Model names change
often, so check the provider's model list. GLM and Kimi don't offer speech-to-text, so when you switch,
uncomment the `STT_` lines and keep transcription on your Groq key.
If a provider rejects JSON mode, set `LLM_JSON_MODE=false`.

## How it decides

- **Projects**: fetched live from Todoist (cached 5 min), sub-projects shown as `Parent / Child`.
  Built-in rules: chores, errands and bills go to your home project; anything tech goes to Work.
  Change them with the `PROJECT_RULES` environment variable (plain English). If nothing fits, the task goes to your Inbox.
- **Priority**: none by default. p1/p2/p3 only when the note explicitly says how urgent or important it is.
- **Due date**: a natural phrase like "tomorrow 5pm" or "every friday", parsed by Todoist in your timezone.
  If Todoist can't parse it, the task is still created with the phrase in its description.

The prompt lives in `buildPrompt()` in `server.js` if you want to tune it.

## Test

`node test.js` runs the full flow against mocked Todoist and AI services.
