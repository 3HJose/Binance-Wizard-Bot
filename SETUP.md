# 🧙 BinanceWizard — Setup Guide

> An OpenClaw AI agent powered by the official Binance Skills Hub

---

## 📋 Prerequisites

- Windows, macOS, or Linux
- Node.js v22 or higher → [nodejs.org](https://nodejs.org)
- A Telegram account
- A Binance account with API access

---

## 🔑 Required API Keys

| Service | Purpose | Link |
|---|---|---|
| Anthropic (Claude) | AI brain | [console.anthropic.com](https://console.anthropic.com) |
| Binance API | Skills Hub integration | [binance.com/api-management](https://www.binance.com/en/my/settings/api-management) |
| Telegram Bot | Chat interface | [@BotFather](https://t.me/BotFather) |

> ⚠️ For Binance API: Enable **Reading** only. Never enable Withdrawals.

---

## ⚙️ Installation

### Step 1 — Install OpenClaw

**macOS / Linux:**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows (PowerShell as Admin):**
```powershell
iwr -useb https://openclaw.ai/install.ps1 -OutFile install.ps1; powershell -ExecutionPolicy Bypass -File install.ps1
```

### Step 2 — Run Onboarding
```bash
openclaw onboard
```

During onboarding:
- ✅ Select **QuickStart** mode
- ✅ Select **Anthropic** as model provider
- ✅ Paste your **Anthropic API key**
- ✅ Select **claude-sonnet-4-6** as default model
- ✅ Select **Telegram (Bot API)** as channel
- ✅ Paste your **Telegram Bot Token**
- ✅ Enable **session-memory** hook

### Step 3 — Install Binance Skills Hub

Ask the agent directly in chat:
```
Help me install the skills below
https://github.com/binance/binance-skills-hub
```

Or install all skills at once when prompted:
```
Install all
```

### Step 4 — Configure Binance API Keys

Send this to your bot:
```
Configure my Binance API keys:
API Key: YOUR_BINANCE_API_KEY
Secret Key: YOUR_BINANCE_SECRET_KEY
```

### Step 5 — Configure the Agent

Copy `AGENTS.md` and `IDENTITY.md` to your OpenClaw workspace:
```
~/.openclaw/workspace/AGENTS.md
~/.openclaw/workspace/IDENTITY.md
```

### Step 6 — Launch the Gateway

```bash
openclaw gateway start
```

### Step 7 — Approve Telegram Pairing

Send `/start` to your bot on Telegram, then approve:
```bash
openclaw pairing approve telegram YOUR_PAIRING_CODE
```

---

## ✅ You're Live!

Send `/start` to your bot. You should see:

```
━━━━━━━━━━━━━━━━━━━━━
🧙 BinanceWizard
Powered by Binance Skills Hub
━━━━━━━━━━━━━━━━━━━━━
```

---

## 🧙 Features

| Command | Feature |
|---|---|
| /balance | 💰 Real-time Binance portfolio |
| /trending | 🔥 Trending tokens now |
| /signals | 📈 Smart money trading signals |
| /audit | 🛡️ Token security audit |
| /market | 📊 Token market data |
| /meme | 🐸 Meme tokens tracker |
| /wallet | 🔍 On-chain wallet analysis |

---

## 🔒 Security Notes

- Never enable Withdrawals on your Binance API key
- Restrict API key to your IP address
- Keep your API keys private — they are stored locally
- Start with Testnet for testing trading features
