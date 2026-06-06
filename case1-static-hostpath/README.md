# Case 1 — Static hostPath PV + PVC + Pod

## What This Case Covers

The simplest possible persistent storage setup in Kubernetes. You manually create a PersistentVolume backed by a directory on the host node's filesystem, then create a PersistentVolumeClaim that binds to it, and finally a Pod that mounts the claim and writes data.

This is the foundation everything else builds on — understand this case and the rest follow naturally.

## Files

| File | What it creates |
|---|---|
| `01-pv.yaml` | PersistentVolume — 1Gi, RWO, Retain, backed by `/mnt/pv-demo/case1` on the node |
| `02-pvc.yaml` | PersistentVolumeClaim — requests 1Gi RWO, no storageClass (manual binding) |
| `03-pod.yaml` | Pod pinned to kubwor1 that writes a timestamped entry to `/data/log.txt` |

## Key Concepts

**hostPath** mounts a directory from the host node directly into the Pod. It is the simplest volume type but comes with important caveats (see Tips below).

**Implicit binding** — the PVC does NOT name a specific PV. Kubernetes scans all `Available` PVs and picks the first one that satisfies:
- Same `storageClassName` (both are `""` here — no class)
- Compatible `accessModes` (PV advertises RWO, PVC requests RWO)
- Sufficient `capacity` (PV has 1Gi, PVC requests 1Gi)

Once bound, the PV's `claimRef` is set and it can't be claimed by any other PVC.

## How to Apply

```bash
# Prerequisites: ensure /mnt/pv-demo/case1 exists on nrs-hq-kubwor1
# ssh user@10.8.3.156 "sudo mkdir -p /mnt/pv-demo/case1 && sudo chmod 777 /mnt/pv-demo/case1"

kubectl apply -f 01-pv.yaml
kubectl get pv pv-case1                    # STATUS = Available

kubectl apply -f 02-pvc.yaml
kubectl get pvc -n pv-demo pvc-case1       # STATUS = Bound, VOLUME = pv-case1

kubectl apply -f 03-pod.yaml
kubectl logs -n pv-demo pod-case1          # See the written data
```

## What to Observe

```bash
# Before PVC is created — PV is Available
kubectl get pv pv-case1 -o wide

# After PVC binds — check the claimRef Kubernetes set on the PV
kubectl describe pv pv-case1 | grep -A6 "Claim:"

# Prove data persists across pod restarts
kubectl delete pod -n pv-demo pod-case1
kubectl apply -f 03-pod.yaml
kubectl logs -n pv-demo pod-case1
# log.txt will have TWO entries — one from each pod instance
```

## Tips & Gotchas

- **hostPath is node-local.** If `pod-case1` restarts and lands on `nrs-hq-kubwor2`, it will NOT see data written by the previous run on `kubwor1`. That's why `03-pod.yaml` uses `nodeSelector`. This is the main reason hostPath is not production-safe in multi-node clusters.

- **`type: DirectoryOrCreate`** means Kubernetes creates the directory if it doesn't exist. However, it's owned by root:root. Some container images running as non-root will fail to write. If that happens, pre-create the directory with the right permissions.

- **`storageClassName: ""`** (empty string) is NOT the same as omitting `storageClassName`. Omitting it means "use the default StorageClass". Setting it to `""` means "no StorageClass — manual binding only". This cluster has no default StorageClass, but it's good practice to be explicit.

- **PVC capacity must be ≤ PV capacity.** You can request 500Mi from a 1Gi PV. But you cannot request 2Gi from a 1Gi PV — the PVC will stay Pending.

## Cleanup

```bash
kubectl delete pod -n pv-demo pod-case1
kubectl delete pvc -n pv-demo pvc-case1
kubectl delete pv pv-case1
```

Order matters: delete the Pod before the PVC, and the PVC before the PV. Deleting a PVC while a Pod is using it will leave the PVC stuck in `Terminating` until the Pod is gone.
