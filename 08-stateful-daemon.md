# Module 08: StatefulSets & DaemonSets 🔴 Advanced

---

## StatefulSet

**StatefulSet** သည် stateful application (database, cache, message queue) အတွက် workload resource ဖြစ်ပါသည်။

### StatefulSet vs Deployment

| Feature | Deployment | StatefulSet |
|---------|-----------|-------------|
| Pod name | Random | Ordered (pod-0, pod-1, pod-2) |
| Pod identity | No | Stable network identity |
| Storage | Shared | Per-pod PersistentVolume |
| Scaling | Random | Ordered |
| Update | Random | Ordered (rolling) |

### StatefulSet YAML

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:15
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard
        resources:
          requests:
            storage: 10Gi
```

### Headless Service

StatefulSet အတွက် DNS-based identity ပေးပါသည်:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  clusterIP: None        # Headless
  selector:
    app: postgres
  ports:
    - port: 5432
```

### DNS Pattern

```
<pod-name>.<service-name>.<namespace>.svc.cluster.local

# ဥပမာ
postgres-0.postgres.default.svc.cluster.local
postgres-1.postgres.default.svc.cluster.local
postgres-2.postgres.default.svc.cluster.local
```

---

## DaemonSet

**DaemonSet** သည် node တစိုင်းချင်းစီတွင် pod တစ်ခု run ပေးပါသည်။

### DaemonSet အသုံးပြုပုံ

- Log collection agent (Fluentd, Filebeat)
- Monitoring agent (Prometheus Node Exporter)
- Network plugin (CNI)
- Storage daemon

### DaemonSet YAML

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: logging
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: fluentd
          image: fluentd:v1.16
          resources:
            limits:
              memory: 200Mi
            requests:
              cpu: 100m
              memory: 200Mi
          volumeMounts:
            - name: varlog
              mountPath: /var/log
            - name: containers
              mountPath: /var/lib/docker/containers
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
        - name: containers
          hostPath:
            path: /var/lib/docker/containers
```

---

## Job

**Job** သည် task တစ်ခုကို run ပြီး complete ဖြစ်သောအခါ ရပ်ပေးပါသည်။

### Job YAML

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  completions: 1
  parallelism: 1
  backoffLimit: 3
  template:
    spec:
      containers:
        - name: migrate
          image: my-app:1.0
          command: ["python", "manage.py", "migrate"]
      restartPolicy: Never
```

### Job Commands

```bash
# Job ဖန်တီးခြင်း
kubectl apply -f job.yaml

# Job status
kubectl get jobs
kubectl describe job db-migration

# Job log
kubectl logs job/db-migration
```

---

## CronJob

**CronJob** သည် scheduled task များအတွက် ဖြစ်ပါသည်။

### CronJob YAML

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-backup
spec:
  schedule: "0 2 * * *"           # Every day at 2 AM
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 5
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: backup-tool:latest
              command: ["/bin/sh", "-c", "pg_dump mydb > /backup/dump.sql"]
              volumeMounts:
                - name: backup-storage
                  mountPath: /backup
          volumes:
            - name: backup-storage
              persistentVolumeClaim:
                claimName: backup-pvc
          restartPolicy: OnFailure
```

### Cron Schedule ဥပမာများ

| Schedule | Description |
|----------|-------------|
| `0 * * * *` | Every hour |
| `0 2 * * *` | Daily at 2 AM |
| `0 2 * * 1` | Every Monday at 2 AM |
| `*/5 * * * *` | Every 5 minutes |
| `0 0 1 * *` | First day of every month |

---

## Job/CronJob အမျိုးအစားများ

| Type | အသုံးပြုပုံ |
|------|-------------|
| **Database migration** | Schema update, data migration |
| **Batch processing** | ETL, report generation |
| **Backup** | Database backup, file backup |
| **Email sending** | Newsletter, notification |
| **Cleanup** | Old data cleanup, temp file removal |

---

**နောက် module:** [09 - Monitoring & Logging →](./09-monitoring-logging.md)
