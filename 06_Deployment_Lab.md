# K8s | Deployment Lab

**Problem Statement:-**

In this lab we will deploy our microservices in the Kubernetes cluster using Deployment object :
- Delete the previously created replicaset of MySQL & attendance
- Create a Deployment of MySQL having 1 replica
    - Pass database name as an env variable
    - Provide port 3306 as a container port
- Create a Deployment of attendance having 2 replica
    - Provide port 8080 as a container port

**What you will not have is the attendance service running as connectivity will not be in place between the MS and database also you won’t be able to expose your MS for public consumption.**

## Deleting previous Pods

```shell
kubectl delete rs attendance-service
kubectl delete rs mysql
```

## MySQL Setup

Let's create a MySQL Deployment manifest with name `mysql-deployment.yaml`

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
kubectl apply -f mysql-deployment.yaml
```

## Attendance Setup

Let's try to setup attendance with Deployment with name `attendance-deployment.yaml`

Firstly, we have to design a Deployment manifest for the same.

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
        env:
        - name: DB_HOST
          value: "attendance-mysql"
        - name: DB_NAME
          value: "attendance_db"
        - name: DB_USERNAME
          value: "attenduser"
        - name: DB_PASSWORD
          value: "attendpass"  
      restartPolicy: Always
```

Let's create the resource in Kubernetes

```shell
kubectl apply -f attendance-deployment.yaml
```


## Validate Services

Let's validate the attendance service.

List out the pod for attendance MS service

```shell
kubectl get pods -l app=emp-attendance
```

**Please Note:- We are not listing all pods, we are searching by this label `app=empm-attendance`**

The output of kubectl get pods command:-

```shell
NAME                     READY   STATUS    RESTARTS   AGE
attendance-service-59cddb888-9nk8z   1/1     Running   0   2m44s
attendance-service-59cddb888-r22j6   1/1     Running   0   2m45s
mysql-776b9c54d-vqfgg                1/1     Running   0   51m
```

```shell
kubectl logs attendance-service-xxx
```

## Listing & Deleting Deployment

```shell
kubectl get deployment
```

```shell
kubectl delete deploy attendance-service
kubectl delete deploy mysql
```


***HomeWork***
- Similar to above deployment, try creating frontend(UI) component deployment.