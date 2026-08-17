# K8s | ConfigMap & Secret Lab

**Problem Statement:-**

In the previous lab we hardcoded all configuration and credentials directly inside the Deployment manifest. This is not a good practice — it makes values hard to update and secrets are exposed in plain text. In this lab we will:

* Create a **ConfigMap** to hold non-sensitive configuration (DB endpoint, DB name)
* Create a **Secret** to hold sensitive credentials (DB username, DB password)
* Learn **all three ways** to mount them into the MySQL and attendance service Deployments
* Replace hardcoded env vars in both Deployments with references to ConfigMap and Secret

**What you will learn:-**

* 3 ways to create a ConfigMap (literal, file, YAML)
* 3 ways to create a Secret (literal, file, YAML)
* 3 ways to consume them in a Deployment (envFrom, env+valueFrom, volume mount)

---

## Pre-requisites

The MySQL and attendance Deployments from the previous lab must be deleted before we begin.

```shell
kubectl delete deploy attendance-service mysql
```

---

## Part 1 — ConfigMap

### What is a ConfigMap?

A ConfigMap stores **non-sensitive** key-value configuration data that pods can consume as environment variables or mounted files. It decouples configuration from the container image so you don't need to rebuild images when config changes.

```
ConfigMap
  ├── DB_HOST  = "mysql-service"
  └── DB_NAME  = "attendance_db"
```

---

### Method 1 — Create ConfigMap from Literals (imperative)

The fastest way — pass each key-value pair directly on the command line.

```shell
kubectl create configmap attendance-config \
  --from-literal=DB_HOST=mysql-service \
  --from-literal=DB_NAME=attendance_db \
  --from-literal=MYSQL_DATABASE=attendance_db
```

Verify:

```shell
kubectl get configmap attendance-config
kubectl describe configmap attendance-config
```

---

### Method 2 — Create ConfigMap from a File

Create a plain text `.env` style properties file first:

```shell
# attendance-config.properties
DB_HOST=mysql-service
DB_NAME=attendance_db
MYSQL_DATABASE=attendance_db
```

Then create the ConfigMap from the file:

```shell
kubectl create configmap attendance-config \
  --from-env-file=attendance-config.properties
```

> **from-file vs from-env-file**
> * `--from-file` — the entire file content becomes the value of a single key (key = filename)
> * `--from-env-file` — each `KEY=VALUE` line in the file becomes a separate key in the ConfigMap

---

### Method 3 — Create ConfigMap from YAML Manifest (declarative) ✅ Recommended

Create a file named `attendance-configmap.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: attendance-config
data:
  DB_HOST: "mysql-service"
  DB_NAME: "attendance_db"
  MYSQL_DATABASE: "attendance_db"
```

Apply it:

```shell
kubectl apply -f attendance-configmap.yaml
```

Verify all keys are present:

```shell
kubectl get configmap attendance-config -o yaml
```

---

## Part 2 — Secret

### What is a Secret?

A Secret stores **sensitive** data such as passwords, tokens, and keys. Values are **base64 encoded** (not encrypted by default — treat them as sensitive but not fully secure without additional cluster hardening).

```
Secret
  ├── MYSQL_ROOT_PASSWORD  = (base64)
  ├── MYSQL_USER           = (base64)
  ├── MYSQL_PASSWORD       = (base64)
  ├── DB_USERNAME          = (base64)
  └── DB_PASSWORD          = (base64)
```

---

### Method 1 — Create Secret from Literals (imperative)

```shell
kubectl create secret generic attendance-secret \
  --from-literal=MYSQL_ROOT_PASSWORD=rootpass \
  --from-literal=MYSQL_USER=attenduser \
  --from-literal=MYSQL_PASSWORD=attendpass \
  --from-literal=DB_USERNAME=attenduser \
  --from-literal=DB_PASSWORD=attendpass
```

Verify (values are masked):

```shell
kubectl get secret attendance-secret
kubectl describe secret attendance-secret
```

To decode a value:

```shell
kubectl get secret attendance-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 --decode
```

---

### Method 2 — Create Secret from a File

Create a plain text file with credentials:

```shell
# db-credentials.env
MYSQL_ROOT_PASSWORD=rootpass
MYSQL_USER=attenduser
MYSQL_PASSWORD=attendpass
DB_USERNAME=attenduser
DB_PASSWORD=attendpass
```

```shell
kubectl create secret generic attendance-secret \
  --from-env-file=db-credentials.env
```

> ⚠️ Do NOT commit this file to source control. Add it to `.gitignore`.

---

### Method 3 — Create Secret from YAML Manifest (declarative) ✅ Recommended

Secret YAML requires values to be **base64 encoded**. First, encode your values:

```shell
echo -n "rootpass"   | base64   # cm9vdHBhc3M=
echo -n "attenduser" | base64   # YXR0ZW5kdXNlcg==
echo -n "attendpass" | base64   # YXR0ZW5kcGFzcw==
```

Create `attendance-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: attendance-secret
type: Opaque
data:
  MYSQL_ROOT_PASSWORD: cm9vdHBhc3M=
  MYSQL_USER: YXR0ZW5kdXNlcg==
  MYSQL_PASSWORD: YXR0ZW5kcGFzcw==
  DB_USERNAME: YXR0ZW5kdXNlcg==
  DB_PASSWORD: YXR0ZW5kcGFzcw==
```

Apply it:

```shell
kubectl apply -f attendance-secret.yaml
```

> **Tip:** You can also use `stringData` in the YAML to avoid manual base64 encoding — Kubernetes will encode the values automatically at apply time:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: attendance-secret
type: Opaque
stringData:
  MYSQL_ROOT_PASSWORD: rootpass
  MYSQL_USER: attenduser
  MYSQL_PASSWORD: attendpass
  DB_USERNAME: attenduser
  DB_PASSWORD: attendpass
```

---

## Part 3 — Mounting Methods

There are **3 ways** to consume a ConfigMap or Secret inside a Deployment. Each serves a different purpose.

---

### Mounting Method A — `envFrom` (Load ALL keys as env vars)

Simplest approach — every key in the ConfigMap/Secret becomes an environment variable automatically.

```yaml
spec:
  containers:
  - name: attendance
    image: k8s-training-attendance-service
    envFrom:
    - configMapRef:
        name: attendance-config        # loads ALL keys from ConfigMap
    - secretRef:
        name: attendance-secret        # loads ALL keys from Secret
```

✅ **Best when:** you want all config values and don't need to rename keys.
❌ **Avoid when:** the ConfigMap/Secret has keys your container doesn't need — it pollutes the environment.

---

### Mounting Method B — `env` + `valueFrom` (Load SPECIFIC keys as env vars)

Pick individual keys and optionally rename them as environment variable names.

```yaml
spec:
  containers:
  - name: attendance
    image: k8s-training-attendance-service
    env:
    - name: DB_HOST                    # env var name inside container
      valueFrom:
        configMapKeyRef:
          name: attendance-config      # ConfigMap name
          key: DB_HOST                 # key to read from ConfigMap
    - name: DB_NAME
      valueFrom:
        configMapKeyRef:
          name: attendance-config
          key: DB_NAME
    - name: DB_USERNAME
      valueFrom:
        secretKeyRef:
          name: attendance-secret      # Secret name
          key: DB_USERNAME             # key to read from Secret
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: attendance-secret
          key: DB_PASSWORD
```

✅ **Best when:** you want fine-grained control, need to rename keys, or pull from multiple ConfigMaps/Secrets.

---

### Mounting Method C — Volume Mount (Mount as files inside container)

The ConfigMap/Secret is mounted as a directory. Each key becomes a **file**, and the file content is the value.

```yaml
spec:
  containers:
  - name: attendance
    image: k8s-training-attendance-service
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config            # directory inside container
      readOnly: true
    - name: secret-volume
      mountPath: /etc/secrets           # directory inside container
      readOnly: true
  volumes:
  - name: config-volume
    configMap:
      name: attendance-config           # creates /etc/config/DB_HOST, /etc/config/DB_NAME
  - name: secret-volume
    secret:
      secretName: attendance-secret     # creates /etc/secrets/DB_PASSWORD, etc.
```

Inside the container, the files look like:

```shell
cat /etc/config/DB_HOST        # outputs: mysql-service
cat /etc/secrets/DB_PASSWORD   # outputs: attendpass
```

✅ **Best when:** your application reads config from files (e.g. Spring Boot `application.properties`, nginx config, TLS certs).
❌ **Avoid for env var–driven apps** — the app must be coded to read from files.

---

### Comparison Table

| | `envFrom` | `env + valueFrom` | Volume Mount |
|---|---|---|---|
| Granularity | All keys | Selected keys | All keys (as files) |
| Rename key | ❌ | ✅ | ❌ |
| App reads from | Env var | Env var | File path |
| Hot reload on update | ❌ | ❌ | ✅ (with delay) |
| Best for | Simple setups | Fine-grained control | File-based config |

---

## Part 4 — Apply to MySQL Deployment

Now let's rewrite the MySQL Deployment using our ConfigMap and Secret with **Method B** (`env + valueFrom`) for clarity and explicitness.

Create `mysql-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
  labels:
    app: attendance-mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: attendance-mysql
  template:
    metadata:
      labels:
        app: attendance-mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        imagePullPolicy: Never
        ports:
        - containerPort: 3306
        env:
        - name: MYSQL_DATABASE
          valueFrom:
            configMapKeyRef:
              name: attendance-config
              key: MYSQL_DATABASE
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: attendance-secret
              key: MYSQL_ROOT_PASSWORD
        - name: MYSQL_USER
          valueFrom:
            secretKeyRef:
              name: attendance-secret
              key: MYSQL_USER
        - name: MYSQL_PASSWORD
          valueFrom:
            secretKeyRef:
              name: attendance-secret
              key: MYSQL_PASSWORD
      restartPolicy: Always
```

Apply:

```shell
kubectl apply -f mysql-deployment.yaml
```

---

## Part 5 — Apply to Attendance Deployment

Now rewrite the attendance Deployment using **Method A** (`envFrom`) to load all config and secrets at once.

Create `attendance-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: attendance-service
  labels:
    app: emp-attendance
spec:
  replicas: 2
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
        image: k8s-training-attendance-service
        imagePullPolicy: Never
        ports:
        - containerPort: 8080
        envFrom:
        - configMapRef:
            name: attendance-config    # loads DB_HOST, DB_NAME
        - secretRef:
            name: attendance-secret    # loads DB_USERNAME, DB_PASSWORD
      restartPolicy: Always
```

Apply:

```shell
kubectl apply -f attendance-deployment.yaml
```

---

## Validate

Check all resources are up:

```shell
kubectl get configmap attendance-config
kubectl get secret attendance-secret
kubectl get deployment
kubectl get pods
```

Verify env vars are injected correctly inside the attendance pod:

```shell
# Get any running attendance pod name
kubectl get pods -l app=emp-attendance

# Exec into the pod and check env vars
kubectl exec -it <attendance-pod-name> -- env | grep DB_
```

Expected output:

```shell
DB_HOST=mysql-service
DB_NAME=attendance_db
DB_USERNAME=attenduser
DB_PASSWORD=attendpass
```

Verify MySQL pod picked up the ConfigMap and Secret values:

```shell
kubectl exec -it <mysql-pod-name> -- env | grep MYSQL_
```

Expected output:

```shell
MYSQL_DATABASE=attendance_db
MYSQL_ROOT_PASSWORD=rootpass
MYSQL_USER=attenduser
MYSQL_PASSWORD=attendpass
```

---

## Updating a ConfigMap or Secret

ConfigMaps and Secrets can be updated independently without touching the Deployment.

```shell
# Edit the ConfigMap directly
kubectl edit configmap attendance-config

# Or patch a specific key
kubectl patch configmap attendance-config \
  --patch '{"data": {"DB_HOST": "new-mysql-service"}}'
```

> ⚠️ Updating a ConfigMap does NOT automatically restart pods when using `envFrom` or `env + valueFrom`. You must manually rollout restart the deployment:

```shell
kubectl rollout restart deployment attendance-service
```

> ✅ Volume-mounted ConfigMaps DO update automatically (after ~1 minute sync delay) without a pod restart.

---

## Listing & Deleting

```shell
# List all
kubectl get configmap
kubectl get secret
kubectl get deployment

# Delete everything
kubectl delete deploy attendance-service mysql
kubectl delete configmap attendance-config
kubectl delete secret attendance-secret
```

---

***HomeWork***
* Try mounting the `attendance-config` ConfigMap as a **volume** inside the attendance service at path `/etc/attendance/config` and verify the files are created inside the container using `kubectl exec`.
* Create a separate ConfigMap for MySQL config and a separate Secret for MySQL credentials, and update the MySQL Deployment to use them.
* Explore `stringData` vs `data` in Secret YAML — what is the difference when you `kubectl get secret -o yaml` after applying each?
