🌤️ Telegram Weather Bot
A Telegram bot that delivers weather forecasts on demand and via daily scheduled notifications, built with Python.
Features
`/weather <city>` — get instant current weather for any city worldwide
`/subscribe <city>` — opt in to a daily weather notification at a fixed time
`/unsubscribe` — stop daily notifications
Background scheduler (APScheduler) handles daily push notifications independently of user requests
Persistent subscriber storage (JSON-based, easy to swap for a real database)
Free weather data via Open-Meteo — no API key required
Tech Stack
`python-telegram-bot` — Telegram Bot API wrapper
`requests` — HTTP calls to weather & geocoding APIs
`APScheduler` — cron-style background job scheduling
Open-Meteo API — geocoding + current weather data
How It Works
User sends `/weather Warsaw` → bot geocodes the city name to coordinates → fetches current weather → formats and replies
User sends `/subscribe Warsaw` → city + coordinates saved to `subscribers.json`
A background scheduler runs daily at a configured time, loops through all subscribers, and pushes a weather update to each one
Setup
```bash
pip install -r requirements.txt
```
Edit `bot.py` and set your Telegram bot token (get one from @BotFather):
```python
TELEGRAM_TOKEN = "your_token_here"
```
Run:
```bash
python bot.py
```
Possible Extensions
Multi-language support
Per-user customizable notification time
Weather alerts (storm warnings, extreme temperatures)
Switch JSON storage to SQLite/PostgreSQL for scale
---
Built as a demonstration of Telegram Bot API integration, third-party API consumption, and scheduled background tasks in Python.
