# traefik

TLS: Traefik issues and auto-renews a wildcard Let's Encrypt cert (`DOMAIN` + `*.DOMAIN`)
via Cloudflare DNS-01. Certs persist in `traefik/acme/acme.json`.

Host-only files (gitignored, create once on the Pi):

```sh
echo 'DOMAIN=example.com' > .env                         # your real domain
printf '%s' '<cloudflare API token>' > traefik/cf_token  # Zone:DNS:Edit + Zone:Read, raw token only
chmod 600 traefik/cf_token
```

Then deploy as usual (`task deploy-all` from `v3/`).

Dashboard (read-only view of routers/services/middlewares/TLS): `https://traefik.$DOMAIN/dashboard/`
(router `router-traefik` → `api@internal` in `traefik/dynamic/dynamic.yml`; LAN-only, no auth).
