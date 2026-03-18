# 🧙 BinanceWizard
> Built with OpenClaw + Binance Skills Hub | Binance AI Hackathon 2026

An elite AI crypto assistant directly integrated with the official Binance Skills Hub, providing real-time trading intelligence, security audits, and portfolio management via Telegram.

---

## ⚡ Powered by Binance Skills Hub

BinanceWizard uses the 14 official skills from the [Binance Skills Hub](https://github.com/binance/binance-skills-hub), giving it direct access to Binance's trading infrastructure and Web3 data.

---

## ✨ Features

| Feature | Skill Used |
|---|---|
| 💰 Real-time portfolio & balance | `assets` |
| 🔥 Trending tokens & smart money inflow | `crypto-market-rank` |
| 📈 Smart money buy/sell signals | `trading-signal` |
| 🛡️ Token security audit & honeypot detection | `query-token-audit` |
| 📊 Token price, volume & market data | `query-token-info` |
| 🐸 Real-time meme token tracker | `meme-rush` |
| 🔍 On-chain wallet analysis | `query-address-info` |
| 🔄 Asset conversion | `convert` |
| 📱 Binance Square posting | `square-post` |

---

## 🛠️ Tech Stack

- **OpenClaw** — AI Agent framework
- **Claude AI** (Anthropic) — Intelligence layer
- **Binance Skills Hub** — 14 official Binance skills
- **Telegram Bot API** — Chat interface
- **BNB Chain / Solana** — On-chain data

---

## 🚀 Setup

See [SETUP.md](SETUP.md) for full installation instructions.

---

## 🔒 Security

- Read-only Binance API (no withdrawal permissions)
- API keys stored locally in OpenClaw workspace
- Never exposed to external servers
