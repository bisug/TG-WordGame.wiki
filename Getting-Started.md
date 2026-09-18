# ◈ Getting Started

This guide will help you set up your own instance of WordSeek. Whether you want to run it locally for development or host it for a community, follow these steps.

---

### ◈ Prerequisites
Before you begin, ensure you have the following installed and ready:
▪ **Bun.js**: The required runtime. The repo pins its version in `.bun-version` (currently 1.4.0). [Install Bun](https://bun.sh/).  
▪ **PostgreSQL**: A running instance of Postgres database.  
▪ **Valkey or Redis**: A running instance for caching and queues (the code uses the Redis protocol; either works).  
▪ **Telegram Bot Token**: Create a bot via [@BotFather](https://t.me/BotFather).  

---

### ◈ Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/bisug/TG-WordGame
   cd TG-WordGame
   ```

2. **Install Dependencies**
   ```bash
   bun install
   ```

3. **Configure Environment Variables**
   Copy the example environment file and fill in your details:
   ```bash
   cp .env.example .env
   ```
   ▸ **Key Variables to Set**:
   - `BOT_TOKEN`: Your bot token from BotFather.
   - `DATABASE_URL`: Your Postgres connection string.
   - `REDIS_URI`: Your Valkey/Redis connection string.
   - `ADMIN_USERS`: Your Telegram User ID (get it from [@userinfobot](https://t.me/userinfobot)).
   - `DAILY_WORDLE_SECRET`: Any long random string. Set a unique value so the daily word rotation can't be precomputed from the public word list.

The full variable reference (including optional ones like `TIME_ZONE`,
`WEB_SERVICE`, and `NODE_ENV` ∈ `development|test|production`) lives in the
[README](https://github.com/bisug/TG-WordGame#configuration).

4. **Initialize the Database**
   Run the migrations to create the necessary tables:
   ```bash
   bun run db:migrate
   ```

5. **Start the Bot**
   ```bash
   bun run start
   ```
   For development with auto-reload:
   ```bash
   bun run dev
   ```

---

### ◈ Basic Configuration
Once the bot is running, you should:
1. Start a chat with the bot and send `/start`.
2. Add the bot to a group and promote it to Admin (required for reading messages and managing topics).
3. Set up your game topics if using a Forum group with `/setgametopic`.

---
*Next: For production hosting options, check the [[Deployment Guide]].*
