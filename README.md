# k8s-demo (Flask)

This repository contains a minimal Kubernetes setup to run a Flask application.

## What’s included
- **Deployment**: `deployment.yaml`
  - 3 replicas
  - Container image: `divasince2005/my-flask-app`
  - Container listens on **5000**
- **Service**: `service.yaml`
  - Exposes the app externally using **LoadBalancer**
  - Service port **80** forwards to **5000** in the pods

## Prerequisites
- A running Kubernetes cluster (e.g., Minikube, kind, or a cloud provider)
- `kubectl` configured to access your cluster

## Apply the manifests
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

## Verify
Check that the pods are running:
```bash
kubectl get pods -l app=flask
```

Check the Deployment and ReplicaSet:
```bash
kubectl get deployment flask-deployment
kubectl rollout status deployment/flask-deployment
```

Check the Service and obtain the external IP/hostname:
```bash
kubectl get service flask-service
```

## Access the application
Once the `EXTERNAL-IP` (or hostname) is available for `flask-service`, open:
- `http://<EXTERNAL-IP>/`

## Notes
- The Deployment uses a selector/label `app: flask`. If you change labels in the Deployment, update the Service selector accordingly.
- `type: LoadBalancer` depends on your cluster/provider supporting external load balancers.

