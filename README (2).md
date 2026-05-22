# Kubernetes Observability Stack
# Prometheus + Grafana + Alertmanager

## Directory Structure

```
k8s-observability/
├── namespace/
│   └── namespace-rbac.yaml         # Namespace, ServiceAccounts, RBAC
├── prometheus/
│   ├── config/
│   │   └── prometheus.yml          # Scrape configs + service discovery
│   ├── rules/
│   │   └── k8s-alerts.yaml         # Alerting rules (nodes, pods, deployments, PVCs)
│   └── prometheus-deploy.yaml      # Deployment, Service, PVC
├── alertmanager/
│   └── alertmanager.yaml           # Config Secret + Deployment + Service
├── node-exporter/
│   └── node-exporter.yaml          # DaemonSet (all nodes) + headless Service
├── kube-state-metrics/
│   └── kube-state-metrics.yaml     # Deployment + Service
├── grafana/
│   ├── grafana-deploy.yaml         # Deployment, PVC, Service + provisioning ConfigMaps
│   └── dashboards/
│       └── k8s-cluster-overview.json
├── ingress/
│   └── ingress.yaml                # Grafana Ingress (nginx + TLS)
└── helm-values.yaml                # One-shot Helm install (recommended)
```

---

## Option A — Helm (Recommended, Production)

```bash
# 1. Add chart repo
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
helm repo update

# 2. Edit helm-values.yaml:
#    - Set slack webhook URL
#    - Set PagerDuty key
#    - Set grafana.example.com domain
#    - Set storageClassName for your cluster

# 3. Install
helm upgrade --install kube-prometheus-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --values helm-values.yaml \
  --wait \
  --timeout 10m

# 4. Access Grafana
kubectl port-forward svc/kube-prometheus-stack-grafana 3000:80 -n monitoring
# open http://localhost:3000 (admin / changeme)
```

---

## Option B — Raw YAML (Fine-grained control)

```bash
# Apply in order
kubectl apply -f namespace/namespace-rbac.yaml

# Build ConfigMaps from files
kubectl create configmap prometheus-config \
  --from-file=prometheus.yml=prometheus/config/prometheus.yml \
  -n monitoring --dry-run=client -o yaml | kubectl apply -f -

kubectl create configmap prometheus-rules \
  --from-file=k8s-alerts.yaml=prometheus/rules/k8s-alerts.yaml \
  -n monitoring --dry-run=client -o yaml | kubectl apply -f -

kubectl apply -f prometheus/prometheus-deploy.yaml
kubectl apply -f alertmanager/alertmanager.yaml
kubectl apply -f node-exporter/node-exporter.yaml
kubectl apply -f kube-state-metrics/kube-state-metrics.yaml

# Build Grafana dashboard ConfigMap
kubectl create configmap grafana-dashboards \
  --from-file=grafana/dashboards/ \
  -n monitoring --dry-run=client -o yaml \
  | kubectl label --local -f - grafana_dashboard=1 \
    --dry-run=client -o yaml | kubectl apply -f -

kubectl apply -f grafana/grafana-deploy.yaml
kubectl apply -f ingress/ingress.yaml
```

---

## Key Prometheus Queries (PromQL)

```promql
# Node CPU usage %
(1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))) * 100

# Node memory usage %
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# Pod restart rate (last 15m)
rate(kube_pod_container_status_restarts_total[15m]) * 60 * 15

# Container CPU throttling
rate(container_cpu_cfs_throttled_seconds_total[5m])
/ rate(container_cpu_cfs_periods_total[5m])

# Memory vs limit
container_memory_working_set_bytes
/ container_spec_memory_limit_bytes

# HTTP request rate (if app exposes http_requests_total)
sum(rate(http_requests_total{job="my-app"}[5m])) by (status_code)

# HTTP error rate
sum(rate(http_requests_total{status_code=~"5.."}[5m]))
/ sum(rate(http_requests_total[5m])) * 100

# P99 latency
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket{job="my-app"}[5m])) by (le)
)
```

---

## Annotate Your App Pods for Auto-Scraping

```yaml
metadata:
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8080"       # your metrics port
    prometheus.io/path: "/metrics"   # default, can omit
```

---

## Grafana Dashboard IDs (import from grafana.com)

| Dashboard | ID |
|---|---|
| Kubernetes Cluster Overview | 7249 |
| Node Exporter Full | 1860 |
| Kubernetes Pod Resources | 6879 |
| Kubernetes Namespace Resources | 7187 |
| Alertmanager | 9578 |
| Kubernetes PVC | 13646 |

Import: Grafana → Dashboards → Import → Enter ID

---

## Useful Commands

```bash
# Reload prometheus config without restart
curl -X POST http://localhost:9090/-/reload

# Check scrape targets
kubectl port-forward svc/prometheus 9090:9090 -n monitoring
# http://localhost:9090/targets

# Check alertmanager config
kubectl port-forward svc/alertmanager 9093:9093 -n monitoring
# http://localhost:9093

# Watch pod metrics in real-time
kubectl top pods -n <namespace> --sort-by=memory

# Check PVC usage
kubectl exec -n monitoring prometheus-0 -- \
  df -h /prometheus
```
