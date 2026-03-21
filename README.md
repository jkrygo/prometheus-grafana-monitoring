# Prometheus + Grafana Monitoring Lab

## Overview
A home lab monitoring stack built with Prometheus, Loki, and Grafana, running on Ubuntu (WSL2).
Collects system metrics via Node Exporter, aggregates logs via Promtail and Loki, and visualizes
everything in Grafana dashboards with alerting to Discord. The entire stack is containerized with
Docker Compose and configured as code via Grafana provisioning.

## Architecture
Node Exporter exposes system metrics on port 9100. Prometheus scrapes those metrics every 15
seconds. Promtail ships logs from the host to Loki. Grafana connects to both Prometheus and Loki
as datasources and renders metrics and logs into a unified dashboard. When an alert condition is
met, Grafana sends a notification to a Discord channel via webhook.
```
Node Exporter (:9100) --> Prometheus (:9090) --> Grafana (:3000) --> Discord
/var/log --> Promtail --> Loki (:3100) --> Grafana (:3000)
```

## Stack
- Prometheus latest
- Node Exporter latest
- Grafana latest
- Loki latest
- Promtail latest
- Ubuntu 24.04 (WSL2)
- Docker Compose

## Features
- Fully containerized stack using Docker Compose, no manual service installation required
- Dashboard, alert rules, and datasources defined as code via Grafana provisioning
- Live dashboard showing CPU usage, memory usage, network traffic, and failed SSH login detection
- Log aggregation via Promtail and Loki ingesting host system logs from /var/log
- Real-time failed SSH login detection using LogQL queries against auth logs
- Three metric-based alert rules routing to Discord: High CPU Usage, High Memory Usage, High Network Traffic
- Prometheus scraping both itself and the host system via Node Exporter
- 15 second scrape interval for near real-time visibility

## Screenshots
See /screenshots folder for dashboard, Loki explore, datasources, alert rules, and contact point examples.

## How to Run
1. Clone the repo:
```bash
git clone https://github.com/jkrygo/prometheus-grafana-monitoring
cd prometheus-grafana-monitoring
```
2. Enable shared mounts (required for WSL2):
```bash
sudo mount --make-rshared /
```
3. Start the stack:
```bash
docker compose up -d
```
4. Access Grafana at http://localhost:3000 (default credentials: admin/admin)

The Prometheus and Loki datasources, dashboard, and alert rules load automatically via provisioning.
You will need to add your own Discord webhook URL under Alerting → Contact points.

## Alert Configuration
- High CPU Usage: fires when CPU exceeds 80%
- High Memory Usage: fires when memory exceeds 85%
- High Network Traffic: fires when received bytes on eth0 exceed 10MB
- Pending period: 1 minute, keep firing: 5 minutes
- Notification channel: Discord webhook

## Log Detection
- Failed SSH login attempts are captured from /var/log/auth.log via Promtail
- Logs are ingested into Loki and queryable via LogQL in Grafana Explore
- A dedicated dashboard panel surfaces failed login events in real time
- To simulate failed logins for testing: `ssh fakeuser@localhost`

## Future Improvements
- Add alert rule for repeated failed SSH logins exceeding a threshold
- Add Alertmanager for more advanced alert routing and deduplication
- Expand log detection to cover sudo escalation and new user creation events
- Monitor additional services such as a web server or database
- Set up a second node to test multi-host scraping
- Deploy stack to Azure VM using Terraform
