# Case 6 — Label Selector Binding

## What This Case Covers

Demonstrates how PVCs can use `selector.matchLabels` (or `matchExpressions`) to guarantee binding to a specific PV — even when multiple PVs have identical capacity and access modes. This is the correct way to implement tiered storage (gold/silver SLAs) or environment-segregated volumes.

## Files

| File | What it creates |
|---|---|
| `01-pv-gold.yaml` | PV with labels `tier: gold`, `env: demo` — 2Gi, RWO |
| `02-pv-silver.yaml` | PV with labels `tier: silver`, `env: demo` — 2Gi, RWO (identical capacity!) |
| `03-pvc-gold.yaml` | PVC with `selector.matchLabels: {tier: gold}` — will only bind to the gold PV |
| `04-pod.yaml` | Pod using the gold PVC |

## The Problem This Solves

Without label selectors, Kubernetes picks any Available PV that satisfies capacity and access mode. If you have two PVs:
- `pv-case6-gold` (2Gi, RWO, backed by fast NVMe)
- `pv-case6-silver` (2Gi, RWO, backed by slower HDD)

A PVC requesting 2Gi RWO could bind to either one — non-deterministically. If you have a workload that requires fast storage, you can't guarantee it won't end up on the HDD-backed PV.

Label selectors solve this by letting the PVC explicitly declare what it wants.

## How Selector Binding Works

```
pvc-case6-gold
  spec.selector.matchLabels:
    tier: gold
       │
       └──► Kubernetes scans Available PVs for labels matching {tier: gold}
                  │
                  ├── pv-case6-gold   (tier=gold) ← MATCHES → Bound
                  └── pv-case6-silver (tier=silver) ← No match → remains Available
```

## How to Apply

```bash
# Create both PVs — same capacity, same access mode
kubectl apply -f 01-pv-gold.yaml -f 02-pv-silver.yaml
kubectl get pv | grep case6
# Both Available — indistinguishable by capacity/access mode alone

# Create PVC with selector
kubectl apply -f 03-pvc-gold.yaml
kubectl get pvc -n pv-demo pvc-case6-gold
# VOLUME = pv-case6-gold  ← correct PV was chosen

kubectl get pv | grep case6
# pv-case6-gold  → Bound
# pv-case6-silver → Available (untouched)
```

```bash
# Verify: inspect the selector stored on the PVC
kubectl get pvc -n pv-demo pvc-case6-gold -o jsonpath='{.spec.selector}' | python3 -m json.tool

# Deploy a pod and verify it runs
kubectl apply -f 04-pod.yaml
kubectl logs -n pv-demo pod-case6
```

## matchExpressions — More Flexible Selectors

The YAML uses `matchLabels` (exact match). For more complex rules, use `matchExpressions`:

```yaml
selector:
  matchExpressions:
    - key: tier
      operator: In
      values: [gold, platinum]   # Accept either tier
    - key: env
      operator: NotIn
      values: [staging]          # Exclude staging PVs
```

`operator` options: `In`, `NotIn`, `Exists`, `DoesNotExist`

## Tips & Gotchas

- **Label selectors disable implicit binding.** Once you set a `selector` on a PVC, Kubernetes ONLY considers PVs that match the selector. It will NOT fall back to unlabeled PVs or PVs with different labels, even if they have the right capacity and access mode. The PVC will stay Pending forever if no matching Available PV exists.

- **Labels must be on the PV, not in annotations.** Kubernetes PV/PVC binding uses `metadata.labels`, not `metadata.annotations`. Putting tier/env in annotations won't work with `matchLabels`.

- **Selectors are one-way.** PVCs select PVs, not the other way around. A PV can't "reserve itself" for a specific PVC using labels — it just sits Available until a matching PVC arrives. Use `volumeName` in the PVC (as in Case 3) if you need explicit one-to-one binding.

- **Combined with `volumeName`.** You can use both `volumeName` AND `selector` in a PVC, but `volumeName` alone is usually sufficient for explicit binding. Using both is redundant unless you want extra safety checks.

- **StorageClass selectors don't work the same way.** A StorageClass controls dynamic provisioning behavior, not PV selection. For label-based binding, you must use `storageClassName: ""` (no class) or a class with `no-provisioner` — otherwise a dynamic provisioner might ignore your labels entirely.

## Cleanup

```bash
kubectl delete pod -n pv-demo pod-case6
kubectl delete pvc -n pv-demo pvc-case6-gold
kubectl delete pv pv-case6-gold pv-case6-silver
```
