# dns

CoreDNS as the home LAN resolver:
- `$DOMAIN` and `*.$DOMAIN` -> `$LAN_IP` (the Pi, where Traefik routes by Host). New apps need no DNS change.
- Everything else is forwarded to Cloudflare (1.1.1.1 / 1.0.0.1), cached.

Host-only file (gitignored, create once on the Pi):

```sh
printf 'DOMAIN=example.com\nLAN_IP=192.168.x.x\n' > .env
```

Deploy as usual (`task deploy-all` from `v3/`), then check from another machine:

```sh
dig @<LAN_IP> dash.<DOMAIN>   # -> LAN_IP
dig @<LAN_IP> github.com      # -> public IP
```

Router: set the DHCP DNS server to the Pi's IP only (no second server, and don't
advertise the router as DNS), so every device uses these overrides.

The Pi itself must not use this server (it would have no DNS while containers are
stopped during a deploy): its DNS is pinned to 1.1.1.1 in `/etc/netplan/90-dns.yaml`.
