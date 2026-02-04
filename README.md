### `README.md`

# Kubernetes Multi-Tier Application (Infrastructure + Orchestration)

This repository demonstrates how to deploy and operate a multi-tier application using **Kubernetes**, with a clean separation between:

- Infrastructure provisioning (Terraform)
- Application orchestration (Kubernetes)
- Container images (Docker)

The project is intentionally structured to mirror how Kubernetes is used in **real production environments**, not as a toy example.

---

## High-Level Overview

At a high level, the system is composed of:

- A frontend application
- A backend application
- A database (stateful)
- Kubernetes-native networking, storage, and rollout mechanisms

Kubernetes is responsible for **running and operating the application**, while infrastructure provisioning (VPCs, nodes, load balancers) is handled separately via Terraform.

---

## Repository Structure

```

.
├── docker/         # Container build contexts (images)
├── docs/           # Architecture, dataflow, and operational docs
├── kubernetes/     # Kubernetes manifests (runtime orchestration)
├── terraform/      # Infrastructure provisioning (imported later)
└── README.md

```

---

## Kubernetes Structure

```
kubernetes/
├── base/           # Cluster-wide primitives (low churn)
├── apps/           # Application workloads (high churn)
├── ingress/        # Traffic entry into the cluster
```

### `base/`
Contains shared Kubernetes resources:
- Namespace isolation
- Configuration (ConfigMaps)
- Secrets
- Persistent storage (PVCs)

These change infrequently and form the foundation for all applications.

---

### `apps/`
Contains application-specific workloads:
- Deployments
- Services
- Scaling and rollout behavior

Each application is isolated in its own directory to keep concerns clear and maintainable.

---

### `ingress/`
Defines how external traffic enters the cluster.
This layer handles routing, and later can be extended with TLS and domain-based rules.

## Deployment Philosophy

This project follows a **layered responsibility model**:

- **Terraform** provisions infrastructure
- **Kubernetes** orchestrates applications
- **kubectl / Kubernetes-native tools** handle deployments and rollbacks

Application changes are applied incrementally without re-provisioning infrastructure.

## Goals of This Project

- Demonstrate production-oriented Kubernetes structure
- Emphasize declarative configuration and desired state
- Support safe rollouts and fast rollbacks
- Provide a foundation that can evolve into Helm or GitOps later