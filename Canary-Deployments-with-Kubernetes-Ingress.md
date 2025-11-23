# 🐤 Canary Deployments with Kubernetes Ingress  
Traffic Splitting • Gradual Rollouts • NGINX Ingress Controller

A **Canary Deployment** allows you to route a small percentage of your traffic to a new version of your application while most traffic continues going to the stable (production) version.

This enables:

- Safe testing in production  
- Gradual rollouts  
- Fast rollback  
- A/B testing  

This guide uses the **NGINX Ingress Controller** and works in AKS, Minikube, and any Kubernetes cluster.

---

# ⭐ 1. Architecture Overview

```
Client → Ingress Controller → Ingress Rules → Services:
                             ├── Stable Service (95%)
                             └── Canary Service (5%)
```

You will create:

1. A **stable Deployment**
2. A **canary Deployment**
3. Two **Services**
4. Two **Ingress objects**, one with `canary` annotations

---

# ⭐ 2. Stable Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-stable
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
      version: stable
  template:
    metadata:
      labels:
        app: myapp
        version: stable
    spec:
      containers:
        - name: myapp
          image: nginx:stable
```

---

# ⭐ 3. Canary Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
      version: canary
  template:
    metadata:
      labels:
        app: myapp
        version: canary
    spec:
      containers:
        - name: myapp
          image: nginx:latest
```

---

# ⭐ 4. Services for Stable & Canary

### Stable Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-stable-service
spec:
  selector:
    app: myapp
    version: stable
  ports:
    - port: 8080
      targetPort: 80
```

### Canary Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-canary-service
spec:
  selector:
    app: myapp
    version: canary
  ports:
    - port: 8080
      targetPort: 80
```

---

# ⭐ 5. Ingress for Stable Traffic (95%)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress-stable
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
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
                name: myapp-stable-service
                port:
                  number: 8080
```

---

# ⭐ 6. Ingress for Canary Traffic (5%)

NGINX Ingress supports canary logic using the following annotations:

- `nginx.ingress.kubernetes.io/canary: "true"`  
- `nginx.ingress.kubernetes.io/canary-weight: "5"` → means 5% traffic  

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress-canary
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: "/"
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "5"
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
                name: myapp-canary-service
                port:
                  number: 8080
```

---

# ⭐ 7. How Canary Weight Works

| Weight | Meaning |
|--------|---------|
| `5` | 5% of traffic to canary |
| `20` | 20% of traffic to canary |
| `50` | 50% split |
| `0` | disable canary |
| remove the ingress | 100% stable |

To increase the canary percentage:

```yaml
nginx.ingress.kubernetes.io/canary-weight: "20"
```

Apply with:

```
kubectl apply -f myapp-ingress-canary.yaml
```

---

# ⭐ 8. Testing in Minikube

Start port-forwarding for the Ingress Controller:

```bash
kubectl port-forward -n ingress-nginx \
  service/ingress-nginx-controller \
  8080:80
```

Then access:

```
http://myapp.local:8080
```

Refresh multiple times → you'll see responses from both versions.

---

# ⭐ 9. Testing in AKS

Simply visit the domain:

```
https://myapp.company.com
```

Canary traffic splitting works automatically with real LoadBalancers.

---

# ⭐ 10. Rollback Canary (Instant Undo)

To disable the canary release:

```
kubectl delete ingress myapp-ingress-canary
```

Or set:

```yaml
nginx.ingress.kubernetes.io/canary-weight: "0"
```

Rollback is instant because the stable Ingress remains untouched.

---

# ⭐ 11. Summary

✔ Canary Deployments allow safe production testing  
✔ NGINX Ingress Controller supports traffic-splitting  
✔ Two Deployments → Stable + Canary  
✔ Two Services  
✔ Two Ingress objects  
✔ Canary traffic controlled by annotations  
✔ Easy rollback  
