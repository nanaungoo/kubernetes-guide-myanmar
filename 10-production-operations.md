# Module 10: Production & Operations 🔴 Advanced

---

## High Availability (HA) Cluster

### HA Control Plane

Production environment အတွက် control plane ကို multi-node ဖြင့် deploy လုပ်ပါ:

```
Load Balancer
    ├── Control Plane 1 (etcd, kube-apiserver, scheduler, controller-manager)
    ├── Control Plane 2 (etcd, kube-apiserver, scheduler, controller-manager)
    └── Control Plane 3 (etcd, kube-apiserver, scheduler, controller-manager)
```

### etcd Cluster

```bash
# kubeadm ဖြင့် HA cluster init
sudo kubeadm init --control-plane-endpoint "lb.example.com:6443" --upload-certs
```

---

## Helm (Package Manager)

Helm သည် Kubernetes application များကို package / deploy လုပ်ပေးပါသည်။

### Install

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### Basic Commands

```bash
# Repo add
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Chart search
helm search repo nginx

# Install
helm install my-release bitnami/nginx -n web --create-namespace

# List
helm list -A

# Upgrade
helm upgrade my-release bitnami/nginx --set replicaCount=3

# Rollback
helm rollback my-release 1

# Uninstall
helm uninstall my-release -n web
```

### Custom values.yaml

```yaml
replicaCount: 3
image:
  repository: nginx
  tag: "1.25"
service:
  type: ClusterIP
  port: 80
resources:
  limits:
    cpu: 500m
    memory: 256Mi
```

```bash
helm install my-release bitnami/nginx -f values.yaml
```

---

## GitOps (ArgoCD / Flux)

Git repository ကို single source of truth အဖြစ် အသုံးပြုပြီး cluster state ကို manage လုပ်ခြင်း:

### ArgoCD Install

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### Application YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/user/k8s-manifests.git
    targetRevision: main
    path: apps/my-app
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## CI/CD Pipeline

### GitHub Actions Example

```yaml
name: Deploy to Kubernetes
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build & Push Image
        run: |
          docker build -t my-registry.com/my-app:${{ github.sha }} .
          docker push my-registry.com/my-app:${{ github.sha }}

      - name: Deploy to K8s
        run: |
          kubectl set image deployment/my-app \
            my-app=my-registry.com/my-app:${{ github.sha }} \
            -n production
```

---

## Backup & Disaster Recovery

### etcd Backup

```bash
# etcd snapshot backup
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Restore
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db
```

### Velero (Cluster Backup)

```bash
# Install
velero install \
  --provider aws \
  --bucket my-backup-bucket \
  --secret-file ./credentials-velero

# Backup
velero backup create my-backup --include-namespaces production

# Restore
velero restore create --from-backup my-backup
```

---

## Troubleshooting

### Common Issues

```bash
# Pod Pending
kubectl describe pod my-pod | grep -A 5 "Events:"

# Pod CrashLoopBackOff
kubectl logs my-pod --previous
kubectl describe pod my-pod | grep "Last State"

# Service not reachable
kubectl get endpoints my-service
kubectl describe service my-service

# Node NotReady
kubectl describe node my-node | grep -A 10 "Conditions:"
journalctl -u kubelet -f
```

### Debug Flowchart

```
Pod အလုပ်မလုပ်
├── kubectl get pod → Status ကြည့်
│   ├── Pending → Events ကြည့် (resource/affinity issue)
│   ├── CrashLoopBackOff → Logs ကြည့် (app error)
│   ├── ImagePullBackOff → Image name/tag စစ်
│   └── OOMKilled → Memory limit တိုးပါ
├── kubectl describe pod → Events အသေးစိတ်ကြည့်
└── kubectl logs → Application log ကြည့်
```

---

## Cluster Upgrade

```bash
# kubeadm upgrade
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.32.0

# kubelet upgrade
sudo apt-get update && sudo apt-get install -y kubelet=1.32.0-*
sudo systemctl daemon-reload && sudo systemctl restart kubelet

# Drain/uncordon node
kubectl drain node1 --ignore-daemonsets
# Upgrade node...
kubectl uncordon node1
```

---

## Production Checklist

### Infrastructure
- [ ] HA control plane (3+ nodes)
- [ ] etcd backup scheduled
- [ ] Load balancer for API server
- [ ] Separate node pool for system workloads

### Security
- [ ] RBAC configured
- [ ] NetworkPolicy enforced
- [ ] Pod Security Standards (restricted)
- [ ] Secret encryption at rest
- [ ] Audit logging enabled

### Operations
- [ ] Monitoring (Prometheus + Grafana)
- [ ] Centralized logging (EFK/PLG)
- [ ] Alerting configured
- [ ] CI/CD pipeline
- [ ] GitOps (ArgoCD/Flux)
- [ ] Backup & restore tested

### Performance
- [ ] Resource requests/limits set
- [ ] HPA configured
- [ ] PDB configured
- [ ] Node autoscaler (cloud)

---

## 🎓 Learning Path Complete!

Congratulations! သင်သည် Kubernetes learning path ကို ပြီးမြောက်ပြီ ဖြစ်ပါသည်။

### ဆက်လက်လေ့လာရန်

- **Documentation:** https://kubernetes.io/docs/
- **Tutorials:** https://kubernetes.io/docs/tutorials/
- **API Reference:** https://kubernetes.io/docs/reference/kubernetes-api/
- **Community:** https://kubernetes.io/community/
- **CNCF:** https://www.cncf.io/

---

*ဤ Learning Path ကို Kubernetes documentation (https://kubernetes.io/docs/) ၏ အချက်အလက်များအပေါ် အခြေခံ၍ ရေးသားထားပါသည်။*
