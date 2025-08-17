# WorkProfile Application

## Overview

WorkProfile is a production-ready multi-tier web application built with Flask and MySQL. It is designed for deployment on Kubernetes and supports CI/CD automation for building, testing, and deploying Docker images to GitHub Container Registry (GHCR).

---

## Architecture

WorkProfile follows a three-tier architecture:

1. **Backend (Flask Application)**
   - Python 3.10 based backend serving HTTP endpoints.
   - Configurable via ConfigMaps and environment variables.
   - Contains unit and end-to-end (E2E) tests.

2. **Database (MySQL StatefulSet)**
   - Uses Kubernetes Secrets for credentials.
   - Persistent Volume Claim (PVC) for data durability.
   - Initialization scripts provided via ConfigMap.

3. **Containerization & Registry**
   - Docker images built and tagged semantically (e.g., v1.0.27).
   - Images pushed to GHCR.

4. **Kubernetes Deployment**
   - Deployments and StatefulSets with liveness/readiness probes.
   - Services expose the application internally and externally.
   - Resource limits ensure predictable behavior.

5. **CI/CD Pipeline**
   - GitHub Actions workflow automates building, testing, and deploying.
   - Includes jobs:
     - `build-test` (unit tests + image tagging)
     - `e2e-tests` (integration testing with Docker Compose)
     - `push-image` (push Docker images to GHCR)
     - `deploy-k8s` (deploy to kind or Killercoda environment)

---

## Prerequisites

- Kubernetes cluster (or kind for local testing)
- Docker and Docker Compose
- kubectl CLI installed
- GitHub repository with configured secrets:
  - `GITHUB_TOKEN`
  - `GHCR_TOKEN`

---

## Running Locally with Docker Compose

1. Clone the repository:
   ```bash
   git clone https://github.com/yael318/WorkProfile.git
   cd WorkProfile
