## By using Kubernetes Cluster 

## Prerequisites
* Create a cluster in aks in Azure portal
* Install Visual Studio in PC and connect to Aks cluster.

## Installing Nginx Ingress Controller
* Create all yaml files in one name space Yaml file with help below link

* https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/cloud/deploy.yaml

* To create the Nginx Ingress Controller kubectl create -f <file name>
* Exposing Nginx Ingress Controller using Load Balancer the file is there in yaml file
* Validate the Nginx Ingress Controller

```
kubectl get pods
```

```
kubectl get services
```

## Access pod using https

* In Azure aks, go to Networking>enable http application routing and save

* Installing cert-manager

* To create cert-manager 

```
kubectl create -f <file name>
```

* Check pods are created 

```
kubectl get pods
```

* Create Cluster Issuer

yaml file 
```
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt
  namespace: cert-manager
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: <your email>
    privateKeySecretRef:
      name: letsencrypt
    solvers:
    - http01:
        ingress:
          class: nginx
```

* In Yaml file provide your Email id

* To create Cluster Issuer 
```
kubectl create -f <file name>
```

* Create a Domain name service Record set.

Create an Ingress kind, 
yaml file 
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minimal-ingress
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt"
spec:
  tls:
    - hosts:
      - <your domain URL>
      secretName: letsencrypt
  rules:
    - host: <your domain URL>
      http:
        paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: app
              port:
                number: 80
```

*  In yaml file provide your Domain url

* To create Ingress Kind 

```
kubectl create -f <file name>
```

* Create a sample application pod,
* Application Deployment file

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-deployment
  labels:
    app: app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app
  template:
    metadata:
      labels:
        app: app
    spec:
      containers:
      - name: app
        image: nginx:latest
        ports:
        - containerPort: 80
```

* Create sample application deployment 
```
kubectl create -f <file name>
```

* Create a service for sample application

```
apiVersion: v1
kind: Service
metadata:
  name: app
spec:
  selector:
    app: app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

* create Application service kind 
```
kubectl create -f <file name>
```

* Get Ingress kind IP ad

```
kubectl get Ingress
```

* Create a Record set in Domain Name Service, and provide the Ingress kind IP address and save

* Enter Domain url in browser the connection is secured.

* Reference Links.

* https://phoenixnap.com/kb/how-to-install-nginx-on-ubuntu-20-04

* https://platform9.com/learn/v1.0/tutorials/nginix-controller-via-yaml

* https://cloud.yandex.com/en/docs/managed-kubernetes/tutorials/ingress-cert-manager#install-certs-manager

Reference Yaml files.

* https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/cloud/deploy.yaml

* https://github.com/jetstack/cert-manager/releases/download/v1.9.1/cert-manager.yaml


