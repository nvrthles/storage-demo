# Case 2 — Access Modes (RWO · ROX · RWX)

## What This Case Covers

Demonstrates all three Kubernetes access modes and their practical effect on pod scheduling and concurrent access. Access modes are a constraint on *how* a volume can be mounted — not a security control.

## Files

| File | What it creates |
|---|---|
| `01-pv-rwo.yaml` | PV with `ReadWriteOnce` — one node, read-write |
| `02-pv-rox.yaml` | PV with `ReadOnlyMany` — many nodes, read-only |
| `03-pv-rwx.yaml` | PV with `ReadWriteMany` — many nodes, read-write |
| `04-pvc-rwo.yaml` | PVC requesting RWO |
| `05-pvc-rox.yaml` | PVC requesting ROX |
| `06-pvc-rwx.yaml` | PVC requesting RWX |
| `07-pod-rwo.yaml` | Single pod on kubwor1 using the RWO PVC |
| `08-deployment-rwx.yaml` | Deployment with 2 replicas sharing the RWX PVC |

## Access Mode Summary

| Mode | Short | Multiple Nodes? | Writable? | Typical Backend |
|---|---|---|---|---|
| ReadWriteOnce | RWO | No (one node) | Yes | Block storage (EBS, local disk) |
| ReadOnlyMany | ROX | Yes | No | Pre-populated NFS, ConfigMap-like data |
| ReadWriteMany | RWX | Yes | Yes | NFS, CephFS, Azure Files |

> hostPath technically accepts any access mode you declare, but Kubernetes only enforces node-level exclusivity for RWO. For true RWX enforcement across nodes, you need a distributed filesystem.

## How to Apply

```bash
# Create all PVs and PVCs
kubectl apply -f 01-pv-rwo.yaml -f 02-pv-rox.yaml -f 03-pv-rwx.yaml
kubectl apply -f 04-pvc-rwo.yaml -f 05-pvc-rox.yaml -f 06-pvc-rwx.yaml

kubectl get pv,pvc -n pv-demo | grep case2   # All three Bound

# RWO demo
kubectl apply -f 07-pod-rwo.yaml
kubectl logs -n pv-demo pod-case2-rwo

# RWX demo — two pods share one volume
kubectl apply -f 08-deployment-rwx.yaml
kubectl get pods -n pv-demo -l app=rwx-writer
kubectl exec -n pv-demo deploy/deploy-case2-rwx -- cat /shared/log.txt
```

## Key Demo: RWO Blocks a Second Node

```bash
# Try creating a second pod on kubwor2 using the same RWO PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: pod-rwo-blocker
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

kubectl get pod -n pv-demo pod-rwo-blocker
# Stays Pending with "Multi-Attach error" — the volume is already mounted on kubwor1

kubectl describe pod -n pv-demo pod-rwo-blocker | tail -10
kubectl delete pod -n pv-demo pod-rwo-blocker
```

## Tips & Gotchas

- **RWO means one *node*, not one *pod*.** Multiple pods on the same node CAN all mount an RWO volume simultaneously. The constraint is cross-node, not cross-pod.

- **Mismatched access modes = PVC Pending.** A PVC requesting RWX will never bind to a PV that only advertises RWO. The PVC will sit Pending indefinitely with no obvious error unless you `describe` it.

- **ROX is rare in practice.** It's useful for read-only datasets shared across many pods (e.g., pre-loaded ML model weights, static config). In the real world, ConfigMaps or object storage usually fill this role.

- **RWX + hostPath is a local-only illusion.** Two pods CAN both mount an RWX hostPath volume — but only if they end up on the SAME node (sharing the same filesystem). If they land on different nodes, each sees its own separate filesystem at the same path. Real RWX requires a shared network filesystem like NFS.

- **Deployment with RWO is a footgun.** If you set `replicas: 2` on a Deployment using an RWO PVC, both pods will try to mount it, one will succeed and the other will hang Pending. Use RWX or StatefulSets for multi-replica storage.

## Cleanup

```bash
kubectl delete -f .
```
