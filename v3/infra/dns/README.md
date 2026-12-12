# dns

CoreDNS as the home LAN resolver:
- `$DOMAIN` and `*.$DOMAIN` -> `$LAN_IP` (the Pi, where Traefik routes by Host). New apps need no DNS change.
- `router.asus.com` is forwarded to the router (`$ROUTER_IP`), so the admin page keeps working.
- Everything else is forwarded to Cloudflare (1.1.1.1 / 1.0.0.1), cached.

Host-only file (gitignored, create once on the Pi):

```sh
printf 'DOMAIN=example.com\nLAN_IP=192.168.x.x\nROUTER_IP=192.168.x.1\n' > .env
```

Deploy as usual (`task deploy-all` from `v3/`), then check from another machine:

```sh
dig @<LAN_IP> dash.<DOMAIN>   # -> LAN_IP
dig @<LAN_IP> github.com      # -> public IP
```

## Outside this directory (one-time setup)

1. **Pi's own DNS** — the Pi must not use this server (it would have no DNS while
   containers are stopped during a deploy, so `git pull` would fail). Pin it to Cloudflare:

   ```sh
   sudo install -m 600 host/90-dns.yaml /etc/netplan/90-dns.yaml
   sudo netplan apply
   resolvectl dns   # wlan0 -> 1.1.1.1 1.0.0.1
   ```

2. **Router** (ASUS: LAN -> DHCP Server), only after the `dig` checks above pass:
   - DNS Server 1: the Pi's IP; DNS Server 2: empty
   - Advertise router's IP in addition to user-specified DNS: No

   Rollback if the Pi is down: clear DNS Server 1 (devices fall back to the router).
