# med-notes-bot-keepalive — retired

This repository briefly held a scheduled GitHub Actions workflow that pinged
the health endpoint of a Render free web service, to stop it spinning down
after 15 minutes of inactivity.

**It was removed on purpose.** Running long scheduled jobs in a public
repository just to keep another service warm is not a legitimate use of
GitHub Actions, and nothing should be built on it.

Nothing runs here now: no workflows, no schedules, no secrets.

If the bot needs to stay warm, use a tool built for that — a free uptime
monitor such as UptimeRobot, checking `https://med-notes-bot.onrender.com/health`
every 5 minutes. The bot itself lives in a separate private repository.
