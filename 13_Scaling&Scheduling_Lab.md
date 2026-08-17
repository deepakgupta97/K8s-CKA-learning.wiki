# 🚀 Kubernetes HPA, Pod Priority, Preemption & PDB — Hands-On Lab

> **Session Goal:** Understand how Kubernetes manages workload resilience and scheduling priority — from automatic pod scaling with HPA, to protecting workloads during disruptions with PDB, to ensuring critical pods always get resources through Priority Classes and Preemption.

---

## 📖 Table of Contents

* [Overview](#overview)
* [Concept Map — How These Four Topics Connect](#concept-map--how-these-four-topics-connect)
* [Architecture & Key Concepts](#architecture--key-concepts)
* [Prerequisites](#prerequisites)
* [Lab Structure](#lab-structure)
* [Lab 00 — Metrics Server Setup](#lab-00--metrics-server-setup)
* [Lab 01 — Horizontal Pod Autoscaler (HPA)](#lab-01--horizontal-pod-autoscaler-hpa)
* [Lab 02 — Pod Priority & PriorityClasses](#lab-02--pod-priority--priorityclasses)
* [Lab 03 — Preemption](#lab-03--preemption)
* [Lab 04 — Pod Disruption Budget (PDB)](#lab-04--pod-disruption-budget-pdb)
* [Lab 05 — Putting It All Together (Bonus)](#lab-05--putting-it-all-together-bonus-)
* [Cleanup](#cleanup)
* [References](#references)

---

## Overview

This lab covers four tightly related Kubernetes features that together give you fine-grained control over **workload availability, resource fairness, and scheduling behaviour**.

| Topic | What It Does |
|---|---|
| **HPA** | Automatically scales pod replicas up/down based on CPU, memory, or custom metrics |
| **Pod Priority** | Assigns a numeric priority to pods so the scheduler prefers placing high-priority pods first |
| **Preemption** | Allows a high-priority pod to evict lower-priority pods when the cluster has no free capacity |
| **PDB** | Limits how many pods of a workload can be simultaneously unavailable during voluntary disruptions |

By the end of this lab you will be able to:

* Deploy and test an HPA against CPU load with `metrics-server`
* Define `PriorityClass` objects and assign them to pods
* Observe preemption evicting lower-priority pods to make room for a critical pod
* Create `PodDisruptionBudget` objects and verify they block unsafe node drains
* Combine all four features on a realistic multi-tier application

---

## Concept Map — How These Four Topics Connect

```
                     CLUSTER CAPACITY
                           │
          ┌────────────────┼────────────────┐
          │                │                │
     [Too much load]  [Node full]    [Maintenance]
          │                │                │
          ▼                ▼                ▼
        HPA           Preemption          PDB
  (scale replicas)  (evict low-pri  (protect min
                      pods for        replicas
                      high-pri)       during drain)
                           │
                     PriorityClass
                  (decides who gets evicted)
```

> 💡 **Key Insight:** HPA reacts to *load*. Priority + Preemption reacts to *capacity*. PDB protects against *disruption*. Together they form the complete workload resilience stack.

---

## Architecture & Key Concepts

```
┌─────────────────────────────────────────────────────────┐
│                   Kubernetes Cluster                     │
│                                                          │
│  ┌───────────────────────────────────────────────────┐  │
│  │               HPA Controller Loop                 │  │
│  │  metrics-server → HPA object → Deployment replicas│  │
│  └───────────────────────────────────────────────────┘  │
│                                                          │
│  ┌─────────────────┐   ┌───────────────────────────┐   │
│  │  PriorityClass  │   │   PodDisruptionBudget      │   │
│  │  critical: 1000 │   │   minAvailable: 1          │   │
│  │  high:      500 │   │   selector: app=api        │   │
│  │  low:       100 │   └───────────────────────────┘   │
│  └────────┬────────┘                                     │
│           │ assigned via priorityClassName               │
│  ┌────────▼────────────────────────────────────────┐   │
│  │                   Scheduler                      │   │
│  │  1. Can pod fit? → Yes → Place it               │   │
│  │  2. Can pod fit? → No  → Preempt lower-pri pods │   │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### HPA — Key Fields

| Field | Meaning |
|---|---|
| `scaleTargetRef` | The Deployment / ReplicaSet to scale |
| `minReplicas` | Floor — never scale below this |
| `maxReplicas` | Ceiling — never scale above this |
| `metrics[].resource.target.averageUtilization` | Target CPU/memory utilization % across all pods |

### PriorityClass — Key Fields

| Field | Meaning |
|---|---|
| `value` | Integer priority (higher = more important; system default is ~1 billion) |
| `globalDefault` | If `true`, this class is applied to pods without an explicit class |
| `preemptionPolicy` | `PreemptLowerPriority` (default) or `Never` (non-preempting) |
| `description` | Human-readable explanation of when to use this class |

### PDB — Key Fields

| Field | Meaning |
|---|---|
| `minAvailable` | Minimum pods that must remain up (integer or %) |
| `maxUnavailable` | Maximum pods that may be down at once (integer or %) |
| `selector` | Label selector matching the pods this PDB protects |

> ⚠️ **Rule:** Only one of `minAvailable` or `maxUnavailable` can be set per PDB, not both.

---

## Prerequisites

Before starting the labs, ensure you have:

* A running Kubernetes cluster (v1.26+) — `kind`, `minikube`, or a managed cluster
* `kubectl` configured and connected to your cluster
* Basic familiarity with Deployments, Services, and resource requests/limits

Verify your setup:

```bash
kubectl version --short
kubectl get nodes
kubectl top nodes    # Will fail until metrics-server is installed in Lab 00
```

---

## Lab Structure

```
kubernetes-workload-resilience/
├── 00-prereqs/          # Install and verify metrics-server
├── 01-hpa/              # HPA — CPU-based autoscaling
├── 02-priority/         # PriorityClass definitions and pod assignment
├── 03-preemption/       # Trigger and observe preemption
├── 04-pdb/              # PodDisruptionBudget — protect against drains
└── 05-combined/         # ⭐ Bonus — full attendance app with all features
```

---

## Lab 00 — Metrics Server Setup

**Objective:** Install `metrics-server` so HPA can query live CPU and memory utilisation from pods.

> 📌 **Why this matters:** Without `metrics-server`, the HPA controller cannot fetch resource metrics and will remain in an `<unknown>` state. It is a required dependency for Labs 01 and 05.

### Step 1: Install metrics-server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

If you are running on a local cluster (kind / minikube) without valid TLS certificates, patch the deployment to skip TLS verification:

```bash
kubectl patch deployment metrics-server \
  -n kube-system \
  --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

### Step 2: Wait for metrics-server to be ready

```bash
kubectl wait --namespace kube-system \
  deployment/metrics-server \
  --for=condition=Available \
  --timeout=120s
```

### Step 3: Verify metrics are flowing

```bash
kubectl top nodes
kubectl top pods -A
```

✅ **Expected:** CPU and memory readings appear for each node and pod. If you see `<unknown>`, wait 60 seconds and retry.

---

## Lab 01 — Horizontal Pod Autoscaler (HPA)

**Objective:** Deploy a CPU-intensive workload, attach an HPA, generate load, and watch Kubernetes automatically scale replicas up — then back down when load subsides.

### Concept

The HPA controller queries `metrics-server` every 15 seconds (default). When average CPU utilisation across all pods exceeds the target, it increases `replicas`. When utilisation drops, it scales down (with a 5-minute cool-down by default).

```
                   metrics-server
                        │
                        ▼  (every 15s)
               HPA Controller
                        │
         ┌──────────────┼──────────────┐
         │              │              │
    avg CPU > target  within range   avg CPU < target
         │                                │
    scale UP replicas              scale DOWN replicas
```

### Resources in this lab

| File | Description |
|---|---|
| `attendance-api-deploy.yaml` | Attendance API Deployment with CPU requests set |
| `attendance-api-svc.yaml` | ClusterIP Service for the API |
| `attendance-api-hpa.yaml` | HPA targeting 50% average CPU utilisation |
| `load-generator.yaml` | Busybox pod that hammers the API to generate load |

### Step 1: Deploy the Attendance API with resource requests

> ⚠️ **Important:** HPA only works when pods have `resources.requests.cpu` defined. Without this, `metrics-server` cannot calculate utilisation percentage.

```yaml
# attendance-api-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-api
  labels:
    app: attendance-api
spec:
  replicas: 1
  selector:
    matchLabels:
      app: attendance-api
  template:
    metadata:
      labels:
        app: attendance-api
    spec:
      containers:
      - name: attendance-api
        image: nginx:alpine          # using nginx as a stand-in for the API
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "250m"
            memory: "256Mi"
```

```bash
kubectl apply -f 01-hpa/attendance-api-deploy.yaml
kubectl apply -f 01-hpa/attendance-api-svc.yaml
kubectl get pods -l app=attendance-api
```

### Step 2: Create the HPA

```yaml
# attendance-api-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: attendance-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: attendance-api
  minReplicas: 1
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

```bash
kubectl apply -f 01-hpa/attendance-api-hpa.yaml
kubectl get hpa attendance-api-hpa
```

✅ **Expected:** The `TARGETS` column shows `<current>/<target>` (e.g., `3%/50%`) and `REPLICAS` shows `1`.

### Step 3: Generate CPU load

Open a **second terminal** and watch the HPA in real time:

```bash
# Terminal 2 — watch scaling events
kubectl get hpa attendance-api-hpa --watch
```

In **Terminal 1**, launch the load generator:

```yaml
# load-generator.yaml
apiVersion: v1
kind: Pod
metadata:
  name: load-generator
spec:
  containers:
  - name: load
    image: busybox:1.35
    command: ["/bin/sh", "-c"]
    args:
    - |
      while true; do
        wget -q -O- http://attendance-api-svc > /dev/null 2>&1
      done
```

```bash
kubectl apply -f 01-hpa/load-generator.yaml
```

### Step 4: Observe scale-out

```bash
# Watch CPU utilisation climb and replicas increase
kubectl get hpa attendance-api-hpa --watch

# Also watch pods being created
kubectl get pods -l app=attendance-api --watch
```

✅ **Expected:** Within ~2 minutes, `REPLICAS` climbs from `1` toward `5` as CPU utilisation crosses 50%.

### Step 5: Stop the load and observe scale-in

```bash
kubectl delete pod load-generator
```

Watch the HPA scale back down (takes 5 minutes by default due to the scale-down stabilisation window):

```bash
kubectl get hpa attendance-api-hpa --watch
```

✅ **Expected:** Replicas reduce back to `1` after utilisation drops below the target threshold.

### Step 6: Inspect HPA events

```bash
kubectl describe hpa attendance-api-hpa
```

Look for `Events:` at the bottom — you will see entries like `SuccessfulRescale` with the reason and old/new replica counts.

---

## Lab 02 — Pod Priority & PriorityClasses

**Objective:** Define a hierarchy of `PriorityClass` objects and assign them to pods, so the scheduler always places the most important workloads first.

### Concept

Every pod has a priority value (default: 0). The scheduler uses this value when multiple pods are pending and nodes have limited capacity. Higher-priority pods are placed first. Priority does **not** affect running pods unless a new high-priority pod cannot be scheduled — that triggers preemption (Lab 03).

```
PriorityClass: critical (value: 1000)  ← system-critical services
PriorityClass: high     (value: 500)   ← production workloads
PriorityClass: low      (value: 100)   ← batch jobs, dev workloads
PriorityClass: (none)   (value: 0)     ← default if not specified
```

### Step 1: Create PriorityClass definitions

```yaml
# priority-classes.yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: critical-priority
value: 1000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "Use for system-critical services that must always be scheduled."
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 500
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "Use for production-facing API and frontend deployments."
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 100
globalDefault: true
preemptionPolicy: PreemptLowerPriority
description: "Use for batch jobs, background workers, and non-critical workloads."
```

```bash
kubectl apply -f 02-priority/priority-classes.yaml
kubectl get priorityclasses
```

✅ **Expected:** Your three classes appear alongside the built-in `system-cluster-critical` and `system-node-critical` classes.

### Step 2: Deploy pods with different priorities

```yaml
# attendance-api-high.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: attendance-api
  template:
    metadata:
      labels:
        app: attendance-api
    spec:
      priorityClassName: high-priority      # ← assigned here
      containers:
      - name: attendance-api
        image: nginx:alpine
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
---
# batch-job-low.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: report-generator
spec:
  replicas: 2
  selector:
    matchLabels:
      app: report-generator
  template:
    metadata:
      labels:
        app: report-generator
    spec:
      priorityClassName: low-priority       # ← assigned here
      containers:
      - name: report-generator
        image: busybox:1.35
        command: ["sleep", "3600"]
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
```

```bash
kubectl apply -f 02-priority/attendance-api-high.yaml
kubectl apply -f 02-priority/batch-job-low.yaml
```

### Step 3: Inspect priority assignment on pods

```bash
# Verify priorityClassName is reflected on the pod spec
kubectl get pod -l app=attendance-api -o jsonpath='{.items[0].spec.priorityClassName}'
echo ""
kubectl get pod -l app=report-generator -o jsonpath='{.items[0].spec.priorityClassName}'
echo ""

# See the numeric priority value
kubectl get pod -l app=attendance-api -o jsonpath='{.items[0].spec.priority}'
echo ""
```

✅ **Expected:** API pods show `500`, report-generator pods show `100`.

---

## Lab 03 — Preemption

**Objective:** Simulate a cluster running at capacity, then schedule a critical pod and observe Kubernetes automatically evicting lower-priority pods to make room.

### Concept

Preemption is triggered by the scheduler when a pod cannot fit on any node. The scheduler looks for nodes where evicting lower-priority pods would free enough resources. It evicts those pods gracefully (respecting `terminationGracePeriodSeconds`), then schedules the high-priority pod.

```
New critical pod arrives → Scheduler tries all nodes → No space found
         │
         ▼
Find node where evicting low-priority pods frees enough resources
         │
         ▼
Evict low-priority pods → Schedule critical pod on that node
         │
         ▼
Evicted pods are rescheduled elsewhere (or remain Pending if no room)
```

> ⚠️ **Note:** Preemption evicts pods — the evicted pods are **not deleted permanently**. Their parent Deployment/ReplicaSet will attempt to reschedule them. If there is still no room, they stay `Pending`.

### Step 1: Fill the cluster with low-priority pods

First, determine how much allocatable CPU your node has:

```bash
kubectl describe node | grep -A5 "Allocatable:"
```

Now deploy enough low-priority pods to consume most of the CPU:

```yaml
# fill-cluster.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: low-priority-filler
spec:
  replicas: 6           # adjust based on your node's capacity
  selector:
    matchLabels:
      app: filler
  template:
    metadata:
      labels:
        app: filler
    spec:
      priorityClassName: low-priority
      containers:
      - name: filler
        image: busybox:1.35
        command: ["sleep", "3600"]
        resources:
          requests:
            cpu: "200m"
            memory: "64Mi"
```

```bash
kubectl apply -f 03-preemption/fill-cluster.yaml
kubectl get pods -l app=filler
```

### Step 2: Attempt to schedule a critical pod

```yaml
# critical-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: critical-attendance-gateway
  labels:
    app: critical-gateway
spec:
  priorityClassName: critical-priority
  containers:
  - name: gateway
    image: nginx:alpine
    resources:
      requests:
        cpu: "500m"
        memory: "128Mi"
```

```bash
kubectl apply -f 03-preemption/critical-pod.yaml
```

### Step 3: Observe preemption in action

```bash
# Watch the critical pod — it starts Pending, then transitions to Running
kubectl get pod critical-attendance-gateway --watch

# Watch filler pods — some will be Terminating then Pending
kubectl get pods -l app=filler --watch
```

Check the events on the critical pod:

```bash
kubectl describe pod critical-attendance-gateway
```

Look for `Events:` entries such as:
```
Preempted: [namespace/pod-name], pod low-priority-filler-xxx was preempted.
```

✅ **Expected:** One or more filler pods are evicted and the critical pod transitions from `Pending` → `Running`.

### Step 4: Non-Preempting priority (PreemptionPolicy: Never)

Sometimes you want a high-priority pod to be *scheduled ahead* of other pending pods but **not** evict running pods. Use `preemptionPolicy: Never`:

```yaml
# non-preempting-class.yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority-non-preempting
value: 800
preemptionPolicy: Never
globalDefault: false
description: "High priority but will not evict running pods. Waits for natural capacity."
```

```bash
kubectl apply -f 03-preemption/non-preempting-class.yaml
kubectl get priorityclasses
```

✅ **Key difference:** A pod with `preemptionPolicy: Never` will jump the scheduling queue ahead of lower-priority *pending* pods, but it will **not** evict any running pods.

---

## Lab 04 — Pod Disruption Budget (PDB)

**Objective:** Create `PodDisruptionBudget` objects for the attendance app services and verify that Kubernetes refuses to drain a node when doing so would violate the budget.

### Concept

A PDB limits *voluntary disruptions* — actions initiated by a human or automation (node drain, cluster upgrade, autoscaler scale-down). It does **not** protect against *involuntary disruptions* (node failure, OOM kill).

```
Voluntary disruptions (PDB applies):           Involuntary (PDB does NOT apply):
  - kubectl drain                                - Node hardware failure
  - Cluster upgrade node drain                   - Kernel panic / OOM kill
  - Cluster Autoscaler scale-down               - Network partition
  - Manual pod delete (if via eviction API)
```

### Resources in this lab

| File | Description |
|---|---|
| `attendance-api-pdb.yaml` | PDB: at least 1 API pod must always be available |
| `attendance-ui-pdb.yaml` | PDB: at most 1 UI pod may be unavailable at a time |
| `attendance-db-pdb.yaml` | PDB: at least 2 of 3 DB pods must be available (67%) |

### Step 1: Deploy the attendance app with multiple replicas

```bash
# Ensure attendance-api is running with at least 2 replicas
kubectl scale deployment attendance-api --replicas=2
kubectl get pods -l app=attendance-api
```

### Step 2: Create a PDB using `minAvailable`

```yaml
# attendance-api-pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: attendance-api-pdb
spec:
  minAvailable: 1          # at least 1 pod must be running at all times
  selector:
    matchLabels:
      app: attendance-api
```

```bash
kubectl apply -f 04-pdb/attendance-api-pdb.yaml
kubectl get pdb attendance-api-pdb
```

✅ **Expected output:**

```
NAME                  MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
attendance-api-pdb    1               N/A               1                     5s
```

`ALLOWED DISRUPTIONS` = current replicas (2) − minAvailable (1) = **1**. This means Kubernetes will allow one pod to be disrupted at a time.

### Step 3: Create a PDB using `maxUnavailable`

```yaml
# attendance-ui-pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: attendance-ui-pdb
spec:
  maxUnavailable: 1        # at most 1 pod may be unavailable
  selector:
    matchLabels:
      app: attendance-ui
```

```bash
kubectl apply -f 04-pdb/attendance-ui-pdb.yaml
kubectl get pdb attendance-ui-pdb
```

### Step 4: Create a PDB using a percentage

```yaml
# attendance-db-pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: attendance-db-pdb
spec:
  minAvailable: "67%"      # at least 67% (2 of 3) pods must be up
  selector:
    matchLabels:
      app: attendance-db
```

```bash
kubectl apply -f 04-pdb/attendance-db-pdb.yaml
kubectl get pdb -A
```

### Step 5: Test PDB enforcement with a node drain

Identify the node running one of the attendance-api pods:

```bash
kubectl get pods -l app=attendance-api -o wide
```

Attempt to drain that node:

```bash
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
```

Watch what happens:

```bash
# In a second terminal
kubectl get pods -l app=attendance-api --watch
```

✅ **Expected — PDB protecting with 1 replica:**
If only 1 replica is running and `minAvailable: 1`, the drain **will be blocked**:
```
error when evicting pods/"attendance-api-xxx" -n "default" (will retry after 5s):
Cannot evict pod as it would violate the pod's disruption budget.
```

✅ **Expected — PDB allowing drain with 2 replicas:**
With 2 replicas and `minAvailable: 1`, the drain evicts **one** pod, waits for it to reschedule elsewhere, then proceeds.

### Step 6: Uncordon the node after testing

```bash
kubectl uncordon <node-name>
```

### Step 7: Inspect PDB status in detail

```bash
kubectl describe pdb attendance-api-pdb
```

Key fields in the output:

```
Disruptions Allowed:  1
Current Pods:         2
Desired Healthy:      1
Expected Pods:        2
```

---

## Lab 05 — Putting It All Together ⭐ Bonus

**Objective:** Apply HPA, PriorityClasses, and PDBs together on the full Attendance Application (API + UI + DB) to simulate a production-hardened deployment.

### Target Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Attendance Application                      │
│                                                                  │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐    │
│  │ attendance-ui│   │attendance-api│   │  attendance-db   │    │
│  │ priority:high│   │ priority:high│   │priority:critical │    │
│  │ replicas:2-5 │   │ replicas:2-8 │   │  replicas: 3     │    │
│  │ HPA(cpu:60%) │   │ HPA(cpu:50%) │   │  (StatefulSet)   │    │
│  │ PDB(min:1)   │   │ PDB(min:2)   │   │  PDB(min:2)      │    │
│  └──────────────┘   └──────────────┘   └──────────────────┘    │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  report-generator (batch)                                │   │
│  │  priority: low   replicas: 1   No HPA   No PDB          │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Step 1: Apply all PriorityClasses

```bash
kubectl apply -f 02-priority/priority-classes.yaml
```

### Step 2: Deploy the full application with priorities set

```yaml
# 05-combined/attendance-full-deploy.yaml
# --- Attendance API (high priority, HPA-enabled) ---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: attendance-api
  template:
    metadata:
      labels:
        app: attendance-api
    spec:
      priorityClassName: high-priority
      containers:
      - name: attendance-api
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "250m"
            memory: "256Mi"
---
# --- Attendance UI (high priority, HPA-enabled) ---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-ui
spec:
  replicas: 2
  selector:
    matchLabels:
      app: attendance-ui
  template:
    metadata:
      labels:
        app: attendance-ui
    spec:
      priorityClassName: high-priority
      containers:
      - name: attendance-ui
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "80m"
            memory: "64Mi"
          limits:
            cpu: "200m"
            memory: "128Mi"
---
# --- Report Generator (low priority batch job) ---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: report-generator
spec:
  replicas: 1
  selector:
    matchLabels:
      app: report-generator
  template:
    metadata:
      labels:
        app: report-generator
    spec:
      priorityClassName: low-priority
      containers:
      - name: report-generator
        image: busybox:1.35
        command: ["sleep", "3600"]
        resources:
          requests:
            cpu: "150m"
            memory: "64Mi"
```

```bash
kubectl apply -f 05-combined/attendance-full-deploy.yaml
kubectl get pods
```

### Step 3: Apply HPAs for API and UI

```yaml
# 05-combined/attendance-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: attendance-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: attendance-api
  minReplicas: 2
  maxReplicas: 8
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: attendance-ui-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: attendance-ui
  minReplicas: 2
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
```

```bash
kubectl apply -f 05-combined/attendance-hpa.yaml
kubectl get hpa
```

### Step 4: Apply PDBs for all production services

```yaml
# 05-combined/attendance-pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: attendance-api-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: attendance-api
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: attendance-ui-pdb
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: attendance-ui
```

```bash
kubectl apply -f 05-combined/attendance-pdb.yaml
kubectl get pdb
```

### Step 5: Verify the full picture

```bash
# All deployments with their replica counts
kubectl get deployments

# All HPAs and their current utilisation
kubectl get hpa

# All PDBs and allowed disruptions
kubectl get pdb

# All pods with their priority class
kubectl get pods \
  -o custom-columns="NAME:.metadata.name,STATUS:.status.phase,PRIORITY:.spec.priorityClassName,NODE:.spec.nodeName"
```

✅ **Expected:** All production pods show `high-priority`, batch pod shows `low-priority`. HPAs report active targets. PDBs show `ALLOWED DISRUPTIONS` > 0.

### Step 6: Simulate a peak-load event

```bash
# Launch load generator against attendance-api
kubectl run load-gen --image=busybox:1.35 --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://attendance-api > /dev/null 2>&1; done"

# Watch HPA scale out (in a separate terminal)
kubectl get hpa --watch

# After 3 minutes, delete the load generator
kubectl delete pod load-gen
```

✅ **Key observation:** Even during scale-out, the PDB `minAvailable: 2` ensures at least 2 API pods are always healthy. The HPA and PDB work together — HPA adds pods on demand, PDB prevents unsafe removal.

---

## Cleanup

Remove all resources created during the lab:

```bash
# Lab 01 — HPA
kubectl delete -f 01-hpa/
kubectl delete pod load-generator --ignore-not-found

# Lab 02 — Priority Classes
kubectl delete -f 02-priority/

# Lab 03 — Preemption
kubectl delete pod critical-attendance-gateway --ignore-not-found
kubectl delete -f 03-preemption/

# Lab 04 — PDB
kubectl delete -f 04-pdb/

# Lab 05 — Combined
kubectl delete -f 05-combined/

# Uncordon any drained nodes
kubectl get nodes | grep SchedulingDisabled | awk '{print $1}' | xargs -I{} kubectl uncordon {}

# Remove metrics-server (optional — useful if on a shared cluster)
kubectl delete -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

---

## References

* 📦 [Kubernetes HPA Documentation](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
* 📘 [Kubernetes Pod Priority & Preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
* 🛡️ [Pod Disruption Budgets — Official Docs](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
* 📊 [metrics-server GitHub](https://github.com/kubernetes-sigs/metrics-server)
* 🔀 [HPA with Custom Metrics (KEDA)](https://keda.sh/)
* 🏛️ [Kubernetes Scheduler — Preemption & Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/)
* 📋 [K8s Study Plan Tracker — SharePoint](https://thinkaheadit.sharepoint.com/sites/ALL-AHEADCompany/_layouts/15/Doc.aspx?sourcedoc=%7B469E8EC3-B3BE-4586-870D-DA8C152955A3%7D&file=K8s_Study_Plan_Tracker.xlsx)

---

> 💬 **Tip for learners:** Run Labs 02 and 03 *in sequence* without cleanup between them — seeing preemption live is the most impactful part of this session. Also try setting `minAvailable` on a **single-replica** deployment in Lab 04 and observe the drain being permanently blocked. That is the exact scenario that causes real production outages!

Happy learning! 🎯
