# Lab: MySQL StatefulSet and PVC

## Objective

MySql service used by the attendance application into a single-replica `StatefulSet` with persistent storage.

By the end of this lab, you will:

* Create a headless Service for MySQL.
* Deploy MySQL as a StatefulSet.
* Create a PersistentVolumeClaim using `volumeClaimTemplates`.
* Verify the stable Pod name and persistent storage.
* Connect the attendance application to the MySQL Service.

## Prerequisites

* A running Kubernetes cluster.
* `kubectl` configured for the lab cluster.
* The attendance application from the previous labs.
* The existing MySQL manifest: [`k8s/03-mysql.yaml`](https://github.com/AHEAD-Labs/K8s-Training/blob/main/k8s/03-mysql.yaml).

Check the cluster:

```bash
kubectl get nodes
kubectl get pods
```

## Task 1: Review the current MySQL Deployment

Review the existing MySQL manifest and note the following values. Keep them unchanged when creating the StatefulSet:

* MySQL image and tag.
* Secret names and Secret keys.
* Database name.
* MySQL username and password configuration.
* Container port.
* Existing PVC or storage settings.

```bash
cat k8s/03-mysql.yaml
```

A StatefulSet is used for MySQL because it provides a stable Pod identity and stable storage. Keep MySQL at one replica for this lab. A StatefulSet alone does not configure MySQL replication or high availability.

## Task 2: Create the StatefulSet manifest

Create a new file named `k8s/03-mysql-sts.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
  labels:
    app: mysql
    component: database
spec:
  # Headless Service required by the StatefulSet.
  clusterIP: None
  selector:
    app: mysql
    component: database
  ports:
    - name: mysql
      port: 3306
      targetPort: 3306
      protocol: TCP
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
  labels:
    app: mysql
    component: database
spec:
  serviceName: mysql
  replicas: 1
  selector:
    matchLabels:
      app: mysql
      component: database
  template:
    metadata:
      labels:
        app: mysql
        component: database
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: mysql
          # Use the same image as the current 03-mysql.yaml.
          image: mysql:8.0
          imagePullPolicy: IfNotPresent
          ports:
            - name: mysql
              containerPort: 3306
              protocol: TCP
          env:
            # Keep these Secret names and keys aligned with 03-mysql.yaml.
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-root-pass
                  key: password
            - name: MYSQL_DATABASE
              value: attendance
            - name: MYSQL_USER
              valueFrom:
                secretKeyRef:
                  name: mysql-user-pass
                  key: username
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-user-pass
                  key: password
          volumeMounts:
            - name: mysql-data
              mountPath: /var/lib/mysql
          readinessProbe:
            exec:
              command:
                - sh
                - -c
                - mysqladmin ping -h 127.0.0.1 -u root -p"$MYSQL_ROOT_PASSWORD"
            initialDelaySeconds: 20
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 6
          livenessProbe:
            exec:
              command:
                - sh
                - -c
                - mysqladmin ping -h 127.0.0.1 -u root -p"$MYSQL_ROOT_PASSWORD"
            initialDelaySeconds: 60
            periodSeconds: 20
            timeoutSeconds: 5
            failureThreshold: 6
  # This section creates the PVC for each StatefulSet Pod.
  volumeClaimTemplates:
    - metadata:
        name: mysql-data
        labels:
          app: mysql
          component: database
      spec:
        accessModes:
          - ReadWriteOnce
        # Uncomment and set this if the cluster has no default StorageClass.
        # storageClassName: standard
        resources:
          requests:
            storage: 5Gi
```

> If the current deployment uses different Secret names, keys, image tags, or database values, copy those values from `03-mysql.yaml`. Do not create new credentials for the application unless the lab requires it.

## Storage types used in this lab

Kubernetes storage has two related but different concepts:

* A volume is how storage is mounted into a Pod.
* A PersistentVolumeClaim (PVC) is a request for persistent storage. A PVC is normally backed by a PersistentVolume (PV), either created in advance or provisioned dynamically.

For the attendance application, use dynamic persistent storage through the StatefulSet. The other options are included to show the differences and their limitations.

### 1. `emptyDir`: temporary Pod storage

`emptyDir` creates an empty directory when a Pod is assigned to a node. Containers in the same Pod can share it. The directory survives container restarts, but it is deleted when the Pod is removed from the node.

`emptyDir` is useful for:

* Temporary files.
* Build or cache data.
* Sharing files between containers in one Pod.

It is not suitable for MySQL data because deleting or rescheduling the Pod deletes the database files.

Example:

```yaml
volumes:
  - name: mysql-data
    emptyDir: {}
```

### 2. `hostPath`: a directory on the Kubernetes node

`hostPath` mounts a directory from the node's local filesystem into the Pod. It can be useful for local development or single-node demonstrations, but it ties the Pod to node-local storage.

Risks of using `hostPath` for MySQL:

* Data is not automatically available if the Pod moves to another node.
* Different nodes may have different directory contents.
* It bypasses normal storage provisioning and cluster-level storage management.
* It can expose sensitive files from the node if configured incorrectly.

Example for a lab-only single-node cluster:

```yaml
volumes:
  - name: mysql-data
    hostPath:
      path: /var/lib/attendance-mysql
      type: DirectoryOrCreate
```

`hostPath` is a volume source, not a PVC. It should not be the default choice for the attendance database.

### 3. Static PV and PVC: administrator-created storage

With static provisioning, an administrator creates a PersistentVolume first. A developer then creates a PVC that requests storage. Kubernetes binds the PVC to a compatible PV.

The PV describes the available storage:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: attendance-mysql-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /var/lib/attendance-mysql
    type: DirectoryOrCreate
```

The PVC requests that storage:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: attendance-mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 5Gi
```

Apply and verify the binding:

```bash
kubectl apply -f mysql-pv.yaml
kubectl apply -f mysql-pvc.yaml
kubectl get pv
kubectl get pvc
```

The PVC should move to `Bound`. Static PV/PVC binding is useful when the lab provides a known disk or local directory. It requires manual capacity planning and is less portable than dynamic provisioning.

### 4. Dynamic provisioning with a StorageClass

Dynamic provisioning creates storage when a PVC is submitted. The `StorageClass` identifies the storage provisioner and its policies. Depending on the cluster, the provisioner may create a cloud disk, network volume, or local volume automatically.

Inspect the StorageClasses available in the cluster:

```bash
kubectl get storageclass
kubectl get storageclass -o wide
```

A dynamically provisioned PVC requests a named StorageClass:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: attendance-mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 5Gi
```

When this PVC is applied, the StorageClass provisioner creates a PV and Kubernetes binds it to the PVC:

```bash
kubectl apply -f mysql-pvc.yaml
kubectl get pvc attendance-mysql-pvc
kubectl get pv
```

Do not assume that every cluster uses `standard`. Use the StorageClass name returned by `kubectl get storageclass`. If the cluster has a default StorageClass, `storageClassName` may be omitted.

### 5. StatefulSet `volumeClaimTemplates`: one PVC per Pod

A StatefulSet uses `volumeClaimTemplates` to create a PVC for each Pod. For this lab, one replica creates one PVC named:

```text
mysql-data-mysql-0
```

If the StatefulSet is later changed to three replicas, Kubernetes creates three separate claims:

```text
mysql-data-mysql-0
mysql-data-mysql-1
mysql-data-mysql-2
```

Each MySQL Pod gets its own storage. This is safer than mounting one `ReadWriteOnce` claim into multiple database Pods, but it does not configure MySQL replication. Keep `replicas: 1` unless replication is explicitly configured.

The StatefulSet manifest in this lab uses this pattern:

```yaml
volumeClaimTemplates:
  - metadata:
      name: mysql-data
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 5Gi
```

Because no `storageClassName` is specified in the example, the cluster's default StorageClass is used when one exists. Add the correct StorageClass name when the lab cluster does not have a default.

### Storage decision for the attendance app

| Storage option | Data survives Pod deletion | PVC-backed | Recommended for MySQL data |
| --- | --- | --- | --- |
| `emptyDir` | No | No | No |
| `hostPath` | Only on the same node | No | Lab demonstration only |
| Static PV + PVC | Yes | Yes | When storage is pre-created |
| Dynamic PVC + StorageClass | Yes | Yes | Yes |
| StatefulSet `volumeClaimTemplates` | Yes | Yes | Yes; used in this lab |

## Task 3: Understand the PVC

The `volumeClaimTemplates` section is the StatefulSet PVC definition. Kubernetes creates a PVC for the StatefulSet Pod using this name:

```text
mysql-data-mysql-0
```

The PVC is mounted at `/var/lib/mysql`, which is the MySQL data directory.

Check the available StorageClasses before applying the manifest:

```bash
kubectl get storageclass
```

If a default StorageClass is available, leave `storageClassName` commented. Otherwise, uncomment it and use the StorageClass name returned by the command.

## Task 4: Replace the Deployment

Do not run the old Deployment and the new StatefulSet at the same time. First inspect the existing resources:

```bash
kubectl get deployment mysql
kubectl get service mysql
kubectl get pvc
```

For a clean lab environment, scale down the old Deployment:

```bash
kubectl scale deployment mysql --replicas=0
```

If the existing `mysql` Service is not headless, recreate it before applying the new manifest because `clusterIP` cannot be changed after Service creation:

```bash
kubectl get service mysql -o wide
kubectl delete service mysql
```

Apply the StatefulSet:

```bash
kubectl apply -f k8s/03-mysql-sts.yaml
```

## Task 5: Verify the StatefulSet and PVC

Check the StatefulSet:

```bash
kubectl get statefulset mysql
kubectl rollout status statefulset/mysql
```

Check the Pod:

```bash
kubectl get pods -l app=mysql
kubectl get pod mysql-0 -o wide
```

Expected Pod name:

```text
mysql-0
```

Check the PVC:

```bash
kubectl get pvc
kubectl get pvc mysql-data-mysql-0
kubectl describe pvc mysql-data-mysql-0
```

Expected PVC status:

```text
NAME                 STATUS   VOLUME   CAPACITY   ACCESS MODES
mysql-data-mysql-0   Bound    ...      5Gi        RWO
```

Check the MySQL logs and stable hostname:

```bash
kubectl logs mysql-0
kubectl exec mysql-0 -- hostname
```

The hostname should be:

```text
mysql-0
```

## Task 6: Connect the attendance application

The attendance application should connect to the MySQL Service, not directly to a Pod IP:

```yaml
env:
  - name: DB_HOST
    value: mysql
  - name: DB_PORT
    value: "3306"
```

Use the database name and credentials expected by the existing attendance application.

Verify that the Service resolves from inside the cluster:

```bash
kubectl run mysql-client --rm -it --restart=Never \
  --image=mysql:8.0 -- \
  mysqladmin ping -h mysql -P 3306
```

## Task 7: Demonstrate persistent storage

Delete the MySQL Pod:

```bash
kubectl delete pod mysql-0
```

Watch the StatefulSet recreate it:

```bash
kubectl get pods -l app=mysql -w
```

Verify that the Pod is recreated with the same name and that the PVC still exists:

```bash
kubectl get pod mysql-0
kubectl get pvc mysql-data-mysql-0
```

The Pod name remains `mysql-0`, and the same PVC is reused.

## Cleanup

For a lab cleanup, delete the StatefulSet and Service:

```bash
kubectl delete -f k8s/03-mysql-sts.yaml
```

List the PVCs:

```bash
kubectl get pvc
```

The PVC may remain after the StatefulSet is deleted. Delete it only when the database data is no longer needed:

```bash
kubectl delete pvc mysql-data-mysql-0
```

## Expected result

The attendance application uses MySQL through a stable Service, while MySQL runs as a StatefulSet Pod named `mysql-0` with persistent data stored in `mysql-data-mysql-0`.

## Sources

* [Previous Scaling and Scheduling Lab](https://github.com/AHEAD-Labs/K8s-Training/wiki/13_Scaling%26Scheduling_Lab)
* [Current MySQL Deployment](https://github.com/AHEAD-Labs/K8s-Training/blob/main/k8s/03-mysql.yaml)
* [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
* [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
