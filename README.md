# Apache Kubernetes Deployment with RBAC and Autoscaling

This project deploys an Apache HTTP server on Kubernetes with:
- **Namespace isolation**
- **RBAC** for secure access
- **Horizontal Pod Autoscaler (HPA)**
- **Vertical Pod Autoscaler (VPA)**
- Resource requests and limits

## 📂 Files
- `namespace.yml` → Creates `apache` namespace
- `deployment.yml` → Apache deployment with resource limits
- `service.yml` → Exposes Apache inside the cluster
- `service-account.yml` → Service account for Apache
- `role.yml` → RBAC Role with permissions
- `role-binding.yml` → Binds Role to Service Account
- `hpa.yml` → Horizontal autoscaling config
- `vpa.yml` → Vertical autoscaling config

## 🚀 Deployment Steps
```bash
kubectl apply -f namespace.yml
kubectl apply -f deployment.yml
kubectl apply -f service.yml
kubectl apply -f service-account.yml
kubectl apply -f role.yml
kubectl apply -f role-binding.yml
kubectl apply -f hpa.yml
kubectl apply -f vpa.yml
```

## 📌 Notes
- This deployment uses the `httpd:latest` Apache image.
- HPA is configured for CPU utilization at 5%.
- VPA is set to automatic mode.

## 📷 Architecture
Namespace → Deployment → Service → RBAC → HPA & VPA
