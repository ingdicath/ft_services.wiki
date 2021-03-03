# Welcome to the ft_services wiki!

This page is still under construction :construction:

## Advice about how to start with this project

1. Start building the databases MySQL, InfluDX (telegraf)
2. Wordpress, PHPmyadmin, Grafana
3. Nginx, ftps

## Before start

A developer’s first interaction with Kubernetes is usually on a laptop, often with **Minikube**. Using Minikube, a single-node Kubernetes “cluster” can be deployed on locally as a virtual machine. Minikube supports a variety of different operating systems (OSX, Linux, and Windows) and Hypervisors (Virtualbox, VMware Fusion, KVM, xhyve, and Hyper-V).
The following figure provides some details on setup with Minikube on a single host. 

<p align="center"><img src="https://github.com/ingdicath/images_md/blob/main/minikube.png" width="50%" height="50%"></p>

[Image source](https://platform9.com/docs/deploy-kubernetes-the-ultimate-guide/)



## Basic commands

### minikube

```
# Start
minikube start

# Display dashboard
minikube dashboard

# Stop minikube
minikube stop

# Display profile
minikube profile <"profile's name">

# Delete profile
minikube delete -p <"profile's name">

# List all params we can change
minikube config

# Display a list of global command-line options (applies to all commands)
minikube options

# List help options
minikube <"command"> --help

# Display current ip
minikube ip

# List available addons
minikube addons list
```

### kubectl

:warning: Before start using these commands, be sure minikube is running.
```
# Display all (namespaces, pods, etc)
kubectl get all

# List the current namespaces in a cluster
kubectl get namespaces

# List current pods:
kubectl get pods

# List all pods in ps output format with more information (such as node name):
kubectl get pods -o wide

# List the current deployments:
kubectl get deployments

# List the current services:
kubectl get services

# Display events with changes
kubectl get events -w

# Allow changing between namespaces. Without the name, it will list all namespaces available.
kubens <"namespace's name">

# Display IPs
kubectl get pod -o wide
```

#### Create Namespace / POD / Deployment / Service

- From the terminal

```
# Using command line (for namespace)
kubectl create namespace <"namespace's name">

#Using YALM or JSON file
kubectl apply -f <"filename">
```
- From Dashboard on a webpage


#### Delete Namespace / Pod / Deployment / Service

- From the terminal

```
# Using command line (namespace/ pod)
kubectl delete namespace <"namespace's name">

# Using YALM or JSON file and command line
kubectl delete -f <"filename">
```
- From Dashboard on a webpage


#### PODs/ Deployment details

```
# List the current pods in a cluster
kubectl get pods

# List the current deployment
kubectl get deployments

# List the deployment apps
kubectl get deployments.apps

# Display details about a pod/ service
kubectl describe pod <"pod name">
kubectl describe service <"service name">

# Display logs to see activity and if there are errors
kubectl logs -f <"e.g. pod name">
```

#### Access to PODs
```
# Using command line
kubectl exec -it <"pod's name"> -- /bin/bash

# Check which the Operating System is (inside the pod) 
cat /etc/*release

# List the available hosts(inside the pod)
cat /etc/hosts

# Display connection between two pods (inside the pod; before you had to create a service)
ping mariadb-service
#Kubernetes has an intern DNS, for that reason is able to resolve the connection between pods.
```

### To check to see what was running on port
```
netstat -tulpn
```
 
### Run on Windows

Using the docker motor inside the minikube

1. Run in the terminal:
```
minikube docker-env
```
2. To point your shell to minikube's docker-daemon, run:
```
minikube -p minikube docker-env | Invoke-Expression
```
---
## Concepts

Kubernetes is an orchestrator for microservice apps

- **Masters**: there are in charge
- **Nodes**: are minions, they are doing the work
We've got the code, and we containerize it. And, we define it in an object call a deployment, then we write it up and define it in a YAML file. Then we give the file to K8s on the master, and the master looks at the file and deploys the app on the cluster.

### Namespaces
Kubernetes supports multiple virtual clusters backed by the same physical cluster. 
These virtual clusters are called namespaces.

##### When to Use Multiple Namespaces 
Namespaces are intended for use in environments with many users spread across multiple teams, or projects. 
For clusters with a few to tens of users, you should not need to create or think about namespaces at all.

### Pod
- A Pod is a group of one or more containers, with shared storage and network resources, and a specification for how to run the containers.
- Pods are the smallest deployable units of computing that you can create and manage in Kubernetes.
- Pod is the minimum unit of work.
- Kubernetes Pods are created and destroyed to match the state of your cluster. Pods are nonpermanent resources.
- **ReplicaSets** create and destroy **Pods** dynamically
- Kubernetes run containers always inside of pods.
- A container without a pod in Kubernetes is a naked container.

### Deployment
A Deployment provides declarative updates for Pods and ReplicaSets.

### Services
A Service is an abstraction that defines a logical set of Pods and a policy by which to access them (sometimes this pattern is called a micro-service). The set of Pods targeted by a Service is usually determined by a selector.
Es el punto de entrada, siempre es fijo.

----

## Useful links

### Kubernetes
- [Kubernetes overview](https://www.youtube.com/watch?v=7bA0gTroJjw)
- [Kubernetes tutorial (in Spanish) -  Iñigo Serrano](https://www.youtube.com/playlist?list=PLrb1e2Mp6N_uJSNsV-7SqLFaBdImJsI5x)
- [Kubernetes explained in 15 min](https://www.youtube.com/watch?v=VnvRFRk_51k&amp%3Bindex=1)
- [Kubernetes Tutorial for Beginners [FULL COURSE in 4 Hours]](https://www.youtube.com/watch?v=X48VuDVv0do)
- [yaml files examples](https://kubernetes.io/docs/concepts/services-networking/connect-applications-service/)
- [Kubernetes Overview](https://codeanit.com/blog/kubernetes-overview)

### MetalLB
- [MetalLB installation](https://metallb.universe.tf/installation/)
- [MetalLB installation no cloud](https://medium.com/faun/metallb-configuration-in-minikube-to-enable-kubernetes-service-of-type-loadbalancer-9559739787df)
- [MetalLB IP Address Sharing](https://metallb.universe.tf/usage/)
- [MetalLB yaml](https://metallb.universe.tf/configuration/)

### Alpine
- [Alpine packages](https://pkgs.alpinelinux.org/packages)
- [How To Install Nginx web server on Alpine Linux](https://www.cyberciti.biz/faq/how-to-install-nginx-web-server-on-alpine-linux/)

### telegraf
- [Download telegraf for Alpine](https://github.com/influxdata/telegraf/releases)
- [Configuration github](https://github.com/influxdata/telegraf/blob/master/docs/CONFIGURATION.md)
- [Downloads influxdb, telegraf](https://portal.influxdata.com/downloads/)
- [Configuring Telegraf](https://docs.influxdata.com/telegraf/v1.15/administration/configuration/)
- [Set Up Telegraf, InfluxDB, & Grafana on Kubernetes](https://blog.gojekengineering.com/diy-set-up-telegraf-influxdb-grafana-on-kubernetes-d55e32f8ce48)

:neckbeard::neckbeard::neckbeard::neckbeard:

### VSFTPD (Very Secure File Transfer Protocol Daemon)
- [vsftpd.conf(5) - Linux man page](https://linux.die.net/man/5/vsftpd.conf)
- [vsftpd.conf parameters](http://vsftpd.beasts.org/vsftpd_conf.html)
- [vsftpd](https://security.appspot.com/vsftpd.html)
- [Build a FTP Server on GCP VM with vsftpd](https://medium.com/learn-or-die/build-a-ftp-server-on-gcp-vm-with-vsftpd-e140f81da575)
- [How To Set Up vsftpd](https://www.digitalocean.com/community/tutorials/how-to-set-up-vsftpd-for-a-user-s-directory-on-ubuntu-16-04)
- [vsftpd.conf reference](https://github.com/epoweripione/docker-vsftpd-alpine/blob/master/vsftpd.conf)
- [FTP over SSL Clients (FTPS)](https://studentclearinghouse.info/ftphelp/knowledge-base/configuring-your-firewall-settings/#ssl)

### Grafana
- [Configuration](https://grafana.com/docs/grafana/latest/administration/configuration/)
- [Dashboards](https://grafana.com/docs/grafana/latest/administration/provisioning/#dashboards)
- [Using InfluxDB in Grafana](https://grafana.com/docs/grafana/latest/datasources/influxdb/)
- [Download grafana](https://grafana.com/grafana/download?platform=linux)
- https://github.com/grafana/grafana/blob/master/packaging/docker/Dockerfile
- https://github.com/grafana/grafana/blob/master/Dockerfile

### Others
- [Set up localhost windows](https://stackoverflow.com/questions/42866013/docker-toolbox-localhost-not-working/45822356#45822356)
- [Install brew without sudo](https://stackoverflow.com/questions/35775102/how-to-install-homebrew-packages-locally)
- :neckbeard:[Setup profile](https://superuser.com/questions/187639/zsh-not-hitting-profile)
- [Adding username in Linux](https://linux.die.net/man/8/adduser)
- [Advantages of --no cache](https://stackoverflow.com/questions/49118579/alpine-dockerfile-advantages-of-no-cache-vs-rm-var-cache-apk/49119046)
- [Explanation about certificates](https://www.shellhacks.com/create-csr-openssl-without-prompt-non-interactive/)
- :neckbeard:[Understanding how uid and gid work in Docker containers](https://medium.com/@mccode/understanding-how-uid-and-gid-work-in-docker-containers-c37a01d01cf)
- Windows local ip 192.168.99.100

### Mysql
- [Expose port](https://kinsta.com/knowledgebase/mysql-port/)
- [MySQL Port Reference Tables](https://dev.mysql.com/doc/mysql-port-reference/en/mysql-ports-reference-tables.html)

### Wordpress
- [Editing wp-config-php](https://wordpress.org/support/article/editing-wp-config-php/)

### PHP
- [phpMyAdmin blowfish secret generator](https://phpsolved.com/phpmyadmin-blowfish-secret-generator/?g=[insert_php]echo%20$code;[/insert_php])

### Nginx
- [How To Configure Nginx to Use Custom Error Pages](https://www.digitalocean.com/community/tutorials/how-to-configure-nginx-to-use-custom-error-pages-on-ubuntu-14-04)

### Configmap and secrets
- [How to create a Secret with base64 encode values](https://dev4devs.com/2019/10/22/kubernetes-how-to-create-a-secret-with-base64-encode-values-is-it-safe-to-store-confidential-information/)
-----

### Reverse Proxy
- [Qué es un 'Reverse Proxy'](https://www.blai.blog/2018/07/que-es-un-reverse-proxy.html)

