# 📬 LINE Scheduled Message Bot

A simple LINE bot that sends scheduled messages to everyone who adds it as a friend. Built with Node.js and deployed for free. You can use it for anything — reminders, daily quotes, good morning messages, whatever you like.

---

## What You'll Need

- A LINE account (on your phone)
- A [GitHub](https://github.com) account
- A [Render](https://render.com) account (free)
- An [UptimeRobot](https://uptimerobot.com) account (free)
- [Node.js](https://nodejs.org) installed on your computer
- [VS Code](https://code.visualstudio.com) (recommended)

---

## Step 1: Create a LINE Official Account

1. Go to [manager.line.biz](https://manager.line.biz)
2. Log in with your LINE account
3. Click **"Create Account"** and fill in the details (name, category, etc.)

---

## Step 2: Enable Messaging API

1. Inside LINE OA Manager, go to **Settings** → **Messaging API** → **Enable**
2. Select or create a **Provider** (just use your name)
3. Go to **Settings** → **Response settings** and set:
   - **Response mode** → `Bot`
   - **Greeting message** → `Off`
   - **Auto-response** → `Off`
   - **Webhooks** → `On`

---

## Step 3: Get Your Credentials

1. Go to [developers.line.biz](https://developers.line.biz) and log in
2. Open your channel
3. **Basic settings tab** → copy your **Channel Secret**
4. **Messaging API tab** → click **"Issue"** → copy your **Channel Access Token**

---

## Step 4: Set Up the Project

Open VS Code, press **Ctrl+`** to open the terminal, and run:

```bash
mkdir line-scheduled-bot
cd line-scheduled-bot
npm init -y
npm install @line/bot-sdk express node-cron dotenv
```

Create a `.gitignore` file:
```
.env
node_modules
```

Create a `.env` file with your credentials:
```
LINE_CHANNEL_ACCESS_TOKEN=paste_your_token_here
LINE_CHANNEL_SECRET=paste_your_secret_here
PORT=3000
```

---

## Step 5: Create `index.js`

This is the main bot file. **You only need to edit the top section.**

```javascript
require('dotenv').config();
const express = require('express');
const line = require('@line/bot-sdk');
const cron = require('node-cron');

const config = {
  channelAccessToken: process.env.LINE_CHANNEL_ACCESS_TOKEN,
  channelSecret: process.env.LINE_CHANNEL_SECRET,
};

const client = new line.messagingApi.MessagingApiClient({
  channelAccessToken: config.channelAccessToken,
});

const app = express();

// ============================================================
// CUSTOMIZE: Sent when someone adds the bot as a friend
// ============================================================
const WELCOME_MESSAGE = 'Hi! Thanks for adding me 👋';

// ============================================================
// CUSTOMIZE: Sent when someone texts the bot
// ============================================================
const REPLY_MESSAGE = 'I am just a bot 🤖 I cannot reply to messages!';

// ============================================================
// CUSTOMIZE: Messages to send on schedule (picked randomly)
// ============================================================
const MESSAGES = [
  'Your first scheduled message here!',
  'Your second scheduled message here!',
  'Your third scheduled message here!',
];

// ============================================================
// CUSTOMIZE: When to send messages and which timezone
// Format: '0 hour1,hour2,hour3 * * *'
// Example below sends at 9am, 12pm, and 6pm
// Timezone list: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
// ============================================================
const SCHEDULE = '0 9,12,18 * * *';
const TIMEZONE = 'Asia/Bangkok';

// ============================================================
// --- Do not edit below unless you know what you're doing ---
// ============================================================

app.post('/webhook', line.middleware(config), async (req, res) => {
  const events = req.body.events;
  for (const event of events) {
    if (event.type === 'follow') {
      await client.pushMessage({
        to: event.source.userId,
        messages: [{ type: 'text', text: WELCOME_MESSAGE }]
      });
    }
    if (event.type === 'message' && event.message.type === 'text') {
      await client.replyMessage({
        replyToken: event.replyToken,
        messages: [{ type: 'text', text: REPLY_MESSAGE }]
      });
    }
  }
  res.status(200).json({ status: 'ok' });
});

cron.schedule(SCHEDULE, async () => {
  const message = MESSAGES[Math.floor(Math.random() * MESSAGES.length)];
  try {
    await client.broadcast({
      messages: [{ type: 'text', text: message }]
    });
    console.log('Message sent:', message);
  } catch (err) {
    console.error('Failed to broadcast:', err.message);
  }
}, { timezone: TIMEZONE });

// Test endpoint - visit /test to trigger a message instantly
// Remove this route after you are done testing!
app.get('/test', async (req, res) => {
  const message = MESSAGES[Math.floor(Math.random() * MESSAGES.length)];
  try {
    await client.broadcast({
      messages: [{ type: 'text', text: message }]
    });
    res.status(200).send('Message sent: ' + message);
  } catch (err) {
    res.status(500).send('Failed: ' + err.message);
  }
});

app.get('/', (req, res) => res.status(200).send('Bot is running!'));

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Bot running on port ${PORT}`));
```

---

## Step 6: Deploy to Render

1. Push your code to a **private** GitHub repo via VS Code Source Control:
   - Click the Source Control icon → **Initialize Repository** → **Commit** → **Publish Branch**
   - Make sure `.env` is NOT uploaded (it's covered by `.gitignore`)
2. Go to [render.com](https://render.com) → **New** → **Web Service**
3. Connect your GitHub repo and fill in:
   - **Build Command:** `npm install`
   - **Start Command:** `node index.js`
4. Add **Environment Variables:**
   - `LINE_CHANNEL_ACCESS_TOKEN` → your token
   - `LINE_CHANNEL_SECRET` → your secret
5. Click **Deploy** — you'll get a URL like `https://your-bot.onrender.com`

---

## Step 7: Connect Webhook to LINE

1. Go to [developers.line.biz](https://developers.line.biz) → your channel → **Messaging API** tab
2. Scroll to **Webhook settings**
3. Enter your URL + `/webhook`:
   ```
   https://your-bot.onrender.com/webhook
   ```
4. Click **Update** then **Verify** — it should say **Success**

---

## Step 8: Keep the Server Alive

Render's free tier sleeps after 15 minutes of inactivity which causes the bot to miss scheduled messages. Fix with UptimeRobot:

1. Go to [uptimerobot.com](https://uptimerobot.com) and sign up
2. Click **"Add New Monitor"** and set:
   - **Monitor Type:** `HTTP(s)`
   - **URL:** `https://your-bot.onrender.com`
   - **Interval:** `5 minutes`
3. Click **Create Monitor**

---

## Step 9: Test It

1. Find your bot's **QR code** in the LINE Developers console under the Messaging API tab
2. Scan it to add the bot as a friend — you should get the welcome message
3. Visit `https://your-bot.onrender.com/test` to trigger a message instantly
4. Once confirmed working, **remove the `/test` route** from `index.js` and redeploy

---

## Customization Reference

| Variable | What it does |
|---|---|
| `WELCOME_MESSAGE` | Sent when someone adds the bot |
| `REPLY_MESSAGE` | Sent when someone texts the bot |
| `MESSAGES` | Pool of messages sent on schedule (picked randomly) |
| `SCHEDULE` | When to send — uses cron format |
| `TIMEZONE` | Timezone for the schedule |

### Cron Schedule Format
```
'0 9,12,18 * * *'
 │  └──────── hours to send (9am, 12pm, 6pm)
 └─────────── minute 0 (top of the hour)
```

### Free Tier Message Limit
LINE's free plan allows **200 push messages/month**. Plan your schedule accordingly — 5 messages/day adds up to ~150/month which is safely within the limit.

---

## Tech Stack

| Package | Purpose |
|---|---|
| `@line/bot-sdk` | LINE Messaging API client |
| `express` | Web server to receive webhook events |
| `node-cron` | Scheduler for timed messages |
| `dotenv` | Loads credentials from `.env` file |
