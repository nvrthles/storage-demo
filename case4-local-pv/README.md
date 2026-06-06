# Case 4 — Local PV with NodeAffinity + StorageClass

## What This Case Covers

Introduces the `local` volume type — the production-grade alternative to `hostPath` for node-local storage. Pairs it with a `StorageClass` using `WaitForFirstConsumer` binding mode, which prevents the storage layer from constraining pod scheduling.

This is the pattern used in practice for databases and stateful workloads that need local NVMe/SSD performance without a distributed storage system.

## Files

| File | What it creates |
|---|---|
| `01-storageclass.yaml` | `local-storage` StorageClass — `no-provisioner`, `WaitForFirstConsumer` |
| `02-pv-node1.yaml` | Local PV on `nrs-hq-kubwor1` at `/mnt/pv-demo/case4` |
| `03-pv-node2.yaml` | Local PV on `nrs-hq-kubwor2` at `/mnt/pv-demo/case4` |
| `04-pvc.yaml` | PVC requesting `local-storage` — stays Pending until a Pod is created |
| `05-pod.yaml` | Pod using the PVC — no `nodeSelector` (scheduler decides) |

## hostPath vs local — The Critical Difference

| Aspect | hostPath | local |
|---|---|---|
| Node awareness | None — K8s doesn't know which node the data is on | Declared via `nodeAffinity` in the PV spec |
| Scheduler integration | Pod can land anywhere; data may be on the wrong node | Scheduler reads nodeAffinity and places Pod on the right node |
| WaitForFirstConsumer | Not supported | Supported — enables topology-aware scheduling |
| Recommended use | Development / single-node | Production node-local storage |

## WaitForFirstConsumer vs Immediate

With `volumeBindingMode: Immediate` (the default):
```
PVC created → PVC immediately binds to a PV → Pod must run on that PV's node
```
This can cause Pods to be forced onto nodes they can't run on (insufficient CPU, wrong zone, etc.).

With `volumeBindingMode: WaitForFirstConsumer`:
```
PVC created → PVC stays Pending → Pod created → Scheduler picks optimal node
             → PVC binds to PV on that node → Pod starts
```
The scheduler considers all constraints (resources, taints, topology) before the storage decision is locked in.

## How to Apply

```bash
# Step 1: StorageClass
kubectl apply -f 01-storageclass.yaml
kubectl get storageclass local-storage

# Step 2: PVs (pre-provision on both nodes)
kubectl apply -f 02-pv-node1.yaml -f 03-pv-node2.yaml
kubectl get pv | grep case4   # Both Available

# Step 3: PVC — watch it stay Pending
kubectl apply -f 04-pvc.yaml
kubectl get pvc -n pv-demo pvc-case4
# STATUS = Pending  ← correct! waiting for first consumer

# Step 4: Pod — watch PVC bind in real time
kubectl apply -f 05-pod.yaml
kubectl get pvc -n pv-demo pvc-case4 -w
# Pending → Bound (within seconds of pod scheduling)

kubectl get pv | grep case4
# One PV is now Bound — whichever node the scheduler chose
# The other PV remains Available

kubectl logs -n pv-demo pod-case4
# "Local PV demo — running on node: nrs-hq-kubwor1" (or kubwor2)
```

## What nodeAffinity Looks Like in the PV

```yaml
nodeAffinity:
  required:
    nodeSelectorTerms:
      - matchExpressions:
          - key: kubernetes.io/hostname
            operator: In
            values:
              - nrs-hq-kubwor1
```

This tells Kubernetes: "this storage only exists on kubwor1." Any Pod that binds to this PV will be required to run on kubwor1. The scheduler enforces this — it won't allow the Pod to start anywhere else.

## Tips & Gotchas

- **The directory must exist before the Pod starts.** Unlike `hostPath` with `type: DirectoryOrCreate`, the `local` volume type does not create the directory. Pre-create it on the node:
  ```bash
  ssh user@10.8.3.156 "sudo mkdir -p /mnt/pv-demo/case4 && sudo chmod 777 /mnt/pv-demo/case4"
  ssh user@10.8.3.157 "sudo mkdir -p /mnt/pv-demo/case4 && sudo chmod 777 /mnt/pv-demo/case4"
  ```

- **Local PVs are not automatically provisioned.** Despite the StorageClass, you must create PV YAML for every node manually. There's no magic. The `no-provisioner` name makes this explicit.

- **Node failure = storage loss.** Local PVs have no redundancy. If the node dies, the data is gone. They are best suited for workloads that replicate their own data (Cassandra, Kafka, etcd) rather than relying on the storage layer.

- **StorageClass is reused by Case 5.** `local-storage` doesn't need to be recreated for the StatefulSet demo.

- **Deleting a local PV while Bound will leave the PVC stuck.** The PVC won't delete until the PV is no longer bound. Always delete PVC first, then PV.

## Cleanup

```bash
kubectl delete pod -n pv-demo pod-case4
kubectl delete pvc -n pv-demo pvc-case4
kubectl delete pv pv-case4-node1 pv-case4-node2
# Keep the StorageClass for Case 5, or delete it:
# kubectl delete storageclass local-storage
```
