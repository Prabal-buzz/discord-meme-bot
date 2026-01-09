# Little Suzy — Discord Meme Bot

A tiny Discord bot that fetches memes from the meme-api and posts them when a user sends `$meme`.

**Prerequisites:**
- Python 3.10+ installed
- A Discord bot token (from the Discord Developer Portal)

**Setup:**
1. Install dependencies:

```bash
python3 -m pip install -r requirements.txt
```

If you don't have a `requirements.txt`, install dependencies directly:

```bash
python3 -m pip install discord.py requests python-dotenv
```

2. Create a `.env` file in the project root with the following content:

```env
DISCORD_TOKEN=your_discord_token_here
```

3. Ensure `.env` is not committed (this repo already includes `.env` in `.gitignore`).

**Run:**

```bash
python3 bot.py
```

Then in Discord, send `$meme` in a channel the bot can read and write to — it will reply with a meme URL.

**Security note:**
- Keep your bot token secret. Never post it publicly or commit it to source control.
- Regenerate the token in the Discord Developer Portal if it is ever exposed.

**Files of interest:**
- `bot.py` — main bot code
- `.env` — contains `DISCORD_TOKEN` (not committed)
- `.gitignore` — excludes `.env` and other artifacts

If you'd like, I can add a `requirements.txt`, update `.gitignore`, or add a small example of how to run the bot in Docker. Which would you like next?