<p align="center">
  <b>🇬🇧 English</b> • <a href="README.ru.md">🇷🇺 Русский</a> • <a href="README.uk.md">🇺🇦 Українська</a>
</p>

# Discord Mriamys Bot 🚀

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![discord.py](https://img.shields.io/badge/discord.py-2.x-5865F2?logo=discord&logoColor=white)](https://github.com/Rapptz/discord.py)
[![Database](https://img.shields.io/badge/MariaDB%20%2F%20MySQL-aiomysql-003545?logo=mariadb&logoColor=white)](https://mariadb.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

A multifunctional Discord bot for the **Mriamys** server combining server economy, leveling, achievements, daily quests, thread-based mini-games, music playback, Twitch notifications, and server automation.

---

## ✨ Features

### 💰 Economy, Shop & Streaks
- **VibeCoins**: Internal server currency earned through text and voice channel activity.
- **Activity & Voice Streaks**: Daily activity streaks with streak-at-risk alerts and streak restoration (`cogs/economy.py`).
- **VibeCity Shop** (`cogs/shop.py`, interactive button panel):
  - 🏷️ **Temporary Nickname Change** ("Погоняло", 1 hour) — `1,000` coins.
  - 🎭 **Custom Nickname Prefix / Status** ("Фейковый статус") — `500` coins.
  - ⚡ **x2 XP Boost** (2 hours) — `2,500` coins.
  - 🔊 **Audio Memes in Voice** (1 hour) — `2,000` coins (`cogs/audio_memes.py`).

### 📊 Leveling, Profiles, Achievements & Quests
- **XP & Ranks** (`cogs/leveling.py`, `utils/images.py`): Rank progression with custom profile card images generated via `Easy-PIL`.
- **Interactive Leaderboards** (`/top`): Rankings by XP (Level), VibeCoins, Voice Activity, and Streaks.
- **96 Achievements / Trophies** (`cogs/achievements.py`, `utils/achievements_data.py`): Unlockable milestones across chat, voice, economy, and mini-games.
- **Daily Quests** (`cogs/quests.py`): Automatic progress tracking and coin/XP rewards.

### 🎮 Mini-Games in Dedicated Threads
All mini-games run inside separate Discord threads launched from the shop/game panels so main chat channels stay clean:
- **Casino** (`cogs/casino.py`): Slots, Coinflip, and Dice.
- **Blackjack** (`cogs/blackjack.py`): Solo mode against the dealer and PvP Duels with a rematch button.
- **Vibe Cases** (`cogs/cases.py`): 12 case tiers ranging from Wood (`100` coins) up to Ultimate (`1,000,000` coins).
- **PvP Duels** (`cogs/duels.py`): Coin-bet duels between server members.
- **Quiz** (`cogs/quiz.py`): Solo and PvP Duel modes supporting both the local Russian CSV database (`База КХСМ.csv`, enabled by default via `QUIZ_DATABASE_TYPE = 1`) and Open Trivia DB API with real-time translation (`deep-translator`).

### 🎵 Music Player
- Plays tracks and playlists from **YouTube**, **SoundCloud**, and **Spotify track links** (resolved via YouTube) using `yt-dlp` and `FFmpeg` (`cogs/music.py`).
- Queue management (`/play`, `/queue`, `/stop`) and interactive playback controls (**Play/Pause**, **Skip**, **Repeat**, **Stop**).

### ⚙️ Server Automation, Integrations & Logging
- **Welcome Cards** (`cogs/welcome.py`, `utils/images.py`): Auto-generated welcome banners for new members via `Easy-PIL`.
- **Dynamic Private Voice Channels** (`cogs/dynamic.py`): Automatically creates personal voice rooms when a user joins a trigger channel and deletes them when empty.
- **Self-Assignable Role Menus** (`cogs/roles.py`): Dropdown menus for Gaming roles, Programming skills, and Streamer role.
- **Twitch Live Alerts & Streamer Role** (`cogs/twitch.py`, `cogs/streamer_role.py`): Live stream announcements and automatic streamer role assignment/removal.
- **Telegram Voice Notifications** (`cogs/notifications.py`): Sends Telegram alerts to the administrator when members join or leave voice channels while the admin is not in that channel.
- **Logging & Daily Database Backups** (`cogs/logs.py`): Logs deleted/edited messages, voice channel joins/leaves/moves, and member departures; exports an automated daily MySQL-to-JSON backup to Telegram and the Discord log channel.
- **Discord Activity Cleanup** (`cogs/activity_cleanup.py`): Automatically removes finished Discord Activities messages from text channels.

---

## 🤖 Commands

Most user and admin commands support both slash (`/command`) and prefix (`!command`) invocation.

### User Commands
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/help` | `команды`, `помощь` | Show the bot help guide |
| `/profile [member]` | `ранг`, `rank` | Display your or another member's profile card (level, XP, coins, trophies) |
| `/stat [member]` | `стат`, `статистика`, `stats` | Show detailed text statistics |
| `/top` | `топ` | View server leaderboards |
| `/баланс` | `balance`, `монеты`, `coins` | Check your VibeCoins balance |
| `/play <query/url>` | — | Play a track or playlist (YouTube, SoundCloud, Spotify link) |
| `/queue` | — | Show the current music queue |
| `/stop` | — | Stop playback, clear the queue, and disconnect |

> 💡 **Note:** Shop items and mini-games (Casino, Cases, Duels, Blackjack, Quiz) are operated via interactive buttons in the dedicated shop and game channels.

### Admin Commands
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/adminhelp` | — | Show the administrator command panel |
| `!setup_shop` | — | Initialize the VibeCity Shop panel |
| `!clear_threads` | — | Delete all active game threads in the channel |
| `!казик` | `casino`, `казино`, `казинка` | Create the Casino control panel |
| `!bj_setup` | `блэкджек`, `bj` | Create the Blackjack control panel |
| `!setup_roles` | — | Create self-assignable role menus (Games, IT, Streamer) |
| `!setup_dynamic_voice` | `set_privates`, `приватки` | Create the dynamic private voice rooms category and trigger |
| `!streamer_check` / `!streamer_sync` | — | Check and synchronize automatic streamer roles |

---

## 🛠 Tech Stack

- **Python 3.11+**
- **discord.py 2.x** (`discord.py[voice]`, `PyNaCl`)
- **MariaDB / MySQL** (`aiomysql`, `PyMySQL`)
- **Easy-PIL** (profile & welcome card image generation)
- **yt-dlp**, **FFmpeg**, **spotipy**, **aiohttp**
- **deep-translator**
- **Docker & Docker Compose**, **GitHub Actions** (SSH CI/CD deployment)

---

## 🚀 Installation & Deployment

### 1. Create `.env`
Create a `.env` file in the project root:

```env
# Core (Required)
DISCORD_TOKEN=your_discord_bot_token
DB_HOST=mariadb
DB_USER=mriamys
DB_PASS=your_db_password
DB_NAME=mriamys_bot

# Telegram Notifications & DB Backups (Optional)
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_ADMIN_ID=your_telegram_chat_id
ADMIN_DISCORD_ID=your_discord_user_id

# Twitch Live Alerts & Streamer Role (Optional)
TWITCH_CLIENT_ID=your_twitch_client_id
TWITCH_CLIENT_SECRET=your_twitch_client_secret
TWITCH_CHANNEL=mriamys
TWITCH_ANNOUNCE_CHANNEL_ID=discord_channel_id
STREAMER_ROLE_ID=discord_role_id
STREAMER_ROLE_NAME=Streamer
```

### 2. Run with Docker Compose (Recommended)
`docker-compose.yml` uses an external Docker network named `bots-net`. Create it once if it does not exist yet:

```bash
docker network create bots-net
docker compose up -d --build
```

### 3. Run Locally (Without Docker)
Ensure **Python 3.11+**, **MariaDB/MySQL**, and **FFmpeg** are installed:

```bash
pip install -r requirements.txt
python main.py
```

### 4. CI/CD Deployment
`.github/workflows/deploy.yml` automatically pulls `master` and runs `docker compose up -d --build` on the target VPS via SSH (`SSH_HOST`, `SSH_USER`, `SSH_KEY` repository secrets).

---

## 📁 Project Structure

```text
Discord_mriamys/
├── .github/workflows/deploy.yml   # GitHub Actions SSH auto-deploy
├── assets/
│   ├── fonts/                     # Roboto fonts
│   └── img/                       # Card backgrounds and icons
├── cogs/                          # Bot feature modules (economy, games, music, automation)
├── utils/
│   ├── achievements_data.py       # Definitions for 96 achievements
│   ├── db.py                      # Async MariaDB/MySQL connection pool and queries
│   └── images.py                  # Easy-PIL profile & welcome card rendering
├── База КХСМ.csv                  # Local trivia question dataset
├── config.py                      # Environment & bot settings
├── main.py                        # Bot entry point & persistent view registration
├── requirements.txt               # Python dependencies
├── Dockerfile                     # Container build definition
├── docker-compose.yml             # Docker Compose service definition
├── LICENSE                        # Apache License 2.0
└── NOTICE                         # Author attribution & third-party asset notices
```

---

## 📄 License & Attribution

This project is licensed under the **[Apache License 2.0](LICENSE)** — see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) for details.

You are welcome to copy, modify, and use this project in your own servers or projects. If you do, please:
1. Keep the [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) files intact so attribution to **mriamys** is preserved.
2. Indicate any modifications you make.
3. If you host or publish a modified version on GitHub, please use **Fork** or keep a link back to the original repository: https://github.com/mriamys/Discord_mriamys.
