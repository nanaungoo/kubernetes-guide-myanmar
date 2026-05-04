# Module 01: Introduction & Concepts 🟢 Beginner

---

## Kubernetes (K8s) ဆိုတာ ဘာလဲ?

**Kubernetes** (K8s ဟုလည်း ခေါ်ပါသည်) သည် **containerized workload နှင့် service များကို manage လုပ်သော open-source platform** ဖြစ်ပါသည်။ Google မှ ၂၀၁၄ ခုနှစ်တွင် open-source အဖြစ် ထုတ်ပေးခဲ့ပြီး ယခု CNCF (Cloud Native Computing Foundation) မှ ထိန်းချုပ်ပါသည်။

### Kubernetes ၏ အဓိက capability များ

| Feature | ရှင်းလင်းချက် |
|---------|----------------|
| **Service Discovery & Load Balancing** | Container ကို DNS / IP ဖြင့် expose ပြီး traffic ကို balance လုပ်ပေးခြင်း |
| **Storage Orchestration** | Local, cloud, NFS အပါအဝင် storage ကို auto-mount လုပ်ပေးခြင်း |
| **Automated Rollouts & Rollbacks** | Desired state သတ်မှတ်ပြီး auto-update / rollback လုပ်ပေးခြင်း |
| **Automatic Bin Packing** | Node များပေါ်တွင် container များကို resource အကောင်းဆုံး ခွဲဝေပေးခြင်း |
| **Self-healing** | Fail ဖြစ်သော container ကို auto-restart / replace လုပ်ပေးခြင်း |
| **Secret & Config Management** | Password, API key များကို secure ဖြင့် ထိန်းချုပ်ပေးခြင်း |
| **Horizontal Scaling** | Command / UI / CPU usage ဖြင့် auto-scale လုပ်ပေးခြင်း |
| **Batch Execution** | Batch / CI workload များကို manage လုပ်ပေးခြင်း |

---

## Container Evolution

### 1. Traditional Deployment
Application များကို physical server ပေါ်တွင် run ခြင်း — resource waste များခြင်း။

### 2. Virtualized Deployment
VM များဖြင့် resource share လုပ်ခြင်း — OS overhead ရှိခြင်း။

### 3. Container Deployment
Container ဖြင့် lightweight isolation — **Kubernetes သည် ဤ level ကို orchestrate လုပ်ပေးပါသည်။**

---

## Kubernetes Architecture

### Control Plane (Master Node)

Cluster ၏ brain ဖြစ်ပြီး overall state ကို manage လုပ်ပါသည်:

| Component | အလုပ် |
|-----------|-------|
| **kube-apiserver** | Kubernetes HTTP API ကို expose လုပ်ပေးသော core component |
| **etcd** | Cluster data အားလုံးကို သိမ်းဆည်းထားသော key-value store |
| **kube-scheduler** | Pod ကို node တစ်ခုပေါ်တွင် assign လုပ်ပေးသော component |
| **kube-controller-manager** | Controller များ run ပြီး Kubernetes API behavior ကို implement လုပ်ပေးသော component |
| **cloud-controller-manager** | Cloud provider (AWS/GCP/Azure) နှင့် integrate လုပ်ပေးသော optional component |

### Worker Node Components

Node တစ်ခုချင်းစီတွင် run ပြီး pod များကို maintain လုပ်ပေးပါသည်:

| Component | အလုပ် |
|-----------|-------|
| **kubelet** | Pod များ run နေကြောင်း သေချာစေသော agent |
| **kube-proxy** | Node ပေါ်ရှိ network rule များကို maintain ပြီး Service ကို implement လုပ်ပေးသော component |
| **Container Runtime** | Container များကို run ပေးသော software (containerd, CRI-O) |

---

## Addons

| Addon | အလုပ် |
|-------|-------|
| **CoreDNS** | Cluster-wide DNS resolution |
| **Dashboard** | Web UI ဖြင့် cluster management |
| **Metrics Server** | Container metrics collection |
| **Fluentd/Elasticsearch** | Cluster-level logging |

---

## Kubernetes မဟုတ်သော အရာများ

- **PaaS မဟုတ်ပါ** — Application-level service များ (database, middleware) built-in မပါဝင်ပါ
- **CI/CD မဟုတ်ပါ** — Source code build/deploy workflow ကို မလုပ်ပေးပါ
- **Logging/Monitoring မဟုတ်ပါ** — Integration ပေးပြီး solution ကိုယ်တိုင် မပေးပါ

---

## kubectl ဆိုတာ ဘာလဲ?

**kubectl** သည် Kubernetes cluster နှင့် interact လုပ်သော primary CLI tool ဖြစ်ပါသည်။

```bash
# Cluster info
kubectl cluster-info

# Node များကြည့်ခြင်း
kubectl get nodes

# Pod များကြည့်ခြင်း
kubectl get pods

# Service များကြည့်ခြင်း
kubectl get services
```

---

## အခြေခံ Concept များ အနှစ်ချုပ်

```
Kubernetes Cluster
├── Control Plane (Master)
│   ├── kube-apiserver    (API gateway)
│   ├── etcd              (data store)
│   ├── kube-scheduler    (pod → node assignment)
│   └── controller-manager (state reconciliation)
├── Worker Nodes
│   ├── kubelet           (pod lifecycle)
│   ├── kube-proxy        (networking)
│   └── Container Runtime (containerd/CRI-O)
└── Addons
    ├── DNS, Dashboard, Monitoring, Logging
```

---

**နောက် module:** [02 - Installation & Setup →](./02-installation-setup.md)
