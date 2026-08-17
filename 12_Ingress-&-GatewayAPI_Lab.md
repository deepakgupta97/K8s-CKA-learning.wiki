# 🚀 Kubernetes Ingress & Gateway API — Hands-On Lab

> **Session Goal:** Understand the evolution from Kubernetes Ingress to the Gateway API, explore real-world traffic management scenarios, and gain practical experience with Envoy Gateway as the implementation.

---

## 📖 Table of Contents

* [Overview](#overview)
* [Ingress vs Gateway API — Why the Shift?](#ingress-vs-gateway-api--why-the-shift)
* [Architecture & Key Concepts](#architecture--key-concepts)
* [Prerequisites](#prerequisites)
* [Lab Structure](#lab-structure)
* [Lab 00 — Installation](#lab-00--installation)
* [Lab 01 — Basic Deployment](#lab-01--basic-deployment)
* [Lab 02 — URL Rewriting](#lab-02--url-rewriting)
* [Lab 03 — Traffic Splitting](#lab-03--traffic-splitting)
* [Lab 04 — Weighted Routing (Bonus)](#lab-04--weighted-routing-bonus)
* [Cleanup](#cleanup)
* [References](#references)

---

## Overview

This lab guides you through the hands-on experience of managing Kubernetes traffic using both the traditional **Ingress** resource and the modern **Gateway API**. You will use **Envoy Gateway** as the Gateway API implementation throughout all exercises.

By the end of this lab you will be able to:

* Explain the limitations of Kubernetes Ingress and the advantages of Gateway API
* Install and configure Envoy Gateway using Helm
* Deploy a `GatewayClass`, `Gateway`, and `HTTPRoute`
* Implement URL rewriting, traffic splitting, and weighted routing
* Appreciate the role-oriented design of the Gateway API

---

## Ingress vs Gateway API — Why the Shift?

| Feature | Kubernetes Ingress | Gateway API |
|---|---|---|
| **API Maturity** | `networking.k8s.io/v1` (stable) | `gateway.networking.k8s.io/v1` (GA) |
| **Role Separation** | Single resource, mixed concerns | Cluster Ops → `GatewayClass` / `Gateway`; App Dev → `HTTPRoute` |
| **Traffic Splitting** | Vendor-specific annotations | Native, declarative support |
| **Protocol Support** | HTTP/HTTPS only | HTTP, HTTPS, TCP, TLS, gRPC, UDP |
| **URL Rewriting** | Annotation-based (not portable) | First-class filter |
| **Extensibility** | Limited, annotation-heavy | Policy attachment, custom filters |
| **Multi-tenancy** | Difficult to isolate | Built-in namespace-scoped routing |

> 💡 **Key Insight:** Gateway API was designed to solve the portability and expressiveness gaps of Ingress, replacing messy annotations with native, vendor-neutral Kubernetes resources.

---

## Architecture & Key Concepts

```
┌─────────────────────────────────────────────────────────┐
│                    Gateway API Model                     │
│                                                         │
│  [Cluster Operator]                                     │
│       └── GatewayClass  (defines the controller)       │
│               └── Gateway  (listener config: port/TLS) │
│                                                         │
│  [Application Developer]                               │
│               └── HTTPRoute  (routing rules)           │
│└── Service → Pods               │
└─────────────────────────────────────────────────────────┘
```

| Resource | Owner | Purpose |
|---|---|---|
| `GatewayClass` | Cluster Operator | Links to a controller (e.g., Envoy Gateway) |
| `Gateway` | Cluster Operator | Defines listeners (port, protocol, TLS) |
| `HTTPRoute` | Application Developer | Defines routing rules to backend services |
| `ReferenceGrant` | Namespace Owner | Allows cross-namespace references |

---

## Prerequisites

Before starting the labs, ensure you have:

* A running Kubernetes cluster (v1.26+) — `kind`, `minikube`, or a managed cluster
* `kubectl` configured and connected to your cluster
* `helm` v3.x installed
* Basic familiarity with Kubernetes Deployments and Services

Verify your setup:

```bash
kubectl version --short
helm version --short
kubectl get nodes
```

---

## Lab Structure

```
kubernetes-gateway-api/
├── 00-install/          # Install Gateway API CRDs + Envoy Gateway
├── 01-basic-deploy/     # GatewayClass, Gateway, HTTPRoute — basic routing
├── 02-url-rewrite/      # URL path rewriting with HTTPRoute filters
├── 03-traffic-spiltting/ # Split traffic across multiple backends
└── 04-weighted/         # ⭐ Bonus — weighted traffic distribution
```

---

## Lab 00 — Installation

### Step 1: Install Gateway API CRDs and Envoy Gateway

Install Envoy Gateway using the official Helm chart:

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.6.1 \
  -n envoy-gateway-system \
  --create-namespace
```

### Step 2: Verify the Installation

Wait for the Envoy Gateway controller to be ready:

```bash
kubectl wait --timeout=5m \
  -n envoy-gateway-system \
  deployment/envoy-gateway \
  --for=condition=Available
```

### Step 3: Confirm CRDs are registered

```bash
kubectl get crds | grep gateway.networking.k8s.io
```

You should see resources like `gateways`, `gatewayclasses`, `httproutes`, etc.

---

## Lab 01 — Basic Deployment

**Objective:** Deploy a sample application and expose it using a `GatewayClass`, `Gateway`, and `HTTPRoute`.

### Resources in this lab

| File | Description |
|---|---|
| `gateway_class.yaml` | Defines the GatewayClass linked to Envoy Gateway controller |
| `gateway.yaml` | Creates a Gateway listening on port 80 (HTTP) |
| `httproute.yaml` | Routes traffic from `www.example.com/` to the backend service |
| `deploy.yaml` | Sample backend application deployment |
| `svc.yaml` | ClusterIP service exposing the backend on port 3000 |
| `svc_account.yaml` | ServiceAccount for the backend pod |

### Step 1: Create the GatewayClass

```yaml
# gateway_class.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

```bash
kubectl apply -f 01-basic-deploy/gateway_class.yaml
kubectl get gatewayclass
```

### Step 2: Create the Gateway

```yaml
# gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: eg
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
```

```bash
kubectl apply -f 01-basic-deploy/gateway.yaml
kubectl get gateway
```

### Step 3: Deploy the Application and Service

```bash
kubectl apply -f 01-basic-deploy/svc_account.yaml
kubectl apply -f 01-basic-deploy/deploy.yaml
kubectl apply -f 01-basic-deploy/svc.yaml
```

### Step 4: Create the HTTPRoute

```yaml
# httproute.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: backend
spec:
  parentRefs:
    - name: eg
  hostnames:
    - "www.example.com"
  rules:
    - backendRefs:
        - group: ""
          kind: Service
          name: backend
          port: 3000
          weight: 1
      matches:
        - path:
            type: PathPrefix
            value: /
```

```bash
kubectl apply -f 01-basic-deploy/httproute.yaml
kubectl get httproute
```

### Step 5: Test the Route

```bash
# Get the Gateway's external IP/hostname
export GATEWAY_HOST=$(kubectl get gateway/eg -o jsonpath='{.status.addresses[0].value}')

# Send a request
curl -H "Host: www.example.com" http://${GATEWAY_HOST}/
```

✅ **Expected:** A `200 OK` response from the backend application.

---

## Lab 02 — URL Rewriting

**Objective:** Use `HTTPRoute` filters to rewrite incoming URL paths before forwarding to the backend.

### Concept

URL rewriting allows you to map an external path (e.g., `/api/v1/users`) to an internal backend path (e.g., `/users`). In Gateway API, this is done natively using `URLRewrite` filters — no annotations needed.

### Example HTTPRoute with URL Rewrite

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: backend-rewrite
spec:
  parentRefs:
    - name: eg
  hostnames:
    - "www.example.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api/v1
      filters:
        - type: URLRewrite
          urlRewrite:
            path:
              type: ReplacePrefixMatch
              replacePrefixMatch: /
      backendRefs:
        - name: backend
          port: 3000
```

### Steps

```bash
kubectl apply -f 02-url-rewrite/
kubectl get httproute

# Test the rewritten path
curl -H "Host: www.example.com" http://${GATEWAY_HOST}/api/v1/health
```

✅ **Expected:** The request to `/api/v1/health` is internally forwarded as `/health` to the backend.

---

## Lab 03 — Traffic Splitting

**Objective:** Route traffic across **multiple backend services** using a single `HTTPRoute` with weighted rules.

### Concept

Traffic splitting is critical for:
* **Blue/Green deployments** — instant cutover between two versions
* **Canary releases** — gradually shift a % of users to a new version
* **A/B testing** — route specific segments to different backends

### Example — Splitting traffic between v1 and v2

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: backend-split
spec:
  parentRefs:
    - name: eg
  hostnames:
    - "www.example.com"
  rules:
    - backendRefs:
        - name: backend-v1
          port: 3000
          weight: 80
        - name: backend-v2
          port: 3000
          weight: 20
```

### Steps

```bash
kubectl apply -f 03-traffic-spiltting/

# Send multiple requests and observe the distribution
for i in $(seq 1 10); do
  curl -s -H "Host: www.example.com" http://${GATEWAY_HOST}/ | grep version
done
```

✅ **Expected:** ~80% of responses from `backend-v1` and ~20% from `backend-v2`.

---

## Lab 04 — Weighted Routing ⭐ Bonus

**Objective:** Implement fine-grained **weighted routing** at the route rule level, combining path matching with percentage-based traffic distribution.

### Concept

Weighted routing extends traffic splitting by allowing weight-based rules to be combined with header matching, path matching, or query parameters — enabling sophisticated routing strategies in production environments.

### Example — Header-based canary with weight

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: weighted-canary
spec:
  parentRefs:
    - name: eg
  hostnames:
    - "www.example.com"
  rules:
    # Canary: users with X-Canary: true header go to v2
    - matches:
        - headers:
            - name: X-Canary
              value: "true"
      backendRefs:
        - name: backend-v2
          port: 3000
    # All other traffic split 90/10 between v1 and v2
    - backendRefs:
        - name: backend-v1
          port: 3000
          weight: 90
        - name: backend-v2
          port: 3000
          weight: 10
```

### Steps

```bash
kubectl apply -f 04-weighted/

# Test normal traffic (90/10 split)
for i in $(seq 1 10); do
  curl -s -H "Host: www.example.com" http://${GATEWAY_HOST}/ | grep version
done

# Test canary header routing (always goes to v2)
curl -H "Host: www.example.com" -H "X-Canary: true" http://${GATEWAY_HOST}/
```

✅ **Expected:** Canary header routes 100% to `v2`; all other traffic follows the 90/10 weight split.

---

## Cleanup

Remove all resources created during the lab:

```bash
# Delete all lab resources
kubectl delete -f 04-weighted/
kubectl delete -f 03-traffic-spiltting/
kubectl delete -f 02-url-rewrite/
kubectl delete -f 01-basic-deploy/

# Uninstall Envoy Gateway
helm uninstall eg -n envoy-gateway-system
kubectl delete namespace envoy-gateway-system
```

---

## References

* 📦 [Lab Repository — iam-veeramalla/kubernetes-gateway-api](https://github.com/iam-veeramalla/kubernetes-gateway-api)
* 📘 [Kubernetes Gateway API Official Docs](https://gateway-api.sigs.k8s.io/)
* 🛠️ [Envoy Gateway Documentation](https://gateway.envoyproxy.io/docs/)
* 🔀 [HTTPRoute API Reference](https://gateway-api.sigs.k8s.io/references/spec/#gateway.networking.k8s.io/v1.HTTPRoute)
* 🏛️ [Gateway API Concepts — SIG Network](https://gateway-api.sigs.k8s.io/concepts/api-overview/)

---

> 💬 **Tip for learners:** Try to complete **all 4 labs including the bonus**, as weighted routing is the most commonly asked topic in production Kubernetes environments. Happy learning! 🎯

---

## Lab 05 — Exposing Attendance Service + UI via Kubernetes Ingress

**Objective:** Expose the multi-component **Attendance Application** (Backend API + Frontend UI) using the classic Kubernetes Ingress with NGINX, demonstrating path-based routing across both services.

### Application Architecture

```
                        ┌─────────────────────────────────────┐
  User Browser          │         Kubernetes Cluster          │
       │                │                                     │
       │  HTTP Request  │  ┌──────────────────────────────┐   │
       └───────────────►│  │    NGINX Ingress Controller   │   │
                        │  └───────┬──────────────┬────────┘   │
                        │          │              │             │
                        │  /       │   /api       │             │
                        │          ▼              ▼             │
                        │  ┌──────────────┐ ┌──────────────┐   │
                        │  │ attendance-  │ │ attendance-  │   │
                        │  │    ui svc    │ │  api svc     │   │
                        │  │  (port 80)   │ │  (port 5000) │   │
                        │  └──────┬───────┘ └──────┬───────┘   │
                        │         │                │            │
                        │  ┌──────▼───────┐ ┌──────▼───────┐   │
                        │  │  UI Pods     │ │  API Pods    │   │
                        │  │ (React/Vue)  │ │  (Backend)   │   │
                        │  └─────────────┘ └─────────────-─┘   │
                        └─────────────────────────────────────┘
```

### Step 1: Install NGINX Ingress Controller

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace

# Wait for controller to be ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

### Step 2: Deploy Attendance Backend API

```yaml
# attendance-api-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-api
  labels:
    app: attendance-api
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
      containers:
        - name: attendance-api
          image: ahead-labs/attendance-service:latest
          ports:
            - containerPort: 5000
          env:
            - name: APP_ENV
              value: "production"
---
apiVersion: v1
kind: Service
metadata:
  name: attendance-api-svc
spec:
  selector:
    app: attendance-api
  ports:
    - protocol: TCP
      port: 5000
      targetPort: 5000
```

```bash
kubectl apply -f attendance-api-deploy.yaml
kubectl get pods -l app=attendance-api
```

### Step 3: Deploy Attendance Frontend UI

```yaml
# attendance-ui-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-ui
  labels:
    app: attendance-ui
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
      containers:
        - name: attendance-ui
          image: ahead-labs/attendance-ui:latest
          ports:
            - containerPort: 80
          env:
            - name: API_BASE_URL
              value: "/api"
---
apiVersion: v1
kind: Service
metadata:
  name: attendance-ui-svc
spec:
  selector:
    app: attendance-ui
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

```bash
kubectl apply -f attendance-ui-deploy.yaml
kubectl get pods -l app=attendance-ui
```

### Step 4: Create the Ingress Resource (Path-Based Routing)

```yaml
# attendance-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: attendance-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    nginx.ingress.kubernetes.io/use-regex: "true"
spec:
  ingressClassName: nginx
  rules:
    - host: attendance.example.com
      http:
        paths:
          # Route /api/* → attendance-api-svc (backend)
          - path: /api(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: attendance-api-svc
                port:
                  number: 5000
          # Route / → attendance-ui-svc (frontend)
          - path: /()(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: attendance-ui-svc
                port:
                  number: 80
```

```bash
kubectl apply -f attendance-ingress.yaml
kubectl get ingress attendance-ingress
kubectl describe ingress attendance-ingress
```

### Step 5: Test the Ingress

```bash
# Get the Ingress external IP
export INGRESS_IP=$(kubectl get svc -n ingress-nginx \
  ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

# Test UI (frontend)
curl -H "Host: attendance.example.com" http://${INGRESS_IP}/
# Expected: HTML response from attendance-ui

# Test API (backend)
curl -H "Host: attendance.example.com" http://${INGRESS_IP}/api/health
# Expected: {"status": "ok"} from attendance-api

# Test API list endpoint
curl -H "Host: attendance.example.com" http://${INGRESS_IP}/api/attendance
# Expected: JSON list of attendance records
```

✅ **Expected:** UI loads at `/`, API responds at `/api/*` — both served through a single Ingress IP.

---

## Lab 06 — Exposing Attendance Service + UI via Gateway API ⭐ Full Exposure

**Objective:** Re-implement the same multi-component Attendance Application exposure using the modern **Gateway API** with Envoy Gateway — showcasing the clean role separation, native path-based routing, and URL rewrite filters.

### Architecture

```
                        ┌──────────────────────────────────────────┐
  User Browser          │            Kubernetes Cluster            │
       │                │                                          │
       │                │  ┌──────────────────────────────────┐    │
       │                │  │   GatewayClass (Envoy Gateway)   │    │
       │                │  └──────────────┬───────────────────┘    │
       │                │                 │                         │
       │  HTTP :80      │  ┌──────────────▼───────────────────┐    │
       └───────────────►│  │    Gateway: attendance-gw        │    │
                        │  │    listener: HTTP port 80        │    │
                        │  └───────┬───────────────┬──────────┘    │
                        │          │               │                │
                        │  ┌───────▼──────┐ ┌─────▼────────┐       │
                        │  │  HTTPRoute   │ │  HTTPRoute   │       │
                        │  │  (UI route)  │ │  (API route) │       │
                        │  │  host: /     │ │  host: /api  │       │
                        │  └───────┬──────┘ └─────┬────────┘       │
                        │          │               │                │
                        │  ┌───────▼──────┐ ┌─────▼────────┐       │
                        │  │attendance-ui │ │attendance-api│       │
                        │  │  svc :80     │ │  svc :5000   │       │
                        │  └─────────────┘ └──────────────┘        │
                        └──────────────────────────────────────────┘
```

### Step 1: Create a Dedicated GatewayClass and Gateway

```yaml
# attendance-gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: attendance-gw
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
```

```bash
kubectl apply -f attendance-gateway.yaml
kubectl get gateway attendance-gw
kubectl describe gateway attendance-gw
```

### Step 2: HTTPRoute for the Frontend UI

```yaml
# attendance-ui-route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: attendance-ui-route
spec:
  parentRefs:
    - name: attendance-gw
  hostnames:
    - "attendance.example.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: attendance-ui-svc
          port: 80
```

```bash
kubectl apply -f attendance-ui-route.yaml
kubectl get httproute attendance-ui-route
```

### Step 3: HTTPRoute for the Backend API (with URL Rewrite)

```yaml
# attendance-api-route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: attendance-api-route
spec:
  parentRefs:
    - name: attendance-gw
  hostnames:
    - "attendance.example.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      filters:
        # Strip /api prefix before sending to backend
        - type: URLRewrite
          urlRewrite:
            path:
              type: ReplacePrefixMatch
              replacePrefixMatch: /
      backendRefs:
        - name: attendance-api-svc
          port: 5000
```

```bash
kubectl apply -f attendance-api-route.yaml
kubectl get httproute attendance-api-route
```

### Step 4: Verify All Routes

```bash
kubectl get httproutes
# NAME                    HOSTNAMES                    AGE
# attendance-api-route    ["attendance.example.com"]   30s
# attendance-ui-route     ["attendance.example.com"]   45s

# Describe to confirm parent Gateway binding
kubectl describe httproute attendance-api-route
kubectl describe httproute attendance-ui-route
```

### Step 5: Test Gateway API Routing

```bash
# Get Gateway external IP
export GW_IP=$(kubectl get gateway attendance-gw \
  -o jsonpath='{.status.addresses[0].value}')

# Test UI (frontend — should return HTML)
curl -s -H "Host: attendance.example.com" http://${GW_IP}/
echo ""

# Test API health check
curl -s -H "Host: attendance.example.com" http://${GW_IP}/api/health
echo ""

# Test API attendance records
curl -s -H "Host: attendance.example.com" http://${GW_IP}/api/attendance
echo ""

# Test API specific session
curl -s -H "Host: attendance.example.com" http://${GW_IP}/api/attendance/session/1
echo ""
```

✅ **Expected results:**
* `/` → Frontend UI HTML page
* `/api/health` → `{"status": "ok", "service": "attendance-api"}`
* `/api/attendance` → JSON list of attendance records
* `/api/attendance/session/1` → Attendance for a specific session

### Step 6: Ingress vs Gateway API — Side-by-Side Comparison

| Aspect | Ingress (NGINX) | Gateway API (Envoy) |
|---|---|---|
| **Path stripping** | Annotation-based (`rewrite-target`) | Native `URLRewrite` filter |
| **Role separation** | Single resource owns everything | `Gateway` (ops) + `HTTPRoute` (dev) |
| **Multi-route definition** | Single Ingress YAML with multiple paths | Separate `HTTPRoute` per component |
| **Portability** | NGINX-specific annotations | Vendor-neutral spec |
| **Observability** | Limited, depends on controller | Built-in status conditions per route |
| **Future-proof** | Being phased out for complex use cases | Kubernetes SIG-endorsed standard |

---

## Bonus — Add TLS Termination to the Attendance App

Take the lab one step further by securing the Attendance Application with HTTPS.

### Create a Self-Signed TLS Secret

```bash
openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout tls.key \
  -out tls.crt \
  -subj "/CN=attendance.example.com"

kubectl create secret tls attendance-tls \
  --cert=tls.crt \
  --key=tls.key
```

### Update the Gateway for HTTPS

```yaml
# attendance-gateway-tls.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: attendance-gw
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
    - name: https
      protocol: HTTPS
      port: 443
      tls:
        mode: Terminate
        certificateRefs:
          - name: attendance-tls
```

```bash
kubectl apply -f attendance-gateway-tls.yaml

# Test HTTPS
curl -k -H "Host: attendance.example.com" https://${GW_IP}/
curl -k -H "Host: attendance.example.com" https://${GW_IP}/api/health
```

✅ **Expected:** Both UI and API respond over HTTPS with TLS terminated at the Gateway.

