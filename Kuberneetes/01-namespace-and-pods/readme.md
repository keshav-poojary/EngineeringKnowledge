# Kubernetes Namespace & Pod

## Namespace

A **Namespace** logically divides resources within a Kubernetes cluster.

```bash
# Create
kubectl create namespace my-namespace

# List
kubectl get ns

# Delete
kubectl delete namespace my-namespace
```

## Pod

A **Pod** is the smallest deployable unit in Kubernetes. It contains one or more containers.

```bash
# Create Pod
kubectl run myapp --image=nginx

# Create in namespace
kubectl run myapp --image=nginx -n my-namespace

# List Pods
kubectl get pods

# Pods in namespace
kubectl get pods -n my-namespace

# Pod details
kubectl describe pod myapp

# Logs
kubectl logs myapp

# Delete Pod
kubectl delete pod myapp
```

### Quick Concept

```text
Cluster
│
├── Namespace
│   ├── Pod
│   │   └── Container
│   └── Pod
│       └── Container
│
└── Namespace
    └── Pod
        └── Container
```
