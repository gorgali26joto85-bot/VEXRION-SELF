# Vexrion Self

## Setup

1. Install Python 3.12 or newer.
2. Install dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```
3. Copy `config.example.py` to `config.py`.
4. Open `config.py` and enter your own Telegram API ID, API hash, BotFather token and numeric admin ID.
5. Start the bot:
   ```bash
   python bot.py
   ```

`config.py`, the database, session files and logs are excluded from Git by `.gitignore`.
Never commit real tokens, API hashes, session files, or a database containing user/session data.
