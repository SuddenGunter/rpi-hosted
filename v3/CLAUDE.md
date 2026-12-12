# rpi-hosted v3

Self-hosted stack on a Raspberry Pi (`ssh rpi`, repo checked out at `~/rpi-hosted/v3`).

## Layout
- `iot/`, `infra/`, `apps/`: each top-level dir is an external Docker network; each holds `<app>/docker-compose.yaml`.
- `Taskfile.yaml` + `deploy/Taskfile.yaml`: `task deploy:iot|infra|apps`, or `task deploy-all` (creates networks/volume dirs, `docker compose up -d --wait`).
- Traefik (`infra/traefik/`) routes everything through the file provider `infra/traefik/traefik/dynamic/dynamic.yml`.
  That file is a Go template: use `{{ env "DOMAIN" }}`, never the real domain. It uses a wildcard Let's Encrypt cert via Cloudflare DNS-01.
  Dashboard: `https://traefik.$DOMAIN/dashboard/`.
- `infra/dns/`: CoreDNS is the LAN's DNS server (the router hands out the Pi via DHCP). It answers `$DOMAIN` and `*.$DOMAIN` with the Pi's IP and forwards everything else to the router.
  The Pi itself resolves via 1.1.1.1 (netplan), so it doesn't depend on this container. Keep `dns` running during deploys (see below).

## Change flow
Never edit files on the Pi or scp them over. Every change goes through git:
1. Branch from `main`, commit, push, open a PR on GitHub (`SuddenGunter/rpi-hosted`).
2. Merge the PR into `main`.
3. Deploy on the Pi (below).

## Deploy on the Pi
```sh
ssh rpi
cd ~/rpi-hosted/v3
docker ps --format '{{.Names}}' | grep -v '^dns-' | xargs -r docker stop   # stop all but LAN DNS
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
- `infra/dns/.env`: `DOMAIN=...`, `LAN_IP=<Pi LAN IP>`, `ROUTER_IP=<router LAN IP>`
- `/etc/netplan/90-dns.yaml`, `/etc/sysctl.d/90-nonlocal-bind.conf`: copies of `infra/dns/host/` (see its README)

The Pi also has uncommitted local overrides (e.g. dash.env, mqtt creds, zigbee2mqtt config). That's why the deploy uses stash/pop.
A new secret goes in a gitignored file, gets documented in that app's README, and is created on the Pi over ssh.
