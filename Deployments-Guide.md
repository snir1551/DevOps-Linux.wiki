# Deployments in Kubernetes

## 📦 What Is a Deployment?

A Deployment manages Pods and provides:

- Pod creation  
- Replica control  
- Self-healing  
- Rolling updates  
- Rollbacks  

---

## 🧩 Deployment Structure

### apiVersion & kind

```
apiVersion: apps/v1
kind: Deployment
```

---

### metadata

```
metadata:
  name: myapp-deployment
```

---

### spec

#### replicas

```
replicas: 2
```

#### selector

```
selector:
  matchLabels:
    app: myapp
```

#### template

```
template:
  metadata:
    labels:
      app: myapp
  spec:
    containers:
      - name: myapp-container
        image: myapp:latest
        ports:
          - containerPort: 80
```

---

## 🧠 selector vs template

- selector → which Pods belong to the Deployment  
- template → how Pods are created  

They must match to avoid infinite Pod creation.

---

## 🧪 Apply & Check

Apply:

```
kubectl apply -f myapp-deployment.yaml
```

Check:

```
kubectl get deployments
kubectl get pods
kubectl describe deployment myapp-deployment
```

---

## 🗑 Delete Deployment

```
kubectl delete deployment myapp-deployment
```

---

## Rollouts

```
kubectl rollout status deployment myapp-deployment
kubectl rollout history deployment myapp-deployment
kubectl rollout undo deployment myapp-deployment
```

---

## TL;DR

- Deployment = Pod manager  
- selector must match template labels  
- template.spec defines the Pod (image, ports, env…) 