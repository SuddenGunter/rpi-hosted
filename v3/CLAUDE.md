# rpi-hosted v3

Self-hosted stack on a Raspberry Pi (`ssh rpi`, repo checked out at `~/rpi-hosted/v3`).

## Layout
- `iot/`, `infra/`, `apps/`: each top-level dir is an external Docker network; each holds `<app>/docker-compose.yaml`.
- `Taskfile.yaml` + `deploy/Taskfile.yaml`: `task deploy:iot|infra|apps`, or `task deploy-all` (creates networks/volume dirs, `docker compose up -d --wait`).
- Traefik (`infra/traefik/`) routes everything through the file provider `infra/traefik/traefik/dynamic/dynamic.yml`.
  That file is a Go template: use `{{ env "DOMAIN" }}`, never the real domain. It uses a wildcard Let's Encrypt cert via Cloudflare DNS-01.
  Dashboard: `https://traefik.$DOMAIN/dashboard/`.

## Change flow
Never edit files on the Pi or scp them over. Every change goes through git:
1. Branch from `main`, commit, push, open a PR on GitHub (`SuddenGunter/rpi-hosted`).
2. Merge the PR into `main`.
3. Deploy on the Pi (below).

## Deploy on the Pi
```sh
ssh rpi
cd ~/rpi-hosted/v3
docker stop $(docker ps -q)     # stop running containers, wait for them to exit
git stash                       # Pi keeps uncommitted local overrides
git fetch && git pull
git stash pop
# check that the host-only files below are present (create any new ones the change needs)
task deploy-all
```
Then verify: `docker ps`, `docker compose -f infra/traefik/docker-compose.yaml logs --tail=50 traefik`,
and the affected `https://<app>.$DOMAIN` URLs / the Traefik dashboard.

## Secrets and host-only files
Never commit secrets or the real domain. Host-only, gitignored, created once on the Pi via ssh:
- `infra/traefik/.env`: `DOMAIN=...`
- `infra/traefik/traefik/cf_token`: raw Cloudflare API token (chmod 600)
- `infra/alloy/.env`: `GRAFANA_CLOUD_PROM_URL=...`, `GRAFANA_CLOUD_PROM_USER=...`, `GRAFANA_CLOUD_TOKEN=...`
- `apps/apprise/.env`: `TELEGRAM_BOT_TOKEN=...`, `TELEGRAM_CHAT_ID=...`, `APPRISE_PASSWORD=...`
- `apps/rpmon/.env`: `RPMON_SOURCE=...` (contains the camera password), `RPMON_APPRISE_PASSWORD=...`, `RPMON_PUPPY_NAME=...`

The Pi also has uncommitted local overrides (e.g. dash.env, mqtt creds, zigbee2mqtt config). That's why the deploy uses stash/pop.
A new secret goes in a gitignored file, gets documented in that app's README, and is created on the Pi over ssh.
