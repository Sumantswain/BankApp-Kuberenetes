# 🚀 Multi-Tier Bank Application Deployment on Kubernetes (Kubeadm)

<img width="1279" height="761" alt="Screenshot 2026-06-27 163442" src="https://github.com/user-attachments/assets/903fccc5-014d-4285-9f2d-c182fcf8318d" />

<img width="1279" height="762" alt="Screenshot 2026-06-27 163547" src="https://github.com/user-attachments/assets/3d2f6bde-4d73-403f-82e9-891b3dd69f6f" />

<img width="1274" height="759" alt="image" src="https://github.com/user-attachments/assets/a5872577-a12b-4046-9fe4-f93efb4d928e" />



## 📌 Project Overview

This project demonstrates the deployment of a production-style **Multi-Tier Bank Application** on a self-managed Kubernetes cluster created using **Kubeadm** on AWS EC2 instances.

The cluster consists of one Control Plane (Master Node) and one Worker Node. The application contains a frontend application and a MySQL database deployed using Kubernetes Deployments and Services.

During deployment, several real-world issues such as **CrashLoopBackOff** and **Kubernetes DNS (CoreDNS)** resolution failures were identified and resolved.

---

# Architecture

```
AWS EC2
│
├── Master Node (Control Plane)
│      ├── kube-apiserver
│      ├── scheduler
│      ├── controller-manager
│      ├── etcd
│      └── CoreDNS
│
└── Worker Node
       ├── Frontend Pod
       └── MySQL Pod
```

---

# Technologies Used

* Kubernetes (Kubeadm)
* Ubuntu Server
* AWS EC2
* Containerd
* Calico CNI
* CoreDNS
* YAML Manifests
* kubectl
* Linux

---

# Infrastructure

* 1 Kubernetes Control Plane
* 1 Kubernetes Worker Node
* Container Runtime: Containerd
* Networking: Calico
* DNS: CoreDNS
* Namespace Isolation
* Kubernetes Services
* Deployments

---

# Cluster Setup

The Kubernetes cluster was created using **Kubeadm**.

### Setup Process

* Updated Ubuntu packages
* Disabled Swap
* Configured Kernel Modules
* Installed Containerd
* Installed Kubernetes Components
* Initialized Control Plane
* Installed Calico Network Plugin
* Joined Worker Node to Cluster
* Verified Cluster Health

---

# Application Deployment

A dedicated namespace was created for application deployment.

The project consists of:

* Frontend Application
* MySQL Database
* Kubernetes Deployments
* Kubernetes Services

The application was deployed using Kubernetes manifest files.

---

# Challenges Faced

## 1. CrashLoopBackOff

### Problem

Application pods continuously restarted and entered the CrashLoopBackOff state.

### Troubleshooting

* Checked pod logs
* Described pod events
* Verified container configuration
* Validated Kubernetes manifests
* Verified environment variables
* Checked Service configuration

### Resolution

After correcting the deployment configuration, the application started successfully.

---

## 2. Kubernetes DNS Resolution Failure

### Problem

The frontend application was unable to communicate with the MySQL service using the Kubernetes Service name.

Example:

```
mysql-service
```

DNS resolution inside the cluster failed, preventing database connectivity.

### Investigation

* Verified Service configuration
* Tested DNS resolution inside Pods
* Used `nslookup` for debugging
* Verified CoreDNS Pods
* Checked CoreDNS configuration

### Root Cause

CoreDNS was forwarding DNS requests using `/etc/resolv.conf`, which caused internal service name resolution failures in the cluster environment.

### Solution

Updated the CoreDNS ConfigMap to use reliable external DNS forwarders:

* Google DNS (8.8.8.8)
* Cloudflare DNS (1.1.1.1)

Restarted the CoreDNS deployment after applying the configuration.

### Result

* Service discovery started working correctly.
* Frontend successfully connected to the MySQL database.
* Application became fully operational.

---

# Kubernetes Resources Used

* Namespace
* Deployment
* Service
* Pods
* ConfigMap
* CoreDNS
* Calico Networking

---

# Useful Kubernetes Commands

```
kubectl get nodes
kubectl get pods -A
kubectl get svc
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl rollout restart deployment coredns -n kube-system
kubectl get events
```

---

# Learning Outcomes

Through this project I gained practical experience with:

* Kubernetes Cluster Installation using Kubeadm
* Multi-Node Kubernetes Architecture
* Container Runtime Configuration
* Calico Networking
* Kubernetes Deployments
* Kubernetes Services
* Kubernetes DNS
* CoreDNS Troubleshooting
* Pod Debugging
* CrashLoopBackOff Troubleshooting
* Linux Administration
* Application Deployment on AWS EC2

---

# Project References

* Boardgame Application
* Multi-Tier Bank Application

---

# Future Improvements

* Ingress Controller
* Persistent Volumes
* Horizontal Pod Autoscaler
* Monitoring using Prometheus & Grafana
* CI/CD using Jenkins or GitHub Actions
* Helm Charts
* SSL/TLS with Ingress
* External Load Balancer

---

# Author

**Sumant Swain**

Cloud | DevOps | AWS | Kubernetes
