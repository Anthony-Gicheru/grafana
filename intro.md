#  Grafana 

---

# 1. Introduction to Grafana

Grafana is an open-source **observability and visualization platform** used to monitor infrastructure, applications, databases, and services in real time.

Grafana does **not collect data itself**. Instead, it connects to external systems (data sources) that store metrics, logs, or traces, and then visualizes that data through dashboards.

Grafana is widely used in:

* DevOps
* Site Reliability Engineering (SRE)
* Cloud monitoring
* Infrastructure monitoring
* Application performance monitoring

---

# 2. Observability Concepts

Before using Grafana, you must understand observability fundamentals.

## 2.1 Metrics

Metrics are numeric measurements collected over time.

Examples:

* CPU usage
* Memory usage
* Request count
* Error rate
* Disk utilization

Metrics are typically stored as **time-series data**, meaning each value is associated with a timestamp.

Example:

```
cpu_usage{instance="server1"} 75
```

---

## 2.2 Logs

Logs are text records of events happening in a system.

Example:

```
2026-02-17 10:15:32 ERROR Database connection failed
```

Logs help investigate issues after they occur.

---

## 2.3 Traces (Optional Advanced Concept)

Traces track a request as it moves across multiple services in distributed systems.

---

# 3. Grafana Architecture

Grafana follows a simple architecture:

```
Client (Browser)
        ↓
Grafana Server
        ↓
Data Source (Prometheus, Loki, SQL, etc.)
```

### Components

## 3.1 Grafana Server

* Web application
* Handles authentication
* Executes queries
* Renders dashboards

## 3.2 Data Sources

External systems where data is stored.

Common examples:

* Prometheus
* Loki
* PostgreSQL
* MySQL
* InfluxDB
* Elasticsearch

---

# 4. Installing Grafana (Linux Example)

```bash
sudo apt update
sudo apt install grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

Access in browser:

```
http://localhost:3000
```

Default credentials:

* admin / admin

Change password immediately after first login.

---

# 5. Understanding the Grafana Interface

Main sections:

* Dashboards
* Explore
* Alerting
* Connections (Data Sources)
* Administration

---

# 6. Data Sources in Detail

A data source tells Grafana **where to get data from**.

When adding a data source, you typically configure:

* URL
* Authentication
* Database name (if SQL)
* Access mode
* TLS settings

After configuration, use **Save & Test** to verify connectivity.

---

# 7. Prometheus Integration

Prometheus is a monitoring and alerting toolkit that collects metrics from configured targets.

## 7.1 How Prometheus Works

1. Prometheus scrapes metrics from exporters.
2. Metrics are stored as time-series data.
3. Grafana queries Prometheus using PromQL.

---

## 7.2 Node Exporter

Node Exporter collects system-level metrics such as:

* CPU
* Memory
* Disk
* Network
* File system

Architecture:

```
Node Exporter → Prometheus → Grafana
```

---

# 8. PromQL Basics

PromQL is the query language used by Prometheus.

## 8.1 Instant Vector

Returns current value:

```
node_cpu_seconds_total
```

## 8.2 Range Vector

Returns values over time:

```
node_cpu_seconds_total[5m]
```

## 8.3 Rate Function

Calculates per-second average increase:

```
rate(node_cpu_seconds_total[5m])
```

---

## 8.4 CPU Usage Calculation

```
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

Explanation:

* `mode="idle"` filters idle CPU time.
* `rate()` calculates change over 5 minutes.
* Subtract from 100 to get usage.

---

# 9. Creating Dashboards

## 9.1 Dashboard

A dashboard is a collection of panels.

## 9.2 Panel

A panel is a single visualization.

Panel types:

* Time series
* Stat
* Gauge
* Bar chart
* Table
* Pie chart
* Heatmap

---

## 9.3 Steps to Create a Panel

1. Create Dashboard
2. Add Panel
3. Select Data Source
4. Write Query
5. Choose Visualization
6. Configure axes and legend
7. Save

---

# 10. Visualization Concepts

## 10.1 Time Series

Used for metrics over time.

X-axis: Time
Y-axis: Metric value

Best for:

* CPU usage
* Memory usage
* Request rates

---

## 10.2 Stat Panel

Shows a single value.

Best for:

* Current CPU %
* Active users
* Error count

---

## 10.3 Gauge

Displays value against threshold.

Useful for:

* Disk usage
* Temperature
* Resource capacity

---

# 11. Dashboard Variables

Variables allow dashboards to be dynamic.

Example:

```
label_values(node_cpu_seconds_total, instance)
```

This creates a dropdown of available instances.

Use in query:

```
rate(node_cpu_seconds_total{instance="$instance"}[5m])
```

Benefits:

* Single dashboard for multiple servers
* Interactive filtering
* Cleaner UI

---

# 12. Loki for Logs

Loki is a log aggregation system designed to work with Grafana.

## 12.1 Loki Architecture

```
Application → Promtail → Loki → Grafana
```

* Promtail ships logs
* Loki stores logs
* Grafana queries logs

---

## 12.2 Log Query Example

```
{job="varlogs"} |= "error"
```

* `{}` selects label
* `|=` filters log lines containing text

---

# 13. Alerting

Grafana can create alert rules based on queries.

Alert workflow:

```
Query → Condition → Evaluation → Notification
```

## 13.1 Key Concepts

* Alert rule
* Evaluation interval
* Threshold
* Contact point
* Notification policy

---

## 13.2 Example Alert

Condition:
CPU usage > 80% for 5 minutes

If condition remains true during evaluation window → Alert fires.

---

# 14. User Management

Roles:

* Admin — full access
* Editor — create dashboards
* Viewer — read-only

Best practice:

* Limit admin accounts
* Use strong passwords
* Enable HTTPS

---

# 15. Performance Optimization

Avoid:

* Very long time ranges
* High-cardinality queries
* Complex nested queries

Use:

* Recording rules in Prometheus
* Reasonable refresh intervals
* Label filtering

---

# 16. Folder Organization

Organize dashboards by:

* Environment (Production, Staging)
* Application
* Team

This improves maintainability.

---

# 17. Real-World Monitoring Example

Infrastructure Monitoring Dashboard:

Panels:

* CPU usage
* Memory usage
* Disk usage
* Network throughput
* Load average

Application Monitoring Dashboard:

Panels:

* Request rate
* Error rate
* Latency
* Database connections

---

# 18. Correlating Metrics and Logs

Example:

1. CPU spike observed.
2. Check logs in Loki.
3. Find error entries.
4. Identify root cause.

This is observability in practice.

---

# 19. Security Best Practices

* Disable anonymous access
* Use HTTPS
* Restrict admin rights
* Use strong authentication
* Backup dashboards regularly

---

# 20. Summary

Grafana is:

* A visualization and observability platform
* Used to monitor infrastructure and applications
* Works with multiple data sources
* Supports dashboards, alerting, and logs
* Central tool in modern DevOps environments

---

