# Runbooks

Run on the laptop with the Doppler exports done; `kubectl` runs on the control plane (`$K8S_CP_CONN`).

## Step 0 — Storage backend (once per cluster rebuild)

```bash
ssh "$K8S_CP_CONN" -- "kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml"
ssh "$K8S_CP_CONN" -- "kubectl -n local-path-storage rollout status deploy/local-path-provisioner && kubectl get storageclass"
# expect: local-path ... (default)
```

## Step 1 — Values file on the CP

```bash
ssh "$K8S_CP_CONN" -- "cat > ~/monitoring-values.yaml <<'EOF'
prometheus:
  prometheusSpec:
    scrapeInterval: 1m
    evaluationInterval: 1m
    retention: 1d
    retentionSize: 8GB
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: local-path
          accessModes: [ReadWriteOnce]
          resources: { requests: { storage: 10Gi } }
    resources: { requests: { cpu: 300m, memory: 1Gi } }
alertmanager:
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: local-path
          accessModes: [ReadWriteOnce]
          resources: { requests: { storage: 2Gi } }
grafana:
  persistence:
    enabled: true
    storageClassName: local-path
    size: 5Gi
EOF"
```

(Sizing math at this scale — ~50 targets, 60s scrape: ~1–3 GB/day into Prometheus.)

## Step 2 — Install the release

```bash
# Helm CLI first (RKE2 ships the controller, not the CLI)
ssh "$K8S_CP_CONN" -- "helm version >/dev/null 2>&1 || curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash"

# Grafana admin password from Doppler, passed per-server (`helm` takes it in PLAINTEXT — it bcrypt-hashes internally).
# If a value contains `$`, pre-escape it exactly like the Traefik dashboard hash: ESCAPED=${VAR//$/\$}.
export GRAFANA_ADMIN=$(doppler secrets get GRAFANA_ADMIN_PASSWORD --plain --project astrolumina --config prd)
ssh "$K8S_CP_CONN" -- "helm repo add prometheus-community https://prometheus-community.github.io/helm-charts && helm repo update"
ssh "$K8S_CP_CONN" -- 'helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace -f ~/monitoring-values.yaml --set grafana.adminPassword='"$GRAFANA_ADMIN"
unset GRAFANA_ADMIN
```

## Step 3 — Expose both UIs through Traefik

`/etc/hosts` on the laptop:

```
192.168.122.11 prometheus.k8s.astrolumina.ro
192.168.122.11 grafana.k8s.astrolumina.ro
```

Prometheus needs its basicAuth Secret (full `htpasswd` line in the `users` key, from `PROMETHEUS_AUTH`) **before** the routes:

```bash
export PROMETHEUS_AUTH=$(doppler secrets get PROMETHEUS_AUTH --plain --project astrolumina --config prd)
ESCAPED_AUTH=${PROMETHEUS_AUTH//$/\$}
ssh "$K8S_CP_CONN" -- 'kubectl create secret generic prometheus-auth -n monitoring --from-literal=users='"$ESCAPED_AUTH"' --dry-run=client -o yaml | kubectl apply -f -'
unset PROMETHEUS_AUTH ESCAPED_AUTH
```

The `IngressRoute`s + basicAuth `Middleware` (Grafana route deliberately has no basicAuth — its own login is the gate) are written locally with a quoted `'EOF'` heredoc and piped over SSH: `cat /tmp/monitoring-routes.yaml | ssh "$K8S_CP_CONN" -- "kubectl apply -f -"`. The full YAML is in the [Full-Runbook](Full-Runbook) (Step 3). Then open:

- `http://grafana.k8s.astrolumina.ro` — `admin` + Doppler password in plaintext form; preinstalled dashboards under "Kubernetes / Compute Resources / Cluster" plus the AstroLumina folder.
- `http://prometheus.k8s.astrolumina.ro` — same password via Traefik basicAuth; Status → Targets shows what gets scraped.

Fallback only (proves pods serve even if Traefik misbehaves):

```bash
ssh -L 3000:localhost:3000 "$K8S_CP_CONN" -- kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

## Step 4 — Verify

```bash
ssh "$K8S_CP_CONN" -- "kubectl get pods -n monitoring"
ssh "$K8S_CP_CONN" -- "kubectl get ingressroute -n monitoring"
```

Wait for `Running` on all pods (1–2 minutes on first image pull).

## Step 5 — Application metrics + custom metrics + dashboards

```bash
# On the CP, from the repo root:
kubectl apply -k servicemonitors/    # scrapes: pickup within 1-2 minutes
kubectl apply -k dashboards/         # Grafana dashboards (AstroLumina folder)

# prometheus-adapter: standalone release — version 5.3.0 pinned
helm upgrade --install prometheus-adapter prometheus-community/prometheus-adapter \
  -n monitoring -f values-prometheus-adapter.yaml --version 5.3.0

# Verify the aggregated API and per-pod metrics
kubectl get apiservice v1beta1.custom.metrics.k8s.io        # must become Available=True (~30-60s)
kubectl get --raw /apis/custom.metrics.k8s.io/v1beta1/namespaces/astrolumina-production/pods/*/api_requests_per_minute
kubectl get --raw /apis/custom.metrics.k8s.io/v1beta1/namespaces/astrolumina-production/pods/*/frontend_requests_per_minute
```

## Day-2 operations

- `helm upgrade` after editing values; `helm rollback` if something breaks.
- `helm uninstall monitoring -n monitoring` deletes workloads but **not** the PVCs — data survives (that is a feature here); for a clean slate: `kubectl delete pvc --all -n monitoring`.
- **Grafana admin password reset:** the `--set grafana.adminPassword` value is only consumed on a FRESH database — the old hash lives in Grafana's sqlite DB on the `monitoring-grafana` PVC, so patching the Secret alone changes nothing at login. Full reset: patch the Secret, scale the deploy to 0, delete the PVC, re-create it manually (same 5Gi `local-path` RWO claim — chart PVCs do NOT auto-recreate), scale back to 1; force-delete a pod stuck `Terminating` with `kubectl delete pod <name> -n monitoring --force --grace-period=0`.

## Starter queries

```promql
# Request rate per service (all envs)
sum by (service) (rate(http_requests_total[5m]))

# 95th-percentile latency per route (production booking)
histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{service="booking-api"}[5m])))

# Error ratio per service
sum by (service) (rate(http_requests_total{status=~"5.."}[5m]))
/
sum by (service) (rate(http_requests_total[5m]))
```

## CI

`ci.yml` runs on every push/PR: `yamllint` 1.38.0 over `servicemonitors`; `kustomize build servicemonitors` (kustomize v5.8.2, artifact kept); `kubeconform` v0.8.0 strict schema check (ServiceMonitor skipped — the CRD is served by kube-prometheus-stack, no public schema); Trivy config scan (advisory, `exit-code: 0`, SARIF to the Security tab); Gitleaks v8.30.1 full-history.
