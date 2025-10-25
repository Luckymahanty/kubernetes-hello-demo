# Kubernetes Hello App

## Steps:
1. Deployed Nginx on Minikube using Deployment and Service.
2. Exposed via NodePort (30007).
3. Scaled replicas = 2 for redundancy.

## Commands Used:
- `kubectl apply -f deployment.yaml`
- `kubectl get pods`
- `kubectl get svc`
- `minikube service hello-service --url`

