# Kubernetes Cluster Deployment and Observability Platform

## Project Overview

This project documents my experience deploying and operating a highly available Kubernetes cluster using Ansible and Kubespray.

Rather than relying on a managed Kubernetes service, I built the cluster from scratch on virtual machines and configured the supporting infrastructure required for production-like operation, including high availability control planes, networking, ingress, monitoring, and resource management.

The project focuses not only on deployment but also on observability and operational troubleshooting.

---

## What I Built

### High Availability Kubernetes Cluster

I provisioned a Kubernetes cluster consisting of:

* 3 Control Plane nodes
* 2 Worker nodes

The cluster was deployed using Kubespray and Ansible, providing an automated and reproducible installation process.

To support a highly available control plane, I configured:

* HAProxy
* Keepalived
* Virtual IPs

This setup allows Kubernetes API traffic to remain available even if an individual control plane node becomes unavailable.

---

### Networking

For cluster networking, I deployed Calico as the Container Network Interface (CNI).

Key areas explored include:

* Pod-to-Pod communication
* Service networking
* Cluster routing
* Network policy concepts

I also investigated and modified networking-related manifests to better understand how Kubernetes networking components interact.

---

### Ingress and Traffic Routing

I deployed Traefik as the cluster ingress controller.

The ingress layer provides:

* HTTP routing
* Load balancing
* External service exposure

I configured ingress rules and verified service accessibility across multiple workloads.

---

### Monitoring and Observability

One major focus of this project was building a monitoring stack for cluster observability.

Components include:

* Prometheus
* Grafana
* Alertmanager
* ServiceMonitor resources

Metrics were collected from:

* Kubernetes workloads
* Cluster nodes
* Traefik ingress controller
* kube-state-metrics

I configured Prometheus target discovery and validated metrics collection throughout the cluster.

---

### Workload Management

To understand Kubernetes resource management and authorization mechanisms, I deployed several example applications and experimented with:

* Deployments
* Services
* RBAC
* ResourceQuota
* CPU and memory constraints

These workloads were used both for functionality testing and monitoring validation.

---

## Operational Challenges

A significant part of this project involved diagnosing and resolving real operational issues.

Examples include:

* Prometheus target discovery failures
* ServiceMonitor configuration problems
* kube-state-metrics integration issues
* Traefik metrics exposure troubleshooting
* Kubernetes service reachability debugging
* High availability control plane configuration validation

Through these investigations, I gained hands-on experience with Kubernetes troubleshooting and cluster operations.

---

## Skills Demonstrated

* Kubernetes Administration
* Cluster Deployment and Operations
* Ansible Automation
* Kubespray
* Prometheus Monitoring
* Grafana Visualization
* Alertmanager
* Traefik Ingress
* Calico Networking
* RBAC
* High Availability Infrastructure
* Linux System Administration
* Troubleshooting and Observability



---

## Note

All sensitive information, including credentials, private keys, certificates, and kubeconfig files, has been removed from this repository.
