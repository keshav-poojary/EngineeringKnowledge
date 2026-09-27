# Kubernetes Workloads

## Deployment

A **Deployment** manages **stateless applications**. It creates and manages ReplicaSets, which maintain the desired number of Pods.

```text
Deployment
    ↓
ReplicaSet
    ↓
Pod → Pod → Pod
```

### Commands

```bash
# Create
kubectl create deployment myapp --image=nginx

# Scale
kubectl scale deployment myapp --replicas=3

# Check
kubectl get deployments
kubectl get pods

# Rollout status
kubectl rollout status deployment/myapp

# Rollback
kubectl rollout undo deployment/myapp

# Delete
kubectl delete deployment myapp
```

---

## ReplicaSet

A **ReplicaSet** ensures that the desired number of identical Pods are running.

```text
ReplicaSet
 ├── Pod
 ├── Pod
 └── Pod
```

For example, `replicas: 3` means Kubernetes tries to keep **3 Pods running**.

> Usually, you don't create ReplicaSets directly. A Deployment manages them.

---

## StatefulSet

A **StatefulSet** is used for **stateful applications** that need:

* Stable Pod identity
* Stable network identity
* Persistent storage
* Ordered creation/deletion

```text
StatefulSet
 ├── db-0
 ├── db-1
 └── db-2
```

If `db-1` crashes, StatefulSet recreates **`db-1`** instead of creating an unrelated Pod name.

```text
db-1
 ↓
Crash
 ↓
db-1 recreated
 ↓
Same identity + associated storage
```

Common use cases:

* MySQL
* PostgreSQL
* MongoDB
* Kafka
* Redis

---

## Stateless vs Stateful

### Deployment — Stateless

```text
Deployment
 ├── app-abc
 ├── app-xyz
 └── app-123

Pods are interchangeable.
```

The application doesn't care which Pod handles the request.

### StatefulSet — Stateful

```text
StatefulSet
 ├── db-0 → Storage
 ├── db-1 → Storage
 └── db-2 → Storage

Pods have stable identity and storage.
```

Each Pod can maintain its own persistent data.

---

## 2. ReplicaSet

A **ReplicaSet** makes sure a specific number of identical Pods are running.

For example:

```text
replicas: 3

ReplicaSet
   │
   ├── Pod 1
   ├── Pod 2
   └── Pod 3
```

If one Pod crashes:

```text
Before:
Pod 1
Pod 2
Pod 3

Pod 2 crashes

After:
Pod 1
Pod 3
Pod 4  ← ReplicaSet creates a replacement
```

### Check ReplicaSets

```bash
kubectl get replicasets
```

or:

```bash
kubectl get rs
```

### Important

Normally, you **don't create ReplicaSets directly**.

Instead:

```text
Deployment
     ↓
ReplicaSet
     ↓
Pods
```

The Deployment manages the ReplicaSet.

---

# 3. DaemonSet

A **DaemonSet** ensures that a Pod runs on **every node** (or every node matching a selector).

Example:

```text
Cluster
│
├── Node 1 → DaemonSet Pod
├── Node 2 → DaemonSet Pod
└── Node 3 → DaemonSet Pod
```

If a new node is added:

```text
Node 4 added
     ↓
DaemonSet automatically creates
a Pod on Node 4
```

### Common Use Cases

DaemonSets are commonly used for node-level services such as:

* Log collectors
* Monitoring agents
* Security agents
* Node networking components
* Storage agents

Examples:

```text
Fluent Bit
Prometheus Node Exporter
Datadog Agent
```

### Check DaemonSets

```bash
kubectl get daemonsets
```

or:

```bash
kubectl get ds
```

### Create a DaemonSet

DaemonSets are normally created using YAML.

```yaml
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: nginx-daemon

spec:
  selector:
    matchLabels:
      app: nginx-daemon

  template:
    metadata:
      labels:
        app: nginx-daemon

    spec:
      containers:
        - name: nginx
          image: nginx:latest
```

Apply:

```bash
kubectl apply -f daemonset.yaml
```

Check:

```bash
kubectl get daemonsets
kubectl get pods -o wide
```

---

# Deployment vs ReplicaSet vs DaemonSet

| Resource       | Purpose                       | Pod Distribution |
| -------------- | ----------------------------- | ---------------- |
| **Deployment** | Manage stateless applications | Multiple Pods    |
| **ReplicaSet** | Maintain desired Pod count    | Multiple Pods    |
| **DaemonSet**  | Run a Pod on each node        | One Pod per node |

### Easy Way to Remember

```text
Deployment
    ↓
"Run my application with 3 replicas"

ReplicaSet
    ↓
"Make sure 3 Pods always exist"

DaemonSet
    ↓
"Run one Pod on every node"
```

## Real-World Examples

### Web Application

```text
Deployment
    ↓
ReplicaSet
    ↓
3 × API Pods
```

### Node Monitoring

```text
DaemonSet
    ↓
Node 1 → Monitoring Pod
Node 2 → Monitoring Pod
Node 3 → Monitoring Pod
```

### Key Difference

**Deployment = application-level management**

**ReplicaSet = replica/count management**

**DaemonSet = node-level Pod management**


### Remember

```text
Deployment → Stateless → Web/API
ReplicaSet → Maintains Pod count
StatefulSet → Stateful → Database
```
