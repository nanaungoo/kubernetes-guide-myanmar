# Module 05: Storage & Configuration 🟡 Intermediate

---

## Storage Concepts

Container များသည် ephemeral ဖြစ်ပြီး restart / replace ဖြစ်သောအခါ data ပျောက်ပါသည်။ Persistent storage အတွက် Kubernetes တွင် storage system ပါဝင်ပါသည်။

---

## Volume အမျိုးအစားများ

### 1. emptyDir

Pod lifecycle နှင့်အတူ temporary storage:

```yaml
spec:
  containers:
    - name: my-app
      volumeMounts:
        - name: cache
          mountPath: /cache
  volumes:
    - name: cache
      emptyDir: {}
```

### 2. hostPath

Node filesystem ကို mount လုပ်ခြင်း:

```yaml
volumes:
  - name: host-data
    hostPath:
      path: /data
      type: DirectoryOrCreate
```

### 3. PersistentVolume (PV)

Cluster-level persistent storage:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: standard
  hostPath:
    path: /mnt/data
```

### 4. PersistentVolumeClaim (PVC)

User request ဖြင့် storage claim:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 5Gi
```

### Pod တွင် PVC သုံးခြင်း

```yaml
spec:
  containers:
    - name: my-app
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: my-pvc
```

---

## StorageClass

Dynamic provisioning အတွက် storage type ကို define လုပ်ပေးပါသည်:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  iopsPerGB: "10"
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

### Access Modes

| Mode | Description |
|------|-------------|
| `ReadWriteOnce (RWO)` | Node တစ်ခုတည်းမှ read/write |
| `ReadOnlyMany (ROX)` | Node အများမှ read-only |
| `ReadWriteMany (RWX)` | Node အများမှ read/write |

---

## ConfigMap

Application configuration ကို key-value pair အဖြစ် သိမ်းဆည်းပေးပါသည်။

### ConfigMap ဖန်တီးခြင်း

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  APP_DEBUG: "false"
  database.properties: |
    db.host=postgres
    db.port=5432
    db.name=mydb
```

### Pod ထဲတွင် အသုံးပြုခြင်း

```yaml
spec:
  containers:
    - name: my-app
      envFrom:
        - configMapRef:
            name: app-config
      volumeMounts:
        - name: config-volume
          mountPath: /etc/config
  volumes:
    - name: config-volume
      configMap:
        name: app-config
```

### kubectl ဖြင့်

```bash
# ConfigMap ဖန်တီးခြင်း
kubectl create configmap app-config --from-literal=APP_ENV=production

# File မှ ဖန်တီးခြင်း
kubectl create configmap app-config --from-file=config.properties

# ConfigMap ကြည့်ခြင်း
kubectl get configmap app-config -o yaml
```

---

## Secret

Sensitive data (password, API key, certificate) ကို base64 encoded ဖြင့် သိမ်းဆည်းပေးပါသည်။

### Secret ဖန်တီးခြင်း

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  DB_PASSWORD: cGFzc3dvcmQxMjM=    # base64 encoded
  DB_USER: YWRtaW4=
```

### kubectl ဖြင့်

```bash
# Secret ဖန်တီးခြင်း
kubectl create secret generic db-secret \
  --from-literal=DB_USER=admin \
  --from-literal=DB_PASSWORD=password123

# TLS Secret
kubectl create secret tls tls-secret \
  --cert=tls.crt --key=tls.key
```

### Pod ထဲတွင် အသုံးပြုခြင်း

```yaml
spec:
  containers:
    - name: my-app
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: DB_PASSWORD
      volumeMounts:
        - name: secret-volume
          mountPath: /etc/secrets
          readOnly: true
  volumes:
    - name: secret-volume
      secret:
        secretName: db-secret
```

> ⚠️ **လုံခြုံရေး:** Secret ကို etcd ထဲတွင် encrypt လုပ်ထားရန် `EncryptionConfiguration` သတ်မှတ်ပါ။

---

## Environment Variable ပုံစံများ

```yaml
# Direct value
env:
  - name: APP_PORT
    value: "8080"

# From ConfigMap
env:
  - name: APP_ENV
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: APP_ENV

# From Secret
env:
  - name: DB_PASS
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: DB_PASSWORD

# From Pod metadata
env:
  - name: POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
```

---

## Resource Management

### Resource Requests & Limits

```yaml
resources:
  requests:
    memory: "128Mi"    # Minimum guaranteed
    cpu: "250m"        # 0.25 CPU core
  limits:
    memory: "256Mi"    # Maximum allowed
    cpu: "500m"        # 0.5 CPU core
```

### ResourceQuota (Namespace-level)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: development
spec:
  hard:
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
    pods: "20"
```

### LimitRange (Default)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: development
spec:
  limits:
    - default:
        cpu: "500m"
        memory: "256Mi"
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      type: Container
```

---

**နောက် module:** [06 - Scheduling & Resource Management →](./06-scheduling-resources.md)
