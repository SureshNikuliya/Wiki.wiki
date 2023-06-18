## 1. Install helm
```
wget  https://get.helm.sh/helm-v3.12.1-linux-amd64.tar.gz
tar -zxvf helm-v3.12.1-linux-amd64.tar.gz
mv linux-amd64/helm /usr/local/bin/helm
```

## 2. Clone helm project
```
git clone git@github.com:SureshNikuliya/customer-api-chart.git
```

## 3. Update hosts file access your application using ingress name.
```
minikube ip
vi /etc/hosts (add below content to this file)
192.168.67.2 customer-api.poc.com
```

## 4. Install chart
```
cd customer-api-chart/
oc create namespace customer-api-helm
helm install customer-api-chart ./ -n customer-api-helm
curl customer-api.poc.com
```

## 5. Dry run to test chart changes.
```
helm --dry-run --debug upgrade customer-api-chart ./ -n customer-api-helm
```
