# Monitoring Stack with CI/CD and Centralized Logging

A self-hosted observability stack for a small multi-VM lab, run with Docker Compose and redeployed automatically by a self-hosted GitHub Actions runner. It combines metrics (Prometheus, Grafana, cAdvisor, node_exporter) and logs (Loki, Promtail) in one place.

This repository holds three portfolio projects:

| Project | Topic |
|---|---|
| 5 | Prometheus + Grafana metrics monitoring |
| 6 | CI/CD: automatic redeploy on every push to `main` |
| 9 | Centralized logging with Loki + Promtail (details in [README-project9.md](README-project9.md)) |

## Network topology

`server-vm` (10.10.10.10) and `client-vm` (10.10.10.20) communicate over the internal VirtualBox network `labnet`. Each VM also has a NAT adapter for internet access. The topology is described in [linux-networking-lab](https://github.com/Landry5545/linux-networking-lab#network-topology).

![Architecture diagram](images/architecture-diagram.png)

## What is monitored

| Target | Data | Method |
|---|---|---|
| `server-vm` host | CPU, memory, disk, network | node_exporter (container) |
| `client-vm` host | CPU, memory, disk, network | node_exporter (native, systemd) |
| Docker containers on `server-vm` | Per-container CPU and memory | cAdvisor |
| Prometheus itself | Scrape health, TSDB stats | self-scrape |
| Logs from both VMs | syslog, auth.log, Docker container logs | Promtail → Loki |

## Services

Six containers run on `server-vm`, all on one Docker bridge network (`monitoring`). Image versions are pinned.

| Service | Image | Published port | Role |
|---|---|---|---|
| prometheus | `prom/prometheus:v3.5.4` | 9090 | Metrics scraping and storage (15-day retention) |
| grafana | `grafana/grafana:13.1.0` | 3000 | Dashboards for metrics and logs |
| loki | `grafana/loki:3.7.4` | 3100 | Log storage (7-day retention) |
| promtail | `grafana/promtail:3.6.8` | none | Ships syslog and Docker logs to Loki |
| cadvisor | `gcr.io/cadvisor/cadvisor:v0.55.1` | 127.0.0.1:8080 | Container metrics (not privileged) |
| node-exporter | `prom/node-exporter:v1.11.1` | 127.0.0.1:9101 | Host metrics for `server-vm` |

Prometheus scrapes four targets: itself, `cadvisor:8080`, `node-exporter:9100` and `10.10.10.20:9100` (native node_exporter on `client-vm`).

## Quick start

```bash
git clone https://github.com/Landry5545/monitoring-stack.git
cd monitoring-stack
cp .env.example .env
nano .env          # set GRAFANA_ADMIN_USER and GRAFANA_ADMIN_PASSWORD
docker compose up -d
docker compose ps
```

- The stack refuses to start if the two Grafana variables are missing from `.env`.
- `.env` is listed in `.gitignore`. Never commit real credentials.
- Edit `prometheus/prometheus.yml` first if your VM addresses differ from this lab's (`10.10.10.10`, `10.10.10.20`).
- Grafana is available at `http://<server-vm-ip>:3000`. In this lab it is reached from the host laptop through a VirtualBox NAT port-forward (`localhost:3000`).
- Add data sources with the container names, not `localhost`: Prometheus at `http://prometheus:9090` and Loki at `http://loki:3100`.
- Dashboards imported from Grafana.com: **1860** (Node Exporter Full) and **19908** (cAdvisor Docker Insights).

## CI/CD (Project 6)

A self-hosted GitHub Actions runner on `server-vm` runs as a systemd service. It opens an outbound connection to GitHub, so no inbound SSH and no exposed ports are needed.

Every push to `main`, or a manual run from the Actions tab, triggers `.github/workflows/deploy.yml`:

1. `git fetch origin main` and `git reset --hard origin/main` make the working copy on the VM identical to GitHub.
2. `docker compose up -d --build --remove-orphans` applies the change.
3. `docker compose ps` records the final state in the job log.

Design choices:
- `reset --hard` instead of `git pull`, so a stray local edit on the VM can never block a deploy. Edit files through GitHub, not on the VM.
- `.env` is untracked, so it survives every deploy.
- `concurrency` prevents two deploys from running at once, and a 15-minute timeout stops a hung job.

## Centralized logging (Project 9)

Promtail runs in Docker on both VMs and pushes logs to Loki. The `client-vm` agent sends over `labnet` to `10.10.10.10:3100`. Logs are queried in Grafana Explore next to the metrics, for example `{job="syslog", host="client-vm"}`. Architecture, design decisions and the issues solved are in [README-project9.md](README-project9.md).

## Security notes

- Grafana credentials come from `.env`, not from the repository.
- Image versions are pinned instead of `latest`, so a deploy never changes versions unexpectedly.
- cAdvisor runs without privileged mode and only gets `/dev/kmsg` as a device.
- cAdvisor and node-exporter listen on `127.0.0.1` only. Prometheus reaches them over the Docker network.
- UFW on each VM allows port `9100/tcp` only from known sources.
- Prometheus and Loki have no authentication. This is acceptable for an isolated lab network, but it is not production-ready.

## Repository structure

```text
monitoring-stack/
├── .github/workflows/deploy.yml   # CI/CD: redeploy on push to main
├── images/
│   └── architecture-diagram.png
├── loki/
│   └── loki-config.yaml
├── prometheus/
│   └── prometheus.yml
├── promtail/
│   └── promtail-config.yaml       # Promtail agent for server-vm
├── promtail-client/
│   └── promtail-config.yaml       # Promtail agent for client-vm (syslog, auth.log)
├── .env.example                   # Template for the required variables
├── docker-compose.yml
├── README.md
├── README-project9.md             # Project 9 write-up
└── LICENSE
```

## Why node_exporter runs as a container on server-vm

The first plan was a native node_exporter on `server-vm`, scraped from the Prometheus container. Every host-side address I tried (`10.10.10.10`, `172.17.0.1`, `172.19.0.1`) failed with `context deadline exceeded`, although `curl` from the VM's own shell worked on each one. UFW rules, the empty `DOCKER-USER` chain and IP forwarding were all ruled out.

Because three different "correct" addresses failed in exactly the same way, the problem was not the address. Traffic from any Docker bridge could not reach a host process on this VirtualBox NAT setup. The fix was to stop fighting the routing and run node_exporter as a container on the same `monitoring` network, with `pid: host` and read-only mounts of `/proc`, `/sys` and `/`. The metrics are the same as with a native install.

## Operational notes

- **The VM clock must be correct.** After a snapshot restore or a paused VM, the runner failed with "registration has been deleted from the server" because the clock was days behind. Fix: chrony with `makestep 1 -1` so the clock can always be stepped back into line.
- **A full host disk pauses VirtualBox VMs.** Keep at least 15 GB free on the host drive.

## Known limitations and next steps

- Grafana dashboards and data sources are configured in the UI and stored in the `grafana_data` volume. Next: export them as JSON and provision them from the repository.
- Add alert rules (Prometheus Alertmanager or Grafana alerting).
- Migrate Promtail to Grafana Alloy, the maintained successor.
- Tune cAdvisor to reduce its CPU use.

## License

See [LICENSE](LICENSE).
