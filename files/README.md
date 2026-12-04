# Bizarre Bot

A personal algorithmic trading bot written in Python. Currently at **v7.1** and running in **paper trading mode** (no real money involved).

## Overview

Bizarre Bot scans a watchlist of stocks, evaluates market conditions, and sends alerts through Telegram. I built it as a hands-on project to learn algorithmic trading, risk handling, and reliable automation in Python.

> **Status:** Paper trading only. Not financial advice.

## Features

- Live market scan across a 97-stock watchlist
- Market regime detection with configurable thresholds
- Telegram integration for notifications
- Internet connectivity monitor
- Credentials kept in a `.env` file, never in the code
- Automated test suite (10 local tests, all passing)
- Paper trading mode for safe testing

## Tech Stack

- Python
- Telegram Bot API
- python-dotenv for configuration
- [Add: data library, e.g. pandas / yfinance / your broker or data source]

## Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/bizarre-bot.git
   cd bizarre-bot
   ```
2. Create a virtual environment and install dependencies
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   # source venv/bin/activate   # macOS / Linux
   pip install -r requirements.txt
   ```
3. Create your config file
   ```bash
   copy .env.example .env       # Windows
   # cp .env.example .env       # macOS / Linux
   ```
   Then open `.env` and add your own keys.
4. Run the tests
   ```bash
   python -m pytest
   ```
5. Start the bot
   ```bash
   python <your_main_file>.py
   ```

## Roadmap

- [x] Local test suite passing
- [x] Telegram integration
- [x] First live scan across 97 stocks
- [x] Security hardening (credentials moved to `.env`)
- [ ] Support and resistance level analysis
- [ ] Broker API integration
- [ ] Cloud deployment
- [ ] Live trading (only after extended paper trading)

## Disclaimer

This project is for learning and experimentation. It does not provide financial advice, and trading involves real risk of loss. Use it at your own risk.
