# Prometheus + Grafana Monitoring Lab

## Overview
A home lab monitoring stack built with Prometheus and Grafana, running on Ubuntu (WSL2).
Collects system metrics via Node Exporter and visualizes them in Grafana dashboards with alerting
to Discord.

## Architecture
Node Exporter runs on the host and exposes system metrics on port 9100. Prometheus scrapes those
metrics every 15 seconds and stores them as time series data. Grafana connects to Prometheus as a
data source and renders the metrics into dashboards. When an alert condition is met, Grafana sends
a notification to a Discord channel via webhook.
```
Node Exporter (:9100) --> Prometheus (:9090) --> Grafana (:3000) --> Discord
```

## Stack
- Prometheus 3.10.0
- Node Exporter 1.9.0
- Grafana 12.x
- Ubuntu 24.04 (WSL2)

## Features
- Live dashboard showing CPU, memory, network traffic, and disk metrics
- Three alert rules routing to Discord via webhook: High CPU Usage, High Memory Usage, High Disk Usage
- Prometheus scraping both itself and the host system via Node Exporter
- 15 second scrape interval for near real-time visibility

## Screenshots
See /screenshots folder for dashboard and alert rule examples.

## How to Run
1. Start Prometheus:
```bash
   ./prometheus --config.file=prometheus.yml
```
2. Start Node Exporter:
```bash
   ./node_exporter
```
3. Start Grafana:
```bash
   sudo service grafana-server start
```
4. Access Grafana at http://localhost:3000

## Alert Configuration
- High CPU Usage: fires when CPU exceeds 80%
- High Memory Usage: fires when memory exceeds 85%
- High Disk Usage: fires when disk usage exceeds 85%
- Pending period: 1 minute, keep firing: 5 minutes
- Notification channel: Discord webhook

## Future Improvements
- Add Alertmanager for more advanced alert routing and deduplication
- Monitor additional services such as a web server or database
- Set up a second node to demonstrate multi-host scraping
- Containerize the stack using Docker Compose
