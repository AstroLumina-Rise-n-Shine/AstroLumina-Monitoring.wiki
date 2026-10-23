# Stack

## Components

| Component | Chart / source | Notes |
|---|---|---|
| Prometheus, Grafana, Alertmanager, exporters | `kube-prometheus-stack` (prometheus-community), release `monitoring`, namespace `monitoring` | Values: 1-minute scrape + evaluation, `retention: 1d`, `retentionSize: 8GB`, Prometheus 300m CPU / 1Gi mem requests, PVC-backed storage |
| Storage backend | Rancher `local-path-provisioner` | The cluster ships **zero** StorageClasses; installed once per cluster rebuild. Volumes live on the node's own disk and survive pod restarts and full VM reboots; honest lab trade-off — node-local, so a rescheduled pod leaves old data behind (real prod would use network storage + remote write) |
| PVCs | Prometheus 10Gi, Alertmanager 2Gi, Grafana 5Gi | All `storageClassName: local-path`, `ReadWriteOnce` |
| Custom metrics | `prometheus-adapter` standalone chart (`prometheus-community/prometheus-adapter`, **version 5.3.0**) | kube-prometheus-stack 9x+ no longer bundles an adapter subchart — nesting it in the stack values silently does nothing; hence a separate release |
| Turndown safety | — | `helm uninstall` deletes workloads but **not** the PVCs; data survives until `kubectl delete pvc --all -n monitoring` |

## Metrics sources

- The three Node APIs (astrology, booking, payment) expose `GET /metrics` via `@prometheus-io/client`: Node.js defaults plus `http_requests_total` and `http_request_duration_seconds`, all carrying a constant `service="<api>"` label.
- The frontend serves static files through Nginx; on staging/production it also runs the **nginx-prometheus-exporter sidecar**: `stub_status` (localhost-only) re-exposed as `nginx_http_requests_total` / `nginx_connections_*` on the `metrics` port (9113) of the same `*-live` Service.
- Development runs **no monitoring stack at all by design** (ArgoCD alone).

## Data flow

```mermaid
flowchart LR
    subgraph APPS["App namespaces (staging/production)"]
        API["APIs<br/>GET /metrics<br/>(service label)"]
        FE["frontend *-live Service<br/>nginx-exporter sidecar :9113"]
    end
    subgraph MON["monitoring namespace"]
        SM["ServiceMonitors<br/>(release: monitoring, honorLabels)"]
        PR["Prometheus"]
        AD["prometheus-adapter"]
        GR["Grafana"]
        AL["Alertmanager"]
    end
    SM -->|"discovers targets<br/>via *-live Services"| API
    SM --> FE
    API -->|"30s scrape"| PR
    FE -->|"30s scrape"| PR
    PR --> AGG["custom.metrics.k8s.io/v1beta1<br/>api_requests_per_minute /<br/>frontend_requests_per_minute"]
    PR --> GR
    PR --> AL
    AD -->|"reads rules"| PR
    GR --- CM["Dashboards<br/>(ConfigMaps grafana_dashboard=1)"]
```

## ServiceMonitor wiring (`servicemonitors/`, `kubectl apply -k servicemonitors/`)

- One file per environment (`staging.yaml`, `production.yaml`); four monitors per environment — `astrology-api`, `booking-api`, `payment-api`, `frontend` (the frontend monitor targets the `metrics` port so a missing exporter target is easy to spot on the targets page).
- Each carries the **`release: monitoring`** label required by the Prometheus `serviceMonitorSelector` (chart default for a release named `monitoring`); without it Prometheus ignores the object.
- Staging/production target the `*-live` Services so scrapes survive blue/green flips.
- `interval: 30s`; **`honorLabels: true` on purpose** — each API stamps its own `service="<api>"` label, and with the default `false` the Operator's target label wins and the app's label is renamed to `exported_service`, silently breaking every dashboard/HPA query filtering on it.
- Pickup is automatic at the next discovery refresh (1–2 minutes), no restart needed.

## Custom metrics + HPA (`values-prometheus-adapter.yaml`)

| Metric | Definition | Consumer |
|---|---|---|
| `api_requests_per_minute` | `sum by (namespace, pod) (rate(http_requests_total{route!="/health"}[2m])) * 60` — the `/health` filter stops probes pinning replicas | astrology / booking / payment HPAs, target **20 requests/minute per pod** |
| `frontend_requests_per_minute` | `sum by (namespace, pod) (rate(nginx_http_requests_total[2m])) * 60` — counts everything Nginx sees (kubelet probes ~6/min floor, well below target, so idle pods don't scale) | frontend HPA, target 20 requests/minute per pod |

Resources: requests 100m/128Mi, limits 500m/512Mi — the first live run was OOMKilled under 250m/192Mi while HPAs depended on the metrics API. Probes are widened (10s timeout, failureThreshold 6) because `/healthz` is served by the same busy process answering metric queries.

## Grafana dashboards (`dashboards/`, `kubectl apply -k dashboards/`)

ConfigMaps labeled `grafana_dashboard: "1"` (annotation `grafana_folder: AstroLumina`); the Grafana sidecar auto-loads them into the "AstroLumina" folder. Four dashboards — `frontend`, `astrology API`, `booking API`, `payment API`:

- API dashboards: HPA replicas, pod readiness, request rate per pod/total (excluding `/health`), request mix by status, 5xx ratio, latency (p50/p95/p99), top routes, CPU/memory per pod, restart count over 1h.
- Frontend dashboard: HPA replicas, pod readiness, CPU/memory, restarts, requests per minute per pod and active connections (from the nginx-exporter sidecar).

## UI exposure (Traefik)

- `grafana.k8s.astrolumina.ro` and `prometheus.k8s.astrolumina.ro` on the `websecure` entryPoint with `tls: {}` — Traefik's default self-signed cert (no public DNS ⇒ no Let's Encrypt); HTTP is deliberately **not** served.
- Grafana keeps its own login (`admin` + the `GRAFANA_ADMIN_PASSWORD` passed at install); Prometheus has no login, so it gets a Traefik basicAuth middleware backed by the imperative `prometheus-auth` Secret (`PROMETHEUS_AUTH`, full `htpasswd` line form).
