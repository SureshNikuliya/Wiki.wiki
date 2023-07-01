## 1. Minikube installation
Document you can refer : https://minikube.sigs.k8s.io/docs/start/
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

## 5. Install additional components
```
wget https://github.com/openshift/okd/releases/download/4.5.0-0.okd-2020-07-14-153706-ga/openshift-client-linux-4.5.0-0.okd-2020-07-14-153706-ga.tar.gz
tar -xvf openshift-client-linux-4.5.0-0.okd-2020-07-14-153706-ga.tar.gz
mv oc kubectl /usr/local/bin/
```