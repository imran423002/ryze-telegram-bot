# Ryze Telegram Bot

Telegram bot for managing a user's Ryze/Banglalink account through the supported Ryze API endpoints used by the project.

## Included modules

- Telegram OTP login and multi-user session storage
- Multiple SIM profiles and active SIM switching
- Live account, data, voice and loyalty balance views
- Products/packs browser and coin-to-data purchase flow
- Daily check-in / campaign claim requests and scheduled claim attempts
- Auto-claim scheduling and claim reporting
- 1,000,000,000 coin target progress display (target only; does not alter server balance)
- Admin dashboard, whitelist/access controls, user telemetry and broadcasts
- SQLite persistence and optional GitHub Gist backup
- Flask health endpoints for hosting platforms

## Required environment variables

- `BOT_TOKEN`: Telegram bot token (required)
- `ADMIN_ID`: Telegram numeric user ID of the administrator (required for admin features)
- `GAMIZE_API_KEY`: optional partner API key for Gamize-backed features. Without it, those features return a configuration error.

Optional:

- `PORT` (default `10000`)
- `DATA_DIR` (persistent directory; recommended `/data` on hosts with persistent disks)
- `GITHUB_TOKEN` and `GIST_ID` (optional Gist backup)
- `RENDER_EXTERNAL_URL` (optional keep-alive target)

Do not commit `.env` files, bot tokens, API keys, or user databases to GitHub. Configure secrets in the hosting provider's Environment settings. Rotate any API key that was previously hard-coded or published.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
export BOT_TOKEN="your-telegram-bot-token"
export ADMIN_ID="your-telegram-user-id"
python bot.py
```

## Render deployment

1. Push this folder's files to a GitHub repository.
2. Create a Render **Web Service** from that repository.
3. Use `pip install -r requirements.txt` as Build Command.
4. Use `python bot.py` as Start Command.
5. Add `BOT_TOKEN` and `ADMIN_ID` under Environment. Add `GAMIZE_API_KEY` only if you have an authorized key.
6. Attach a persistent disk and set `DATA_DIR=/data` if the hosting plan supports it.

## Important limitations

- Coin amounts, eligibility, and reward approvals are controlled by Ryze/Gamize servers. The bot cannot set or mint server-side coins.
- The 1B target is a progress display based on the live balance; it is not a balance modification.
- Repeated claim requests may be rejected or rate-limited by the service.
- This source does not include a Toffee stream extractor; the old README/header reference was not backed by an implementation in the supplied Python file.
- API behavior can change. Use only accounts and API access you are authorized to use.
