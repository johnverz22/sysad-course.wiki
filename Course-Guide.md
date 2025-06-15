**Course Title:**
**Modern System Administration and Maintenance**

**Course Description:**
This hands-on course trains you to manage modern IT infrastructure using both on-premise and cloud-based systems. You’ll learn to configure servers, automate tasks, secure environments, and deploy scalable services.

You’ll start by building and managing virtual machines locally, then shift to cloud operations using Microsoft Azure. By Week 4, you’ll containerize services with Docker. In Week 6, you’ll deploy and manage applications using Kubernetes.

This course emphasizes real-world, transferable skills across platforms.

**What You’ll Learn:**

* Server setup and configuration (Linux and Windows)
* Networking, user management, and system security
* Cloud infrastructure deployment on Azure
* Backup, monitoring, and automation using Ansible
* Running containerized apps with Docker
* Orchestrating services with Kubernetes

---

## **Week 1: Core Concepts + On-Premise Setup**

### Objectives

* Understand system administration responsibilities
* Set up and manage local VMs

### Topics

* What sysadmins do today (on-prem, cloud, hybrid)
* Virtualization tools: VirtualBox, VMware
* Linux (Ubuntu Server) and Windows Server installation
* Networking basics: NAT, Bridged, Host-only

### Activities

* Install and configure Ubuntu and Windows Server in VirtualBox
* Set static IPs, enable SSH/RDP
* Run basic diagnostics: `ip a`, `ping`, `tracert`, `netstat`

### References

* **Book**: *UNIX and Linux System Administration Handbook* (Nemeth et al.)
* **Docs**: [VirtualBox Networking](https://www.virtualbox.org/manual/ch06.html)
* **Video**: “Set up Linux VM in VirtualBox” – NetworkChuck on YouTube

---

## **Week 2: User Management, File Systems, and Security**

### Objectives

* Manage local users, permissions, and services

### Topics

* Users/groups, file permissions (`chmod`, `icacls`)
* Services and daemons (`systemctl`, Windows Services)
* Scheduled tasks: cron, Task Scheduler
* Logs and monitoring (`journalctl`, Event Viewer)

### Activities

* Create users with limited access
* Set file/folder permissions and audit logs
* Schedule a system cleanup script

### References

* **Book**: *How Linux Works* by Brian Ward
* **Docs**: [Microsoft Learn: Windows Admin Center](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/overview)
* **Video**: “Linux Permissions in 100 Seconds” – Fireship

---

## **Week 3: Networking and Transition to Azure**

### Objectives

* Configure network settings
* Begin working in Azure

### Topics

* IP/DNS/DHCP/Subnets overview
* Firewalls: UFW, Windows Defender Firewall
* Azure basics: Resource Groups, Virtual Networks, NSGs
* Deploy VMs in Azure via portal and CLI

### Activities

* Assign static IPs on local VMs
* Create Azure free account and deploy a Linux VM
* Configure NSGs to allow/deny SSH, RDP, HTTP

### References

* **Docs**: [Azure Network Security Groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
* **Video**: “Azure Virtual Machine Hands-On” – FreeCodeCamp

---

## **Week 4: Storage, Backups, and Docker**

### Objectives

* Manage storage and begin containerization with Docker

### Topics

* Mounting disks, RAID, filesystems (ext4, NTFS)
* Backups: rsync, robocopy, Azure Backup
* Docker architecture: images, containers, volumes
* Docker vs VM

### Activities

* Add and mount a disk on both local and Azure VMs
* Schedule a local backup with `cron` and upload to Azure Blob
* Install Docker and run an nginx container
* Map ports and mount volumes in Docker

### References

* **Book**: *Docker Deep Dive* by Nigel Poulton (2023 Edition)
* **Docs**: [Azure Backup](https://learn.microsoft.com/en-us/azure/backup/)
* **Docs**: [Docker Getting Started Guide](https://docs.docker.com/get-started/)
* **Video**: “Docker in 100 Seconds” – Fireship

---

## **Week 5: Automation and Monitoring**

### Objectives

* Automate system tasks and monitor system health

### Topics

* Scripting: Bash, PowerShell basics
* Ansible for automation
* Azure Update Manager and Automation Accounts
* Monitoring: Grafana, Prometheus (local), Azure Monitor

### Activities

* Write a script to install packages and configure a web server
* Use Ansible to patch local systems
* Configure Azure VM monitoring and alert rules
* Set up a local Grafana dashboard for logs/metrics

### References

* **Book**: *Ansible for DevOps* by Jeff Geerling
* **Docs**: [Azure Monitor Overview](https://learn.microsoft.com/en-us/azure/azure-monitor/overview)
* **Video**: “Prometheus + Grafana Setup” – TechWorld with Nana

---

## **Week 6: Kubernetes and Final Project**

### Objectives

* Deploy, scale, and manage containerized workloads with Kubernetes

### Topics

* Kubernetes core components: Pods, Services, Deployments
* Local cluster: Minikube or k3s
* Azure Kubernetes Service (AKS) overview
* Rolling updates, self-healing, resource limits

### Activities

* Set up Minikube on local system
* Deploy a simple app (frontend + backend + DB)
* Explore `kubectl logs`, `scale`, `get events`
* Optional: Deploy app to AKS via Azure CLI or portal

### References

* **Book**: *The Kubernetes Book* by Nigel Poulton (2023 Edition)
* **Docs**: [Kubernetes Official Docs](https://kubernetes.io/docs/home/)
* **Docs**: [AKS Quickstart](https://learn.microsoft.com/en-us/azure/aks/kubernetes-walkthrough)
* **Video**: “Kubernetes in 100 Seconds” – Fireship

---

## **Final Project **

### Option A: On-Premise

* Deploy a LAMP stack + Grafana + backup service on local VMs
* Use Docker + Docker Compose
* Automate setup with Ansible
* Simulate and respond to a system failure

### Option B: Azure

* Mirror the stack using Azure VMs or AKS
* Configure NSGs, backups, monitoring, scaling
* Compare performance, cost, and manageability
