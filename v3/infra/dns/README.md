# dns

CoreDNS as the home LAN resolver:
- `$DOMAIN` and `*.$DOMAIN` -> `$LAN_IP` (the Pi, where Traefik routes by Host). New apps need no DNS change.
- Everything else -> the router (`$ROUTER_IP`), cached. The router still answers local names
  (short hostnames from DHCP, reverse lookups, `router.asus.com`) and forwards the rest to its WAN DNS.

Host-only file (gitignored, create once on the Pi):

```sh
cat > .env <<'END'
DOMAIN=example.com       # your real domain (same as infra/traefik/.env)
LAN_IP=192.168.1.10      # the Pi's LAN IP
ROUTER_IP=192.168.1.1    # the router's LAN IP
END
```

Deploy as usual (`task deploy-all` from `v3/`), then check from another machine:

```sh
dig @$LAN_IP dash.$DOMAIN      # -> $LAN_IP
dig @$LAN_IP router.asus.com   # -> $ROUTER_IP
dig @$LAN_IP github.com        # -> public IP
```

## Outside this directory (one-time setup)

1. **Pi host config** (`host/`):
   - `90-dns.yaml`: the Pi resolves via Cloudflare, not via this server. Otherwise it would
     have no DNS while containers are stopped, and `git pull` would fail.
   - `90-nonlocal-bind.conf`: lets Docker bind `$LAN_IP:53` before Wi-Fi has its IP at boot.
     Without it CoreDNS can fail to start after a reboot.

   ```sh
   sudo install -m 600 host/90-dns.yaml /etc/netplan/90-dns.yaml
   sudo netplan apply
   resolvectl dns                    # wlan0 -> 1.1.1.1 1.0.0.1
   sudo install -m 644 host/90-nonlocal-bind.conf /etc/sysctl.d/90-nonlocal-bind.conf
   sudo sysctl --system
   ```

2. **Router** (ASUS: LAN -> DHCP Server), only after the `dig` checks above pass
   and the container comes back after a Pi reboot:
   - DNS Server 1: the Pi's IP; DNS Server 2: empty
   - Advertise router's IP in addition to user-specified DNS: No

   Rollback if the Pi is down: clear DNS Server 1 (devices fall back to the router).

## Caveats
- All of `$DOMAIN` is answered here: a subdomain hosted elsewhere needs its own entry in the Corefile.
- IPv6 is off on the LAN today. If it is enabled on the router, the router also advertises
  its own IPv6 DNS, which bypasses this server.
