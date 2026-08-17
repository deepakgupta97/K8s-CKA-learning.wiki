# K8s | Pod Lab

**Problem Statement:-**

In this lab, we will run MySQL and attendance MS in our k8s cluster using the pod resource of Kubernetes

By the end of this lab you will be able to run your MS using the first resource or kind of k8s i.e Pod.

**What you will not have is auto-recovery of your MS if the pod crashes due to any reason you have to manually create the pod again.**

**Load existing local images into minikube (quickest)**
```shell
# Check what images you have locally on the host
docker images | grep attendance

# Load them directly into minikube's image store
minikube image load k8s-training-attendance-service:latest
minikube image load k8s-training-attendance-ui:latest
minikube image load mysql:8.0

# Verify images are inside minikube
minikube image ls | grep attendance
```

## MySQL Setup

Let's design and create a Pod manifest for MySQL with the name of `mysql-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql
spec:
  containers:
  - name: mysql
    image: mysql:8.0
    imagePullPolicy: Never 
    env:
    - name: MYSQL_DATABASE
      value: attendance_db
    - name: MYSQL_ROOT_PASSWORD
      value: rootpass
    - name: MYSQL_USER
      value: attenduser
    - name: MYSQL_PASSWORD
      value: attendpass  
  restartPolicy: Always
```

Once the manifest is ready let's create a resource from it.

```shell
kubectl apply -f mysql-pod.yaml
```

Verify it by listing pod

```shell
kubectl get pods
```

## Attendance Setup

Let's design and create a Pod manifest for Attendance with the name of `attendance-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: attendance-service
spec:
  containers:
  - name: attendance
    image: k8s-training-attendance-service
    imagePullPolicy: Never 
  restartPolicy: Always
```

Once the manifest is ready let's create a resource from it.

```shell
kubectl apply -f attendance-pod.yaml
```

Verify it by listing pod

```shell
kubectl get pods
```
