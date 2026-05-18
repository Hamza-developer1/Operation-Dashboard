# System Health Dashboard

A production-style observability stack built with **Grafana**, **Prometheus**, and **Node Exporter** — fully containerized and runnable with a single command.

This project monitors host-level system metrics (CPU, memory, disk, network) and demonstrates the core skills used in real-world observability work: metrics collection, PromQL querying, dashboarding, and alerting.

## Architecture

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│ Node Exporter│─────▶│  Prometheus  │─────▶│   Grafana    │
│  (metrics)   │      │  (storage +  │      │ (dashboards) │
│              │      │   alerting)  │      │              │
└──────────────┘      └──────────────┘      └──────────────┘
   port 9100             port 9090              port 3000
```

- **Node Exporter** collects host metrics from the underlying machine
- **Prometheus** scrapes metrics every 15 seconds and evaluates alert rules
- **Grafana** queries Prometheus and renders dashboards

## Quick Start

Requirements: Docker and Docker Compose installed.

```bash
git clone https://github.com/<your-username>/system-health-dashboard.git
cd system-health-dashboard
docker compose up -d
```

Then open:

- **Grafana**: http://localhost:3000 (login: `admin` / `admin`)
- **Prometheus**: http://localhost:9090
- **Node Exporter raw metrics**: http://localhost:9100/metrics

## Importing the Pre-Built Dashboard

1. In Grafana, click the **+** icon → **Import dashboard**
2. Enter dashboard ID **1860** (Node Exporter Full)
3. Select **Prometheus** as the data source → **Import**

You'll immediately see CPU, memory, disk, and network panels populated with live data from your machine.

## Sample PromQL Queries

Useful queries to experiment with in Grafana's Explore view:

| Metric | Query |
|---|---|
| CPU usage (%) | `100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` |
| Memory used (%) | `(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100` |
| Disk used (%) | `(1 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})) * 100` |
| Network RX rate | `rate(node_network_receive_bytes_total[5m])` |

## Configured Alerts

Three alert rules are defined in `prometheus/alerts.yml` and viewable at http://localhost:9090/alerts:

- **HighCPUUsage** — fires when CPU > 80% for 5 minutes
- **HighMemoryUsage** — fires when memory > 85% for 5 minutes
- **LowDiskSpace** — fires when root disk > 90% for 10 minutes

## Project Structure

```
.
├── docker-compose.yml              # Service orchestration
├── prometheus/
│   ├── prometheus.yml              # Scrape configuration
│   └── alerts.yml                  # Alert rules
└── grafana/
    └── provisioning/
        ├── datasources/            # Auto-configures Prometheus datasource
        └── dashboards/             # Dashboard auto-loading config
```

## What I Learned

- Setting up a multi-container observability stack with Docker Compose
- Configuring Prometheus scrape jobs and service discovery
- Writing PromQL queries against time-series data
- Building and customizing Grafana dashboards
- Defining alert rules with thresholds, durations, and severity labels
- Provisioning Grafana datasources and dashboards as code

## Next Steps / Possible Extensions

- Add **Alertmanager** to route alerts to Slack or email
- Add **cAdvisor** to monitor the Docker containers themselves
- Add a sample application instrumented with the Prometheus client library to expose custom application metrics
- Add **Loki** for log aggregation alongside metrics

## Cleanup

```bash
docker compose down -v
```

## License

MIT
