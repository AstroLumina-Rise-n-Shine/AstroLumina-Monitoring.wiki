# AstroLumina Monitoring Wiki

Prometheus + Grafana observability for the AstroLumina Kubernetes lab: the `kube-prometheus-stack` Helm release (Prometheus, Grafana, Alertmanager, node-exporter, kube-state-metrics) in the `monitoring` namespace, per-environment ServiceMonitors scrapes of the three Node APIs and the Nginx frontend exporter, standalone `prometheus-adapter` custom metrics feeding the HPA scaling signal, and the four AstroLumina Grafana dashboards.

The repository README points here. Operational content is organized into the
stack overview and runbooks below, including the complete installation guide.

## Pages

| Page | Purpose |
|---|---|
| [Stack](Stack) | Components, storage, routing, scrape wiring, custom metrics, dashboards |
| [Runbooks](Runbooks) | Step-by-step install, day-2 operations, verification, starter queries |
| [Full-Runbook](Full-Runbook) | Complete migrated installation and operations guide |

## Related repositories

- [AstroLumina-Kubernetes](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Kubernetes) / [AstroLumina-Helm](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Helm) — workloads whose Deployments expose `/metrics` and `secrets.doppler.com/reload`
- [AstroLumina-ArgoCD wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-ArgoCD/wiki/Bootstrap) — same cluster, same Doppler/Traefik patterns
- [AstroLumina-Ansible wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Ansible/wiki/Provisioning) — the RKE2 cluster this stack runs on
