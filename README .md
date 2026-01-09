# Highly Available Stateful Platform on Kubernetes

## 📌 Project Overview

This project implements a production-grade, highly available web platform on Kubernetes. It demonstrates Kubernetes reliability primitives such as StatefulSets, PodDisruptionBudgets, Anti-Affinity, rolling updates, persistent storage, and automated backups.

The platform consists of:
- A stateless Flask web application
- A PostgreSQL database deployed using StatefulSet
- Persistent volumes for data durability
- Kubernetes-native resilience mechanisms

---

## 🏗 Architecture Diagram

Users → Service → Web Pods → Headless Service → PostgreSQL StatefulSet → PVCs

---

## 🧰 Prerequisites
- Docker Desktop
- Kubernetes (Kind or Minikube)
- kubectl
- Git

---

## 📁 Repository Structure

See project root for Dockerfile, docker-compose.yml, src/, and k8s/ directory.

---

## 🧪 Application Logic Validation

```bash
docker-compose up --build
```

Open http://localhost:8080

---

## ☸ Kubernetes Deployment

```bash
kubectl apply -f k8s/
```

---

## 🌐 Access Web App

```bash
kubectl port-forward svc/web 8080:80 -n ha-platform
```

Open http://localhost:8080

---

## 🗄 Database Verification

```bash
kubectl exec -it postgres-0 -n ha-platform -- psql -U appuser -d appdb
```

---

## 🔄 Backup Verification

```bash
kubectl get cronjob -n ha-platform
```

---

## 🛡 PDB Verification

```bash
kubectl get pdb -n ha-platform
```

---

## 🔁 Resilience Test

```bash
kubectl drain kind-worker --ignore-daemonsets
kubectl uncordon kind-worker
```

---

## 🎯 Outcome

The platform demonstrates high availability, persistence, fault tolerance, and Kubernetes production best practices.

---

## 👤 Author
Sathi Dileep Kumar Reddy
