Excellent call. This is exactly how a **clean, reviewable milestone** should be wrapped up.
# Deployment

This document describes how the application is deployed and operated using
Kubernetes-native workflows.

It focuses on **application lifecycle management**, not infrastructure
provisioning.

## Deployment Scope

This project separates responsibilities clearly:

- **Infrastructure provisioning** is handled outside Kubernetes (e.g. Terraform)
- **Application deployment** is handled entirely by Kubernetes

Once the cluster exists, no infrastructure changes are required for
application updates.

## Deployment Workflow

### 1. Build Container Images

Each application component is built as an immutable container image.

Typical steps:
- Build image locally or in CI
- Tag with a version or commit hash
- Push to a container registry

Images are never modified after being pushed.

### 2. Apply Kubernetes Manifests

Application changes are deployed declaratively using Kubernetes manifests.

```bash
kubectl apply -f kubernetes/base/
kubectl apply -f kubernetes/apps/
kubectl apply -f kubernetes/ingress/
````

Kubernetes reconciles the desired state automatically.

### 3. Rolling Updates

Deployments use rolling updates by default:

* New pods are created gradually
* Old pods are terminated only after new pods become ready
* Traffic is never sent to unready pods

This enables zero-downtime deployments for stateless services.

### 4. Rollback Strategy

If a deployment introduces an error, it can be rolled back immediately.

```bash
kubectl rollout undo deployment/<deployment-name>
```

Rollback behavior:

* Restores the previous pod version
* Does not affect infrastructure
* Does not require rebuilding images

## Stateful Deployment Considerations

Stateful services (e.g. databases):

* Use persistent volumes
* Are accessed only through Services
* Do not store data inside pod filesystems

Pod restarts or rescheduling do not cause data loss.

## Environment Separation

Environments are isolated using Kubernetes namespaces.

Typical pattern:

* `dev`
* `staging`
* `production`

This allows:

* Independent deployments
* Scoped access control
* Resource quota enforcement

## Operational Guarantees

This deployment model ensures:

* Declarative, repeatable deployments
* Fast rollback on failure
* No SSH access to nodes
* No manual intervention during normal operations
* Clear separation between infrastructure and application concerns

## Evolution Path

This deployment approach can evolve naturally into:

* Helm-based packaging
* GitOps-driven continuous delivery
* Automated promotion between environments

The core deployment model remains unchanged.