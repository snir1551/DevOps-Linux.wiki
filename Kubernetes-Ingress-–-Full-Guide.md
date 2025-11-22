# 🌐 Kubernetes Ingress – Full Guide  
Full Structure • Flow • Explanation • Examples • Troubleshooting

Ingress is a core Kubernetes resource that exposes internal applications to the outside world over HTTP/HTTPS.  
It works as a smart and flexible router in front of your Services.

Ingress enables routing based on:

- 🟦 Domain (Host)
- 🟩 Path
- 🟨 Ports
- 🟧 Custom behavior (Annotations)

Ingress always forwards traffic to **ClusterIP Services**.

---

# ⭐ 1. What Is an Ingress?

An Ingress is an **HTTP router** inside your Kubernetes cluster.

It allows:

### ✔ External access to your applications  
Through a public domain or IP.

### ✔ Path-based routing  
Example:
```
/api → api-service
/app → frontend-service
```

### ✔ TLS/HTTPS support

### ✔ Integration with an Ingress Controller  
Examples:
- NGINX Ingress Controller (most common)
- Traefik
- HAProxy
- Istio Gateway

An Ingress **does nothing by itself** — it requires an Ingress Controller.

---

# ⭐ 2. The Traffic Flow (Critical to Understand)

This is how traffic travels through the system:

```
Client (Browser / Postman)
        │
        ▼
Ingress Controller (NGINX)
        │
        ▼
Ingress (Routing Rules)
        │
        ▼
Service (ClusterIP)
        │
        ▼
Pods (Containers)
```

If one of these components is misconfigured → traffic fails.

---

# ⭐ 3. Full Ingress Example (We Explain It Below)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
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
                name: myapp-service
                port:
                  number: 8080
```

---

# ⭐ 4. Ingress Structure Breakdown (Every Field Explained)

## 🔵 apiVersion
```
apiVersion: networking.k8s.io/v1
```
The API group for Ingress.

---

## 🔵 kind
```
kind: Ingress
```
Defines the resource type.

---

## 🔵 metadata
```yaml
metadata:
  name: myapp-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
```

### ✔ name  
The name of the Ingress object.

### ✔ annotations  
Extra behavior for the Ingress Controller.

Example:
```
nginx.ingress.kubernetes.io/rewrite-target: /
```
Rewrites incoming paths (useful for path-based routing).

---

## 🔵 spec
Contains all Ingress logic.

---

## 🔵 ingressClassName
```yaml
ingressClassName: nginx
```

Links the Ingress to the correct Ingress Controller.

This must match an existing IngressClass:

```
kubectl get ingressclass
kubectl get ingressclass nginx -o yaml
```

---

## 🔵 rules (Routing Rules)
```yaml
rules:
  - host: myapp.local
```

### ✔ host  
The domain to match.

In Minikube, this is mapped via hosts file:  
`127.0.0.1 myapp.local`

In AKS, it is a real public domain.

---

## 🔵 http section
```yaml
http:
  paths:
```

Defines HTTP routing rules.

---

## 🔵 paths
```yaml
- path: /
  pathType: Prefix
```

### ✔ path  
This is the incoming URL path.

### ✔ pathType: Prefix  
Matches any path that *starts with* `/`, such as:
```
/
/api
/app/home
```

---

## 🔵 backend (Where the traffic goes)
```yaml
backend:
  service:
    name: myapp-service
    port:
      number: 8080
```

This determines the internal target:

- `name` → the Service to forward to  
- `port.number` → the Service port (NOT the pod port)

Traffic flow becomes:

```
Ingress (80)
/ → Service (8080)
/ → Pods (containerPort 80)
```

---

# ⭐ 5. Full Working Example

### Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp-container
          image: nginx
          ports:
            - containerPort: 80
```

### Service (Must be ClusterIP!)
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

### Ingress (Your example — correct)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
...
```

---

# ⭐ 6. Ingress in Minikube vs AKS

## 🟣 Minikube (Docker Driver)

- No real LoadBalancer  
- No public IP  
- Cannot access minikube IP  
- Requires port-forward:

```
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80
```

Then access:

```
http://myapp.local:8080
```

---

## 🔵 AKS (Azure Kubernetes Service)

- Real LoadBalancer  
- Real Public IP  
- No port-forward needed  
- Real DNS (Azure DNS, Cloudflare)

Access:

```
https://myapp.company.com
```

---

# ⭐ 7. Troubleshooting Guide

| Issue | Symptom | Solution |
|-------|---------|-----------|
| No ingress controller | Ingress not responding | `kubectl get pods -A | grep ingress` |
| Service is NodePort/LoadBalancer | 404 / no routing | Change to ClusterIP |
| Wrong ingressClassName | Ingress ignored | Check: `kubectl get ingressclass` |
| Host mismatch | Cannot resolve domain | Fix DNS / hosts file |
| Missing port-forward (Minikube) | Connection refused | Start port-forward again |

---

# ⭐ 8. TL;DR Summary

- Ingress = HTTP router  
- Requires an Ingress Controller  
- Works only with ClusterIP Services  
- Routes by host and path  
- Minikube → must port-forward  
- AKS → real LB + DNS  

---
