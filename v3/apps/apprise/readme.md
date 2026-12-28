# apprise

HTTP gateway for Telegram notifications ([Apprise API](https://github.com/caronc/apprise-api)).
Everything is sent by one bot to one group chat, so clients need neither the bot token nor the chat id.

## Setup

1. Create a bot with [@BotFather](https://t.me/BotFather) and add it to the group.
2. Send `/start@<bot name>` in the group, then find the group's `chat.id` (a negative number) in
   `https://api.telegram.org/bot<token>/getUpdates`.
3. Create `.env` in this directory on the Pi (gitignored). `task deploy:apps` fails without it:

```sh
cat > .env <<'END'
TELEGRAM_BOT_TOKEN=123456789:AA...
TELEGRAM_CHAT_ID=-100...
END
chmod 600 .env
```

4. Point `apprise.$DOMAIN` at the Pi wherever the other app hostnames are defined (`/etc/hosts`, VPS CoreDNS).

The chat id changes if Telegram upgrades the group to a supergroup. Update `.env` and redeploy if that happens.

## Usage

`POST https://apprise.$DOMAIN/notify`, or `http://apprise:8000/notify` from containers on the `apps` and `iot` networks
(e.g. Node-RED, which can't resolve `*.$DOMAIN`).

| Field    | Required                | Notes                                                      |
| -------- | ----------------------- | ---------------------------------------------------------- |
| `body`   | yes, unless files are attached | over 4096 characters is split into several messages |
| `title`  | no                      | shown in bold above the body                               |
| `format` | no                      | `text` (default), `markdown` or `html`                     |
| `attach` | no                      | multipart file upload, up to 50 MB                         |

```sh
curl "https://apprise.$DOMAIN/notify" -H 'Content-Type: application/json' \
  -d '{"title": "Backup failed", "body": "disk is full"}'

curl "https://apprise.$DOMAIN/notify" -F title=Report -F body='see attached' -F attach=@report.pdf
```

`200` means Telegram accepted the message. Any other status means it wasn't fully delivered.
There is no retry queue, so clients that care must retry.

LAN-only, no auth: anyone who can reach it can post to the group.
