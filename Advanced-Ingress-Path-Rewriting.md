# 🔀 Advanced Ingress Path Rewriting (NGINX Ingress Controller)

Path rewriting allows you to modify the request path **before it reaches the Service/Pod**.  
This is critical for routing APIs, frontend apps, and microservices behind an Ingress.

This document covers:

- Basic rewrites  
- Prefix stripping  
- Regex rewrites  
- Capture groups (`$1`, `$2`…)  
- Multi-path API Gateway patterns  
- Minikube & AKS testing  

---

# ⭐ 1. Why Path Rewriting Is Needed

Client sends:

```
/api/users
```

But the service listens on:

```
/users
```

Without rewrite → the backend receives `/api/users` and returns 404.

Ingress fixes this with rewrite logic.

---

# ⭐ 2. Basic Rewrite (Everything → "/")

This is used when the backend serves everything from `/` (e.g., React, Angular).

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
```

Effect:

```
/anything/here → /
```

---

# ⭐ 3. Rewrite With Prefix Stripping Using Regex

Client calls:

```
/api/users
```

Backend expects:

```
/users
```

Ingress:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-gateway
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$1
spec:
  ingressClassName: nginx
  rules:
    - host: myapp.local
      http:
        paths:
          - path: /api/(.*)
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 8080
```

Explanation:

| Part | Meaning |
|------|---------|
| `/api/(.*)` | capture whatever comes after `/api/` |
| `$1` | insert the captured part into the rewritten path |

Example:

```
/api/users → /users
/api/products/123 → /products/123
```

---

# ⭐ 4. Multi-Path API Gateway

Route different API groups to different services.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-gateway
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$1
spec:
  ingressClassName: nginx
  rules:
    - host: myapp.local
      http:
        paths:
          - path: /api/user/(.*)
            pathType: Prefix
            backend:
              service:
                name: user-service
                port:
                  number: 8080

          - path: /api/order/(.*)
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 8080
```

This creates a real gateway:

```
/api/user/... → user-service
/ api/order/... → order-service
```

---

# ⭐ 5. Rewrite Without Regex (Simple)

If the backend listens on `/`, and you simply want to forward everything there:

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
```

No regex.  
Everything becomes `/`.

---

# ⭐ 6. No Rewrite (Preserve Path)

If the backend accepts the original path,  
**remove** `rewrite-target`.

Example:

```
/users → /users
```

Backend receives the exact same path.

---

# ⭐ 7. Testing in Minikube

Expose the Ingress Controller:

```bash
kubectl port-forward -n ingress-nginx \
  service/ingress-nginx-controller \
  8080:80
```

Then:

```
curl http://myapp.local:8080/api/users
```

Rewrite rules will apply automatically.

---

# ⭐ 8. Testing in AKS (Production)

Ingress is exposed through a real Azure Load Balancer:

```
https://api.company.com/api/users
```

No port-forwarding needed.  
Ingress handles rewrites natively.

---

# ⭐ 9. Summary Table

| Goal | Example | Solution |
|------|---------|----------|
| Remove `/api` prefix | `/api/users → /users` | Regex + rewrite-target |
| Send everything to `/` | `/anything → /` | rewrite-target: `/` |
| API Gateway with multiple services | `/api/user/*`, `/api/order/*` | multiple paths |
| Don’t change the path | `/users → /users` | remove rewrite annotation |

---