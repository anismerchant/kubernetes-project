# Docker Directory

This directory exists to support **local development and validation**, not production
deployment.

Its primary purposes are:

- Run the full application stack locally using Docker Compose
- Debug application logic quickly
- Validate database connectivity and environment configuration
- Define and test container images that can later be pushed to Docker Hub for
  Kubernetes consumption

In this project, we **do not build all images locally**.  
The frontend uses a prebuilt Docker Hub example image
(`dockersamples/examplevotingapp_vote`) to keep the focus on orchestration and
architecture rather than image authoring.

## What This Directory Is For

### Docker Compose (Local Only)

`docker-compose.yml` is used to:

- Spin up all services on a single machine
- Validate service-to-service communication
- Confirm environment variables and database connections
- Iterate quickly without Kubernetes overhead

This provides fast feedback before deploying to Kubernetes.

## Why We Keep Both Docker Compose and Kubernetes

### Docker Compose lets you:

- Run everything locally in seconds
- Debug application logic
- Validate database connectivity

### Kubernetes lets you:

- Validate orchestration behavior
- Test failure and recovery scenarios
- Scale services and perform rollbacks

They share **concepts**, not **files**.

## Professional Rule of Thumb

- **Docker Compose is never used in production**
- **Kubernetes is never debugged like Docker Compose**

Different tools.  
Same mental model.

## Key Boundary

- Docker defines **what runs** (images, processes)
- Kubernetes defines **how it runs** (scheduling, scaling, resilience)

This separation keeps the system clean, testable, and production-ready.
