# Overview
* Falco is a cloud native runtime security tool for Linux operating systems. It is designed to detect and alert on abnormal behavior and potential security threats in real-time.
* At its core, Falco is a kernel event monitoring and detection agent that captures events, such as syscalls, based on custom rules.
* Falco can enhance these events by integrating metadata from the container runtime and Kubernetes. 

# What can Falco detect?
 Falco can detect and alert on any behavior that involves making Linux system calls. Falco alerts can be triggered by the use of specific system calls, their arguments, and by properties of the calling process. For example, Falco can easily detect incidents including but not limited to:

* A shell is running inside a container or pod in Kubernetes.
* A container is running in privileged mode, or is mounting a sensitive path, such as /proc, from the host.
* A server process is spawning a child process of an unexpected type.
* Unexpected read of a sensitive file, such as /etc/shadow.
* A non-device file is written to /dev.
* A standard system binary, such as ls, is making an outbound network connection.
* A privileged pod is started in a Kubernetes cluster.

# Installing Falco

# Prerequisites
* Create a cluster in aks in Azure portal
* Kubectl CLI connected and having access to run commands
* helm should be installed in local
* Add slack channel and integrate web hook, by installing the add webhook and generate the url copy that url and add to the upgrade file 

# Installing Falco in Aks cluster
* Connect to cluster using visual studio 
* Adding Falco helm Repo
```
 helm repo add falcosecurity https://falcosecurity.github.io/charts
```
* this command will ad the remote repo in to our local repository
* Now you can install Falco using Helm by running the following command
```
helm install falco --set tty=true falcosecurity/falco --namespace falco --create-namespace
```
```
kubectl get pods -n falco -o wide
```
```
helm repo update
```
# UpGrade charts.yaml file, adding web hook slack url before running below command 
```
helm upgrade -i falco falcosecurity/falco \
  --set falcosidekick.enabled=true \
  --set falcosidekick.webui.enabled=true \
  --set auditLog.enabled=true \
  --set falco.jsonOutput=true \
  --set falco.fileOutput.enabled=true \
  --set falcosidekick.config.slack.webhookurl="slack-web-hook-url"
```
* check the services installed or not 
```
kubectl get all -n falco
```
* To gets logs of falco
```
kubectl logs <pod_name> -n falco
```
* To verify the alerts from falco do any sample deployment in privileged mode, check alerts in slack channel.
* Now we can detect above mentioned alerts [ What can Falco detect? ]

## Ref Links.
* https://github.com/falcosecurity/falco
* https://www.youtube.com/watch?v=obhUD10CQ1E
* https://itnext.io/getting-started-with-falco-48e8631b6f86








