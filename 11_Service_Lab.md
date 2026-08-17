# K8s | Service Lab

**Problem Statement:-**

In the previous labs our MySQL and attendance-service pods could run, but they had no stable way to communicate with each other or be reached from outside the cluster. Pods get new IP addresses every time they restart — so hardcoding a pod IP is unreliable. This is exactly the problem a **Service** solves.

In this lab we will:

* Understand what a Kubernetes Service is and why it is needed
* Create a **ClusterIP** Service — internal pod-to-pod communication
* Create a **NodePort** Service — expose a service outside the cluster via node port
* Create a **LoadBalancer** Service — cloud-native external exposure with a dedicated IP
* Wire the MySQL and attendance-service from previous labs using Services so they can actually communicate

**What you will learn:-**

* How kube-proxy and iptables route traffic to pods via a Service
* How `selector` ties a Service to a set of pods
* The port trilogy — `port`, `targetPort`, `nodePort`
* When to use which Service type

---

## Pre-requisites

ConfigMap, Secret, and both Deployments from the previous labs must be running:

```shell
kubectl get configmap attendance-config
kubectl get secret attendance-secret
kubectl get deployment mysql attendance-service
kubectl get pods
```

---

## What is a Kubernetes Service?

A **Service** is a stable, virtual networking endpoint that sits in front of a group of pods. It provides:

* A **fixed ClusterIP** that never changes even if pods are replaced
* **Load balancing** — distributes traffic across all matching pods
* **DNS resolution** — every Service gets a DNS name inside the cluster: `<service-name>.<namespace>.svc.cluster.local`

### How does it find the right pods?

A Service uses a **`selector`** — a label query. Any pod whose labels match the selector automatically becomes a backend (called an **Endpoint**) for that Service.

```
Service (selector: app=emp-attendance)
        │
        ├──► Pod [app=emp-attendance, pod-hash=aaa]   IP: 10.0.0.1
        ├──► Pod [app=emp-attendance, pod-hash=bbb]   IP: 10.0.0.2
        └──► Pod [app=emp-attendance, pod-hash=ccc]   IP: 10.0.0.3
```

When a pod is deleted and replaced, the new pod gets the same label → it is automatically added to the Service endpoints. The Service IP never changes.

### Port Trilogy

Every Service involves three port concepts:

| Port | Where it lives | Meaning |
|---|---|---|
| `port` | Service | Port the Service listens on (what clients call) |
| `targetPort` | Pod / Container | Port on the pod the Service forwards traffic to |
| `nodePort` | Node (VM/host) | Port opened on every node (NodePort type only) |

```
Client → Service:port → Pod:targetPort
External → Node:nodePort → Service:port → Pod:targetPort
```

---

## Service Types Overview

| Type | Accessible From | Use Case |
|---|---|---|
| **ClusterIP** | Inside cluster only | Pod-to-pod communication (default) |
| **NodePort** | Outside cluster via Node IP + port | Dev/testing, on-prem without LB |
| **LoadBalancer** | Outside cluster via dedicated external IP | Production on cloud (AWS, GCP, Azure) |
| **ExternalName** | Inside cluster | Map a Service to an external DNS name |

Each type **builds on the previous** — a NodePort Service also creates a ClusterIP; a LoadBalancer Service also creates a NodePort and a ClusterIP.

```
LoadBalancer
    └── NodePort
            └── ClusterIP
```

---

## Part 1 — ClusterIP

### What is it?

**ClusterIP** is the default Service type. It assigns the Service a virtual IP that is only reachable from within the cluster. External traffic cannot reach a ClusterIP directly.

```
[attendance pod] ──► mysql-service:3306 (ClusterIP) ──► [mysql pod]

Outside world ──✗──► ClusterIP (not reachable)
```

### When to use it?

* Database services (MySQL, Redis, PostgreSQL) — should never be directly exposed externally
* Internal microservice communication (attendance-service calling mysql)
* Any backend service that only needs to be called by other services in the cluster

---

### Lab — ClusterIP for MySQL

The attendance-service needs to reach MySQL. We will create a ClusterIP Service for MySQL so the attendance pods can connect using a stable DNS name `mysql-service` instead of a pod IP.

Create `mysql-clusterip.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-service            # DNS name: mysql-service.default.svc.cluster.local
  labels:
    app: attendance-mysql
spec:
  type: ClusterIP                # default — can be omitted
  selector:
    app: attendance-mysql        # must match label on MySQL pod template
  ports:
  - name: mysql
    port: 3306                   # Service listens on 3306
    targetPort: 3306             # forwards to container port 3306
    protocol: TCP
```

Apply:

```shell
kubectl apply -f mysql-clusterip.yaml
```

Verify the Service and its Endpoints:

```shell
kubectl get service mysql-service
kubectl get endpoints mysql-service
```

Expected output:

```shell
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
mysql-service   ClusterIP   10.96.45.123    <none>        3306/TCP   10s

NAME            ENDPOINTS          AGE
mysql-service   10.244.1.5:3306    10s    ← pod IP auto-registered
```

> **Please Note:-** `EXTERNAL-IP` is `<none>` for ClusterIP — this is expected. It is not reachable from outside.

Now update the `attendance-config` ConfigMap so `DB_HOST` points to the Service name instead of a hardcoded pod IP:

```shell
kubectl patch configmap attendance-config   --patch '{"data": {"DB_HOST": "mysql-service"}}'
```

Restart attendance pods to pick up the new env var:

```shell
kubectl rollout restart deployment/attendance-service
kubectl rollout status deployment/attendance-service
```

Test DNS resolution from inside an attendance pod:

```shell
kubectl exec -it <attendance-pod-name> -- nslookup mysql-service
# or
kubectl exec -it <attendance-pod-name> -- curl mysql-service:3306
```

---

## Part 2 — NodePort

### What is it?

**NodePort** exposes the Service on a **static port on every node** in the cluster (range: 30000–32767). Any request hitting `<NodeIP>:<NodePort>` is forwarded to the Service, which then load-balances to the pods.

```
External Client
       │
       ▼
  Node IP : NodePort (e.g. 192.168.1.10:30080)
       │
       ▼
  Service ClusterIP : port (10.96.10.5:80)
       │
       ├──► attendance pod 1 :8080
       ├──► attendance pod 2 :8080
       └──► attendance pod 3 :8080
```

### When to use it?

* Local development and testing on bare-metal or Minikube
* On-premises clusters without a cloud load balancer
* Quick demo access — not recommended for production (opens ports on every node)

---

### Lab — NodePort for Attendance Service

Create `attendance-nodeport.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: attendance-nodeport
  labels:
    app: emp-attendance
spec:
  type: NodePort
  selector:
    app: emp-attendance          # matches attendance pods
  ports:
  - name: http
    port: 80                     # Service ClusterIP port (internal callers use this)
    targetPort: 8080             # container port on attendance pod
    nodePort: 30080              # port opened on every Node (30000-32767)
    protocol: TCP
```

Apply:

```shell
kubectl apply -f attendance-nodeport.yaml
```

Verify:

```shell
kubectl get service attendance-nodeport
```

Expected output:

```shell
NAME                   TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
attendance-nodeport    NodePort   10.96.88.200   <none>        80:30080/TCP   8s
```

> The `PORT(S)` column shows `80:30080` — Service port 80 mapped to NodePort 30080.

Get the Node IP and access the service:

```shell
# Get node IP
kubectl get nodes -o wide

# Access via NodePort (replace with your node IP)
curl http://<NODE-IP>:30080/health
```

On Minikube specifically:

```shell
minikube service attendance-nodeport --url
# Outputs: http://192.168.49.2:30080
```

Check that endpoints are correctly wired:

```shell
kubectl get endpoints attendance-nodeport
```

### NodePort Range and Assignment

```shell
# Let Kubernetes auto-assign a NodePort (omit nodePort field)
spec:
  ports:
  - port: 80
    targetPort: 8080
    # nodePort not specified → Kubernetes picks from 30000-32767

# Check what was assigned
kubectl get service attendance-nodeport -o jsonpath='{.spec.ports[0].nodePort}'
```

> **Please Note:-** If you specify a `nodePort` manually and it is already in use by another Service, the apply will fail with a port conflict error.

---

## Part 3 — LoadBalancer

### What is it?

**LoadBalancer** is the production-grade way to expose a Service externally on cloud platforms (AWS EKS, GCP GKE, Azure AKS). The cloud provider provisions an external load balancer (e.g. AWS ELB/ALB, GCP TCP LB) and assigns a dedicated **external IP** automatically.

```
Internet Users
       │
       ▼
  External Load Balancer (provisioned by cloud)
  IP: 34.102.45.67 : 80
       │
       ▼
  NodePort on each node : 31500
       │
       ▼
  ClusterIP : 80
       │
       ├──► attendance pod 1 :8080
       ├──► attendance pod 2 :8080
       └──► attendance pod 3 :8080
```

A LoadBalancer Service also creates a NodePort and a ClusterIP automatically — it is a superset.

### When to use it?

* Production workloads on cloud-managed Kubernetes (EKS, GKE, AKS)
* Any service that needs a stable external IP with cloud-managed HA load balancing
* Not available on bare-metal without MetalLB or similar

---

### Lab — LoadBalancer for Attendance Service

Create `attendance-loadbalancer.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: attendance-lb
  labels:
    app: emp-attendance
  annotations:
    # AWS EKS example — provisions a Network Load Balancer
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
spec:
  type: LoadBalancer
  selector:
    app: emp-attendance          # matches attendance pods
  ports:
  - name: http
    port: 80                     # external-facing port
    targetPort: 8080             # pod container port
    protocol: TCP
```

Apply:

```shell
kubectl apply -f attendance-loadbalancer.yaml
```

Watch for the External IP to be provisioned (takes 1–3 min on cloud):

```shell
kubectl get service attendance-lb -w
```

Expected output progression:

```shell
NAME             TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
attendance-lb    LoadBalancer   10.96.77.10     <pending>     80:31500/TCP   5s
attendance-lb    LoadBalancer   10.96.77.10     34.102.45.67  80:31500/TCP   90s   ← IP assigned
```

Access the service once External IP is assigned:

```shell
curl http://34.102.45.67/health
```

> **On Minikube (no cloud provider):** `EXTERNAL-IP` will stay `<pending>` forever. Use this command to simulate it:
> ```shell
> minikube tunnel     # run in a separate terminal — grants external IPs to LoadBalancer services
> ```

Check all three layers were created (ClusterIP + NodePort + LoadBalancer):

```shell
kubectl describe service attendance-lb
# Look for: Type, NodePort, Endpoints, LoadBalancer Ingress
```

---

## Part 4 — Validate Full Communication Flow

With both Services in place, the full communication path is:

```
External User
     │
     ▼  (port 80)
attendance-lb (LoadBalancer)
     │
     ▼  (port 8080)
attendance pods
     │
     ▼  (mysql-service DNS, port 3306)
mysql-service (ClusterIP)
     │
     ▼  (port 3306)
mysql pod
```

Validate Services and endpoints are all healthy:

```shell
kubectl get services
kubectl get endpoints
```

Expected output:

```shell
NAME                   TYPE           CLUSTER-IP      EXTERNAL-IP    PORT(S)        AGE
mysql-service          ClusterIP      10.96.45.123    <none>         3306/TCP       10m
attendance-nodeport    NodePort       10.96.88.200    <none>         80:30080/TCP   8m
attendance-lb          LoadBalancer   10.96.77.10     34.102.45.67   80:31500/TCP   5m
```

Test attendance pod can resolve and reach MySQL via Service DNS:

```shell
kubectl exec -it <attendance-pod-name> -- nslookup mysql-service.default.svc.cluster.local
kubectl exec -it <attendance-pod-name> -- env | grep DB_HOST
# DB_HOST=mysql-service
```

Check Service events if endpoints are missing:

```shell
kubectl describe service mysql-service
# Look for: Endpoints — if it shows <none>, the selector does not match any pod labels
```

---

## Debugging Services — Common Issues

### Issue 1 — Endpoints shows `<none>`

```shell
kubectl get endpoints <service-name>
# NAME            ENDPOINTS   AGE
# mysql-service   <none>      2m   ← no pods matched
```

**Cause:** Service `selector` does not match pod labels.

```shell
# Check what labels the pods actually have
kubectl get pods --show-labels

# Check what selector the Service is using
kubectl describe service mysql-service | grep Selector
```

**Fix:** Ensure pod template `labels` and Service `selector` are identical.

---

### Issue 2 — Connection Refused on NodePort

```shell
curl http://<NODE-IP>:30080
# curl: (7) Failed to connect
```

**Check:** Is the pod actually running and ready?

```shell
kubectl get pods -l app=emp-attendance
kubectl describe pod <pod-name>   # check Events for errors
```

**Check:** Is the `targetPort` correct (does it match `containerPort` in the Deployment)?

```shell
kubectl describe service attendance-nodeport | grep TargetPort
```

---

### Issue 3 — LoadBalancer stays `<pending>`

```shell
kubectl get service attendance-lb
# EXTERNAL-IP = <pending>
```

**Cause:** You are on a bare-metal/local cluster with no cloud provider integration.

**Fix options:**
* On Minikube: run `minikube tunnel` in a separate terminal
* On bare-metal: install [MetalLB](https://metallb.universe.tf/)
* On cloud: ensure your cluster has the correct IAM/cloud permissions to provision load balancers

---

## Key kubectl Commands — Service Reference

```shell
# List all services
kubectl get services
kubectl get svc               # short alias

# Describe a service (see endpoints, events, selector)
kubectl describe service <name>

# Get endpoints (shows pod IPs backing a service)
kubectl get endpoints <name>

# Test a ClusterIP service from inside a pod
kubectl exec -it <pod-name> -- curl <service-name>:<port>

# Test DNS resolution from inside a pod
kubectl exec -it <pod-name> -- nslookup <service-name>

# Expose a deployment quickly (imperative — for testing only)
kubectl expose deployment attendance-service   --type=NodePort --port=80 --target-port=8080 --name=attendance-quick

# Get the NodePort assigned to a service
kubectl get svc <name> -o jsonpath='{.spec.ports[0].nodePort}'

# Get the ClusterIP of a service
kubectl get svc <name> -o jsonpath='{.spec.clusterIP}'

# Delete a service
kubectl delete service <name>
```

---

## Comparison Summary

| | ClusterIP | NodePort | LoadBalancer |
|---|---|---|---|
| Accessible from outside cluster | ❌ | ✅ via Node IP | ✅ via dedicated IP |
| Stable internal DNS | ✅ | ✅ | ✅ |
| Auto load balances pods | ✅ | ✅ | ✅ |
| Port range restriction | None | 30000–32767 | None |
| Requires cloud provider | ❌ | ❌ | ✅ (or MetalLB) |
| Production recommended | For internal | Dev/testing | ✅ Yes |
| Creates ClusterIP | ✅ itself | ✅ yes | ✅ yes |

---

## Cleanup

```shell
kubectl delete service mysql-service attendance-nodeport attendance-lb
kubectl delete deployment mysql attendance-service
kubectl delete configmap attendance-config
kubectl delete secret attendance-secret
```

---

***HomeWork***
* What happens when you scale the attendance Deployment to 5 replicas — does `kubectl get endpoints` automatically update? Verify this.
* Research what a **Kubernetes Ingress/Gateway** is and how it differs from a LoadBalancer Service — what problem does Ingress solve that a LoadBalancer Service alone cannot?
