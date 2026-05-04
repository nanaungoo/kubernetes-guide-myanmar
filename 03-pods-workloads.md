# Module 03: Pods & Workloads 🟢 Beginner

---

## Pod ဆိုတာ ဘာလဲ?

**Pod** သည် Kubernetes ရှိ အသေးဆုံး deployable unit ဖြစ်ပါသည်။ Pod တစ်ခုတွင် container တစ်ခု သို့မဟုတ် တစ်ခုထက်ပို၍ ပါဝင်နိုင်ပါသည်။

### Pod Characteristics

- Pod တစ်ခုထဲရှိ container များသည် network namespace ကို share လုပ်ပါသည်
- တူညီသော Pod ထဲရှိ container များ `localhost` ဖြင့် ဆက်သွယ်နိုင်ပါသည်
- Pod သည် ephemeral ဖြစ်ပြီး ပြန်ဖန်တီးလို့ မရပါ (replaced, not repaired)

---

## Pod YAML Definition

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: my-app
    env: development
spec:
  containers:
    - name: nginx
      image: nginx:1.25
      ports:
        - containerPort: 80
      resources:
        requests:
          memory: "64Mi"
          cpu: "250m"
        limits:
          memory: "128Mi"
          cpu: "500m"
```

### kubectl ဖြင့် Pod Manage

```bash
# Pod ဖန်တီးခြင်း
kubectl apply -f pod.yaml

# Pod များကြည့်ခြင်း
kubectl get pods
kubectl get pods -o wide          # အသေးစိတ်
kubectl get pods --all-namespaces # namespace အားလုံး

# Pod detail ကြည့်ခြင်း
kubectl describe pod my-pod

# Pod log ကြည့်ခြင်း
kubectl logs my-pod
kubectl logs my-pod -f            # Follow (streaming)
kubectl logs my-pod -c container  # Specific container

# Pod ထဲသို့ shell ဝင်ခြင်း
kubectl exec -it my-pod -- /bin/bash
kubectl exec -it my-pod -- sh

# Pod ဖျက်ခြင်း
kubectl delete pod my-pod
```

---

## Deployment

**Deployment** သည် ReplicaSet ကို manage လုပ်ပြီး pod များကို declarative update ပေးပါသည်။ Stateless application အတွက် recommended ဖြစ်ပါသည်။

### Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: my-app
          image: my-app:1.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              memory: "128Mi"
              cpu: "250m"
            limits:
              memory: "256Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
```

### Deployment Commands

```bash
# Deployment ဖန်တီးခြင်း
kubectl apply -f deployment.yaml

# Deployment ကြည့်ခြင်း
kubectl get deployments
kubectl describe deployment my-app

# Replica count ပြောင်းခြင်း
kubectl scale deployment my-app --replicas=5

# Image update (rolling update)
kubectl set image deployment/my-app my-app=my-app:2.0

# Rollout status ကြည့်ခြင်း
kubectl rollout status deployment/my-app

# Rollback
kubectl rollout undo deployment/my-app
kubectl rollout undo deployment/my-app --to-revision=2

# Rollout history
kubectl rollout history deployment/my-app
```

---

## ReplicaSet

**ReplicaSet** သည် pod replica အရေအတွက်ကို maintain လုပ်ပေးပါသည်။ Deployment မှ auto-manage ဖြစ်ပါသည်။

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: my-app
          image: my-app:1.0
```

---

## Health Check (Probes)

| Probe | အလုပ် | Failure ဖြစ်ပါက |
|-------|-------|-----------------|
| **livenessProbe** | Container ရှင်/သေ စစ်ဆေးခြင်း | Container restart |
| **readinessProbe** | Traffic လက်ခံနိုင်/မနိုင် စစ်ဆေးခြင်း | Service endpoint မှ ဖယ်ရှားခြင်း |
| **startupProbe** | Application start ပြီး/မပြီး စစ်ဆေးခြင်း | Container restart |

### Probe Type များ

```yaml
# HTTP Probe
livenessProbe:
  httpGet:
    path: /health
    port: 8080

# TCP Probe
livenessProbe:
  tcpSocket:
    port: 3306

# Command Probe
livenessProbe:
  exec:
    command: ["cat", "/tmp/healthy"]
```

---

## Workload Resource အမျိုးအစားများ

| Resource | အသုံးပြုပုံ |
|----------|-------------|
| **Deployment** | Stateless application (web server, API) |
| **StatefulSet** | Stateful application (database, cache) |
| **DaemonSet** | Node တစ်ခုချင်းစီတွင် run (logging agent, monitoring) |
| **Job** | One-time task (batch job, migration) |
| **CronJob** | Scheduled task (backup, report) |

---

## Namespace

**Namespace** သည် cluster ထဲတွင် resource များကို logical group ခွဲပေးပါသည်။

```bash
# Namespace များကြည့်ခြင်း
kubectl get namespaces

# Namespace ဖန်တီးခြင်း
kubectl create namespace my-namespace

# Specific namespace ထဲတွင် resource ဖန်တီးခြင်း
kubectl apply -f deployment.yaml -n my-namespace

# Default namespace ပြောင်းခြင်း
kubectl config set-context --current --namespace=my-namespace
```

### Default Namespaces

| Namespace | အသုံးပြုပုံ |
|-----------|-------------|
| `default` | Resource မသတ်မှတ်ပါက default |
| `kube-system` | Kubernetes system component |
| `kube-public` | Public access resource |
| `kube-node-lease` | Node heartbeat data |

---

## Label & Selector

**Label** သည် object များကို identify / group လုပ်ပေးပါသည်။

```yaml
metadata:
  labels:
    app: my-app
    environment: production
    tier: frontend
```

### Label Selector

```bash
# Label ဖြင့် filter
kubectl get pods -l app=my-app
kubectl get pods -l environment=production,tier=frontend
```

---

**နောက် module:** [04 - Services & Networking →](./04-services-networking.md)
