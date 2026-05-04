# Module 04: Services & Networking 🟡 Intermediate

---

## Service ဆိုတာ ဘာလဲ?

**Service** သည် pod အုပ်စုတစ်ခုကို stable endpoint တစ်ခုဖြင့် expose လုပ်ပေးပါသည်။ Pod များ ပြောင်းလဲသွားသော်လည်း Service IP/DNS သည် မပြောင်းပါ။

---

## Service Type များ

### 1. ClusterIP (Default)

Internal-only access — cluster ထဲမှသာ access နိုင်ပါသည်။

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80           # Service port
      targetPort: 8080    # Container port
```

### 2. NodePort

Node IP + port ဖြင့် external access ပေးပါသည်။

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service-nodeport
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080     # 30000-32767 range
```

### 3. LoadBalancer

Cloud provider load balancer ဖြင့် external access ပေးပါသည်။

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service-lb
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8080
```

### 4. ExternalName

External service ကို CNAME record ဖြင့် map လုပ်ပေးပါသည်။

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.example.com
```

---

## Service Commands

```bash
# Service များကြည့်ခြင်း
kubectl get services
kubectl describe service my-service

# Endpoint ကြည့်ခြင်း
kubectl get endpoints my-service

# Service ဖျက်ခြင်း
kubectl delete service my-service
```

---

## Ingress

**Ingress** သည် HTTP/HTTPS routing ကို manage လုပ်ပေးပါသည်။ Hostname / path အလိုက် service အမျိုးမျိုးသို့ route လုပ်ပေးပါသည်။

### Ingress Controller Install

```bash
# NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.0/deploy/static/provider/cloud/deploy.yaml
```

### Ingress YAML

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 8080
  tls:
    - hosts:
        - app.example.com
      secretName: tls-secret
```

---

## Gateway API (Ingress successor)

ပိုမို advanced traffic routing capability ပေးပါသည်:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: my-gateway
spec:
  gatewayClassName: nginx
  listeners:
    - name: http
      port: 80
      protocol: HTTP
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: my-route
spec:
  parentRefs:
    - name: my-gateway
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: backend-service
          port: 8080
```

---

## DNS for Services

Kubernetes cluster ထဲတွင် service များကို DNS ဖြင့် ရှာနိုင်ပါသည်:

```
# Same namespace
<service-name>

# Cross namespace
<service-name>.<namespace>.svc.cluster.local

# Pod IP
<pod-ip-address>.<namespace>.pod.cluster.local
```

### ဥပမာ

```
# my-service ကို same namespace ထဲမှ access
curl http://my-service

# Cross-namespace access
curl http://my-service.production.svc.cluster.local
```

---

## NetworkPolicy

**NetworkPolicy** သည် pod ကြား traffic flow ကို control လုပ်ပေးပါသည်။

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend
        - namespaceSelector:
            matchLabels:
              env: production
      ports:
        - protocol: TCP
          port: 5432
  egress:
    - to:
        - ipBlock:
            cidr: 10.0.0.0/8
      ports:
        - protocol: TCP
          port: 53
```

---

## Networking Model

Kubernetes networking model ၏ အခြေခံ rule များ:

1. **Pod ↔ Pod** — NAT မလိုဘဲ တိုက်ရိုက် ဆက်သွယ်နိုင်ပါသည်
2. **Node ↔ Pod** — Node မှ pod အားလုံးကို access နိုင်ပါသည်
3. **Pod ↔ Pod (cross-node)** — Node အမျိုမျိုးရှိ pod များ ဆက်သွယ်နိုင်ပါသည်
4. **CNI Plugin** — Flannel, Calico, Cilium ကဲ့သို့သော plugin များဖြင့် implement လုပ်ပါသည်

---

## Service Type Summary

```
External → LoadBalancer → Service → Pod(s)
External → NodePort → Service → Pod(s)
Internal → ClusterIP → Service → Pod(s)
External → Ingress/Gateway → Service → Pod(s)
```

---

**နောက် module:** [05 - Storage & Configuration →](./05-storage-configuration.md)
