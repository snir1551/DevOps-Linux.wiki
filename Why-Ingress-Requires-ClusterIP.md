# Why Ingress Requires ClusterIP (Not LoadBalancer)

## ⭐ Overview

When exposing applications in Kubernetes, **Ingress** is the recommended and most powerful method.  
However, for Ingress to work correctly, the Service behind it **must be ClusterIP**, not LoadBalancer.

This document explains why.

---

## 1. 🔍 What Each Component Does

### **Deployment**
- Creates Pods  
- Controls replica count  
- Performs rollouts and rollbacks  

### **Service (ClusterIP)**
- Provides a stable internal endpoint  
- Load-balances traffic **inside the cluster**  
- Only reachable within Kubernetes  

### **Ingress**
- The **external HTTP/S router** of the cluster  
- Exposes one or many Services through:
  - Hostnames (e.g., `myapp.company.com`)
  - Paths (e.g., `/api`, `/ui`)
  - TLS/HTTPS  
- Works with an **Ingress Controller** (NGINX, Traefik, etc.)

### **LoadBalancer Service**
- Creates a *cloud* Load Balancer (AKS / GKE / EKS)  
- Assigns a **Public IP**  
- Used when you want a standalone endpoint without Ingress  

---

## 2. 🧱 Correct Architecture With Ingress

When using Ingress, the flow should look like this:

```
Internet → Load Balancer (from cloud) → Ingress Controller → Service (ClusterIP) → Pods
```

This is the industry standard in AKS, GKE, EKS, and production environments.

---

## 3. ❌ Why You Should NOT Use LoadBalancer With Ingress

### 🔥 Reason 1: It Creates Two External Entry Points  
If the Service is `LoadBalancer`, you end up with **two** ways into the cluster:

```
LoadBalancer → Service
Ingress → LoadBalancer → Service
```

This is unnecessary and confusing.  
Production uses **only one external entry point**: the Ingress.

---

### 🔥 Reason 2: Ingress Works ONLY With ClusterIP Services  
Ingress Controllers internally route to:

```
<service-name>.<namespace>.svc.cluster.local
```

This DNS exists **only for ClusterIP services**.  
Ingress does not route to LoadBalancer services.

---

### 🔥 Reason 3: LoadBalancer Costs Money in AKS  
A LoadBalancer service in AKS creates:

- Azure Load Balancer
- Public IP  
- Network resources

If every microservice uses LoadBalancer → costs grow fast.

**Ingress lets multiple services share one LB.**

---

## 4. ✔ Correct Setup With Ingress

### Service should be ClusterIP:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: ClusterIP
  selector:
    app: myapp
  ports:
    - port: 8080
      targetPort: 80
```

### Ingress routes external traffic to the Service:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: myapp.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: myapp-service
                port:
                  number: 8080
```

---

## 5. 🧠 Summary

| Component | Purpose | Exposed Outside Cluster? | With Ingress? |
|----------|---------|---------------------------|---------------|
| **ClusterIP** | Internal load balancing | ❌ No | ✔ Required |
| **NodePort** | Exposes node port 30000–32767 | ⚠️ Technically yes | ❌ Not recommended |
| **LoadBalancer** | Creates cloud LB & public IP | ✔ Yes | ❌ Not needed (duplicate) |
| **Ingress** | HTTP router for multiple services | ✔ Yes | ✔ Best practice |

---

## 🎯 Key Takeaway

**When using Ingress → Services must be ClusterIP.  
Ingress becomes the single unified external access point.**  
This is exactly how AKS and most production Kubernetes clusters are designed.