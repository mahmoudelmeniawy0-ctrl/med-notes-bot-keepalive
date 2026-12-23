# med-notes-bot-keepalive

Keeps the Telegram notes bot's Render free web service awake.

Render spins a free web service down after 15 minutes without inbound
traffic, and waking it up takes ~50 seconds. This repo only exists to ping
the bot's public health endpoint on a schedule:

- `.github/workflows/keepalive.yml` — every hour a job runs for ~65 minutes
  and pings `https://med-notes-bot.onrender.com/health` every 5 minutes.
- `.github/workflows/keep-active.yml` — a weekly commit so GitHub does not
  disable the schedule after 60 days of repository inactivity.

Nothing private lives here: `/health` is a public endpoint that returns a
status, the lecture count, the deployed commit and the size of each lecture
file. The bot itself is in a separate private repository.

Actions minutes are free for public repositories, which is why this is public.
