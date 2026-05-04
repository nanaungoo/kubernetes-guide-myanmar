# Module 06: Scheduling & Resource Management 🟡 Intermediate

---

## kube-scheduler

**kube-scheduler** သည် pod ကို node တစ်ခုပေါ်တွင် assign လုပ်ပေးပါသည်။ Scheduling decision သည်:
- Resource requirement
- Node constraint
- Affinity/Anti-affinity rule
- Taint/Toleration

အပေါ် မူတည်ပါသည်။

---

## Node Selector

Node label ဖြင့် pod ကို specific node ပေါ်တွင် schedule လုပ်ခြင်း:

```yaml
spec:
  nodeSelector:
    disktype: ssd
    gpu: "true"
```

```bash
# Node label ထည့်ခြင်း
kubectl label nodes node1 disktype=ssd
kubectl label nodes node1 gpu=true
```

---

## Node Affinity

ပိုမို advanced node selection rule များ:

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:    # Hard requirement
        nodeSelectorTerms:
          - matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values:
                  - amd64
                  - arm64
      preferredDuringSchedulingIgnoredDuringExecution:   # Soft preference
        - weight: 100
          preference:
            matchExpressions:
              - key: zone
                operator: In
                values:
                  - us-east-1a
```

---

## Pod Affinity & Anti-Affinity

Pod များကို အခြား pod များနှင့် အတူတကွ သို့မဟုတ် ခွဲခြား schedule လုပ်ခြင်း:

```yaml
spec:
  affinity:
    podAffinity:                    # Same node as related pod
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - cache
          topologyKey: kubernetes.io/hostname
    podAntiAffinity:                # Different node from related pod
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchExpressions:
                - key: app
                  operator: In
                  values:
                    - web
            topologyKey: kubernetes.io/hostname
```

---

## Taint & Toleration

**Taint** သည် node ကို "pod မခွင့်ပြု" ဟု mark လုပ်ပါသည်။ **Toleration** ဖြင့် taint ကို accept လုပ်သော pod များသာ schedule ဖြစ်ပါသည်။

```bash
# Taint ထည့်ခြင်း
kubectl taint nodes node1 key=value:NoSchedule

# Taint ဖယ်ရှားခြင်း
kubectl taint nodes node1 key=value:NoSchedule-
```

### Toleration

```yaml
spec:
  tolerations:
    - key: "key"
      operator: "Equal"
      value: "value"
      effect: "NoSchedule"
    - key: "special"
      operator: "Exists"
      effect: "NoExecute"
      tolerationSeconds: 3600
```

### Taint Effect များ

| Effect | ရှင်းလင်းချက် |
|--------|----------------|
| `NoSchedule` | Pod အသစ်များ schedule မလုပ်ပါ |
| `PreferNoSchedule` | ဖြစ်နိုင်ပါက schedule မလုပ်ပါ |
| `NoExecute` | Existing pod များကိုပါ evict လုပ်ပါသည် |

---

## Horizontal Pod Autoscaler (HPA)

CPU/Memory usage ပေါ် မူတည်ပြီး pod replica အရေအတွက်ကို auto-scale လုပ်ပေးပါသည်။

### Prerequisites

Metrics Server install ထားရန်:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### HPA YAML

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

### kubectl ဖြင့်

```bash
# HPA ဖန်တီးခြင်း
kubectl autoscale deployment my-app --min=2 --max=10 --cpu-percent=70

# HPA status
kubectl get hpa
kubectl describe hpa my-app-hpa
```

---

## Vertical Pod Autoscaler (VPA)

Pod ၏ resource request/limit ကို auto-adjust လုပ်ပေးပါသည်။

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
      - containerName: my-app
        minAllowed:
          cpu: 100m
          memory: 128Mi
        maxAllowed:
          cpu: 2
          memory: 4Gi
```

---

## Priority Class

Pod priority ကို define လုပ်ပြီး resource contention ဖြစ်သောအခါ scheduling order ကို ထိန်းချုပ်ပေးပါသည်:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "High priority class for critical workloads"
```

---

## Pod Disruption Budget (PDB)

Maintenance / voluntary disruption အတွက် pod availability ကို ensure လုပ်ပေးပါသည်:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  minAvailable: 2        # အနည်းဆုံး 2 ခု available ရှိရမည်
  # maxUnavailable: 1    # သို့မဟုတ် 1 ခုသာ unavailable ဖြစ်နိုင်မည်
  selector:
    matchLabels:
      app: my-app
```

---

## Scheduling Decision Flow

```
Pod ဖန်တီး
    → Filter (node ရွေးချယ်)
        ├── Node Selector စစ်
        ├── Affinity rule စစ်
        ├── Taint/Toleration စစ်
        └── Resource available စစ်
    → Score (node အဆင့်သတ်မှတ်)
        ├── Resource balance
        ├── Affinity preference
        └── Topology spread
    → Bind (အကောင်းဆုံး node ရွေးပြီး assign)
```

---

**နောက် module:** [07 - Security & RBAC →](./07-security-rbac.md)
