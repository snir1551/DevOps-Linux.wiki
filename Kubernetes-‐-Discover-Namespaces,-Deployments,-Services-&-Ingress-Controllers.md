# 🔍 How to Discover Namespaces, Deployments, Services & Ingress Controllers

This page collects all reliable ways to find:

- ✔ Namespace of any resource  
- ✔ Ingress Controller components  
- ✔ Deployments, Services, Pods  
- ✔ IngressClass configuration  
- ✔ Alternatives for PowerShell, CMD, Linux, macOS  

---

# 🧩 1. List All Namespaces

```bash
kubectl get ns
```

---

# 🧩 2. Find Namespace of Any Deployment (All Methods)

You *never guess* namespaces — you scan for them.

## ✅ A) **PowerShell method (works for you):**

```powershell
kubectl get deployment -A | Select-String ingress
```

## ✅ B) **Linux / macOS method (or WSL):**

```bash
kubectl get deployment -A | grep ingress
```

## ✅ C) **Portable method (works everywhere):**

```bash
kubectl get deployment --all-namespaces | findstr ingress
```

Works in:

- Windows CMD  
- PowerShell  
- Git Bash  
- WSL  
- Linux/macOS  

---

# 🧩 3. Find Namespace of Any Service

### PowerShell:
```powershell
kubectl get svc -A | Select-String ingress
```

### Linux/macOS:
```bash
kubectl get svc -A | grep ingress
```

### Portable:
```bash
kubectl get svc -A | findstr ingress
```

---

# 🧩 4. Find Namespace of Any Pod

```bash
kubectl get pods -A | findstr ingress
```

Result example:

```
ingress-nginx   ingress-nginx-controller-9cc49f96f-7rllc   1/1   Running
```

→ Namespace = `ingress-nginx`.

---

# 🧩 5. List All IngressClasses

```bash
kubectl get ingressclass
```

### Show full config:

```bash
kubectl get ingressclass nginx -o yaml
```

This tells you:

- the class name  
- the controller identifier  
- whether it is the default class  
- metadata/labels  

Example:

```yaml
spec:
  controller: k8s.io/ingress-nginx
```

---

# 🧩 6. Find the Ingress Controller Service

```bash
kubectl get svc -n ingress-nginx
```

Expected name:

```
ingress-nginx-controller
```

---

# 🧩 7. Find the Ingress Controller Deployment

```bash
kubectl get deployment -n ingress-nginx
```

---

# 🧩 8. Find Which IngressClass an Ingress Uses

```bash
kubectl describe ingress myapp-ingress
```

Look for:

```
ingressClassName: nginx
```

---

# 🧩 9. Summary Table

| Goal | PowerShell | Linux/macOS | Works Everywhere |
|------|------------|-------------|------------------|
| Find deployment namespace | `Select-String` | `grep` | `findstr` |
| Find service namespace | `Select-String` | `grep` | `findstr` |
| Find pod namespace | `Select-String` | `grep` | `findstr` |
| List all namespaces | `kubectl get ns` | same | same |
| See IngressClass | `-o yaml` | same | same |

---

# 🎯 Final Reminder

**You never guess service names, controller names, or namespaces.  
You always discover them with:**

```
kubectl get <resource> -A | findstr <keyword>
```

This works 100% of the time in every environment.
