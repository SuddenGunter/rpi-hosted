# alloy

[Grafana Alloy](https://grafana.com/docs/alloy/latest/) sends metrics to Grafana Cloud every 60s. Dashboards and alerts live there.
The free plan allows 10k active series and keeps 14 days.

It collects:

- the Pi itself: CPU, memory, disk, network, temperature
- containers with the `__alloy_export=true` label that serve `/metrics` on port 9999 (currently Traefik)

Alloy uses the host's network and PID namespaces, mounts `/` read-only and has the Docker socket. Treat it as root on the Pi.

## Setup

1. In Grafana Cloud, open the stack's Prometheus details for the push URL and username (a number),
   and create a token that can write metrics.
2. Create `.env` in this directory on the Pi (gitignored). `task deploy:infra` fails without it:

```sh
cat > .env <<'END_ENV'
GRAFANA_CLOUD_PROM_URL=https://prometheus-....grafana.net/api/prom/push
GRAFANA_CLOUD_PROM_USER=123456
GRAFANA_CLOUD_TOKEN=glc_...
END_ENV
chmod 600 .env
```

## Add a container

Serve metrics on port 9999, then in its compose file:

```yaml
    labels:
      - "__alloy_export=true"
    expose:
      - 9999/tcp
```

The compose service name becomes the `job` label. Check how many series it adds, some exporters produce thousands.

## Debugging

`docker compose logs alloy`, or the Alloy UI, which only listens on the Pi's localhost:
`ssh -L 12345:localhost:12345 rpi`, then open http://localhost:12345.
