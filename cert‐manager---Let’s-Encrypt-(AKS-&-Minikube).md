# 🔐 cert-manager + Let’s Encrypt (AKS & Minikube)  
Full Guide • TLS • Automatic Certificates • Production & Local

This page explains how to configure **HTTPS (TLS)** using **cert-manager** and **Let’s Encrypt**, both in:

- 🟦 **AKS (Azure Kubernetes Service)** — production-ready  
- 🟩 **Minikube** — local development with self-signed certificates

---

# ⭐ 1. What Is cert-manager?

`cert-manager` is the industry-standard Kubernetes controller for managing TLS certificates.

It handles:

- Automatic HTTPS certificates  
- Integration with Let’s Encrypt  
- Renewals before expiration  
- Validation (HTTP-01 / DNS-01 challenges)  
- Storing certs as Kubernetes Secrets  

✔ Required for real HTTPS in AKS  
✔ Optional for Minikube (self-signed often easier)

---

# ⭐ 2. Install cert-manager (AKS & Minikube)

This installation works for **all Kubernetes clusters**.

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true
```

Verify:

```bash
kubectl get pods -n cert-manager
```

Expected:

```
cert-manager
cert-manager-webhook
cert-manager-cainjector
```

---

# 🔵 PART A — Let's Encrypt TLS for AKS (Production)

AKS supports real HTTPS using:

- Public IP from Azure Load Balancer  
- Real DNS domain  
- Let’s Encrypt via cert-manager  

---

# ⭐ A1 — Requirements for AKS

1. **Your Ingress must have a Public IP**
   ```
   kubectl get ingress
   ```
   Example:
   ```
   ADDRESS: 20.55.18.33
   ```

2. **Your DNS must point to that Public IP**
   In Azure DNS / Cloudflare / GoDaddy:

   ```
   A record:
   app.example.com → 20.55.18.33
   ```

3. **Port 80 & 443 must be open**

4. **NGINX Ingress Controller installed**

---

# ⭐ A2 — Create ClusterIssuer for Let’s Encrypt (Production)

`cluster-issuer.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-production
spec:
  acme:
    email: your-email@example.com
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-production
    solvers:
      - http01:
          ingress:
            class: nginx
```

Apply:

```bash
kubectl apply -f cluster-issuer.yaml
```

---

# ⭐ A3 — Ingress with Automatic HTTPS (AKS)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-production"
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx

  tls:
    - hosts:
        - app.example.com
      secretName: myapp-tls

  rules:
    - host: app.example.com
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

cert-manager will:

1. Request a Let’s Encrypt certificate  
2. Handle the HTTP-01 challenge  
3. Store the certificate in `myapp-tls`  
4. Enable HTTPS automatically  

Test:

```
https://app.example.com
```

✔ No warnings  
✔ Real HTTPS  
✔ Auto-renewal

---

# 🟩 PART B — TLS for Minikube (Local)

Minikube does **not** support Let’s Encrypt  
(because it has no public IP and no real DNS).

So for local development we use:

### ✔ Self-signed certificates  
✔ TLS Secrets  
✔ Ingress with TLS  
✔ Port-forward to expose HTTPS

---

# ⭐ B1 — Generate Local Self-Signed Certificate

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key \
  -out tls.crt \
  -subj "/CN=myapp.local/O=myapp"
```

Create Kubernetes secret:

```bash
kubectl create secret tls myapp-tls \
  --cert=tls.crt \
  --key=tls.key
```

---

# ⭐ B2 — Enable Ingress in Minikube

```
minikube addons enable ingress
```

---

# ⭐ B3 — Ingress with TLS (Minikube)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx

  tls:
    - hosts:
        - myapp.local
      secretName: myapp-tls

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

# ⭐ B4 — Hosts File (Local DNS)

In Windows:

```
C:\Windows\System32\drivers\etc\hosts
```

Add:

```
127.0.0.1 myapp.local
```

---

# ⭐ B5 — Port-forward HTTPS (Minikube Docker Driver)

```
kubectl port-forward -n ingress-nginx \
   service/ingress-nginx-controller \
   8443:443
```

Access:

```
https://myapp.local:8443
```

Browser will show a warning  
(because the cert is self-signed — expected).

---

# ⭐ 3. Compare AKS vs Minikube TLS

| Feature | AKS (Production) | Minikube (Local) |
|--------|------------------|------------------|
| Uses Let’s Encrypt | ✔ Yes | ❌ No |
| Public IP | ✔ Yes | ❌ No |
| Real DNS | ✔ Yes | ❌ No |
| Self-signed cert | ❌ No | ✔ Yes |
| Port-forward required | ❌ No | ✔ Yes |
| Auto-renew certs | ✔ Yes | ❌ No |
| Best use case | Production HTTPS | Local testing |

---

# ⭐ 4. Verification Commands

### Check certificate secret:
```
kubectl get secret myapp-tls
```

### Check cert-manager:
```
kubectl get pods -n cert-manager
```

### Check certificate status (AKS only):
```
kubectl describe certificate -A
```

### Check Issuer:
```
kubectl describe clusterissuer letsencrypt-production
```

---

# 🎯 Summary

### AKS path:
✔ cert-manager  
✔ ClusterIssuer  
✔ Ingress + TLS  
✔ Real domain  
✔ Let’s Encrypt  
✔ Auto-renew  
✔ Production-grade HTTPS

### Minikube path:
✔ Self-signed cert  
✔ TLS secret  
✔ Ingress TLS  
✔ Port-forward  
✔ Hosts file  
✔ Local-only HTTPS

---