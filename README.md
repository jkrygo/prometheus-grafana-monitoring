# Prometheus + Grafana Monitoring Lab

## Overview
A home lab monitoring stack built with Prometheus and Grafana, running on Ubuntu (WSL2).
Collects system metrics via Node Exporter and visualizes them in Grafana dashboards with alerting
to Discord. The entire stack is containerized with Docker Compose and configured as code via
Grafana provisioning.

## Architecture
Node Exporter runs on the host and exposes system metrics on port 9100. Prometheus scrapes those
metrics every 15 seconds and stores them as time series data. Grafana connects to Prometheus as a
data source and renders the metrics into dashboards. When an alert condition is met, Grafana sends
a notification to a Discord channel via webhook.
```
Node Exporter (:9100) --> Prometheus (:9090) --> Grafana (:3000) --> Discord
```

## Stack
- Prometheus latest
- Node Exporter latest
- Grafana latest
- Ubuntu 24.04 (WSL2)
- Docker Compose

## Features
- Fully containerized stack using Docker Compose, no manual service installation required
- Dashboard and alert rules defined as code via Grafana provisioning, loaded automatically on startup
- Live dashboard showing CPU usage, memory usage, and network traffic
- Three alert rules routing to Discord via webhook: High CPU Usage, High Memory Usage, High Network Traffic
- Prometheus scraping both itself and the host system via Node Exporter
- 15 second scrape interval for near real-time visibility

## Screenshots
See /screenshots folder for dashboard, alert rules, and contact point examples.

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

The Prometheus datasource, dashboard, and alert rules load automatically via provisioning.
You will need to add your own Discord webhook URL under Alerting > Contact points.

## Alert Configuration
- High CPU Usage: fires when CPU exceeds 80%
- High Memory Usage: fires when memory exceeds 85%
- High Network Traffic: fires when received bytes on eth0 exceed 10MB
- Pending period: 1 minute, keep firing: 5 minutes
- Notification channel: Discord webhook

## Future Improvements
- Add Alertmanager for more advanced alert routing and deduplication
- Add Loki for log aggregation and security event detection
- Monitor additional services such as a web server or database
- Set up a second node to demonstrate multi-host scraping
