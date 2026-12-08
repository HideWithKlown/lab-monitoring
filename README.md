# Project LPVM: Lab Monitoring and Security

Web-based monitoring of a physical Linux server and an office Windows laptop, viewed from a browser on the LAN.

- **Grafana + Prometheus** show performance: CPU, RAM, disk and network, plus per-container metrics.
- **Wazuh** shows security: alerts, vulnerabilities, file integrity and configuration checks.
- **Docker Compose** runs the monitoring stack and the file server stack, so each part can be rebuilt on a new machine quickly.

![Project diagram](docs/diagram.png)

> Add the full-resolution Obsidian canvas export as `docs/diagram.png`.

---

## Architecture

| Machine | Role | OS | Address |
|---|---|---|---|
| Personal laptop | Host for VirtualBox, monitored endpoint | Windows 10, 32 GB RAM | 192.168.0.31 |
| VM1 (VirtualBox) | Grafana, Prometheus, Wazuh | Ubuntu 26.10, 16 GB RAM, 50 GB disk | 192.168.0.39 |
| File server | File sharing, monitored endpoint | Ubuntu 26.04, 4 GB RAM | 192.168.0.33 |

### Data flow

```
Laptop (windows_exporter :9182) ───────┐
File server (Node Exporter :9200) ─────┼──► Prometheus :9090 ──► Grafana :3000
VM1 (Node Exporter, cAdvisor) ─────────┘

Laptop (Wazuh agent) ───────┐
File server (Wazuh agent) ──┴──► Wazuh manager (1514 data, 1515 enrollment) ──► Wazuh dashboard :443
```

---

## Components

### Monitoring stack (Docker Compose on VM1)

| Service | Purpose |
|---|---|
| Grafana | Dashboards and visualization |
| Prometheus | Scrapes and stores metrics (15 day retention) |
| Node Exporter | Linux host metrics for VM1 |
| cAdvisor | Per-container metrics |

Targets scraped by Prometheus: VM1, the file server (Node Exporter), and the Windows laptop (windows_exporter).

### Security monitoring (Wazuh)

Wazuh 4.14, installed with the all-in-one installer directly on VM1 (not in Docker). Agents run on the file server and the laptop and report to the manager on VM1.

Features in use: security alerts, vulnerability detection, file integrity monitoring, and configuration assessment (CIS).

### File server stack (Docker Compose on the file server)

File Browser (web file management), Caddy (reverse proxy with HTTPS) and ClamAV (malware scanning).

---

## Ports

| Port | Service | Host |
|---|---|---|
| 3000 | Grafana | VM1 |
| 9090 | Prometheus | VM1 |
| 8080 | cAdvisor | VM1 |
| 443 | Wazuh dashboard | VM1 |
| 1514 / 1515 | Wazuh agent data / enrollment | VM1 |
| 55000 | Wazuh API (internal) | VM1 |
| 9200 | Node Exporter (published port) | File server |
| 9182 | windows_exporter | Laptop |

Everything is reachable on the LAN only. Nothing is forwarded to the internet.

---

## Setup overview

1. **Install Docker and Docker Compose** from Docker's apt repository on VM1 and the file server.
2. **Deploy the monitoring stack** on VM1: `docker compose up -d` in the Grafana stack folder (Grafana, Prometheus, Node Exporter, cAdvisor), with `prometheus.yml` listing the scrape targets.
3. **Deploy Node Exporter on the file server** with Docker Compose, publishing the port on the server's LAN address.
4. **Install windows_exporter** on the laptop and allow its port in Windows Firewall from VM1 only.
5. **Install Wazuh** on VM1:
   ```bash
   curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
   ```
6. **Enroll the agents** using the commands from the Wazuh dashboard (Endpoints, Deploy new agent), with the manager address set to VM1.
7. **Import Grafana dashboards** (Node Exporter Full, Windows Exporter) and map them to the Prometheus datasource.

---

## Issues solved

| Problem | Cause | Fix |
|---|---|---|
| Server metrics unreachable though ping worked | UFW and firewalld were both active, and firewalld rejected the traffic before UFW's allow rule applied | Opened the port in firewalld with a rich rule limited to VM1 |
| Prometheus crash-looping | Typo in `prometheus.yml`, then a duplicate job name | Validate every change with `promtool check config` before restarting |
| Grafana: "Datasource ${DS_PROMETHEUS} not found" | Dashboard imported without mapping a datasource | Re-imported with the Prometheus datasource selected |
| Windows CPU panel showed "No data" | windows_exporter renamed the metric to `windows_cpu_time_seconds_total` | Rewrote the query and compared it with Task Manager |
| Wazuh agent would not enroll | Agent config pointed at the machine's own IP instead of the manager | Set the manager address to VM1 and re-enrolled |
| Wazuh manager failed to start | systemd start timeout (45 s) too short for the first start | Raised `TimeoutStartSec` with a drop-in override |

Debugging approach: test one layer at a time (service, listening port, firewall, network path), read the logs, and use `tcpdump` to see what actually reaches the machine.

---

## Example query

Windows CPU usage in Grafana:

```promql
100 - (avg by (instance) (rate(windows_cpu_time_seconds_total{mode="idle"}[$__rate_interval])) * 100)
```

---

## Limitations

- VM1 runs on the laptop it monitors, so Grafana and Wazuh stop when the laptop sleeps or shuts down.
- Wazuh and the Docker stack share one VM.

## Next steps

- Alerting: Grafana alert rules and Wazuh notifications
- HTTPS for Grafana through Caddy
- Centralized logs with Grafana Loki
- Ansible playbook to deploy exporters and Wazuh agents automatically
- Move monitoring to always-on hardware

---

## Tools

Grafana, Prometheus, Wazuh, Docker, Docker Compose, VirtualBox, Ubuntu, UFW, firewalld, fail2ban, ClamAV, Caddy, File Browser.

## Author

Self-taught IT professional working toward networking and infrastructure roles.

