# Kubernetes Persistent Volumes — Demo Guide

**Cluster:** Tax Admin Cluster  
**Namespace:** `pv-demo`  


---

## Concepts at a Glance

| Object | Scope | Who Creates It | What It Represents |
|---|---|---|---|
| **PersistentVolume (PV)** | Cluster-wide | Admin | A piece of actual storage (disk, NFS, cloud volume) |
| **PersistentVolumeClaim (PVC)** | Namespace | Developer | A request for storage — "give me 1Gi, RWO" |
| **StorageClass** | Cluster-wide | Admin | A storage profile (provisioner, reclaim policy, bind mode) |

A PVC is like a ticket — you describe what you need, and Kubernetes finds (or creates) a PV that matches.

```
Pod → PVC → PV → Physical Storage (disk / NFS / cloud)
```

### PV Lifecycle

```
Available → Bound → Released → Available (after manual reclaim)
                 ↘ Deleted  (if reclaimPolicy: Delete + provisioner)
```

### Access Modes

| Mode | Abbreviation | Meaning |
|---|---|---|
| ReadWriteOnce | RWO | Read-write by one node at a time |
| ReadOnlyMany | ROX | Read-only by many nodes simultaneously |
| ReadWriteMany | RWX | Read-write by many nodes simultaneously |

> Note: Support depends on the storage backend. hostPath and local volumes only reliably support RWO.

### Reclaim Policies

| Policy | What happens when PVC is deleted |
|---|---|
| **Retain** | PV stays, enters `Released` state. Data preserved. Admin must reclaim manually. |
| **Delete** | PV and underlying storage are deleted automatically (requires a provisioner). |
| **Recycle** | *Deprecated.* Wipes data and makes PV `Available` again. |

---

## Environment Setup

Set your kubeconfig once at the start of your terminal session:

```bash
export KUBECONFIG="/Users/nvrthles/NRS Infra/Tax Admin Cluster/Kubeconfig/63912218-48cc-4de5-b860-541e74e30c35"
```

Verify connectivity:

```bash
kubectl get nodes
# Expected: nrs-hq-kubmas1 (control-plane), nrs-hq-kubwor1, nrs-hq-kubwor2
```

### Pre-flight: Create Host Directories on Worker Nodes

hostPath and local PVs need the directories to exist on the worker nodes before Pods start.  
SSH into each worker and run:

```bash
# On nrs-hq-kubwor1 (10.8.3.156)
ssh user@10.8.3.156
sudo mkdir -p /mnt/pv-demo/{case1,case2-rwo,case2-rox,case2-rwx,case3-retain,case3-delete,case4,case5-0,case6-gold,case6-silver}
sudo chmod 777 /mnt/pv-demo/*

# On nrs-hq-kubwor2 (10.8.3.157)
ssh user@10.8.3.157
sudo mkdir -p /mnt/pv-demo/{case4,case5-1}
sudo chmod 777 /mnt/pv-demo/*
```

### Create the Namespace

```bash
kubectl apply -f pv-demo/00-namespace.yaml

# Verify
kubectl get namespace pv-demo
```

---

## Case 1 — Static hostPath PV + PVC + Pod

**Directory:** `case1-static-hostpath/`

**What this demonstrates:**
- The most basic PV/PVC workflow
- How a PVC implicitly binds to an Available PV by matching capacity and access mode
- How a Pod mounts a PVC and writes persistent data

### Architecture

```
pod-case1  →  pvc-case1  →  pv-case1  →  /mnt/pv-demo/case1 (on kubwor1)
```

### Step 1: Create the PV

```bash
kubectl apply -f pv-demo/case1-static-hostpath/01-pv.yaml

kubectl get pv pv-case1
# STATUS should be: Available
```

**What `kubectl get pv` shows:**

| Field | Meaning |
|---|---|
| CAPACITY | Storage size advertised by the PV |
| ACCESS MODES | RWO / ROX / RWX |
| RECLAIM POLICY | What happens when PVC is deleted |
| STATUS | Available / Bound / Released / Failed |
| CLAIM | Which PVC is bound (namespace/name) |
| STORAGECLASS | Empty = no class (manual binding) |

### Step 2: Create the PVC

```bash
kubectl apply -f pv-demo/case1-static-hostpath/02-pvc.yaml

kubectl get pvc -n pv-demo pvc-case1
# STATUS should change to: Bound
# VOLUME should show: pv-case1
```

**What just happened:**  
Kubernetes scanned all `Available` PVs and found `pv-case1` — same storageClass (`""`), access mode (`RWO`), and sufficient capacity (1Gi). It set both the PV and PVC to `Bound` and wrote a `claimRef` into the PV locking it to this PVC.

```bash
# Inspect the binding
kubectl describe pv pv-case1 | grep -A5 "Claim:"
kubectl describe pvc -n pv-demo pvc-case1 | grep "Volume:"
```

### Step 3: Create the Pod

```bash
kubectl apply -f pv-demo/case1-static-hostpath/03-pod.yaml

kubectl get pod -n pv-demo pod-case1 -w
# Wait until STATUS = Running
```

```bash
# See the data the pod wrote
kubectl logs -n pv-demo pod-case1
```

**Verify data persists — delete and recreate the pod:**

```bash
kubectl delete pod -n pv-demo pod-case1
kubectl apply -f pv-demo/case1-static-hostpath/03-pod.yaml
kubectl logs -n pv-demo pod-case1
# The log.txt file now has TWO entries — data survived the pod restart
```

### Cleanup

```bash
kubectl delete -f pv-demo/case1-static-hostpath/03-pod.yaml
kubectl delete -f pv-demo/case1-static-hostpath/02-pvc.yaml
kubectl delete -f pv-demo/case1-static-hostpath/01-pv.yaml
```

---

## Case 2 — Access Modes (RWO · ROX · RWX)

**Directory:** `case2-access-modes/`

**What this demonstrates:**
- The three access modes and how they constrain scheduling
- How RWX enables multiple pods on different nodes to share storage
- That RWO allows only one node at a time (not one pod — one node)

### Architecture

```
pod-case2-rwo  →  pvc-case2-rwo  →  pv-case2-rwo  (one node, read-write)
                  pvc-case2-rox  →  pv-case2-rox  (many nodes, read-only)
deploy-case2-rwx (2 replicas) →  pvc-case2-rwx  →  pv-case2-rwx  (many nodes, read-write)
```

### Apply all PVs and PVCs

```bash
kubectl apply -f pv-demo/case2-access-modes/01-pv-rwo.yaml
kubectl apply -f pv-demo/case2-access-modes/02-pv-rox.yaml
kubectl apply -f pv-demo/case2-access-modes/03-pv-rwx.yaml
kubectl apply -f pv-demo/case2-access-modes/04-pvc-rwo.yaml
kubectl apply -f pv-demo/case2-access-modes/05-pvc-rox.yaml
kubectl apply -f pv-demo/case2-access-modes/06-pvc-rwx.yaml

kubectl get pv,pvc -n pv-demo | grep case2
# All three PVCs should be Bound
```

### RWO — Single Pod, Single Node

```bash
kubectl apply -f pv-demo/case2-access-modes/07-pod-rwo.yaml
kubectl logs -n pv-demo pod-case2-rwo
```

**Key point:** Try to create a second pod on a *different node* using the same RWO PVC — it will stay Pending because the volume is already mounted on kubwor1.

```bash
# Demonstration: second pod trying to use the same RWO PVC from kubwor2
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: pod-case2-rwo-2
  namespace: pv-demo
spec:
  nodeSelector:
    kubernetes.io/hostname: nrs-hq-kubwor2
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "60"]
    volumeMounts:
    - name: vol
      mountPath: /data
  volumes:
  - name: vol
    persistentVolumeClaim:
      claimName: pvc-case2-rwo
EOF

kubectl get pod -n pv-demo pod-case2-rwo-2
# STATUS = Pending (cannot mount RWO volume that is already on another node)
kubectl describe pod -n pv-demo pod-case2-rwo-2 | grep -A3 "Events:"
kubectl delete pod -n pv-demo pod-case2-rwo-2
```

### RWX — Multiple Pods Sharing Storage

```bash
kubectl apply -f pv-demo/case2-access-modes/08-deployment-rwx.yaml

kubectl get pods -n pv-demo -l app=rwx-writer
# Two pods, potentially on different nodes

# Both pods write to the same file
kubectl exec -n pv-demo deploy/deploy-case2-rwx -- cat /shared/log.txt
# Should show entries from two different hostnames
```

### Cleanup

```bash
kubectl delete -f pv-demo/case2-access-modes/
```

---

## Case 3 — Reclaim Policies (Retain vs Delete)

**Directory:** `case3-reclaim-policies/`

**What this demonstrates:**
- `Retain`: PV survives PVC deletion, data is preserved, PV enters `Released` state
- `Delete`: PV is deleted with PVC (only fully automatic with a dynamic provisioner)
- How to manually reclaim a Released PV so it can bind again

### Apply PVs and PVCs

```bash
kubectl apply -f pv-demo/case3-reclaim-policies/01-pv-retain.yaml
kubectl apply -f pv-demo/case3-reclaim-policies/02-pv-delete.yaml
kubectl apply -f pv-demo/case3-reclaim-policies/03-pvc-retain.yaml
kubectl apply -f pv-demo/case3-reclaim-policies/04-pvc-delete.yaml

kubectl get pv | grep case3
# Both should be Bound
```

### Write Data via Pod

```bash
kubectl apply -f pv-demo/case3-reclaim-policies/05-pod.yaml
kubectl logs -n pv-demo pod-case3-retain
# Shows "Important data written..."
```

### Demonstrate Retain Policy

```bash
# Delete the pod, then the PVC
kubectl delete pod -n pv-demo pod-case3-retain
kubectl delete pvc -n pv-demo pvc-case3-retain

kubectl get pv pv-case3-retain
# STATUS = Released  ← data is still on disk, but PV cannot bind to a new PVC yet
```

**Why can't a new PVC bind to a Released PV?**  
The PV still has a `claimRef` pointing to the deleted PVC. Kubernetes won't let a different PVC bind to it until an admin explicitly clears that reference.

```bash
# Inspect the stale claimRef
kubectl get pv pv-case3-retain -o jsonpath='{.spec.claimRef}' | python3 -m json.tool
```

### Manually Reclaim the PV

```bash
# Remove the claimRef — PV transitions from Released → Available
kubectl patch pv pv-case3-retain -p '{"spec":{"claimRef":null}}'

kubectl get pv pv-case3-retain
# STATUS = Available  ← ready to bind to a new PVC
```

**Verify data is still there:**

```bash
# SSH into nrs-hq-kubwor1 and check:
ssh user@10.8.3.156 "cat /mnt/pv-demo/case3-retain/important.txt"
# The file is still there despite the PVC being deleted
```

### Demonstrate Delete Policy

```bash
kubectl get pv pv-case3-delete
# STATUS = Bound (bound to pvc-case3-delete)

kubectl delete pvc -n pv-demo pvc-case3-delete

kubectl get pv pv-case3-delete
# For a statically provisioned hostPath PV, the PV object is NOT deleted —
# Delete policy only triggers automatic deletion when a dynamic provisioner manages the PV.
# This is an important nuance: always verify behavior with your specific storage backend.
```

### Cleanup

```bash
kubectl delete -f pv-demo/case3-reclaim-policies/
```

---

## Case 4 — Local PV with NodeAffinity + StorageClass

**Directory:** `case4-local-pv/`

**What this demonstrates:**
- `local` volume type (vs `hostPath`) — declares node ownership explicitly via `nodeAffinity`
- `StorageClass` with `provisioner: kubernetes.io/no-provisioner`
- `volumeBindingMode: WaitForFirstConsumer` — PVC stays Pending until a Pod schedules
- How the scheduler uses PV nodeAffinity to co-locate Pod and storage

### hostPath vs local — Key Difference

| | hostPath | local |
|---|---|---|
| Node binding | None — pod can land on any node | Declared via `nodeAffinity` |
| Scheduler awareness | Not volume-aware | Scheduler respects nodeAffinity |
| WaitForFirstConsumer support | No | Yes |
| Recommended for production | No | Yes (still needs operator care) |

### Step 1: Create the StorageClass

```bash
kubectl apply -f pv-demo/case4-local-pv/01-storageclass.yaml

kubectl get storageclass local-storage
# VOLUMEBINDINGMODE should be: WaitForFirstConsumer
```

### Step 2: Create PVs on Both Nodes

```bash
kubectl apply -f pv-demo/case4-local-pv/02-pv-node1.yaml
kubectl apply -f pv-demo/case4-local-pv/03-pv-node2.yaml

kubectl get pv | grep case4
# Both Available, storageClass = local-storage
```

### Step 3: Create the PVC

```bash
kubectl apply -f pv-demo/case4-local-pv/04-pvc.yaml

kubectl get pvc -n pv-demo pvc-case4
# STATUS = Pending  ← WaitForFirstConsumer — PVC waits for a Pod
```

**Why Pending?**  
With `WaitForFirstConsumer`, Kubernetes intentionally delays binding. It waits to see where the Pod gets scheduled, then binds the PVC to the PV on that node. This prevents PVC binding from constraining pod scheduling to the wrong node.

### Step 4: Create the Pod — Watch Binding Happen

```bash
kubectl apply -f pv-demo/case4-local-pv/05-pod.yaml

# Watch binding in real time
kubectl get pvc -n pv-demo pvc-case4 -w
# Should transition: Pending → Bound (once pod is scheduled)

kubectl get pod -n pv-demo pod-case4 -w
# STATUS transitions: Pending → ContainerCreating → Running
```

```bash
# Find out which node/PV was chosen
kubectl get pvc -n pv-demo pvc-case4 -o jsonpath='{.spec.volumeName}'

kubectl logs -n pv-demo pod-case4
# Shows "Local PV demo — running on node: nrs-hq-kubwor1" (or kubwor2)
```

### Cleanup

```bash
kubectl delete -f pv-demo/case4-local-pv/05-pod.yaml
kubectl delete -f pv-demo/case4-local-pv/04-pvc.yaml
kubectl delete -f pv-demo/case4-local-pv/02-pv-node1.yaml
kubectl delete -f pv-demo/case4-local-pv/03-pv-node2.yaml
# Keep the StorageClass — Case 5 reuses it
```

---

## Case 5 — StatefulSet with volumeClaimTemplates

**Directory:** `case5-statefulset/`

**What this demonstrates:**
- `volumeClaimTemplates` — each StatefulSet Pod automatically gets its own PVC
- Stable storage identity: Pod `webapp-0` always uses PVC `data-webapp-0`
- Data survives Pod deletion and rescheduling
- Scale up/down behavior

### Pre-requisite

Case 4's StorageClass must exist:
```bash
kubectl get storageclass local-storage
# If missing: kubectl apply -f pv-demo/case4-local-pv/01-storageclass.yaml
```

### Step 1: Create PVs (2 replicas = 2 PVs)

```bash
kubectl apply -f pv-demo/case5-statefulset/01-pv-sts-0.yaml
kubectl apply -f pv-demo/case5-statefulset/02-pv-sts-1.yaml

kubectl get pv | grep case5
# pv-case5-sts-0 on kubwor1, pv-case5-sts-1 on kubwor2 — both Available
```

### Step 2: Create the Headless Service

StatefulSets require a headless service for stable DNS.

```bash
kubectl apply -f pv-demo/case5-statefulset/04-headless-service.yaml
```

### Step 3: Create the StatefulSet

```bash
kubectl apply -f pv-demo/case5-statefulset/03-statefulset.yaml

# Watch pods come up one at a time (ordered rollout)
kubectl get pods -n pv-demo -l app=webapp -w
# webapp-0 starts first, then webapp-1
```

```bash
# Kubernetes auto-created one PVC per Pod
kubectl get pvc -n pv-demo | grep data-webapp
# data-webapp-0  Bound  pv-case5-sts-0
# data-webapp-1  Bound  pv-case5-sts-1
```

```bash
# Check each pod's logs
kubectl logs -n pv-demo webapp-0
kubectl logs -n pv-demo webapp-1
```

### Demonstrate Stable Identity

```bash
# Delete webapp-0 — it will be recreated and reattach to the same PVC
kubectl delete pod -n pv-demo webapp-0

kubectl get pods -n pv-demo -w
# New webapp-0 pod appears

kubectl logs -n pv-demo webapp-0
# history.txt now has TWO entries for webapp-0 — data persisted across restart
```

**PVCs are NOT deleted when pods are deleted** — that is intentional. StatefulSet PVCs must be deleted manually:

```bash
kubectl get pvc -n pv-demo | grep data-webapp
# Still there, even though pod was recreated
```

### Scale Down and Back Up

```bash
# Scale down to 1 replica
kubectl scale statefulset -n pv-demo webapp --replicas=1
# webapp-1 pod is deleted, but data-webapp-1 PVC remains

kubectl get pvc -n pv-demo | grep data-webapp
# data-webapp-1 still exists — data preserved

# Scale back up
kubectl scale statefulset -n pv-demo webapp --replicas=2
kubectl logs -n pv-demo webapp-1
# history.txt has the original entry AND the new start entry
```

### Cleanup

```bash
kubectl delete statefulset -n pv-demo webapp
kubectl delete svc -n pv-demo webapp
# PVCs must be deleted manually (StatefulSet doesn't own them)
kubectl delete pvc -n pv-demo data-webapp-0 data-webapp-1
kubectl delete pv pv-case5-sts-0 pv-case5-sts-1
```

---

## Case 6 — Label Selector Binding

**Directory:** `case6-label-selectors/`

**What this demonstrates:**
- How PVCs use `selector.matchLabels` to target a specific PV
- Prevents accidental binding when multiple PVs have the same capacity and access mode
- Useful for tiered storage (gold/silver SLAs) or environment segregation (prod/staging)

### Architecture

```
pv-case6-gold  (tier=gold)  ←── pvc-case6-gold (selector: tier=gold)  ← pod-case6
pv-case6-silver (tier=silver) ← unbound (no PVC requests tier=silver)
```

### Step 1: Create Both PVs

Both PVs have **identical** capacity (2Gi) and access mode (RWO). Without a selector, a PVC could bind to either. With the selector, binding is deterministic.

```bash
kubectl apply -f pv-demo/case6-label-selectors/01-pv-gold.yaml
kubectl apply -f pv-demo/case6-label-selectors/02-pv-silver.yaml

kubectl get pv | grep case6
# Both Available — same size, same access mode
```

### Step 2: Create the PVC with Selector

```bash
kubectl apply -f pv-demo/case6-label-selectors/03-pvc-gold.yaml

kubectl get pvc -n pv-demo pvc-case6-gold
kubectl get pv | grep case6
# pvc-case6-gold → Bound to pv-case6-gold (tier=gold)
# pv-case6-silver → still Available (selector prevented binding)
```

**Inspect the selector on the PVC:**

```bash
kubectl get pvc -n pv-demo pvc-case6-gold -o jsonpath='{.spec.selector}' | python3 -m json.tool
```

### Step 3: Pod Uses the Labeled Storage

```bash
kubectl apply -f pv-demo/case6-label-selectors/04-pod.yaml
kubectl logs -n pv-demo pod-case6
# "Using gold-tier storage"
```

### Cleanup

```bash
kubectl delete -f pv-demo/case6-label-selectors/
```

---

## Quick Reference — Essential Commands

### Inspect PV/PVC State

```bash
# All PVs cluster-wide
kubectl get pv

# All PVCs in pv-demo namespace
kubectl get pvc -n pv-demo

# Full detail (events, bindings, capacity)
kubectl describe pv <pv-name>
kubectl describe pvc -n pv-demo <pvc-name>

# Raw JSON/YAML for scripting
kubectl get pv <pv-name> -o yaml
kubectl get pvc -n pv-demo <pvc-name> -o jsonpath='{.spec.volumeName}'
```

### Watch for State Changes

```bash
# Watch PVC bind in real time
kubectl get pvc -n pv-demo -w

# Watch pod start up
kubectl get pod -n pv-demo -w

# Events (shows scheduling/binding errors)
kubectl get events -n pv-demo --sort-by='.lastTimestamp'
```

### Exec Into a Pod to Inspect Volume

```bash
kubectl exec -it -n pv-demo <pod-name> -- sh
# Inside pod:
df -h /data          # Check mount and available space
ls -la /data         # List files on the volume
cat /data/log.txt    # Read persisted data
```

### Reclaim a Released PV

```bash
# After PVC is deleted, PV enters Released state
# Clear claimRef to make it Available again
kubectl patch pv <pv-name> -p '{"spec":{"claimRef":null}}'
```

### Check Storage Classes

```bash
kubectl get storageclass
kubectl describe storageclass local-storage
```

### Force Delete a Terminating PVC

```bash
# If a PVC is stuck terminating (pod not fully terminated yet)
kubectl delete pvc -n pv-demo <pvc-name> --grace-period=0 --force
```

---

## Full Teardown

Remove everything created by this demo:

```bash
# Delete namespace and all namespaced resources (PVCs, pods, deployments, services)
kubectl delete namespace pv-demo

# Delete cluster-scoped resources (PVs and StorageClass are NOT namespace-scoped)
kubectl delete pv pv-case1 pv-case2-rwo pv-case2-rox pv-case2-rwx \
               pv-case3-retain pv-case3-delete \
               pv-case4-node1 pv-case4-node2 \
               pv-case5-sts-0 pv-case5-sts-1 \
               pv-case6-gold pv-case6-silver

kubectl delete storageclass local-storage

# Verify nothing remains
kubectl get pv | grep -E "case[1-6]"
kubectl get storageclass local-storage
```

Clean up host directories (run on each worker node):

```bash
# On nrs-hq-kubwor1 and nrs-hq-kubwor2
sudo rm -rf /mnt/pv-demo/
```

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| PVC stuck `Pending` | No matching Available PV | Check storageClass, access mode, capacity match; check PV labels if using selector |
| PVC stuck `Pending` with `local-storage` | WaitForFirstConsumer — no Pod yet | Apply the Pod; PVC binds after scheduling |
| Pod stuck `Pending` with `Multi-Attach error` | RWO volume already mounted on another node | Delete the pod holding the volume or use a different PVC |
| PV stuck `Released` | claimRef still set after PVC deletion | Patch PV: `kubectl patch pv <name> -p '{"spec":{"claimRef":null}}'` |
| `hostPath` directory missing | Dir doesn't exist on the node | SSH to node and create it; `type: DirectoryOrCreate` creates it on the fly |
| StatefulSet pod won't start | PVC capacity or storageClass mismatch with pre-provisioned PV | Check PVC name convention: `<claimName>-<statefulset>-<ordinal>` |
