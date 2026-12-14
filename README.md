# blood-bank-project-manifest-files

Here are the manifest files to deploy the application.

## Part 2 - Kubernetes Manifests

| # | File | Kind | Purpose |
|---|------|------|---------|
| 2.1 | `configmap.yml` | ConfigMap | Non-secret app configuration |
| 2.2 | `secrets.yml` | Secret | Database credentials |
| 2.3 | `quota.yml` | ResourceQuota | Caps total resources in the namespace |
| 2.4 | `sc.yml` | StorageClass | Dynamic EBS (gp3) provisioning |
| 2.5 | `service.yml` | Service | Stable names/IPs for the app and the DB |
| 2.6 | `statefulset.yml` | StatefulSet + headless Service | MySQL with persistent storage |
| 2.7 | `deploy.yml` | Deployment | Stateless web app |
| 2.8 | `hpa.yml` | HorizontalPodAutoscaler | Autoscaling for the app |
| 2.9 | `pdb.yml` | PodDisruptionBudget | Availability during voluntary disruptions |
| 2.10 | `ingress.yml` | Ingress | HTTP routing to the app |
| 2.11 | `network-pol.yml` | NetworkPolicy | Only app pods may reach the DB |

---

## 2.1 `configmap.yml`

A ConfigMap stores **non-secret** configuration as key/value pairs. The app Deployment loads these as environment variables (`envFrom`).

`DB_HOST: "mysqldb"` is the **name of a Kubernetes Service**. Cluster DNS turns it into the service IP, so a Service named `mysqldb` must exist (see `service.yml`).

```yaml
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: bank-config
  namespace: default
data:
  DB_HOST: "mysqldb"
  DB_PORT: "3306"
```

---

## 2.2 `secrets.yml`

A Secret stores sensitive data. Values under `data:` are **base64 encoded, not encrypted**. Anyone can decode them:

```bash
echo cm9vdA== | base64 -d          # -> root
echo YWRtaW4xMjM= | base64 -d      # -> admin123
```

The MySQL StatefulSet loads these as environment variables.

> **Note:** the official `mysql` image expects `MYSQL_ROOT_PASSWORD` (and optionally `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`). The keys below only work if your custom image `bank:db` reads `DB_USER` and `DB_PASSWORD`.

> **Production:** never commit real secrets to Git. Use AWS Secrets Manager with the External Secrets Operator or the Secrets Store CSI driver, or Sealed Secrets.

```yaml
---
apiVersion: v1
kind: Secret
metadata:
  name: bank-secret
  namespace: default
type: Opaque
data:
  DB_USER: cm9vdA==
  DB_PASSWORD: YWRtaW4xMjM=
```

---

## 2.3 `quota.yml` (fixed)

A ResourceQuota caps the **total** resources all pods in a namespace can request. When a new pod would push the namespace over the limit, the API server **rejects** it, so the pod is never created.

**Bug in the original:** the quota allowed `requests.cpu: "2"` and `requests.memory: "4Gi"`, but the workloads needed:

| Workload | Calculation | Total |
|----------|-------------|-------|
| Deployment | 3 pods x 500m CPU / 1Gi | 1.5 CPU / 3Gi |
| StatefulSet | 3 pods x 500m CPU / 1Gi | 1.5 CPU / 3Gi |
| **Total** | | **3 CPU / 6Gi** (more than the quota) |

The StatefulSet pods were rejected. No pod meant no "consumer" for the PVC, so it stayed `Pending` (see `WaitForFirstConsumer` in `sc.yml`). The limits below leave room for the app, the DB and HPA scale-out.

Check usage with:

```bash
kubectl describe resourcequota bank-quota
```

```yaml
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: bank-quota
  namespace: default
spec:
  hard:
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
    pods: "15"
    services: "6"
    configmaps: "10"
    secrets: "10"
    persistentvolumeclaims: "5"
```

---

## 2.4 `sc.yml` (StorageClass)

A StorageClass is a "template" for creating disks on demand (**dynamic provisioning**). When a PVC asks for `storageClassName: bank-storage`, Kubernetes asks the provisioner to create a matching volume.

- **`provisioner: ebs.csi.aws.com`**: the EBS CSI driver (needs `ebs-csi.tf`).
- **`type: gp3`**: general-purpose SSD, cheaper and faster than gp2.
- **`fsType: ext4`**: filesystem formatted on the volume.
- **`volumeBindingMode: WaitForFirstConsumer`**: the volume is not created until a pod using the PVC is scheduled. Kubernetes then creates the EBS volume in the **same AZ** as that pod's node. (With `Immediate`, the disk could land in us-east-1a while the pod runs in us-east-1b, and the pod could never mount it.)
- **`allowVolumeExpansion: true`**: you can grow the PVC later by editing its storage size.
- **`reclaimPolicy: Retain`**: deleting the PVC does **not** delete the EBS volume, so data survives. You must delete leftover volumes by hand in the EC2 console, or you keep paying for them. (The other option, `Delete`, removes the disk together with the PVC.)

> **`pv.yml` is not needed.** With dynamic provisioning, PersistentVolumes are created automatically. You write a PV by hand only for static provisioning (an existing disk).

```yaml
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: bank-storage
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Retain
parameters:
  type: gp3
  fsType: ext4
```

---

## 2.5 `service.yml` (fixed)

A Service gives a stable name and IP to a changing set of pods. It finds its pods with `selector`, which must **match the pod labels**.

- **`bank-service`**: ClusterIP on port 80, selects the app pods (`app=bank`). The Ingress sends traffic here.
- **`mysqldb`**: ClusterIP on port 3306, selects the MySQL pod (`app=db`). The app reaches the DB at host `mysqldb` (from the ConfigMap).

**Bug in the original:** the DB service was named `bank-mysql-service` and selected `app=bank-mysql`. No pod has that label, so the service had no endpoints. Its name also did not match `DB_HOST=mysqldb`.

Check that a service finds pods:

```bash
kubectl get endpoints <service-name>
```

```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: bank-service
  namespace: default
spec:
  type: ClusterIP
  selector:
    app: bank
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80

---
apiVersion: v1
kind: Service
metadata:
  name: mysqldb
  namespace: default
spec:
  type: ClusterIP
  selector:
    app: db
  ports:
    - protocol: TCP
      port: 3306
      targetPort: 3306
```

---

## 2.6 `statefulset.yml` (fixed, includes its headless service)

A StatefulSet runs stateful apps such as databases. Unlike a Deployment, it gives each pod:

- a **stable name**: `bank-statefulset-0`, `-1`, `-2` (not random suffixes)
- its **own PVC** from `volumeClaimTemplates`, which follows the pod when it is rescheduled. The PVC is named `<template-name>-<pod-name>`, for example `bank-persistent-storage-bank-statefulset-0`
- **ordered start and stop** (pod 0 first, then 1, ...)

**Headless Service (`clusterIP: None`):** a StatefulSet needs one in `serviceName`. Instead of one virtual IP, DNS returns each pod's own address, for example:

```
bank-statefulset-0.bank-mysql-headless.default.svc.cluster.local
```

**Fixes made:**

1. `serviceName` was `bank-service`, the app's normal service. It now points to a headless service that selects `app=db`.
2. `replicas` 3 -> 1. Three plain MySQL pods are three **separate** databases with no replication. Writes to pod 0 never reach pod 1. Real HA MySQL needs replication (for example a MySQL operator) or a managed service such as Amazon RDS.
3. `subPath: mysql`. A new ext4 volume contains a `lost+found` folder. MySQL refuses to set up in a non-empty data directory and crash-loops. `subPath` mounts an empty subfolder instead.
4. Smaller requests so the pod fits on the nodes and in the quota.

```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: bank-mysql-headless
  namespace: default
spec:
  clusterIP: None
  selector:
    app: db
  ports:
    - name: mysql
      port: 3306
      targetPort: 3306

---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: bank-statefulset
  namespace: default
spec:
  serviceName: bank-mysql-headless
  replicas: 1
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
        - name: bank-container
          image: 324908171224.dkr.ecr.us-east-1.amazonaws.com/bank:db
          ports:
            - name: mysql
              containerPort: 3306
              protocol: TCP
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "500m"
              memory: "1Gi"
          envFrom:
            - secretRef:
                name: bank-secret
          volumeMounts:
            - name: bank-persistent-storage
              mountPath: /var/lib/mysql
              subPath: mysql
  volumeClaimTemplates:
    - metadata:
        name: bank-persistent-storage
      spec:
        storageClassName: bank-storage
        accessModes:
          - ReadWriteOnce      # EBS can attach to only ONE node at a time
        resources:
          requests:
            storage: 1Gi
```

---

## 2.7 `deploy.yml`

A Deployment runs **stateless** pods (the web app). Any pod can replace any other, and it supports rolling updates and rollbacks.

- **`replicas: 3`**: the HPA overrides this once it is running.
- **selector/labels `app=bank`**: must match `bank-service` and the PDB.
- **`resources.requests`**: what the scheduler *reserves* on a node. **`resources.limits`**: the hard maximum. Going over the memory limit gets the container OOMKilled; going over the CPU limit only slows it down. The HPA needs requests to calculate utilization.
- **`envFrom` `configMapRef`**: loads `DB_HOST` and `DB_PORT` as env variables.
- **`livenessProbe`**: when it fails, kubelet **restarts** the container.
- **`readinessProbe`**: when it fails, the pod is **removed from the Service endpoints** and gets no traffic, but is not restarted.
- **`initialDelaySeconds`**: waits before the first probe so the app has time to start.

> **Note:** the app also needs DB credentials. If it reads them from env, add the secret as well:
>
> ```yaml
>           - secretRef:
>               name: bank-secret
> ```

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bank-deployment
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: bank
  template:
    metadata:
      labels:
        app: bank
    spec:
      containers:
        - name: bank-container
          image: 324908171224.dkr.ecr.us-east-1.amazonaws.com/bank:app
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "1"
              memory: "2Gi"
          envFrom:
            - configMapRef:
                name: bank-config
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 15
            periodSeconds: 5
```

---

## 2.8 `hpa.yml` (HorizontalPodAutoscaler)

The HPA adds or removes app pods based on load. Here it keeps `bank-deployment` between 2 and 10 pods, aiming for 50% average CPU utilization (measured against the pod's CPU **request** of 500m).

Example: 3 pods averaging 400m (80%) -> HPA scales to about 5 pods.

**Requirement:** metrics-server must be installed, or the HPA shows `<unknown>` targets. Install it with:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

(or add it as an EKS add-on: `metrics-server`)

Keep in mind `maxReplicas x requests` must fit in the ResourceQuota and on the nodes. The Cluster Autoscaler or Karpenter can add nodes.

```yaml
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: bank-hpa
  namespace: default
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: bank-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

---

## 2.9 `pdb.yml` (PodDisruptionBudget)

A PDB protects availability during **voluntary** disruptions such as node drains, node group upgrades and cluster autoscaler scale-downs.

`minAvailable: 1` means Kubernetes will not evict an app pod (`app=bank`) if that would leave fewer than 1 running. It does **not** protect against crashes or node failures (involuntary disruptions).

```yaml
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: bank-pdb
  namespace: default
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: bank
```

---

## 2.10 `ingress.yml` (fixed)

An Ingress is a set of HTTP routing rules (host/path -> Service). It does nothing alone: an **Ingress Controller** must be installed to carry out the rules. This manifest uses NGINX annotations, so install the NGINX ingress controller:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/aws/deploy.yaml
```

The controller creates an AWS load balancer. Get its address with:

```bash
kubectl get ingress bank-ingress
```

**Fix:** added `ingressClassName: nginx` so the right controller picks up this Ingress.

- path `/` with `pathType: Prefix` -> all URLs go to `bank-service:80`
- `rewrite-target: /` -> rewrites the request path before forwarding

(AWS alternative: the AWS Load Balancer Controller with `ingressClassName: alb`, which creates an Application Load Balancer.)

```yaml
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bank-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: bank-service
                port:
                  number: 80
```

---

## 2.11 `network-pol.yml` (new - the original file was empty)

By default every pod can talk to every other pod. A NetworkPolicy is a firewall for pods. This one says: the MySQL pods (`app=db`) accept traffic **only** from the app pods (`app=bank`), on TCP 3306. Everything else trying to reach the DB is blocked.

**Requirement:** NetworkPolicies are enforced only when the CNI supports them. On EKS, turn on network policy in the VPC CNI add-on (`enableNetworkPolicy: "true"`) or install Calico. Without that, the policy is accepted but has no effect.

```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-app-to-db
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: bank
      ports:
        - protocol: TCP
          port: 3306
```
