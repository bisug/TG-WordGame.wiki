# ◈ WordSeek Wiki

Welcome to the official WordSeek documentation. This wiki contains everything you need to play, manage, and deploy the WordSeek Telegram bot.

---

### ◈ Quick Navigation
▸ **[Gameplay Guide](Gameplay-Guide)** — Master the rules and mechanics.  
▸ **[Getting Started](Getting-Started)** — Installation and basic setup.  
▸ **[Commands Reference](Commands-Reference)** — Full list of player and admin commands.  
▸ **[Deployment Guide](Deployment-Guide)** — Hosting instructions for various platforms.  
▸ **[Admin & Moderation](Admin-&-Moderation)** — Ban, captcha, tracking, and topic tools.  
▸ **[Developer Guide](Developer-Guide)** — Architecture, tooling, and contributing.  
▸ **[FAQ & Troubleshooting](FAQ-&-Troubleshooting)** — Common issues and fixes.  

---

### ◈ Core Features
▪ **Multi-Length Modes**: Support for 4, 5, and 6-letter word challenges.  
▪ **Daily WordSeek**: Unique daily puzzles globally synced (Private Chat).  
▪ **Multiplayer Support**: High-performance group gameplay with real-time feedback.  
▪ **Leaderboards**: Competitive rankings for individuals, groups, and global players.  
▪ **Forum Integration**: Advanced tools for Telegram Forum groups and topics.  

---

### ◈ Technical Overview
WordSeek is engineered for reliability and performance:
- **Language**: TypeScript 7 (native preview compiler)
- **Runtime**: Bun (v1.4+), pinned via `.bun-version`
- **Bot Framework**: grammY (Bot API 10.3), with the runner, auto-retry plugins
- **Data Persistence**: PostgreSQL via Kysely (type-safe SQL) & Valkey/Redis (cache, rate limits, BullMQ queues)
- **Tooling**: Biome (lint/format), Zod (env & session validation)

---

### ◈ Support & Community
If you encounter issues or have suggestions:
- **Official Group**: [WordGuesser](https://t.me/wordguesser)
- **Updates Channel**: [WordSeek Updates](https://t.me/WordSeek)
- **Bug Reports**: Open an issue on [GitHub](https://github.com/bisug/TG-WordGame/issues)

---
*Maintained fork of [binamralamsal/WordSeek](https://github.com/binamralamsal/WordSeek), kept current by the WordSeek community.*
