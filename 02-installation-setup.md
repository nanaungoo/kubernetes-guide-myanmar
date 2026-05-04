# Module 02: Installation & Setup 🟢 Beginner

---

## Kubernetes Setup Option များ

| Method | အသုံးပြုသင့်သော အခြေအနေ |
|--------|--------------------------|
| **Minikube** | Local development, learning |
| **kind** | CI/CD, local testing |
| **kubeadm** | Production cluster (self-managed) |
| **Managed Service** | Cloud production (EKS, GKE, AKS) |

---

## kubectl Installation

### macOS

```bash
# Homebrew
brew install kubectl

# Binary
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/
```

### Linux

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/
```

### Windows

```powershell
curl -LO "https://dl.k8s.io/release/v1.32.0/bin/windows/amd64/kubectl.exe"
```

### Version Check

```bash
kubectl version --client
```

---

## Minikube (Local Development)

Minikube သည် local machine ပေါ်တွင် single-node Kubernetes cluster တစ်ခု ဖန်တီးပေးပါသည်။

### Install

```bash
# macOS
brew install minikube

# Linux
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### Start Cluster

```bash
minikube start
```

### Basic Commands

```bash
# Cluster status
minikube status

# Dashboard ဖွင့်ခြင်း
minikube dashboard

# Stop cluster
minikube stop

# Delete cluster
minikube delete
```

---

## kind (Kubernetes in Docker)

Docker container ထဲတွင် Kubernetes node များ run ပေးပါသည်။

### Install

```bash
# macOS
brew install kind

# Linux
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
```

### Create Cluster

```bash
# Default single-node cluster
kind create cluster

# Named cluster
kind create cluster --name my-cluster

# Multi-node cluster (kind-config.yaml)
kind create cluster --config kind-config.yaml
```

### kind-config.yaml (Multi-node)

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

---

## kubeadm (Production Cluster)

Official tool ဖြင့် production-grade cluster တည်ဆောက်ခြင်း။

### Prerequisites

- 2+ Linux machine (VM သို့မဟုတ် physical)
- 2+ CPU cores per machine
- 2GB+ RAM per machine
- Container runtime (containerd) install ထားရန်

### Install kubeadm

```bash
# containerd install
sudo apt-get update && sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo systemctl restart containerd

# kubeadm, kubelet, kubectl install
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update && sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

### Init Control Plane

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

### Setup kubectl

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### Install CNI (Network Plugin)

```bash
# Calico
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

# သို့မဟုတ် Flannel
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

### Join Worker Node

```bash
# Control plane init output မှ join command ကို copy ပြီး worker node တွင် run
sudo kubeadm join <control-plane-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

---

## Cloud Managed Kubernetes

| Provider | Service | Command |
|----------|---------|---------|
| **Google (GKE)** | Google Kubernetes Engine | `gcloud container clusters create` |
| **AWS (EKS)** | Elastic Kubernetes Service | `eksctl create cluster` |
| **Azure (AKS)** | Azure Kubernetes Service | `aks create` |

---

## kubectl Configuration

### kubeconfig File

`~/.kube/config` ထဲတွင် cluster, user, context information သိမ်းဆည်းပါသည်။

### Context Management

```bash
# Context များကြည့်ခြင်း
kubectl config get-contexts

# Context switch
kubectl config use-context my-cluster

# Current context
kubectl config current-context
```

---

## ✅ Setup Checklist

- [ ] kubectl install ပြီးပြီ
- [ ] Minikube/kind/kubeadm ဖြင့် cluster တစ်ခု run နေပြီ
- [ ] `kubectl get nodes` run ပြီး node များ မြင်ရပြီ
- [ ] `kubectl cluster-info` run ပြီး cluster info ရပြီ

---

**နောက် module:** [03 - Pods & Workloads →](./03-pods-workloads.md)
