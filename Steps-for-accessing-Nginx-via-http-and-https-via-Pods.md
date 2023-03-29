## By using Kubernetes Cluster 

## Prerequisites
* Create a cluster in aks in Azure portal
* Install Visual Studio in PC and connect to Aks cluster.

## Installing Nginx Ingress Controller
* Create all yaml file in one name space Yaml file with help below link
* https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/cloud/deploy.yaml
* kubectl create -f Exposing Nginx Ingress Controller using Load Balancer the file is there in yaml file Validate the Nginx  Ingress Controller
* kubectl get pods
* kubectl get services

## Access pod using https