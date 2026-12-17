# Hey!

I build **memory tools for AI agents** and **real-time monitoring systems** in Python and Rust.

## [Temnora](https://github.com/nensinga/temnora)

What did an agent know when it made a decision? If a correction arrives two days late, I want to see both the original answer and the revised one, down to the messages behind each.

Temnora uses SQLite to track when a rule took effect and when the agent learned about it. A local language model can extract decisions from plain text. The evaluation shows where the model mistook a suggestion for an instruction.

[Try the interactive timeline](https://nensinga.github.io/temnora/) · [See the 24 test cases and results](https://github.com/nensinga/temnora/tree/main/evals)

##  What I'm running: Watchtower

A private 24/7 monitoring platform I designed and operate on my own Linux server.

[![Sources](https://img.shields.io/badge/250+_sources-watched_24/7-0A66C2?style=for-the-badge)](#)
[![Speed](https://img.shields.io/badge/10--30_s-publish_to_alert-2EA043?style=for-the-badge)](#)
[![Filters](https://img.shields.io/badge/AI-filtered_alerts-8250DF?style=for-the-badge)](#)

- **Discovery:** news sitemaps, RSS, YouTube channels, app store listings, GitHub accounts, web page diffs
- **Filtering:** fast code rules first, then narrow AI checks with structured answers
- **Delivery:** Telegram channels and desktop pop-ups, with an outbox that survives outages
- **Operations:** systemd services, SQLite, per-source backoff, latency tracking, deploys with backups

##  Open source tools

| Project | What it does |
|---|---|
| [**poison-guard**](https://github.com/nensinga/poison-guard) | Finds address poisoning on Solana: lookalike addresses that imitate the wallets you pay, with a check before every payment. Rust |
| [**solana-wallet-watch**](https://github.com/nensinga/solana-wallet-watch) | Telegram alerts seconds after a Solana wallet buys, sells, sends, receives or claims pump.fun fees, with catch-up after downtime |
| [**watchtower**](https://github.com/nensinga/watchtower) | News, web page and freelance job alerts from one config: keyword + AI filters, noise-free page diffs, one retrying outbox |

All three have tests that run on every push. The watchtower repo is the open-source part of the Watchtower system above.

## 🛠 Tools I work with

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bots-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

##  Work with me

I take on small, well-defined builds:

- 🔔 Alert bots for Telegram or Discord: news, websites, prices, listings, announcements
- 👀 Website and app change tracking
- 🪙 Crypto tools for traders and teams: wallet alerts and security, on-chain monitoring, exchange and DEX integrations
- 🤖 AI filtering and summaries of incoming content
- ⚙️ Automations and integrations on your own server

