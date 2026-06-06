# Case 3 — Reclaim Policies (Retain · Delete)

## What This Case Covers

Demonstrates what Kubernetes does with a PersistentVolume after its PersistentVolumeClaim is deleted. This is critical to understand before running stateful workloads in production — getting it wrong means either losing data or leaking storage.

## Files

| File | What it creates |
|---|---|
| `01-pv-retain.yaml` | PV with `persistentVolumeReclaimPolicy: Retain` |
| `02-pv-delete.yaml` | PV with `persistentVolumeReclaimPolicy: Delete` |
| `03-pvc-retain.yaml` | PVC explicitly bound to the Retain PV (via `volumeName`) |
| `04-pvc-delete.yaml` | PVC explicitly bound to the Delete PV (via `volumeName`) |
| `05-pod.yaml` | Pod that writes "important data" to the Retain volume |
| `06-pv-reclaim-patch.yaml` | Reference file — shows the patch to manually reclaim a Released PV |

## The Three Policies

| Policy | PVC Deleted → PV becomes | Data | Auto? |
|---|---|---|---|
| **Retain** | `Released` | Preserved | No — admin must act |
| **Delete** | `Deleted` (PV object gone) | Removed | Yes — needs provisioner |
| ~~Recycle~~ | ~~`Available` (wiped)~~ | ~~Deleted~~ | Deprecated in K8s 1.11 |

## PV Lifecycle with Retain

```
Available → Bound (PVC exists) → Released (PVC deleted) → Available (after patch)
```

The `Released` state is a safety net. Kubernetes will not let a new PVC bind to a Released PV until an admin explicitly clears the `claimRef`. This prevents accidental data access by a different workload.

## How to Apply

```bash
kubectl apply -f 01-pv-retain.yaml -f 02-pv-delete.yaml
kubectl apply -f 03-pvc-retain.yaml -f 04-pvc-delete.yaml

kubectl get pv | grep case3   # Both Bound
```

### Write data, then delete the PVC

```bash
kubectl apply -f 05-pod.yaml
kubectl logs -n pv-demo pod-case3-retain   # "Important data written..."

kubectl delete pod -n pv-demo pod-case3-retain
kubectl delete pvc -n pv-demo pvc-case3-retain

kubectl get pv pv-case3-retain
# STATUS = Released  ← not Available, not Deleted — just Released
```

### Inspect the stale claimRef

```bash
kubectl get pv pv-case3-retain -o jsonpath='{.spec.claimRef}' | python3 -m json.tool
# Shows: apiVersion, kind, name, namespace, uid of the DELETED PVC
```

### Manually reclaim the PV

```bash
kubectl patch pv pv-case3-retain -p '{"spec":{"claimRef":null}}'

kubectl get pv pv-case3-retain
# STATUS = Available  ← can now bind to a new PVC
```

### Verify data was preserved

```bash
ssh user@10.8.3.156 "cat /mnt/pv-demo/case3-retain/important.txt"
# File is still there even after PVC and pod were deleted
```

## Tips & Gotchas

- **`Delete` policy on static PVs is a no-op.** When you statically provision a PV (create the YAML yourself), deleting the PVC with `reclaimPolicy: Delete` deletes the PV *object* but does NOT clean up the underlying storage (the directory on disk). Only dynamic provisioners (like the AWS EBS or GCE PD provisioners) actually delete the backing volume. On this cluster with `kubernetes.io/no-provisioner`, delete just means the PV object disappears.

- **Default policy for dynamic provisioning is `Delete`.** This is intentional — cloud disks cost money and you don't want orphaned EBS volumes. But it means accidentally deleting a PVC in production can be catastrophic. Always set `Retain` for production stateful workloads and manage cleanup manually.

- **`Released` ≠ `Available`.** A new PVC requesting the same capacity and access mode will NOT bind to a Released PV. You must patch the `claimRef` to null first.

- **Explicit binding with `volumeName`** is used in this case (the PVCs name a specific PV). This guarantees that each PVC binds to the intended PV regardless of what other PVs exist. Without `volumeName`, the PV selector might pick the wrong PV if capacities are identical.

- **Protecting production PVCs.** Consider adding a `kubectl annotate pvc my-pvc kubectl.kubernetes.io/last-applied-configuration-` and using Kubernetes RBAC to restrict who can delete PVCs. Also use `PodDisruptionBudgets` to prevent accidental evictions.

## Cleanup

```bash
kubectl delete pod -n pv-demo pod-case3-retain 2>/dev/null; true
kubectl delete pvc -n pv-demo pvc-case3-retain pvc-case3-delete 2>/dev/null; true
kubectl delete pv pv-case3-retain pv-case3-delete 2>/dev/null; true
```
