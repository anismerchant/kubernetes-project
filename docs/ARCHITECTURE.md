# Architecture

This document describes the high-level architecture of the system and the
responsibility boundaries between infrastructure, Kubernetes, and application
components.

The goal is to clearly separate **what is built**, **what runs**, and **what
changes frequently**, following industry best practices.


## Architecture Overview

The system is deployed as a **multi-tier application** running on Kubernetes.
Kubernetes is responsible for application orchestration, while infrastructure
provisioning is handled externally.

At runtime, the architecture looks like this:

```
┌──────────────────────────────────────────────────────────┐
│                    External Client                       │
│                   (Browser / API)                        │
└────────────────────────────┬─────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│                     Ingress Layer                        │
│              (HTTP routing, entry point)                 │
│               e.g. nginx / ALB / Traefik                 │
└────────────────────────────┬─────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│                   Frontend Service                       │
│        (ClusterIP – stable DNS & load balancing)         │
└────────────────────────────┬─────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│                    Frontend Pods                         │
│                (Stateless application)                   │
│            UI / client-side rendering layer              │
└────────────────────────────┬─────────────────────────────┘
                             │  HTTP / REST
                             ▼
┌──────────────────────────────────────────────────────────┐
│                    Backend Service                       │
│        (ClusterIP – stable DNS & load balancing)         │
└────────────────────────────┬─────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│                     Backend Pods                         │
│                (Stateless application)                   │
│           Business logic / API processing                │
└────────────────────────────┬─────────────────────────────┘
                             │  SQL / TCP
                             ▼
┌──────────────────────────────────────────────────────────┐
│                    Database Service                      │
│        (ClusterIP – stable DNS endpoint)                 │
└────────────────────────────┬─────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│                     Database Pod                         │
│                 (Stateful service)                       │
│                e.g. MySQL / PostgreSQL                   │
└────────────────────────────┬─────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│               Persistent Volume Storage                  │
│        (Data survives pod restarts & rescheduling)       │
└──────────────────────────────────────────────────────────┘
```

## Layered Responsibility Model

The architecture follows a strict separation of concerns.

### Infrastructure Layer (Terraform)

**Responsibilities:**

- Networking (VPC, subnets, routing)
- Compute (nodes or managed node groups)
- Load balancers
- IAM and security primitives
- Kubernetes cluster creation

Terraform is used **only** for infrastructure lifecycle management.
It is not involved in application deployment or runtime operations.

### Orchestration Layer (Kubernetes)

**Responsibilities:**

- Scheduling workloads
- Restarting failed pods
- Scaling applications
- Managing rolling updates and rollbacks
- Service discovery and internal networking
- Declarative desired-state reconciliation

Kubernetes continuously ensures that the actual system state matches the
declared configuration.

### Application Layer

**Responsibilities:**

- Application logic
- Container images
- Configuration via environment variables
- Health signaling (readiness and liveness)

Applications are deployed as **stateless services** where possible.
Stateful components rely on Kubernetes-managed persistent storage.

## Kubernetes Object Responsibilities

| Object     | Responsibility                       |
| ---------- | ------------------------------------ |
| Namespace  | Logical isolation and scoping        |
| Deployment | Stateless workload management        |
| Service    | Stable networking and load balancing |
| ConfigMap  | Non-sensitive configuration          |
| Secret     | Sensitive configuration              |
| PVC        | Persistent storage abstraction       |
| Ingress    | External traffic routing             |

Each object exists to serve a single, well-defined purpose.

## Stateless vs Stateful Design

- **Stateless services** (frontend, backend):
  - Managed using Deployments
  - Can be scaled horizontally
  - Safe to restart or reschedule

- **Stateful services** (database):
  - Require persistent storage
  - Data is stored outside the pod lifecycle
  - Pod recreation does not imply data loss

This separation allows the system to be resilient and maintainable.

## Asynchronous Processing Extension (Voting App)

Some applications require **asynchronous processing** to decouple user
interaction from backend persistence and business logic.

The voting application deployed in this project extends the baseline
architecture with a **message queue and worker pattern**.

This does not replace the synchronous model — it **augments it**.

### Extended Runtime Flow (Async)

```
Frontend Pods
│
│ HTTP POST /vote
▼
Redis Service
│
│ Queue (in-memory)
▼
Worker Pods
│
│ Apply business logic
▼
Database Service
```

### Responsibilities of Added Components

#### Redis (Queue Layer)

- Acts as a lightweight message broker
- Buffers incoming votes
- Decouples frontend responsiveness from database writes
- Enables retry and backpressure handling

Redis is accessed via a Kubernetes **Service**, not directly by pod IP.

#### Worker Pods

- Stateless background processors
- Consume messages from Redis
- Apply application-specific logic
- Persist results to the database

Workers can be scaled independently of frontend or backend services.

### Why This Pattern Is Used

- Improves frontend responsiveness
- Isolates failure domains
- Supports burst traffic
- Reflects real-world production architectures

### Kubernetes Guarantees Remain Unchanged

Even with asynchronous processing:

- All communication still flows through Services
- Pods remain stateless
- Persistent data is stored outside pod lifecycles
- Kubernetes remains the single source of truth for runtime state

## Failure and Recovery Model

- Pod failures are handled automatically by Kubernetes
- Unhealthy pods are replaced without manual intervention
- Rolling updates allow new versions to be deployed safely
- Rollbacks restore previous versions quickly in case of failure

No SSH access or manual server intervention is required.

## Design Principles

- Declarative configuration over imperative commands
- Clear separation of infrastructure and application concerns
- Immutable container images
- Self-healing systems
- Minimal operational overhead

## Evolution Path

This architecture is intentionally designed to evolve:

- Kubernetes manifests can be packaged into Helm charts
- Deployment workflows can transition to GitOps
- Infrastructure can be expanded without impacting applications
- Additional services can be added without structural changes

The foundation remains stable as complexity increases.
