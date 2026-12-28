# GitHub to Telegram

[github_crypto_monitor.py](github_crypto_monitor.py) checks the latest commit in each repository, summarises its message and sends an update to Telegram. The labels come from keywords and added or removed files. The bot doesn’t review the actual code changes.

## Configuration

Use a Python environment with the dependencies in [requirements.txt](requirements.txt). The summariser uses `facebook/bart-large-cnn` and may download model weights on first use.

Set these environment variables outside the repository.

| Variable | Value |
| --- | --- |
| `REPOS` | Comma-separated `owner/repo` names with no spaces |
| `GITHUB_TOKEN` | Read-only access to the repositories being monitored |
| `TELEGRAM_BOT_TOKEN` | Token for the sending bot |
| `TELEGRAM_CHAT_ID` | Destination chat ID |

Running `python github_crypto_monitor.py` sends real messages. Only monitor repositories whose commit information can be shared with everyone in the destination chat.

## What counts as new?

The loop waits five minutes between passes. It remembers one SHA per repository in memory, so restarting can repeat an alert and several quick pushes can produce a single update.

[Dhruvang Choudhari’s project notes on polling and missed commits](https://www.dhruvang.me/projects#github-telegram-bot)
