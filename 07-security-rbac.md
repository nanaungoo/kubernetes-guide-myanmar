# Module 07: Security & RBAC 🟡 Intermediate

---

## Kubernetes Security Model

Kubernetes security သည် defense-in-depth approach ကို အသုံးပြုပါသည်:

```
Cluster Level → Namespace Level → Pod Level → Container Level
```

---

## RBAC (Role-Based Access Control)

### Role (Namespace-level)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: development
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
```

### ClusterRole (Cluster-wide)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "list"]
```

### RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: development
subjects:
  - kind: User
    name: jane
    apiGroup: rbac.authorization.k8s.io
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### ClusterRoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: global-secret-reader
subjects:
  - kind: ServiceAccount
    name: monitoring
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```

### RBAC Commands

```bash
# Role ကြည့်ခြင်း
kubectl get roles -n development
kubectl get clusterroles

# RoleBinding ကြည့်ခြင်း
kubectl get rolebindings -n development

# Permission check
kubectl auth can-i create pods --as=jane -n development
```

---

## ServiceAccount

Pod များအတွက် identity ပေးပါသည်:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: development
```

### Pod ထဲတွင် အသုံးပြုခြင်း

```yaml
spec:
  serviceAccountName: my-app-sa
  containers:
    - name: my-app
      image: my-app:1.0
```

### ServiceAccount Token

```bash
# Token ဖန်တီးခြင်း
kubectl create token my-app-sa -n development

# Secret ဖြင့် token ဖန်တီးခြင်း
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: my-app-sa-token
  annotations:
    kubernetes.io/service-account.name: my-app-sa
type: kubernetes.io/service-account-token
EOF
```

---

## Pod Security Standards

### Pod Security Admission (PSA)

Namespace label ဖြင့် security level သတ်မှတ်ခြင်း:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

### Security Level များ

| Level | Description |
|-------|-------------|
| `privileged` | Unrestricted (system namespace များအတွက်) |
| `baseline` | Known privilege escalation ကာကွယ်ခြင်း |
| `restricted` | Strictest — best practice |

### Restricted Pod Spec

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: my-app
      image: my-app:1.0
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

---

## NetworkPolicy (Firewall)

Pod ကြား traffic ကို control လုပ်ခြင်း:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - port: 8080
```

---

## Secret Encryption

etcd ထဲရှိ secret များကို encrypt လုပ်ခြင်း:

```yaml
# /etc/kubernetes/enc/enc.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <base64-encoded-secret>
      - identity: {}
```

---

## Image Security

```yaml
spec:
  containers:
    - name: my-app
      image: my-registry.com/my-app:1.0@sha256:abc123...  # Digest pin
  imagePullSecrets:
    - name: registry-secret
```

---

## Audit Logging

```yaml
# /etc/kubernetes/audit.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  - level: Metadata
    resources:
      - group: ""
        resources: ["secrets"]
  - level: RequestResponse
    resources:
      - group: ""
        resources: ["pods"]
    verbs: ["create", "update", "delete"]
```

---

## Security Best Practice

1. **RBAC** — Least privilege principle ကျင့်သုံးပါ
2. **Pod Security** — `restricted` level သုံးပါ
3. **NetworkPolicy** — Default deny ချပြီး allow လိုသော traffic ကိုသာ ခွင့်ပြုပါ
4. **Secret Encryption** — etcd ထဲရှိ secret များကို encrypt လုပ်ပါ
5. **Image Pin** — `latest` tag ရှောင်ပြီး digest ဖြင့် pin ပါ
6. **ServiceAccount** — Default SA ကို မသုံးပါနှင့်
7. **Audit Logging** — Enable လုပ်ပြီး review ပါ

---

**နောက် module:** [08 - StatefulSets & DaemonSets →](./08-stateful-daemon.md)
