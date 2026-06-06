# Case 5 — StatefulSet with volumeClaimTemplates

## What This Case Covers

Demonstrates the most important real-world pattern for stateful applications: a StatefulSet that automatically creates a dedicated PVC for each Pod via `volumeClaimTemplates`. Each Pod has a stable name, stable DNS, and stable storage — all three survive Pod deletion and rescheduling.

Typical use cases: databases (MySQL, PostgreSQL, MongoDB), message queues (Kafka), distributed caches (Redis Cluster).

## Files

| File | What it creates |
|---|---|
| `01-pv-sts-0.yaml` | Local PV on kubwor1 — will bind to `data-webapp-0` |
| `02-pv-sts-1.yaml` | Local PV on kubwor2 — will bind to `data-webapp-1` |
| `03-statefulset.yaml` | StatefulSet `webapp` with 2 replicas and a `volumeClaimTemplate` |
| `04-headless-service.yaml` | Headless Service required for stable Pod DNS |

## Pre-requisite

The `local-storage` StorageClass from Case 4 must exist:

```bash
kubectl get storageclass local-storage
# If missing:
kubectl apply -f ../case4-local-pv/01-storageclass.yaml
```

## How StatefulSet Storage Works

When the StatefulSet is created with `replicas: 2` and a `volumeClaimTemplate` named `data`:

```
StatefulSet webapp (replicas=2)
  └─ webapp-0  →  PVC data-webapp-0  →  pv-case5-sts-0  →  /mnt/pv-demo/case5-0 (kubwor1)
  └─ webapp-1  →  PVC data-webapp-1  →  pv-case5-sts-1  →  /mnt/pv-demo/case5-1 (kubwor2)
```

PVC naming convention: `<claimTemplateName>-<statefulsetName>-<ordinalIndex>`

This is deterministic. `webapp-0` will ALWAYS bind to `data-webapp-0`, regardless of restarts.

## How to Apply

```bash
# Ensure directories exist on nodes first:
# ssh user@10.8.3.156 "sudo mkdir -p /mnt/pv-demo/case5-0 && sudo chmod 777 /mnt/pv-demo/case5-0"
# ssh user@10.8.3.157 "sudo mkdir -p /mnt/pv-demo/case5-1 && sudo chmod 777 /mnt/pv-demo/case5-1"

# Pre-provision PVs
kubectl apply -f 01-pv-sts-0.yaml -f 02-pv-sts-1.yaml
kubectl get pv | grep case5   # Both Available

# Headless service (required before StatefulSet)
kubectl apply -f 04-headless-service.yaml

# StatefulSet — watch ordered pod creation
kubectl apply -f 03-statefulset.yaml
kubectl get pods -n pv-demo -l app=webapp -w
# webapp-0 starts first (must be Running before webapp-1 starts)

# Auto-created PVCs
kubectl get pvc -n pv-demo | grep data-webapp
# data-webapp-0 → pv-case5-sts-0
# data-webapp-1 → pv-case5-sts-1
```

## Demonstrate Stable Storage Identity

```bash
# Write to webapp-0's storage
kubectl logs -n pv-demo webapp-0
# "Pod webapp-0 started at <time>"

# Delete the pod — StatefulSet will recreate it
kubectl delete pod -n pv-demo webapp-0

kubectl get pods -n pv-demo -w
# A new webapp-0 pod appears

kubectl logs -n pv-demo webapp-0
# history.txt now has TWO entries — same identity, same storage, new pod
```

## Scale Up and Down

```bash
# Scale down (webapp-1 is removed, highest ordinal first)
kubectl scale statefulset -n pv-demo webapp --replicas=1
kubectl get pods -n pv-demo -l app=webapp
# Only webapp-0 remains

# PVC is NOT deleted — data is preserved
kubectl get pvc -n pv-demo | grep data-webapp
# data-webapp-1 still exists

# Scale back up — webapp-1 reattaches to its original PVC
kubectl scale statefulset -n pv-demo webapp --replicas=2
kubectl logs -n pv-demo webapp-1
# history.txt shows the original entry + the new start entry
```

## Stable DNS (Headless Service)

With the headless service in place, each pod gets a stable DNS A record:

```
webapp-0.webapp.pv-demo.svc.cluster.local  →  Pod IP of webapp-0
webapp-1.webapp.pv-demo.svc.cluster.local  →  Pod IP of webapp-1
```

Other pods in the cluster can always reach `webapp-0` by its DNS name, regardless of restarts or rescheduling — the IP may change, but the DNS name stays constant.

## Tips & Gotchas

- **PVCs survive StatefulSet deletion.** When you `kubectl delete statefulset webapp`, the Pods are deleted but `data-webapp-0` and `data-webapp-1` PVCs are NOT deleted. This is intentional safety behavior. Delete the PVCs explicitly when you're done.

- **Pods start and stop in order.** Scale-up: 0, 1, 2... Scale-down: N, N-1, N-2... This ensures dependent pods (like a primary database) are always up before replicas start.

- **Pre-provisioning requires matching PV count.** With `no-provisioner`, you must create exactly as many PVs as StatefulSet replicas. If you scale to 3 replicas but only have 2 PVs, `webapp-2` will stay Pending.

- **`volumeClaimTemplates` can't be changed after creation.** You can't change the storage size or class of an existing StatefulSet's volumeClaimTemplates. To resize, you must delete and recreate the StatefulSet (PVCs survive) or patch PVCs individually (if the StorageClass allows volume expansion).

- **Use `kubectl rollout` to manage StatefulSet updates.** StatefulSets support `kubectl rollout status`, `kubectl rollout pause`, and `kubectl rollout undo` — same as Deployments.

## Cleanup

```bash
kubectl delete statefulset -n pv-demo webapp
kubectl delete svc -n pv-demo webapp
# Manually delete PVCs (StatefulSet doesn't own them)
kubectl delete pvc -n pv-demo data-webapp-0 data-webapp-1
kubectl delete pv pv-case5-sts-0 pv-case5-sts-1
```
