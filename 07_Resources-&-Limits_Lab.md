**In this lab we will learn about the following topics:**

* Resource and limits

* namespaces

* Quota

### Create a namespace, or use your existing namespace

Create a namespace 'attendance' by running the following command:
```bash
kubectl create namespace attendance
```
Check if the namespace is created:
```bash
kubectl get ns
```

### Create resource quota for the namespace

Save the following manifest file with the name quota.yaml

```
apiVersion: v1
kind: ResourceQuota
metadata:
  name: mem-cpu-attendance
  namespace: attendance
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
```
Run command:
```bash
kubectl apply -f quota.yaml
```

Now run the following command to check the resource usage of the namespace:
```bash
kubectl describe quota -n attendance
``` 

### Create a deployment of mysql with resource and limits specified:
```
---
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
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```
Store the above file as mysql-deployment.yaml

Run the command to create a deployment:
```bash
kubectl apply -f mysql-deployment.yaml
```

### Create a deployment of attendance with resource and limits specified:

```
---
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
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

Save the above file as attendance-deployment.yaml

Run the command to create a deployment:
```bash
kubectl apply -f attendance-deployment.yaml
```

### After creating the deployments, again check the resource usage of the attendance namespace

Resource usage can be checked by command:
```bash
kubectl describe quota -n attendance
```