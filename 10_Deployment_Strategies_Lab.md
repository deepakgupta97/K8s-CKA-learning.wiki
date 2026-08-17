# K8s | Deployment Strategies Lab

**Problem Statement:-**

In production, releasing a new version of your application requires a strategy — how do you move from `v1` to `v2` without breaking users? Kubernetes supports multiple deployment strategies, each with different trade-offs around downtime, risk, and rollback speed.

In this lab we will cover:

* **Recreate** — stop all v1 pods, then start v2 (causes downtime)
* **Rolling Update** — gradually swap v1 pods for v2 (zero downtime, default strategy)
* **Blue/Green** — run two full environments, flip traffic instantly *(theoretical)*
* **Canary** — send a small % of traffic to v2 while v1 handles the rest *(theoretical)*

**What you will use:-**

* The `attendance-service` Deployment from the previous lab
* ConfigMap `attendance-config` and Secret `attendance-secret` assumed to be present
* Two image versions: `k8s-training-attendance-service:v1` and `k8s-training-attendance-service:v2`

---

## Pre-requisites

Ensure the ConfigMap and Secret from the previous lab are in place:

```shell
kubectl get configmap attendance-config
kubectl get secret attendance-secret
```

Tag your local images to simulate v1 and v2:

```shell
docker tag k8s-training-attendance-service k8s-training-attendance-service:v1
docker tag k8s-training-attendance-service k8s-training-attendance-service:v2
```

---

## Strategy 1 — Recreate

### What is it?

The **Recreate** strategy terminates ALL existing pods first, waits until they are fully gone, and only then creates the new pods with the updated image.

```
v1 pods:  [■] [■] [■]
                        ← all killed at once (downtime here)
v2 pods:              [□] [□] [□]
```

**When to use it:**
* Your application cannot run two versions simultaneously (e.g. it holds a database lock or has a schema migration that is not backward compatible)
* Downtime is acceptable (e.g. internal tools, batch jobs)

**Trade-offs:**

| | |
|---|---|
| Downtime | ✅ Yes — gap between v1 termination and v2 start |
| Simplicity | ✅ Very simple |
| Risk | ⚠️ If v2 fails to start, service is down |

---

### Lab — Recreate Strategy

Create `attendance-recreate.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-service
  labels:
    app: emp-attendance
spec:
  replicas: 3
  strategy:
    type: Recreate          # ← Recreate strategy
  selector:
    matchLabels:
      app: emp-attendance
  template:
    metadata:
      labels:
        app: emp-attendance
    spec:
      containers:
      - name: attendance
        image: k8s-training-attendance-service:v1    # start with v1
        imagePullPolicy: Never
        ports:
        - containerPort: 8080
        envFrom:
        - configMapRef:
            name: attendance-config
        - secretRef:
            name: attendance-secret
      restartPolicy: Always
```

Deploy v1:

```shell
kubectl apply -f attendance-recreate.yaml
kubectl get pods -l app=emp-attendance -w
```

Now simulate a release to v2 — update the image and apply:

```shell
kubectl set image deployment/attendance-service \
  attendance=k8s-training-attendance-service:v2
```

Watch what happens — all v1 pods terminate before any v2 pod starts:

```shell
kubectl get pods -l app=emp-attendance -w
```

Expected output pattern:

```shell
NAME                                  READY   STATUS        RESTARTS   AGE
attendance-service-xxxx-aaa           1/1     Terminating   0          3m
attendance-service-xxxx-bbb           1/1     Terminating   0          3m
attendance-service-xxxx-ccc           1/1     Terminating   0          3m
attendance-service-yyyy-ddd           0/1     Pending       0          1s   ← v2 only starts AFTER all v1 are gone
attendance-service-yyyy-eee           0/1     ContainerCreating 0      2s
```

Check the rollout event history to confirm Recreate behaviour:

```shell
kubectl describe deployment attendance-service | grep -A5 "OldReplicaSets\|NewReplicaSet\|Events"
```

---

## Strategy 2 — Rolling Update

### What is it?

The **Rolling Update** strategy gradually replaces old pods with new ones, ensuring that a minimum number of pods are always available during the update. This is the **default** strategy in Kubernetes.

```
Start:     [v1] [v1] [v1] [v1]

Step 1:    [v1] [v1] [v1] [v2]    ← one v2 added (maxSurge)
Step 2:    [v1] [v1] [v2] [v2]    ← one v1 removed, one v2 added
Step 3:    [v1] [v2] [v2] [v2]
Step 4:    [v2] [v2] [v2] [v2]    ← rollout complete
```

### Key Parameters

| Parameter | Description | Default |
|---|---|---|
| `maxSurge` | Max extra pods above desired count during update | `25%` |
| `maxUnavailable` | Max pods that can be unavailable during update | `25%` |

> Both values can be set as an **integer** (e.g. `1`) or a **percentage** (e.g. `25%`).

**Examples with 4 replicas:**

| Config | Behaviour |
|---|---|
| `maxSurge: 1, maxUnavailable: 0` | Always 4 pods running — safe, slower |
| `maxSurge: 0, maxUnavailable: 1` | Never more than 4 pods — resource-efficient |
| `maxSurge: 2, maxUnavailable: 1` | Fastest rollout — up to 5 pods, min 3 available |

**Trade-offs:**

| | |
|---|---|
| Downtime | ✅ Zero (if configured correctly) |
| Two versions running together | ⚠️ Yes — briefly during rollout |
| Rollback speed | ✅ Fast (`kubectl rollout undo`) |

---

### Lab — Rolling Update Strategy

Create `attendance-rolling.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-service
  labels:
    app: emp-attendance
  annotations:
    kubernetes.io/change-cause: "Initial release v1"    # used in rollout history
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1              # at most 5 pods total during update
      maxUnavailable: 0        # always keep all 4 pods available
  selector:
    matchLabels:
      app: emp-attendance
  template:
    metadata:
      labels:
        app: emp-attendance
    spec:
      containers:
      - name: attendance
        image: k8s-training-attendance-service:v1
        imagePullPolicy: Never
        ports:
        - containerPort: 8080
        envFrom:
        - configMapRef:
            name: attendance-config
        - secretRef:
            name: attendance-secret
      restartPolicy: Always
```

Deploy v1:

```shell
kubectl apply -f attendance-rolling.yaml
kubectl rollout status deployment/attendance-service
```

#### Trigger a Rolling Update to v2

```shell
kubectl set image deployment/attendance-service \
  attendance=k8s-training-attendance-service:v2 \
  --record
```

> `--record` captures the command in rollout history. It is deprecated in newer Kubernetes versions — use the `kubernetes.io/change-cause` annotation instead (shown above).

Watch the rolling update in real time:

```shell
kubectl get pods -l app=emp-attendance -w
```

Expected output pattern:

```shell
NAME                                  READY   STATUS              RESTARTS   AGE
attendance-service-xxxx-aaa           1/1     Running             0          5m
attendance-service-xxxx-bbb           1/1     Running             0          5m
attendance-service-xxxx-ccc           1/1     Running             0          5m
attendance-service-xxxx-ddd           1/1     Running             0          5m
attendance-service-yyyy-eee           0/1     ContainerCreating   0          3s   ← v2 starts (surge)
attendance-service-yyyy-eee           1/1     Running             0          8s   ← v2 ready
attendance-service-xxxx-aaa           1/1     Terminating         0          5m   ← v1 removed
...
```

Check rollout is complete:

```shell
kubectl rollout status deployment/attendance-service
# Waiting for deployment "attendance-service" rollout to finish: 2 out of 4 new replicas have been updated...
# deployment "attendance-service" successfully rolled out
```

#### View Rollout History

```shell
kubectl rollout history deployment/attendance-service
```

Output:

```shell
REVISION  CHANGE-CAUSE
1         Initial release v1
2         kubectl set image deployment/attendance-service attendance=k8s-training-attendance-service:v2
```

View details of a specific revision:

```shell
kubectl rollout history deployment/attendance-service --revision=1
```

#### Rollback to Previous Version

If v2 has issues, roll back to v1 instantly:

```shell
# Rollback to immediately previous revision
kubectl rollout undo deployment/attendance-service

# Rollback to a specific revision
kubectl rollout undo deployment/attendance-service --to-revision=1
```

Confirm rollback:

```shell
kubectl rollout status deployment/attendance-service
kubectl get pods -l app=emp-attendance -o jsonpath='{.items[*].spec.containers[*].image}'
```

#### Pause and Resume a Rollout

Useful when you want to release to a small number of pods first and observe before continuing:

```shell
# Trigger update
kubectl set image deployment/attendance-service \
  attendance=k8s-training-attendance-service:v2

# Pause the rollout immediately — only some pods updated
kubectl rollout pause deployment/attendance-service

# Inspect, test the partially updated pods...
kubectl get pods -l app=emp-attendance -o wide

# Resume when confident
kubectl rollout resume deployment/attendance-service
```

---

## Strategy 3 — Blue/Green *(Theoretical)*

### What is it?

Blue/Green maintains **two identical production environments** at all times:

* **Blue** = current live version (v1)
* **Green** = new version (v2), deployed but not receiving traffic

Traffic is switched from Blue to Green **instantly** by updating the Kubernetes Service selector. If Green has issues, you switch the selector back to Blue — instant rollback.

```
                     ┌─────────────────────┐
Users ──► Service ──►│  selector: v1 (Blue) │──► [v1] [v1] [v1]
                     └─────────────────────┘

                                              [v2] [v2] [v2]  ← Green (running, no traffic)

                     ┌──────────────────────┐
Users ──► Service ──►│  selector: v2 (Green) │──► [v2] [v2] [v2]
                     └──────────────────────┘

                      [v1] [v1] [v1]  ← Blue (idle, kept for rollback)
```

### How it works in Kubernetes

**Step 1 — Deploy Blue (v1) and create a Service pointing to it:**

```yaml
# blue-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: emp-attendance
      version: v1
  template:
    metadata:
      labels:
        app: emp-attendance
        version: v1               # ← Blue label
    spec:
      containers:
      - name: attendance
        image: k8s-training-attendance-service:v1
        imagePullPolicy: Never
        ports:
        - containerPort: 8080
```

```yaml
# attendance-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: attendance-service
spec:
  selector:
    app: emp-attendance
    version: v1                   # ← pointing to Blue
  ports:
  - port: 80
    targetPort: 8080
```

**Step 2 — Deploy Green (v2) but service still points to Blue:**

```yaml
# green-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: emp-attendance
      version: v2
  template:
    metadata:
      labels:
        app: emp-attendance
        version: v2               # ← Green label
    spec:
      containers:
      - name: attendance
        image: k8s-training-attendance-service:v2
        imagePullPolicy: Never
        ports:
        - containerPort: 8080
```

**Step 3 — Test Green internally, then switch traffic:**

```shell
# Switch the Service selector from v1 → v2 (instant cutover)
kubectl patch service attendance-service \
  -p '{"spec":{"selector":{"version":"v2"}}}'
```

**Step 4 — Rollback if needed (instant):**

```shell
kubectl patch service attendance-service \
  -p '{"spec":{"selector":{"version":"v1"}}}'
```

### Trade-offs

| | |
|---|---|
| Downtime | ✅ Zero — instant cutover |
| Rollback speed | ✅ Instant (just flip the selector) |
| Resource cost | ❌ Double the infrastructure (both environments run simultaneously) |
| Two versions live at same time | ✅ No — only one receives traffic at a time |
| Database migrations | ⚠️ Complex — both versions must be DB compatible during the window |
| Best for | High-traffic production apps where even brief downtime is unacceptable |

---

## Strategy 4 — Canary *(Theoretical)*

### What is it?

A **Canary** release sends a **small percentage of real traffic** to the new version (v2) while the majority of users continue on the stable version (v1). You gradually increase traffic to v2 as confidence grows, and you roll back if metrics degrade.

The term comes from "canary in a coal mine" — if the canary dies, the miners evacuate.

```
Users (100%)
     │
     ├──────── 90% ──────► [v1] [v1] [v1] [v1] [v1] [v1] [v1] [v1] [v1]
     │
     └──────── 10% ──────► [v2]
```

### How it works in Kubernetes (Replica-based)

Kubernetes has no native traffic-weight concept at the Service level — the simplest way to simulate canary is through **replica ratios**. If the Service selector matches both versions, traffic is distributed proportionally to the number of pods.

**Step 1 — Deploy v1 with 9 replicas and v2 with 1 replica (10% canary):**

```yaml
# v1-stable.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-stable
spec:
  replicas: 9                    # 90% of traffic
  selector:
    matchLabels:
      app: emp-attendance        # same selector as Service
  template:
    metadata:
      labels:
        app: emp-attendance
        track: stable
    spec:
      containers:
      - name: attendance
        image: k8s-training-attendance-service:v1
        imagePullPolicy: Never
        ports:
        - containerPort: 8080
```

```yaml
# v2-canary.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-canary
spec:
  replicas: 1                    # 10% of traffic
  selector:
    matchLabels:
      app: emp-attendance        # same selector as Service → Service routes to BOTH
  template:
    metadata:
      labels:
        app: emp-attendance
        track: canary
    spec:
      containers:
      - name: attendance
        image: k8s-training-attendance-service:v2
        imagePullPolicy: Never
        ports:
        - containerPort: 8080
```

```yaml
# Service routes to BOTH deployments via shared label
apiVersion: v1
kind: Service
metadata:
  name: attendance-service
spec:
  selector:
    app: emp-attendance          # matches pods from BOTH stable and canary
  ports:
  - port: 80
    targetPort: 8080
```

**Step 2 — Gradually increase canary traffic:**

```shell
# Increase canary to ~30% (3 out of 10 pods)
kubectl scale deployment attendance-canary --replicas=3
kubectl scale deployment attendance-stable --replicas=7

# Increase to ~50%
kubectl scale deployment attendance-canary --replicas=5
kubectl scale deployment attendance-stable --replicas=5

# Full promotion — all traffic to v2
kubectl scale deployment attendance-canary --replicas=10
kubectl scale deployment attendance-stable --replicas=0

# Delete stable after full confidence
kubectl delete deployment attendance-stable
```

**Step 3 — Rollback if canary shows errors:**

```shell
kubectl scale deployment attendance-canary --replicas=0
kubectl scale deployment attendance-stable --replicas=10
```

### Advanced Canary — Using Ingress (NGINX / Istio)

For **precise traffic splitting** (e.g. exactly 5% regardless of replica count), use an Ingress controller with weight annotations:

```yaml
# NGINX Ingress canary annotation example
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: attendance-canary-ingress
  annotations:
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "10"    # exactly 10% to canary
spec:
  rules:
  - host: attendance.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: attendance-canary-svc
            port:
              number: 80
```

Service meshes like **Istio** and **Linkerd** offer even finer control — routing by headers, user segments, geographic region, or cookie values.

### Trade-offs

| | |
|---|---|
| Downtime | ✅ Zero |
| Risk | ✅ Lowest — only a % of users see v2 |
| Rollback | ✅ Fast — scale canary to 0 |
| Observability required | ❌ Yes — you must monitor error rates and latency to make promotion decisions |
| Complexity | ⚠️ Medium to High (especially with precise weight control) |
| Two versions live at same time | ⚠️ Yes — users may get different experiences |
| Best for | Features needing real-world validation, high-risk changes |

---

## Strategy Comparison Summary

| Strategy | Downtime | Rollback Speed | Resource Cost | Complexity | Best For |
|---|---|---|---|---|---|
| Recreate | ✅ Yes | Medium | Low | Very Low | Schema migrations, internal tools |
| Rolling Update | ✅ Zero | Fast | Low | Low | Most production workloads (default) |
| Blue/Green | ✅ Zero | Instant | High (2×) | Medium | Zero-tolerance downtime, instant rollback |
| Canary | ✅ Zero | Fast | Low–Medium | Medium–High | Risk-sensitive feature releases |

---

## Key kubectl Commands — Rollout Reference

```shell
# Check status of a rollout in progress
kubectl rollout status deployment/attendance-service

# View rollout history
kubectl rollout history deployment/attendance-service

# View a specific revision
kubectl rollout history deployment/attendance-service --revision=2

# Rollback to previous version
kubectl rollout undo deployment/attendance-service

# Rollback to a specific revision
kubectl rollout undo deployment/attendance-service --to-revision=1

# Pause a rollout mid-way
kubectl rollout pause deployment/attendance-service

# Resume a paused rollout
kubectl rollout resume deployment/attendance-service

# Restart all pods in a deployment (triggers rolling update)
kubectl rollout restart deployment/attendance-service
```

---

## Cleanup

```shell
kubectl delete deployment attendance-service attendance-blue attendance-green
kubectl delete deployment attendance-stable attendance-canary
kubectl delete service attendance-service
```

---

***HomeWork***
* Set `maxSurge: 0` and `maxUnavailable: 2` on the Rolling Update — observe how the behaviour changes from the lab default. What is the minimum number of pods available during the update?
* Simulate a **failed rollout**: deploy `attendance-service:v3` using an intentionally wrong image name (`k8s-training-attendance-service:does-not-exist`) and use `kubectl rollout undo` to recover.
* Research the difference between a **readinessProbe** and a **livenessProbe** — why is a `readinessProbe` critical for zero-downtime Rolling Updates?
