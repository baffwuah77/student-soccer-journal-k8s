# Student Soccer Journal - Kubernetes Deployment

This repository contains Kubernetes manifests for deploying the Student Soccer Journal application.

## Architecture
- **Frontend**: React application (Port 80)
- **Backend**: API service (Port 5000)
- **Database**: PostgreSQL 14

## Prerequisites
- Docker Desktop with Kubernetes enabled
- kubectl CLI tool
- Git

## Quick Start

### Deploy to Local Kubernetes
```bash
# Clone the repository
git clone https://github.com/baffwuah77/student-soccer-journal-k8s.git
cd student-soccer-journal-k8s

# Deploy all resources
kubectl apply -f k8s/

# Check deployment status
kubectl get pods -n student-journal

# Access the application
# http://localhost:30080
```

### Verify Deployment
```bash
# Check all resources
kubectl get all -n student-journal

# Check logs
kubectl logs -n student-journal deployment/backend
kubectl logs -n student-journal deployment/frontend
kubectl logs -n student-journal deployment/postgres
```

### Clean Up
```bash
# Delete all resources
kubectl delete namespace student-journal
```

## Project Structure

## Configuration

### Database Credentials
Default credentials are in `k8s/secrets.yaml`. **Change these for production!**

### Scaling
```bash
# Scale backend
kubectl scale deployment backend -n student-journal --replicas=3

# Scale frontend
kubectl scale deployment frontend -n student-journal --replicas=3
```

## Troubleshooting

### Pods not starting
```bash
kubectl describe pod <pod-name> -n student-journal
kubectl logs <pod-name> -n student-journal
```

### Database connection issues
```bash
# Check postgres pod
kubectl exec -it deployment/postgres -n student-journal -- psql -U student -d studentdb

# Test connection from backend
kubectl exec -it deployment/backend -n student-journal -- env
```

## License
MIT
