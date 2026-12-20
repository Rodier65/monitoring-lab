# 📊 Observability Lab

> Centralized **metrics, logs, traces and email alerting** for a Linux VPS, Docker containers and an instrumented app — all in one Grafana.

![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana_12-F46800?logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F5A800?logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?logo=opentelemetry&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)

![Grafana dashboard](docs/grafana-dashboard.png)

## ✨ Highlights

- 🟢 **Metrics** — host (Node Exporter), containers (cAdvisor) and app `/metrics` in Prometheus
- 🟠 **Logs** — every Docker container's logs shipped by Grafana Alloy to Loki
- 🟣 **Traces** — Flask → OpenTelemetry Collector → Tempo ([opentelemetry-lab](https://github.com/Rodier65/opentelemetry-lab))
- 🔴 **Alerts** — Prometheus rules → Alertmanager → email via Brevo SMTP (TLS), **tested end to end**
- 📈 **3 dashboards** — Infrastructure · Containers · App (request rate, 5xx, latency P50/P95/P99)
- 🔐 **Secure config** — secrets outside Git, read-only mounts, changes only via Pull Request

## 🏗️ Architecture

![Observability Lab Architecture](docs/architecture.png)

| Signal | Pipeline | Answers |
|---|---|---|
| 🟢 Metrics | Node Exporter · cAdvisor · Flask → **Prometheus** | *Is something overloaded or slow?* |
| 🟠 Logs | Docker → **Alloy** → **Loki** | *What exactly happened?* |
| 🟣 Traces | Flask → **OTel Collector** → **Tempo** | *Where does a request lose time?* |
| 🔴 Alerts | Prometheus → **Alertmanager** → Brevo | *Who must know right now?* |
| 🌐 Access | Internet → **Nginx** → Grafana (`127.0.0.1:3000`) | *Single public entry point* |

The app, Collector and Tempo live in a [separate repo](https://github.com/Rodier65/opentelemetry-lab); both stacks share the Docker network `applications-network`.

## 🚨 Alerting

| Alert | Condition | Severity |
|---|---|---|
| `NodeExporterDown` | exporter unreachable > 1 min | critical |
| `HighContainerCPUUsage` | container > 80 % of one core for 5 min | warning |

**Validated:** rules checked with `promtool` → CPU stress container → alert `firing` → Alertmanager → email received via Brevo.

![Alertmanager firing](docs/alertmanager-firing.png)

## 🚀 Quick start

```bash
docker network create applications-network   # once
for s in loki alloy prometheus alertmanager; do
  docker compose -f "$s/docker-compose.yml" up -d
done
docker compose up -d                          # Grafana + cAdvisor
```

> Alertmanager needs the Brevo SMTP secret file at its configured path — never commit it.

## 📁 Structure

```text
monitoring-lab/
├── alertmanager/   alertmanager.yml · docker-compose.yml
├── alloy/          config.alloy · docker-compose.yml
├── loki/           docker-compose.yml
├── prometheus/     prometheus.yml · rules/alerts.yml · docker-compose.yml
├── docs/           architecture.png · grafana-dashboard.png · alertmanager-firing.png
└── docker-compose.yml   # Grafana + cAdvisor
```
## Infrastructure Monitoring Dashboard

The Infrastructure Overview dashboard provides real-time visibility into VPS resources.

![Infrastructure Overview](docs/infrastructure-overview.png)

### Monitored metrics

- **CPU Usage:** CPU utilization.
- **RAM Usage:** Memory utilization.
- **Disk Usage:** Root filesystem (`/`) utilization.
- **Network Traffic:** Incoming (Receive) and outgoing (Transmit) traffic.
- **System Load:** Load averages over 1, 5 and 15 minutes.


## 🔭 Roadmap

- [ ] HTTPS for Grafana (Let's Encrypt)
- [ ] Dashboards & datasources as code
- [ ] GitOps with Argo CD
- [ ] Kubernetes / EKS monitoring
- [ ] Integration with the BMI cloud-native platform

---

👤 **Clin Rodier Motchimie** — DevOps / Cloud Engineer · [GitHub](https://github.com/Rodier65) · [lacasadevops.de](https://lacasadevops.de)