# Module 09: Monitoring & Logging 🔴 Advanced

---

## Monitoring Stack

### Metrics Server

Built-in resource metrics (CPU, memory) collection:

```bash
# Install
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Usage
kubectl top nodes
kubectl top pods -n default
```

### Prometheus + Grafana

Production-grade monitoring stack:

```bash
# Helm ဖြင့် install
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```

### Key Metrics

| Metric | Description |
|--------|-------------|
| `container_cpu_usage_seconds_total` | CPU usage |
| `container_memory_working_set_bytes` | Memory usage |
| `kube_pod_status_phase` | Pod phase (Running/Pending/Failed) |
| `kube_node_status_condition` | Node health |
| `kube_deployment_status_replicas_available` | Available replicas |

### Custom Metrics (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  metrics:
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "100"
```

---

## Logging Architecture

### Logging Agent Pattern (DaemonSet)

```
Node → Fluentd/Fluent Bit (DaemonSet) → Elasticsearch/Loki → Kibana/Grafana
```

### EFK Stack (Elasticsearch + Fluentd + Kibana)

```bash
# Elasticsearch
helm install elasticsearch elastic/elasticsearch -n logging --create-namespace

# Fluentd
helm install fluentd bitnami/fluentd -n logging

# Kibana
helm install kibana elastic/kibana -n logging
```

### PLG Stack (Promtail + Loki + Grafana)

```bash
# Loki Stack
helm install loki grafana/loki-stack -n logging --create-namespace
```

### kubectl ဖြင့် Log

```bash
# Pod log
kubectl logs my-pod
kubectl logs my-pod -f                    # Follow
kubectl logs my-pod --previous            # Previous container
kubectl logs my-pod -c my-container       # Specific container

# Multi-pod log
kubectl logs -l app=my-app --all-containers

# Namespace log
kubectl logs -n production -l app=backend
```

---

## Dashboard (Web UI)

```bash
# Dashboard install
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml

# Access token ဖန်တီးခြင်း
kubectl create token -n kubernetes-dashboard kubernetes-dashboard

# Port forward
kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard 8443:443
```

Browser တွင် `https://localhost:8443` ကို ဖွင့်ပါ။

---

## kubectl Debug Tools

### Events

```bash
# Cluster events
kubectl get events --sort-by='.lastTimestamp'
kubectl get events -n production --field-selector type=Warning
```

### Resource Usage

```bash
# Node resource
kubectl describe nodes | grep -A 5 "Allocated resources"

# Pod resource
kubectl describe pod my-pod | grep -A 3 "Limits\|Requests"
```

### Debug Pod

```bash
# Debug pod (ephemeral container)
kubectl debug -it my-pod --image=busybox:1.36 --target=my-container

# Node debug
kubectl debug node/my-node -it --image=ubuntu
```

---

## Health Check Monitoring

```bash
# Pod health
kubectl get pods -o wide | grep -v Running

# Deployment status
kubectl rollout status deployment/my-app

# Endpoint check
kubectl get endpoints my-service

# Readiness/Liveness status
kubectl describe pod my-pod | grep -A 10 "Conditions:"
```

---

## Alerting (Prometheus AlertManager)

### AlertRule ဥပမာ

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: pod-alerts
spec:
  groups:
    - name: pod-health
      rules:
        - alert: PodCrashLooping
          expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Pod {{ $labels.pod }} is crash looping"
        - alert: PodNotReady
          expr: kube_pod_status_ready{condition="true"} == 0
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "Pod {{ $labels.pod }} is not ready"
        - alert: HighMemoryUsage
          expr: container_memory_working_set_bytes / container_spec_memory_limit_bytes > 0.9
          for: 5m
          labels:
            severity: warning
```

---

## Observability Best Practice

1. **Metrics** — Prometheus + Grafana ဖြင့် resource / application metrics
2. **Logging** — Centralized logging (EFK/PLG stack)
3. **Tracing** — Jaeger / Tempo ဖြင့် distributed tracing
4. **Dashboard** — Key metric များကို dashboard တွင် ပြပါ
5. **Alerting** — Critical issue အတွက် alert ထားပါ
6. **Retention** — Log/metric retention policy သတ်မှတ်ပါ

---

**နောက် module:** [10 - Production & Operations →](./10-production-operations.md)
