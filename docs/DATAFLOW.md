# Data Flow

This document describes how data and requests flow through the system at runtime. It complements the architecture documentation by focusing on **behavior**, not structure.

The goal is to make request handling, service boundaries, and failure behavior
clear and predictable.

## High-Level Request Flow

At runtime, all external traffic follows a single, controlled path through the system:

```
Client → Ingress → Frontend → Backend → Database → Storage
```

Each hop exists to enforce a clear responsibility boundary and to ensure that
application components remain decoupled from infrastructure details.

## Step-by-Step Request Lifecycle

### 1. External Client → Ingress

- A request originates from an external client (browser or API consumer).
- The request reaches the cluster via the **Ingress layer**.
- The Ingress acts as the **only external entry point**.

Responsibilities:
- HTTP routing (host/path-based)
- Forwarding traffic to internal services
- No business logic

### 2. Ingress → Frontend Service

- The Ingress forwards traffic to the **Frontend Service**.
- The Service provides:
  - A stable virtual IP
  - DNS-based service discovery
  - Load balancing across frontend pods

The Ingress never talks directly to pods.

### 3. Frontend Service → Frontend Pods

- The Frontend Service distributes traffic across available frontend pods.
- Frontend pods are **stateless**.
- Any pod can handle any request.

Responsibilities:
- Serve UI or client-facing responses
- Forward API calls to the backend
- No direct database access

Scaling behavior:
- Frontend pods can be scaled horizontally without coordination.

### 4. Frontend Pods → Backend Service

- The frontend communicates with the backend using internal HTTP calls.
- Requests are sent to the **Backend Service**, not directly to pods.

Why this matters:
- Backend pod IPs are ephemeral
- The Service provides a stable DNS name
- Load balancing happens automatically

### 5. Backend Service → Backend Pods

- The Backend Service distributes traffic across backend pods.
- Backend pods are **stateless**.

Responsibilities:
- Business logic
- Validation and processing
- Data access coordination

Backend pods do not store persistent state locally.

### 6. Backend Pods → Database Service

- Backend pods connect to the database through the **Database Service**.
- The Database Service provides:
  - Stable DNS
  - Isolation from pod restarts
  - A consistent connection endpoint for applications

Importantly, the Database Service represents the **authoritative reference**
to the data layer from the application’s perspective.

No application code depends on database pod IPs or external hostnames.

### 7. Database Service → Data Layer (Two Valid Implementations)

The Database Service abstracts the underlying data implementation.
This layer can be backed by one of the following:

#### Option A: In-Cluster Database Pod

- The Service routes traffic to a database pod running inside the cluster.
- The database operates as a **stateful workload**.

Responsibilities:
- Data persistence
- Transaction handling
- Consistency guarantees

#### Option B: External Managed Database (Production-Common)

- The Service resolves to an **external managed database**
  (e.g. RDS, Cloud SQL, managed MySQL/Postgres).
- Kubernetes does not manage the database lifecycle.
- Kubernetes **does** manage:
  - The connection endpoint
  - Credentials (via Secrets)
  - Application-level intent

From the application’s perspective, both options behave identically.

### 8. Persistent Data Boundary

- When using an in-cluster database, data is written to a **Persistent Volume**.
- When using a managed external database, data persists outside the cluster.

In both cases:
- Data survives pod restarts and rescheduling
- Application pods remain stateless
- The data lifecycle is independent of the pod lifecycle

This layer represents the **durable data boundary**, not a specific storage
implementation.

## External Managed Databases and Kubernetes as SSOT

When the data layer is implemented using a managed external database
(e.g. RDS, Cloud SQL, Azure SQL), Kubernetes does not manage the database
lifecycle directly.

However, Kubernetes remains the **Single Source of Truth (SSOT)** for the
application by owning the integration contract.

Specifically, Kubernetes manages:

- **Connection endpoints**
  - External databases are exposed to applications via Kubernetes Services
    (e.g. `ExternalName` or Service + Endpoints).
  - Applications connect using stable, Kubernetes-managed DNS names.

- **Credentials**
  - Database credentials are stored and injected via Kubernetes Secrets.
  - Applications never hardcode endpoints or credentials.

- **Application-level intent**
  - Kubernetes manifests explicitly declare which applications depend on
    which database resources.
  - These relationships are version-controlled and auditable.

From the application’s perspective, accessing an in-cluster database or an
external managed database follows the same dataflow and trust boundaries.
Only the underlying implementation differs.

## Kubernetes as Single Source of Truth

Even when the database is externally managed, Kubernetes remains the **Single
Source of Truth** for the application by owning:

- Service discovery (stable DNS via Services)
- Access configuration (Secrets)
- Application intent (desired state declared in manifests)

Applications never hardcode external endpoints or credentials.
They rely exclusively on Kubernetes-managed references.

## Failure and Recovery Behavior

### Pod Failure
- Kubernetes automatically replaces failed pods.
- Services continue routing traffic to healthy pods.
- No manual intervention required.

### Application Update
- Deployments perform rolling updates.
- Old and new pods coexist during rollout.
- Traffic is only sent to ready pods.

### Rollback
- A failed deployment can be rolled back instantly.
- Kubernetes restores the previous pod version.
- No infrastructure changes are required.

## Key Design Guarantees

- No component depends on pod IPs
- No direct frontend-to-database access
- Stateless services scale horizontally
- Persistent data survives pod restarts
- Traffic always flows through explicit services
- External dependencies are abstracted behind Kubernetes primitives

## Summary

This data flow ensures:

- Clear trust boundaries
- Predictable runtime behavior
- Safe scaling and updates
- Minimal blast radius during failures

By treating Kubernetes as the **control plane** — even when data lives outside
the cluster — the system remains resilient, portable, and easy to evolve.
