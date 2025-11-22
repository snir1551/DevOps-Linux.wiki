# Kubernetes + Minikube Full Guide

## 1. Start Minikube

```
minikube start --driver=docker
```

Check nodes:

```
kubectl get nodes
```

---

## 2. Viewing Cluster Resources

List pods:

```
kubectl get pods
```

List namespaces:

```
kubectl get namespaces
```

List services:

```
kubectl get svc
```

---

## 3. Running a Simple Pod

Run an nginx pod:

```
kubectl run hello --image=nginx --port=80
```

Check pods:

```
kubectl get pods
```

Delete the pod:

```
kubectl delete pod hello
```

---

## 4. Exposing a Pod With a Service

Expose the pod:

```
kubectl expose pod hello --type=NodePort --port=80
```

Check services:

```
kubectl get svc
```

Open in browser:

```
minikube service hello --url
```

Delete service:

```
kubectl delete svc hello
```

---

## 5. Creating a Deployment (YAML)

### Create `myapp-deployment.yaml`:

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
          image: myapp:latest
          ports:
            - containerPort: 80
```

> Replace `myapp:latest` with `nginx:1.27` if you don’t have your own image.

### Apply:

```
kubectl apply -f myapp-deployment.yaml
```

### Check:

```
kubectl get deployments
kubectl get pods
kubectl describe deployment myapp-deployment
```

### Delete:

```
kubectl delete deployment myapp-deployment
```

---

## 6. Deleting Resources (General)

Delete pod:

```
kubectl delete pod <name>
```

Delete service:

```
kubectl delete svc <name>
```

Delete all:

```
kubectl delete all --all
```

---

## 7. Switching Between Minikube and AKS

View contexts:

```
kubectl config get-contexts
```

Switch to Minikube:

```
kubectl config use-context minikube
```

Switch to AKS:

```
kubectl config use-context aks-cluster-dev
```

Check current:

```
kubectl config current-context
```

---

## 8. Stopping / Resetting Minikube

```
minikube stop
minikube delete
```

---

# Kubernetes Deployment – Full Summary

## 📦 What Is a Deployment?

A Deployment manages Pods in Kubernetes:

- Manages creation and restart of Pods  
- Maintains replica count  
- Self-healing  
- Rolling updates  
- Rollbacks  

---

## 🧩 Deployment Structure

### 1. `apiVersion` + `kind`

```
apiVersion: apps/v1
kind: Deployment
```

---

### 2. `metadata`

```
metadata:
  name: myapp-deployment
```

This is the **Deployment name**.

---

### 3. `spec`

#### ✔ replicas

```
replicas: 2
```

How many Pods to run.

---

#### ✔ selector

```
selector:
  matchLabels:
    app: myapp
```

Tells Kubernetes which Pods belong to the Deployment.  
Must match template labels.

---

#### ✔ template

Defines **how Pods are created**:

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

### Template contains:

#### 🟦 metadata.labels  
Must match the selector.

#### 🟩 spec  
Defines the Pod:

- containers  
- image  
- ports  
- env  
- resources  
- probes  
- volumes  
- security  
- initContainers  
- affinity / tolerations  
- etc.

---

## 🧠 Why Both `selector` and `template`?

- `selector` = which Pods to manage  
- `template` = how to create those Pods  

If they don’t match → Deployment doesn’t recognize its own Pods.

---

## 🔍 Deployment Behavior

- Self-healing  
- Rolling updates  
- Scaling  
- Rollbacks:

```
kubectl rollout undo deployment myapp-deployment
```

---

## 🧪 Applying a Deployment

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

## 🗑 Deleting a Deployment

```
kubectl delete deployment myapp-deployment
```

---

## TL;DR

- Deployment = Pod manager  
- selector = which Pods belong to it  
- template = how Pods look  
- labels in template **must match** selector  
- metadata.name != label  
- template.spec = containers, ports, env, etc.  