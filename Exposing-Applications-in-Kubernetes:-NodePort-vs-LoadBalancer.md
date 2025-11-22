# Exposing Applications in Kubernetes: NodePort vs LoadBalancer

## 1. NodePort

### What is NodePort?

- Exposes the Service on a **high port (30000–32767)** on each node.
- Access pattern: `NodeIP:NodePort`
- Common for:
  - Local clusters (Minikube)
  - Internal debugging
- Rarely used directly in production.

---

### Example: NodePort Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: NodePort
  selector:
    app: myapp
  ports:
    - port: 80        # Service port (inside cluster)
      targetPort: 80  # Container port (in the Pod)
      nodePort: 30080 # External port on the node
```

Apply:

```bash
kubectl apply -f myapp-service.yaml
kubectl get svc myapp-service
```

---

### Accessing NodePort (Minikube)

#### Option A – Recommended (works with Docker driver):

```bash
minikube service myapp-service --url
```

- Minikube opens a tunnel and prints a URL like:
  - `http://127.0.0.1:XXXXX`
- Open that URL in your browser.

#### Option B – Direct Node IP (may not work with Docker driver):

```bash
minikube ip   # for example: 192.168.49.2
```

Then:

```text
http://192.168.49.2:30080
```

> Note: With `--driver=docker` on Windows this often **does not work** directly from the browser,
> because the node IP is inside Docker’s virtual network.  
> In that case, always use `minikube service`.

---

## 2. LoadBalancer

### What is LoadBalancer?

- In a real cloud cluster (AKS / GKE / EKS):
  - Creates a **real cloud Load Balancer** with a **public IP**.
  - External access pattern: `http://<PUBLIC-IP>:<PORT>`
- In Minikube:
  - There is no real cloud LB.
  - Minikube simulates it via `minikube tunnel` and usually exposes it as `127.0.0.1`.

---

### Example: LoadBalancer Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: LoadBalancer
  selector:
    app: myapp
  ports:
    - port: 8080      # External Service port (what clients use)
      targetPort: 80  # Container port (in the Pod)
      nodePort: 30080 # Optional: nodePort used behind the scenes
```

Apply:

```bash
kubectl apply -f myapp-service.yaml
kubectl get svc myapp-service
```

Initially you’ll see:

```text
EXTERNAL-IP   <pending>
```

---

### Accessing LoadBalancer (Minikube)

1. Run tunnel (in a separate terminal):

```bash
minikube tunnel
```

> Keep this terminal **open** – closing it will drop the tunnel.

2. Check the Service again:

```bash
kubectl get svc myapp-service
```

You should now see something like:

```text
NAME            TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)         AGE
myapp-service   LoadBalancer   10.105.54.59   127.0.0.1     8080:30080/TCP  ...
```

3. Access in browser:

```text
http://127.0.0.1:8080
```

> On Windows, ports **below 1024** (like `80`) may fail due to OS permissions,  
> so using `port: 8080` is safer for LoadBalancer in Minikube.

---

### Accessing LoadBalancer (AKS / real cloud)

In AKS you don’t use `minikube tunnel`.

1. Apply the same `type: LoadBalancer` Service.
2. Run:

```bash
kubectl get svc myapp-service
```

You’ll get a real public IP in `EXTERNAL-IP`, for example:

```text
EXTERNAL-IP   20.35.18.66
```

Then access:

```text
http://20.35.18.66:8080
```

(or port 80 if that’s what you defined).

---

## 3. NodePort vs LoadBalancer – Summary

| Feature             | NodePort                           | LoadBalancer                                 |
|---------------------|------------------------------------|----------------------------------------------|
| Exposed on          | Node IP + high port (30000–32767) | Public IP (cloud) or 127.0.0.1 (Minikube)   |
| Typical use         | Local/dev, debugging              | Real external traffic, production           |
| In Minikube         | `minikube service` recommended     | `minikube tunnel` required                  |
| In AKS              | Rarely used directly              | Standard pattern (often behind Ingress)     |
| Needs cloud LB      | ❌ No                              | ✅ Yes (AKS/GKE/EKS)                         |

---

## 4. When to Use What?

- **Local learning with Minikube:**
  - Start with **NodePort** + `minikube service`.
  - Practice **LoadBalancer** + `minikube tunnel` to mimic AKS behavior.

- **Real cluster in AKS:**
  - Use **LoadBalancer** or (even better) **Ingress + ClusterIP** behind it.