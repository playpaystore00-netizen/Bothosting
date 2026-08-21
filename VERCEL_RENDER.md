# NOVAL deployment: Render and Vercel

This bot supports two delivery modes, but **one Telegram bot token must have only one active update receiver at a time**. Use Render for the full hosting panel and long-running child bots. Use Vercel only when you want Telegram webhook delivery and do not run the Render worker with the same token.

## Render

Create a background worker from `render.yaml`, set `BOT_TOKEN` to a newly generated BotFather token, and set `FORCE_CHANNEL_ID` to the numeric ID of the private-invite main channel. Add the bot as an administrator to the main channel and the `@TEAMNOVALMETHOD` group so Telegram membership checks work. Keep `BOT_MODE=polling`.

## Vercel

Deploy the same directory as a Vercel project, set the same environment variables, and set `BOT_MODE=webhook`. After deployment, register the webhook once using Telegram’s Bot API, replacing the placeholders:

```text
https://api.telegram.org/bot<BOT_TOKEN>/setWebhook?url=https://<your-vercel-domain>/api/index.py
```

Do not run the Render worker simultaneously with this token. The support/update invite link is displayed in the bot UI but is not part of the force-subscription list.

## Security

The token previously sent in chat should be revoked and regenerated in BotFather before deployment. Store it only as a host environment variable; do not put it in `bot.py`, `.env.example`, Git, or a public Vercel project.
