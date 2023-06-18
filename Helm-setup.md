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
```
### Access apis using CURL commands
```
[home]
curl customer-api.poc.com

[Initialize Database]
kubectl exec -i mysql-set-0 -- <user>-u root -p<pwd> < db.sql

[Users List]
curl customer-api.poc.com/api/users

[Create User]
curl -H "Content-Type: application/json" -X POST -d '{ "user" : { "name":"User-1","surname":"Test-1", "address":"GOA-1", "dob":"01/0/1000"}}' customer-api.poc.com/api/user

[Update user]
curl -H "Content-Type: application/json" -X PUT -d '{ "user" : { "name":"User-2","surname":"Test-2", "address":"GOA-2-Update", "dob":"01/0/1000"}}' customer-api.poc.com/api/user/2

[Delete User]
curl -X DELETE customer-api.poc.com/api/user/1

[Upload file]
curl -X POST -H "Content-Type: multipart/form-data" -F 'file=@"./Untitled.txt"' http://customer-api.poc.com/api/upload_file
```

## 5. Dry run to test chart changes.
```
helm --dry-run --debug upgrade customer-api-chart ./ -n customer-api-helm
```
