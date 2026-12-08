# Project LPVM: Lab Monitoring and Security

Web-based monitoring of a physical Linux server and an office Windows laptop, viewed from a browser on the LAN.

## What it does

- **Grafana + Prometheus**: CPU, RAM, disk and network for both machines, plus container metrics (cAdvisor)
- **Wazuh**: alerts, vulnerabilities, file integrity and configuration checks
- **Docker Compose**: runs the monitoring stack and the file server stack

## Setup

| Machine | Role | Address |
|---|---|---|
| Laptop (Windows 10) | VirtualBox host, monitored | 192.168.0.31 |
| VM1 (Ubuntu) | Grafana, Prometheus, Wazuh | 192.168.0.39 |
| File server (Ubuntu) | File sharing, monitored | 192.168.0.33 |

## Ports

| Port | Service |
|---|---|
| 3000 | Grafana |
| 9090 | Prometheus |
| 443 | Wazuh dashboard |
| 1514 / 1515 | Wazuh agents |
| 9200 / 9182 | Exporters (server / laptop) |

LAN only, nothing exposed to the internet.

## Next steps

Alerting, HTTPS for Grafana, centralized logs with Loki, Ansible deployment.

## Tools

Grafana, Prometheus, Wazuh, Docker, VirtualBox, Ubuntu, UFW, firewalld, fail2ban
