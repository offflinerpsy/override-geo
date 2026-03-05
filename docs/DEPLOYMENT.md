# Deployment Guide

## Server

- VPS at `89.23.96.192`
- nginx serving static files
- Web root: `/var/www/antifreelance/client/geo/`
- Public URL: `https://aggressorbulkit.online/geo/`

## Deploying Changes

Copy files to the server:

```bash
scp -r index.html img/ case-studies/ root@89.23.96.192:/var/www/antifreelance/client/geo/
```

That's it. No build step, no restart needed. nginx picks up the changes immediately.

## Configuration

### Telegram Bot

Lead notifications go to a Telegram bot. The bot token and chat ID are hardcoded in `index.html` (three locations — search for `api.telegram.org` to find them all).

To change the bot:
1. Create a new bot via @BotFather in Telegram
2. Get the token
3. Replace all three instances in `index.html`
4. Make sure the bot is added to the target group (or the user has started a chat with it)

### Chat ID

The target chat ID is also hardcoded. To find a group's chat ID, add the bot to the group and check updates via:

```
https://api.telegram.org/bot<TOKEN>/getUpdates
```

## Troubleshooting

**Form shows "Something went wrong"**
The Telegram API returned an error. Common causes:
- Bot token is invalid or revoked (check with `/getMe`)
- Bot hasn't been added to the target chat
- Chat ID is wrong

**Logos don't load**
Check that the `img/` directory was copied to the server. The logos are served locally, not from CDNs.
