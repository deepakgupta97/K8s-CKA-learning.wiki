# K8s | Kubectl Lab

Let's try to run an mysql pod on Kubernetes using Imperative way.

## Installation

Kubectl is a command-line tool for controlling Kubernetes clusters.

### Linux
Download the latest release with the command:
```shell
curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
```

Make the kubectl binary executable.
```shell
chmod +x ./kubectl
```

Move the binary into your PATH.
```shell
sudo mv ./kubectl /usr/local/bin/kubectl
```

### macOS

Download the latest release with the command:
```shell
curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/darwin/amd64/kubectl"
```

Make the kubectl binary executable.
```shell
chmod +x ./kubectl
```

Move the binary into your PATH.
```shell
sudo mv ./kubectl /usr/local/bin/kubectl
```

#### Run Command

Let's create our very first namespace for our Microservice. And to set the context of the namespace created so we don't have to use the `-n` flag again and again.

```shell
kubectl create ns attendance
kubectl config set-context --current --namespace=<your-name>
```

```shell
kubectl run mysql --image=mysql:8.0
```

In this command, we are using the run command to create an mysql pod on Kubernetes.

- `--image` flag is used to provide the name of the image

#### Logs and Get-Command

Let's validate the elasticsearch by reading its stdout logs, but for that, we have to get the name of the container, because Kubernetes appends its own id with the container as well.

To list the containers, we can use this command:-

```shell
kubectl get pods
```

Once we get the name of the pod/container we can read their logs:-

```shell
kubectl logs mysql
```

#### Exec Command

Let's try to go inside the running container of elasticsearch and validate its functionality.

```shell
kubectl exec -it mysql bash
```

Just like docker, we will use `exec` with `it` mode to access the container


#### Delete Command

Let's delete the complete elasticsearch setup

```shell
kubectl delete pod mysql
```

## MySQL Setup

Now let's try to setup MySQL on Kubernetes with kubectl client

```shell
kubectl run mysql --image=mysql:8.0 --env MYSQL_DATABASE=attendance_db --env MYSQL_ROOT_PASSWORD=rootpass --env MYSQL_USER=attenduser --env MYSQL_PASSWORD=attendpass
```

```shell
kubectl get pods
```

Let's try to create the table using this SQL file

```shell
kubectl exec -it mysql bash
```

Let's delete the setup

```shell
kubectl delete pod mysql
```
