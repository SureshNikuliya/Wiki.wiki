# Minikube Setup

- Document you can refer : https://minikube.sigs.k8s.io/docs/start/

## 1. Minikube installation
```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

## 2. Configuring minikube drivers
```
apt-get update
apt install docker.io -y
minikube config set driver docker
```

## 3. Start cluster
```
minikube start --kubernetes-version=v1.23.8 --force
```

## 4. Enable ingress addon
```
minikube addons enable ingress
``` 