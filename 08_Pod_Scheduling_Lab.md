
# ⎈ Kubernetes Chronicles — Scheduling Deep Dive

**Study Group:** Kubernetes Study Group
**Trainer:** Deepak Gupta
**Topic:** Pod Scheduling — Node Selector · Node Affinity · Taint & Toleration
**Week:** 3 – 4

---

# 📌 Table of Contents

1. [Why Pod Placement Matters](#1-why-pod-placement-matters)
2. [nodeName](#2-nodename)
3. [Node Selector](#3-node-selector)
4. [Node Affinity](#4-node-affinity)
5. [Taints and Tolerations](#5-taints-and-tolerations)
6. [Comparison — When to Use What](#6-comparison--when-to-use-what)
7. [Combining All Three](#7-combining-all-three)
8. [Hands-On Labs](#8-hands-on-labs)
9. [Quick Reference Cheat Sheet](#9-quick-reference-cheat-sheet)
10. [Interview / CKA Tips](#10-interview--cka-tips)

---

# 1. Why Pod Placement Matters

By default, the `kube-scheduler` places pods on any available node using resource availability scoring. But in production clusters you often need precise control:

* GPU workloads should run only on GPU nodes
* High-memory analytics pods should land on memory-optimised nodes
* Critical system addons should not share nodes with noisy-neighbour workloads
* Tenant workloads should be isolated to dedicated nodes

Kubernetes provides three complementary mechanisms to express these constraints:

| Mechanism | Who Acts | Direction | Hard or Soft | Bypasses Scheduler? |
|---|---|---|---|---|
| `nodeName` | Pod → Node | Direct bind | Hard | ✅ Yes |
| Node Selector | Pod → Node | Attraction | Hard | ❌ No |
| Node Affinity | Pod → Node | Attraction | Hard or Soft | ❌ No |
| Taint & Toleration | Node → Pod | Repulsion | Hard or Soft | ❌ No |

---

# 2. nodeName

## What Is It?

`nodeName` is the most direct way to assign a pod to a node. When `nodeName` is set in the pod spec, the pod is **bound directly to that node, completely bypassing the kube-scheduler**. The kubelet on the named node picks it up and runs it.

## How It Works

```
Normal flow:   Pod created → kube-scheduler evaluates → assigns node → kubelet runs pod
nodeName flow: Pod created → kubelet on named node runs it directly (scheduler skipped)
```

## Deployment Spec

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nodename-workload
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nodename-workload
  template:
    metadata:
      labels:
        app: nodename-workload
    spec:
      nodeName: node01        # ← binds directly to node01, no scheduler involved
      containers:
        - name: app
          image: nginx
```

```bash
# Verify — pod must land on node01
kubectl get pods -o wide
```

## Limitations and Gotchas

| Situation | What Happens |
|---|---|
| Node `node01` does not exist | Pod stays in `Pending` forever |
| Node exists but has insufficient resources | Pod is scheduled anyway but fails to start (kubelet rejects it) |
| Node has a `NoSchedule` taint | Pod is still placed — `nodeName` bypasses taint checks too |
| Replicas > 1 | ALL replicas land on the same single node — no spreading |

> ⚠️ Because `nodeName` bypasses the scheduler entirely, it also bypasses taint/toleration checks, affinity rules, and resource filtering. Use it only for debugging, static system pods (like those in `/etc/kubernetes/manifests`), or very specific pinning scenarios — never for production workloads at scale.

## When nodeName Is Used Internally

Kubernetes itself uses `nodeName` after the scheduler makes a decision — it writes the chosen node name into `spec.nodeName` to bind the pod. So `nodeName` is effectively the output of the scheduling process, not just an input you set manually.

---

# 3. Node Selector

## What Is It?

`nodeSelector` is the simplest scheduling constraint. You label a node and then add a matching `nodeSelector` field in the pod spec. The scheduler will only place the pod on nodes that carry all the specified labels.

## Labelling a Node

```bash
# Add a label to a node
kubectl label node node01 disktype=ssd

# Verify
kubectl get node node01 --show-labels
```

## Deployment Spec

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ssd-workload
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ssd-workload
  template:
    metadata:
      labels:
        app: ssd-workload
    spec:
      containers:
        - name: app
          image: nginx
      nodeSelector:
        disktype: ssd       # all pods land ONLY on nodes with this label
```

## Limitations

* Supports only exact key=value matching — no expressions like "in", "not in", "exists"
* If no matching node exists, all pods stay in `Pending` forever
* For richer logic, use Node Affinity

---

# 4. Node Affinity

## What Is It?

Node Affinity is an advanced, expressive replacement for `nodeSelector`. It supports operators like `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt` and allows you to specify whether a rule is mandatory or merely preferred.

## Two Rule Types

| Rule | Behaviour |
|---|---|
| `requiredDuringSchedulingIgnoredDuringExecution` | Hard rule — pod won't schedule unless matched |
| `preferredDuringSchedulingIgnoredDuringExecution` | Soft rule — scheduler prefers matching nodes, falls back if none |

> `IgnoredDuringExecution` — if node labels change after scheduling, the running pod is NOT evicted.

## Required (Hard) — Pod Must Match

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gpu-workload
spec:
  replicas: 2
  selector:
    matchLabels:
      app: gpu-workload
  template:
    metadata:
      labels:
        app: gpu-workload
    spec:
      containers:
        - name: ml-trainer
          image: tensorflow/tensorflow:latest-gpu
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: nvidia.com/gpu
                    operator: In
                    values:
                      - "true"
```

## Preferred (Soft) — Try to Match, Fallback OK

```yaml
affinity:
  nodeAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80                    # higher = stronger preference (1–100)
        preference:
          matchExpressions:
            - key: zone
              operator: In
              values:
                - us-east-1a
```

## Supported Operators with Examples

### `In` — Label value must be one of the listed values

```yaml
# Pod schedules only on nodes labelled zone=us-east-1a OR zone=us-east-1b
- key: zone
  operator: In
  values:
    - us-east-1a
    - us-east-1b
```

```bash
kubectl label node node01 zone=us-east-1a
kubectl label node node02 zone=eu-west-1a   # this node will NOT match
```

---

### `NotIn` — Label value must NOT be any of the listed values

```yaml
# Pod avoids nodes labelled env=dev or env=staging — lands only on prod nodes
- key: env
  operator: NotIn
  values:
    - dev
    - staging
```

```bash
kubectl label node node01 env=prod      # ✅ eligible
kubectl label node node02 env=dev       # ❌ excluded
```

> Useful for anti-affinity style rules — "keep this pod away from non-production nodes."

---

### `Exists` — Label key must be present (value doesn't matter)

```yaml
# Pod schedules on any node that has the key "gpu" — regardless of its value
- key: gpu
  operator: Exists
  # NOTE: do NOT include a values field when using Exists
```

```bash
kubectl label node node01 gpu=true      # ✅ matches (key exists)
kubectl label node node02 gpu=v100      # ✅ matches (key exists, any value)
# node03 with no gpu label             # ❌ doesn't match
```

> Useful when you label nodes with a capability key but don't standardise the value.

---

### `DoesNotExist` — Label key must be absent entirely

```yaml
# Pod schedules only on nodes that have NO "maintenance" label
- key: maintenance
  operator: DoesNotExist
  # NOTE: do NOT include a values field
```

```bash
kubectl label node node01 maintenance=true   # ❌ excluded — key exists
# node02 with no maintenance label           # ✅ eligible
```

> Great for keeping workloads off nodes that are flagged for maintenance or decommission.

---

### `Gt` — Label value must be greater than the specified number (numeric string comparison)

```yaml
# Pod schedules only on nodes with more than 8 CPU cores
- key: cpu-count
  operator: Gt
  values:
    - "8"     # must be a single string representing a number
```

```bash
kubectl label node node01 cpu-count=4    # ❌ 4 is not > 8
kubectl label node node02 cpu-count=16   # ✅ 16 > 8
kubectl label node node03 cpu-count=8    # ❌ 8 is not > 8 (strict greater than)
```

> Note: The label value must be parseable as an integer. Kubernetes does string-to-integer conversion internally.

---

### `Lt` — Label value must be less than the specified number

```yaml
# Pod schedules only on nodes with fewer than 50 running pods (custom label)
- key: current-pod-count
  operator: Lt
  values:
    - "50"
```

```bash
kubectl label node node01 current-pod-count=30   # ✅ 30 < 50
kubectl label node node02 current-pod-count=60   # ❌ 60 is not < 50
```

> `Gt` and `Lt` are rarely seen in the wild but useful for custom capacity or tier labels.

---

### Combining Operators (AND logic within a `matchExpressions` block)

Multiple expressions under one `nodeSelectorTerms` entry are **ANDed** — all must match:

```yaml
# Node must be in us-east zone AND have gpu label AND NOT be in maintenance
nodeSelectorTerms:
  - matchExpressions:
      - key: zone
        operator: In
        values: [us-east-1a, us-east-1b]
      - key: gpu
        operator: Exists
      - key: maintenance
        operator: DoesNotExist
```

Multiple `nodeSelectorTerms` entries are **ORed** — any one matching is enough:

```yaml
# Node is in us-east OR has a gpu label — either is acceptable
nodeSelectorTerms:
  - matchExpressions:
      - key: zone
        operator: In
        values: [us-east-1a]
  - matchExpressions:
      - key: gpu
        operator: Exists
```

---

## Labelling Nodes for Affinity

```bash
kubectl label node node02 zone=us-east-1a
kubectl label node node03 nvidia.com/gpu=true
```

---

# 5. Taints and Tolerations

## Concept

While Node Selector and Node Affinity tell pods where to go (attraction), Taints and Tolerations work the opposite way — a **taint repels pods from a node**, unless the pod has a matching **toleration** that says "I can handle this."

```
Node (Taint applied) → repels pods
Pod (Toleration defined) → allowed on tainted node
```

## Taint Format

```
key=value:effect
```

## Three Taint Effects

| Effect | Behaviour |
|---|---|
| `NoSchedule` | New pods without a matching toleration are NOT scheduled. Existing pods are unaffected. |
| `PreferNoSchedule` | Scheduler tries to avoid placing non-tolerating pods here, but may still do so if needed. |
| `NoExecute` | New pods without a matching toleration are not scheduled AND existing pods without a toleration are evicted. |

## Applying a Taint to a Node

```bash
# Add a taint
kubectl taint node node01 gpu=true:NoSchedule

# Verify
kubectl describe node node01 | grep -i taint

# Remove a taint (add a trailing dash -)
kubectl taint node node01 gpu=true:NoSchedule-
```

## Deployment with Toleration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gpu-workload
spec:
  replicas: 2
  selector:
    matchLabels:
      app: gpu-workload
  template:
    metadata:
      labels:
        app: gpu-workload
    spec:
      containers:
        - name: trainer
          image: tensorflow/tensorflow:latest-gpu
      tolerations:
        - key: "gpu"
          operator: "Equal"
          value: "true"
          effect: "NoSchedule"
```

## Toleration Operators

| Operator | Meaning |
|---|---|
| `Equal` | key, value, and effect must all match |
| `Exists` | key (and optionally effect) must match — value is ignored |

## Tolerating All Taints (Wildcard)

```yaml
tolerations:
  - operator: "Exists"    # tolerates every taint on every node
```

> Note: Core system components like `kube-proxy` carry this wildcard toleration so they can run on any node, including master/control-plane nodes.

## Built-In System Taints

Kubernetes automatically applies these taints to control scheduling during cluster events:

| Taint | Trigger |
|---|---|
| `node.kubernetes.io/not-ready` | Node is not healthy |
| `node.kubernetes.io/unreachable` | Node controller cannot reach the node |
| `node.kubernetes.io/memory-pressure` | Node is under memory pressure |
| `node.kubernetes.io/disk-pressure` | Node is under disk pressure |
| `node-role.kubernetes.io/control-plane` | Applied to control plane nodes |

---

# 5. Comparison — When to Use What

| Scenario | Best Tool |
|---|---|
| "Only run on SSD nodes" — simple exact match | Node Selector |
| "Prefer GPU nodes, but fallback to CPU is OK" | Node Affinity (preferred) |
| "Must run on GPU nodes, fail otherwise" | Node Affinity (required) |
| "No one should use this node EXCEPT authorised pods" | Taint (NoSchedule) + Toleration |
| "Drain this node — evict current pods and block new ones" | Taint (NoExecute) |
| "Isolate tenant workloads to dedicated nodes" | Node Affinity + Taint & Toleration together |

Key differences at a glance:

* Node Selector / Affinity — pod chooses the node (attraction)
* Taint & Toleration — node rejects unwanted pods (repulsion)
* They are complementary, not interchangeable

---

# 6. Combining All Three

For strong workload isolation (e.g. GPU tenancy), always use all three together:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dedicated-gpu-workload
spec:
  replicas: 2
  selector:
    matchLabels:
      app: dedicated-gpu-workload
  template:
    metadata:
      labels:
        app: dedicated-gpu-workload
    spec:
      containers:
        - name: ml-job
          image: tensorflow/tensorflow:latest-gpu
      # ① Must land on a GPU node (hard affinity)
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: nvidia.com/gpu
                    operator: In
                    values:
                      - "true"
      # ② Tolerate the GPU node's taint so we're not repelled
      tolerations:
        - key: "nvidia.com/gpu"
          operator: "Equal"
          value: "true"
          effect: "NoSchedule"
```

On the node side:

```bash
# Label the node
kubectl label node gpu-node01 nvidia.com/gpu=true

# Taint the node — repel everything without a toleration
kubectl taint node gpu-node01 nvidia.com/gpu=true:NoSchedule
```

Result: Only pods that BOTH tolerate the taint AND match the affinity rule land on `gpu-node01`. All other pods are blocked.

---

# 7. Hands-On Labs

## Lab 1 — nodeName

```bash
# Step 1: Deploy a Deployment pinned directly to node01
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lab1-nodename
spec:
  replicas: 1
  selector:
    matchLabels:
      app: lab1-nodename
  template:
    metadata:
      labels:
        app: lab1-nodename
    spec:
      nodeName: node01
      containers:
        - name: nginx
          image: nginx
EOF

# Step 2: Confirm it lands directly on node01 (no scheduler involvement)
kubectl get pods -l app=lab1-nodename -o wide

# Step 3: Scale to 2 replicas — observe BOTH pods go to node01
kubectl scale deployment lab1-nodename --replicas=2
kubectl get pods -l app=lab1-nodename -o wide

# Cleanup
kubectl delete deployment lab1-nodename
```

## Lab 2 — Node Selector

```bash
# Step 1: Label a node
kubectl label node <node-name> env=production

# Step 2: Deploy a Deployment with nodeSelector
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lab2-nodeselector
spec:
  replicas: 2
  selector:
    matchLabels:
      app: lab2-nodeselector
  template:
    metadata:
      labels:
        app: lab2-nodeselector
    spec:
      containers:
        - name: nginx
          image: nginx
      nodeSelector:
        env: production
EOF

# Step 3: Verify all pods land on the labelled node
kubectl get pods -l app=lab2-nodeselector -o wide

# Step 4: Remove the label — new pods will stay Pending
kubectl label node <node-name> env-
kubectl rollout restart deployment lab2-nodeselector
kubectl get pods -l app=lab2-nodeselector -o wide   # observe Pending

# Cleanup
kubectl delete deployment lab2-nodeselector
```

## Lab 3 — Node Affinity

```bash
# Step 1: Label two nodes differently
kubectl label node node01 tier=frontend
kubectl label node node02 tier=backend

# Step 2: Deploy with required affinity for backend tier
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lab3-affinity
spec:
  replicas: 2
  selector:
    matchLabels:
      app: lab3-affinity
  template:
    metadata:
      labels:
        app: lab3-affinity
    spec:
      containers:
        - name: app
          image: nginx
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: tier
                    operator: In
                    values:
                      - backend
EOF

# Step 3: Confirm pods land only on node02 (backend)
kubectl get pods -l app=lab3-affinity -o wide

# Cleanup
kubectl delete deployment lab3-affinity
```

## Lab 4 — Taints and Tolerations

```bash
# Step 1: Taint a node
kubectl taint node node01 dedicated=gpu:NoSchedule

# Step 2: Deploy WITHOUT toleration — all pods stay Pending on node01
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lab4-no-toleration
spec:
  replicas: 1
  selector:
    matchLabels:
      app: lab4-no-toleration
  template:
    metadata:
      labels:
        app: lab4-no-toleration
    spec:
      containers:
        - name: app
          image: nginx
EOF
kubectl describe pod -l app=lab4-no-toleration   # Events show taint rejection

# Step 3: Deploy WITH toleration — should schedule on node01
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lab4-toleration
spec:
  replicas: 2
  selector:
    matchLabels:
      app: lab4-toleration
  template:
    metadata:
      labels:
        app: lab4-toleration
    spec:
      containers:
        - name: app
          image: nginx
      tolerations:
        - key: "dedicated"
          operator: "Equal"
          value: "gpu"
          effect: "NoSchedule"
EOF
kubectl get pods -l app=lab4-toleration -o wide

# Cleanup
kubectl delete deployment lab4-no-toleration lab4-toleration
kubectl taint node node01 dedicated=gpu:NoSchedule-
```

## Lab 5 — NoExecute Eviction

```bash
# Step 1: Deploy and pin to node01 using nodeName
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lab5-evict
spec:
  replicas: 1
  selector:
    matchLabels:
      app: lab5-evict
  template:
    metadata:
      labels:
        app: lab5-evict
    spec:
      nodeName: node01
      containers:
        - name: app
          image: nginx
EOF
kubectl get pods -l app=lab5-evict -o wide   # confirm on node01

# Step 2: Apply a NoExecute taint — pod gets evicted immediately
kubectl taint node node01 maintenance=true:NoExecute

# Step 3: Watch eviction happen
kubectl get pods -l app=lab5-evict -w

# Cleanup
kubectl taint node node01 maintenance=true:NoExecute-
kubectl delete deployment lab5-evict
```

---

# 8. Quick Reference Cheat Sheet

```
NODE NAME (bypasses scheduler entirely)
─────────────────────────────────────────────────────────
spec:
  nodeName: <exact-node-name>             # pinned directly — no label needed

NODE SELECTOR
─────────────────────────────────────────────────────────
kubectl label node <node> key=value        # label a node
spec:
  nodeSelector:
    key: value                             # deployment template spec

NODE AFFINITY
─────────────────────────────────────────────────────────
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:   # hard
        nodeSelectorTerms:
          - matchExpressions:
              - key: <key>
                operator: In | NotIn | Exists | DoesNotExist
                values: [<value>]

      preferredDuringSchedulingIgnoredDuringExecution:  # soft
        - weight: 1–100
          preference:
            matchExpressions:
              - key: <key>
                operator: In
                values: [<value>]

TAINTS & TOLERATIONS
─────────────────────────────────────────────────────────
kubectl taint node <node> key=value:effect    # add taint
kubectl taint node <node> key=value:effect-   # remove taint

Effects: NoSchedule | PreferNoSchedule | NoExecute

spec:
  tolerations:
    - key: "<key>"
      operator: "Equal" | "Exists"
      value: "<value>"                  # omit if operator=Exists
      effect: "NoSchedule"             # omit to match all effects
```

---

# 9. Interview / CKA Tips

* `nodeSelector` is the oldest and simplest — but it cannot express "NOT" or "OR" conditions. Node Affinity was introduced to overcome these limitations.
* Both `requiredDuring…` and `preferredDuring…` use the suffix `IgnoredDuringExecution` — there is no `RequiredDuringExecution` available as of Kubernetes 1.30 (in alpha/beta).
* A `Taint` alone does NOT guarantee a pod lands on a node — it only repels other pods. Pair it with Node Affinity for guaranteed placement.
* `NoExecute` is the most aggressive taint effect — it evicts already-running pods. Use it for maintenance/drain scenarios.
* `PreferNoSchedule` is like "please avoid this node" — not a hard block.
* The `tolerationSeconds` field (used with `NoExecute`) lets a pod survive on a tainted node for a set duration before eviction.
* System pods (kube-proxy, CoreDNS) tolerate built-in taints like `node.kubernetes.io/not-ready` with a `tolerationSeconds` of 300 — this is why they survive short node blips.
* In CKA exams: use `kubectl explain pod.spec.affinity.nodeAffinity` and `kubectl explain pod.spec.tolerations` to look up field names quickly without memorising YAML.
* You can describe a node to see all its taints: `kubectl describe node <node> | grep -A5 Taints`
