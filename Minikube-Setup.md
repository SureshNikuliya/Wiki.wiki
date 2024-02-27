## 1. Minikube installation
Document you can refer : https://minikube.sigs.k8s.io/docs/start/
```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

## 2. Configuring minikube drivers
```
apt-get update
follow doc : https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

minikube config set driver docker
```

## 3. Start cluster
```
minikube start --kubernetes-version=v1.25 --force
```

## 4. Enable ingress addon
```
minikube addons enable ingress
``` 

## 5. Install additional components
```
wget https://github.com/openshift/okd/releases/download/4.10.0-0.okd-2022-07-09-073606/openshift-client-linux-4.10.0-0.okd-2022-07-09-073606.tar.gz
tar -xvf openshift-client-linux-4.10.0-0.okd-2022-07-09-073606.tar.gz
mv oc kubectl /usr/local/bin/
```