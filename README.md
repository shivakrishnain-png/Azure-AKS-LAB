# Azure AKS Enterprise Operations Lab

## Overview

This repository contains my hands-on Azure Kubernetes Service (AKS) lab focused on real-world enterprise operational concepts rather than basic container deployment demos.

The lab was designed to bridge traditional infrastructure/storage operations with cloud-native Kubernetes platform engineering.

The implementation covers:

* AKS deployment
* Kubernetes runtime operations
* Pod lifecycle management
* Self-healing validation
* Rolling updates
* Azure-native monitoring
* Persistent storage orchestration
* Azure Disk CSI
* Azure Files CSI
* Enterprise storage behavior mapping (SAN vs NAS concepts)

---

# Lab Environment

| Component           | Value                            |
| ------------------- | -------------------------------- |
| Cloud Platform      | Microsoft Azure                  |
| Kubernetes Platform | Azure Kubernetes Service (AKS)   |
| Region              | West Europe                      |
| Resource Group      | rg-aks-lab-we                    |
| AKS Cluster         | aks-prod-lab-shiva               |
| Network Model       | Azure CNI Overlay                |
| Node Size           | Standard_D2ls_v5                 |
| Monitoring          | Azure Monitor Container Insights |

---

# Architecture Highlights

## AKS Platform Components

* AKS Managed Cluster
* Azure CNI Overlay Networking
* Azure LoadBalancer Integration
* Managed Identity
* OIDC & Workload Identity
* Azure Monitor Integration

## Kubernetes Runtime Components

* Deployments
* ReplicaSets
* Pods
* Services
* Rolling Restart Validation
* Self-Healing Validation

## Storage Components

### Azure Disk CSI

* PersistentVolumeClaims (PVC)
* PersistentVolumes (PV)
* Dynamic Provisioning
* Stateful Persistence Validation

### Azure Files CSI

* Shared RWX Storage
* Multi-pod Shared Mount Validation
* NAS-style Shared Storage Behavior

---

# Key Validations Performed

## 1. Kubernetes Self-Healing

Validated automatic pod recreation after manual pod deletion using ReplicaSets.

## 2. Rolling Restart Validation

Validated Kubernetes rolling deployment behavior and ReplicaSet transitions.

## 3. Azure Disk CSI Persistence

Validated persistent storage surviving pod deletion and recreation.

## 4. Azure Files CSI Shared Storage

Validated ReadWriteMany (RWX) shared storage access across multiple pods simultaneously.

---

# Enterprise Storage Mapping

| Kubernetes Storage | Enterprise Equivalent |
| ------------------ | --------------------- |
| Azure Disk CSI     | SAN / Block Storage   |
| Azure Files CSI    | NAS / Shared Storage  |

---

# Repository Contents

| File                     | Description                         |
| ------------------------ | ----------------------------------- |
| architecture-diagram.png | AKS enterprise architecture diagram |
| AKS_Enterprise_SOP.pdf   | Complete operational SOP            |
| pvc.yaml                 | Azure Disk CSI PVC                  |
| pvc-pod.yaml             | Stateful pod configuration          |
| azurefile-pvc.yaml       | Azure Files RWX PVC                 |
| azurefile-pod1.yaml      | Shared storage pod 1                |
| azurefile-pod2.yaml      | Shared storage pod 2                |

---

# Skills & Concepts Covered

* Azure Kubernetes Service (AKS)
* Kubernetes Operations
* Container Runtime Operations
* Azure CNI Overlay Networking
* Kubernetes Services & LoadBalancers
* ReplicaSets
* Rolling Updates
* Self-Healing
* Persistent Volumes
* Persistent Volume Claims
* CSI Drivers
* Azure Disk CSI
* Azure Files CSI
* RWX vs RWO
* Stateful Workloads
* Shared Storage Orchestration
* Azure Monitor

---

# Next Planned Enhancements

* NGINX Ingress Controller
* TLS Termination
* Horizontal Pod Autoscaler (HPA)
* Prometheus & Grafana
* Key Vault CSI Driver
* Multi-node Scheduling
* Taints & Tolerations
* Pod Affinity / Anti-affinity
* Private AKS Cluster

---

# Learning Outcome

This lab helped strengthen understanding of how Kubernetes abstracts:

* compute lifecycle
* storage lifecycle
* networking
* workload orchestration

while integrating with Azure-native cloud services and enterprise storage concepts.

---
