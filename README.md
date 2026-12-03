# n8n Weather Telegram Bot

A self-hosted **n8n** automation that checks the live weather in **Leeds, UK** and sends a Telegram message telling me whether I need a coat.

This was my first n8n project, built to learn the basics of workflow automation: triggers, REST APIs, expressions, conditional logic and credentials.

![Workflow canvas](Screenshots/workflow.png)

---

## What it does

1. Runs every morning on a schedule (or manually for testing)
2. Fetches the current temperature and wind speed from the free [Open-Meteo API](https://open-meteo.com/)
3. Builds a readable weather message
4. Decides whether a coat is needed (temperature below **8°C**)
5. Sends the result to my phone through a Telegram bot

**Example message:**

> It is 6.3°C in Leeds with wind at 6.5 km/h — Wear a coat!

![Telegram message](Screenshots/telegram.jpeg)

---

## How it works

```
Schedule Trigger / Manual Trigger
        │
        ▼
HTTP Request  (GET Open-Meteo API)
        │
        ▼
Edit Fields   (build "Message")
        │
        ▼
If            (temperature_2m < 8 ?)
   ├── true  ──► Edit Fields1  (Advice: "Wear a coat!")  ──┐
   └── false ──► Edit Fields2  (Advice: "No coat needed") ─┤
                                                           ▼
                                              Telegram (Send a text message)
```

| Node | Purpose |
|------|---------|
| **Schedule Trigger** | Starts the workflow every day at 8:00 am |
| **Manual Trigger** | Lets me run it on demand while testing |
| **HTTP Request** | Calls the Open-Meteo API for Leeds (lat 53.80, lon -1.55) |
| **Edit Fields** | Creates the `Message` field using n8n expressions |
| **If** | Checks whether the temperature is below 8°C |
| **Edit Fields1 / 2** | Set the `Advice` text for each branch |
| **Telegram** | Sends `Message — Advice` to my Telegram chat |

### Key expressions

Weather message:
```
It is {{ $json.current.temperature_2m }}°C in Leeds with wind at {{ $json.current.wind_speed_10m }} km/h
```

If condition (reaches back to the HTTP Request node):
```
{{ $('HTTP Request').item.json.current.temperature_2m }}   is less than   8
```

Telegram text:
```
{{ $('Edit Fields').item.json.Message }} — {{ $json.Advice }}
```

---

## Tech used

- **n8n** (self-hosted, Community Edition)
- **Open-Meteo API** (free, no API key needed)
- **Telegram Bot API** (via @BotFather)
- n8n expressions, conditional branching and credentials

---

## Setup

### 1. Run n8n locally

With Node.js installed:
```bash
npx n8n
```

Or with Docker:
```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Then open **http://localhost:5678**.

### 2. Import the workflow

1. In n8n, create a new workflow
2. Click the **⋯** menu → **Import from File**
3. Select `weather-bot.json` from this repo

### 3. Create a Telegram bot

1. In Telegram, message **@BotFather** and send `/newbot`
2. Follow the prompts and copy the **bot token**
3. Open your new bot and press **Start** (a bot can't message you until you do)
4. Message **@userinfobot** to get your **chat ID**

### 4. Configure the Telegram node

1. Open the **Send a text message** node
2. Create a new Telegram credential and paste your bot token
3. Replace `YOUR_CHAT_ID` with your own chat ID

### 5. Change the location (optional)

Edit the latitude and longitude in the HTTP Request URL:
```
https://api.open-meteo.com/v1/forecast?latitude=53.80&longitude=-1.55&current=temperature_2m,wind_speed_10m
```

### 6. Activate

Save the workflow and switch it to **Active** so the Schedule Trigger runs.

> **Note:** The schedule only fires while n8n is running. To get a message every day, host n8n on an always-on machine (e.g. a home server).

---

## Things I learned (and debugged)

- **Picking the right field:** the API returns `temperature_2m` twice: once under `current_units` (the text `"°C"`) and once under `current` (the actual number). Using the wrong one caused a *"Wrong type: '°C' is a string but was expecting a number"* error in the If node.
- **Field names are case-sensitive:** `Advice` and `advice` are different fields.
- **Referencing earlier nodes:** when a node's input doesn't contain the data you need, `$('Node Name').item.json...` lets you reach back to an earlier node.
- **Telegram bots can't start conversations:** you have to press **Start** on your bot first.
