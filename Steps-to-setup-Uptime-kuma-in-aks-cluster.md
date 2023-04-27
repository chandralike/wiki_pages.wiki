* Uptime Kuma is an open source platform that makes it easy to deploy, configure, and manage highly available and scalable applications across multiple cloud providers.
* It is highly secure and provides a secure way to configure and deploy applications.
* Kuma supports advanced routing, service discovery, and load-balancing capabilities.
* It is highly customizable and extensible, making it easy to tailor the platform to your specific needs.
* It supports an array of cloud providers, so you can deploy your applications to whichever provider best meets your requirements.

# Prerequisites
* Create a cluster in aks in Azure portal
* Kubectl CLI connected and having access to run commands

## Installing Uptime kuma in Aks cluster
* Connect to aks using visual studio 
* Create the below yaml files and run it.
* First create namespace  yaml file
```
kind: Namespace
apiVersion: v1
metadata:
  name: kuma
```
* Then create deployment yaml file 
```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: uptime-kuma
  namespace: kuma
spec:
  replicas: 1
  serviceName: uptime-kuma-service
  selector:
    matchLabels:
      app: uptime-kuma
  template:
    metadata:
      labels:
        app: uptime-kuma
    spec:
      containers:
        - name: uptime-kuma
          image: louislam/uptime-kuma:latest
          env:
            - name: UPTIME_KUMA_PORT
              value: "3001"
            - name: PORT
              value: "3001"
          ports:
            - name: uptime-kuma
              containerPort: 3001
              protocol: TCP
          volumeMounts:
            - name: kuma-data
              mountPath: /app/data

  volumeClaimTemplates:
    - metadata:
        name: kuma-data
      spec:
        accessModes: ["ReadWriteOnce"]
        volumeMode: Filesystem
        resources:
          requests:
            storage: 1Gi
```
* Create yaml file  for service
```
apiVersion: v1
kind: Service
metadata:
  name: uptime-kuma-service
  namespace: kuma
spec:
  selector:
    app: uptime-kuma
  ports:
    - protocol: TCP
      name: uptime-kuma
      port: 3001
      targetPort: 3001
```

* Then run the following commands one by one 

```
Kubectl create -f ns.yaml
```
```
Kubectl create -f deployment.yaml
```
```
Kubectl create -f service.yaml
```
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.1/deploy/static/provider/cloud/deploy.yaml
```
```
kubectl apply -f https://github.com/jetstack/cert-manager/releases/download/v1.7.0/cert-manager.yaml
```
```
kubectl get pods -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --watch
```
```
kubectl get svc --namespace=ingress-nginx
```

* Then create required dns records with load balancer ip address
* Create a ClusterIssuer yaml file and give email address in it.
```
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt
  namespace: cert-manager
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: chandra.kiran@enercent.co
    privateKeySecretRef:
      name: letsencrypt
    solvers:
    - http01:
        ingress:
          class: nginx
```
* create yaml file for ingress and add dns name in ingress file
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kuma
  namespace: kuma
  annotations:
    kubernetes.io/ingress.class: "nginx"    
    nginx.ingress.kubernetes.io/backend-protocol: "HTTP"
    cert-manager.io/cluster-issuer: "letsencrypt"
spec:
  tls:
  - hosts:
    - test.gettruepower.net
    secretName: letsencrypt
  rules:
  - host: test.gettruepower.net
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: uptime-kuma-service
            port:
              number: 3001
```
* Run following command one by one 
```
Kubectl create -f cluster-issuer.yaml
```
```
Kubectl create -f ingress.yaml
```
```
Kubectl get ingress
```
* Enter Domain url in browser the connection is secured.
* Then add required monitor in url
* Create a status page using monitors and set alerts to email or slack

## Ref Links.
* https://thedatabaseme.de/2022/02/12/how-to-deploy-uptime-kuma-on-kubernetes/

