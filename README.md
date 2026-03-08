# Kubernetes Voting Application Deployment

This project demonstrates how to deploy a **multi-tier Voting Application** on a Kubernetes cluster using Deployment, Service, and Secret YAML configurations.

The application consists of multiple microservices, including a voting frontend, worker service, result application, Redis, and PostgreSQL database.

---

## Architecture Overview

The system contains the following components:

* **Voting App** – Frontend application where users vote.
* **Redis** – Temporary storage for votes.
* **Worker App** – Processes votes from Redis and sends them to PostgreSQL.
* **PostgreSQL** – Stores vote data permanently.
* **Result App** – Displays the voting results.

---

## Project Files

### Application Deployments

| File Name                     | Description                                         |
| ----------------------------- | --------------------------------------------------- |
| `voting-app-deployment.yml`   | Deploys the voting frontend application             |
| `worker-app-deployment.yml`   | Deploys the worker service that processes votes     |
| `result-app-deployment.yml`   | Deploys the result application to show vote results |
| `redis-app-deployment.yml`    | Deploys Redis for temporary vote storage            |
| `postgres-app-deployment.yml` | Deploys PostgreSQL database                         |

---

### Kubernetes Services

| File Name                  | Description                     |
| -------------------------- | ------------------------------- |
| `voting-app-service.yml`   | Exposes the voting application  |
| `result-app-service.yml`   | Exposes the result application  |
| `redis-app-service.yml`    | Service for Redis communication |
| `postgres-app-service.yml` | Service for PostgreSQL database |

---

### Security Configuration

| File Name    | Description                                                         |
| ------------ | ------------------------------------------------------------------- |
| `secret.yml` | Stores sensitive information such as database username and password |

---

## Deployment Steps

### 1️⃣ Create Kubernetes Cluster

Example using **EKS**:

```bash
eksctl create cluster \
--name voting-cluster \
--region us-east-2 \
--nodegroup-name voting-nodes \
--node-type t3.medium \
--nodes 2
```

---

### 2️⃣ Apply Kubernetes Manifests

Deploy all components:

```bash
kubectl apply -f .
```

Or deploy step by step:

```bash
kubectl apply -f secret.yml
kubectl apply -f postgres-app-deployment.yml
kubectl apply -f postgres-app-service.yml
kubectl apply -f redis-app-deployment.yml
kubectl apply -f redis-app-service.yml
kubectl apply -f voting-app-deployment.yml
kubectl apply -f voting-app-service.yml
kubectl apply -f worker-app-deployment.yml
kubectl apply -f result-app-deployment.yml
kubectl apply -f result-app-service.yml
```

---

### 3️⃣ Verify Pods and Services

Check running pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get svc
```

---

## Technologies Used

* Kubernetes
* Docker
* Redis
* PostgreSQL
* Microservices Architecture

---

## Author

**Tawfeeq Ahmed**
DevOps Engineer
