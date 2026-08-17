# K8s | Replicaset Lab

**Problem Statement:-**

In this lab we will try to see the failover/recovery capability of replicaset:
- Delete the previously created pods of MySQL & attendance
- Create a replica set of MySQL having 1 replica
    - Pass database name as an env variable
    - Provide port 3306 as a container port
- Create a replica set of attendance having 2 replica
    - Provide port 8080 as a container port

**What you will not have is the attendance service running as connectivity will not be in place between the MS and database also you won’t be able to expose your MS for public consumption.**

## Deleting previous Pods

```shell
kubectl delete pod attendance-service
kubectl delete pod mysql
```

## MySQL Setup

Let's create a MySQL replicaset manifest with name `mysql-replicaset.yaml`

```yaml
apiVersion: apps/v1
kind: ReplicaSet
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
          value: "attendance_db"
        - name: MYSQL_ROOT_PASSWORD
          value: rootpass
        - name: MYSQL_USER
          value: attenduser
        - name: MYSQL_PASSWORD
          value: attendpass  
      restartPolicy: Always

```

Let's create the resource in Kubernetes

```shell
kubectl apply -f mysql-replicaset.yaml
```

## Attendance Setup

Let's try to setup attendance with replicaset with name `attendance-replicaset.yaml`

Firstly, we have to design a replicaset manifest for the same.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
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
      restartPolicy: Always
```

Let's create the resource in Kubernetes

```shell
kubectl apply -f attendance-replicaset.yaml
```


## Validate Services

Let's validate the attendance service.

List out the pod for attendance MS service

```shell
kubectl get pods -l app=emp-attendance
```

**Please Note:- We are not listing all pods, we are searching by this label `app=empms-attendance`**

The output of kubectl get pods command:-

```shell
NAME                     READY   STATUS    RESTARTS   AGE
attendance-service-c6dpw   1/1     Running   0          5s
attendance-service-m589f   1/1     Running   0          5s
mysql-w8jbg                1/1     Running   0          103s
```

```shell
kubectl logs attendance-service-xxx
```

## Listing & Deleting Replicaset

```shell
kubectl get rs
```

```shell
kubectl delete rs attendance-service
kubectl delete rs mysql
```