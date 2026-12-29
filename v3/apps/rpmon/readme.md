# rpmon

[Puppy monitor](https://github.com/SuddenGunter/rpmon): listens to the camera's audio, recognises barks, whines and howls,
and sends a Telegram message through [apprise](../apprise/readme.md).

The message comes with the last 5 s of audio as a voice message, so the group can hear whoever is talking near the
camera. To send text only, add `RPMON_CLIP_SECONDS=0` to `.env`.

## Setup

Create `.env` in this directory on the Pi (gitignored). `task deploy:apps` fails without it:

```sh
cat > .env <<'END'
RPMON_SOURCE=rtsp://USER:PASS@CAMERA_IP:554/h264Preview_01_sub
RPMON_APPRISE_PASSWORD=...
RPMON_PUPPY_NAME=...
END
chmod 600 .env
```

- `RPMON_APPRISE_PASSWORD` is `APPRISE_PASSWORD` from `apps/apprise/.env`.
- Write values without quotes or trailing comments.
- Percent-encode special characters in the camera password: `@` is `%40`, `$` is `%24`.

Thresholds and other optional settings are listed in rpmon's
[.env.example](https://github.com/SuddenGunter/rpmon/blob/main/.env.example).

Send a test message:

```sh
docker compose run --rm rpmon --test-notification
```

## Metrics

Alloy sends them to Grafana Cloud with `job="rpmon"`. See rpmon's README for the list and example queries.
`rpmon_source_up` is 0 while the camera is unreachable.

There is no web UI, so it has no Traefik route.
