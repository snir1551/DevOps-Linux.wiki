# Working With Minikube (Basics Guide)

## 1. Start Minikube

```
minikube start --driver=docker
```

Verify the cluster is running:

```
kubectl get nodes
```

---

## 2. Viewing Cluster Resources

List all pods:

```
kubectl get pods
```

List all namespaces:

```
kubectl get namespaces
```

List all services:

```
kubectl get svc
```

---

## 3. Running Your First Pod

Run an nginx pod:

```
kubectl run hello --image=nginx --port=80
```

Check pod status:

```
kubectl get pods
```

---

## 4. Exposing a Pod With a Service

Expose the `hello` pod:

```
kubectl expose pod hello --type=NodePort --port=80
```

Check the service:

```
kubectl get svc
```

Open the service in browser:

```
minikube service hello --url
```

---

## 5. Creating a Deployment (YAML)

Apply deployment:

```
kubectl apply -f myapp-deployment.yaml
```

Apply service:

```
kubectl apply -f myapp-service.yaml
```

Check resources:

```
kubectl get deployments
kubectl get pods
kubectl get svc
```

---

## 6. Deleting Resources

Delete a pod:

```
kubectl delete pod hello
```

Delete a deployment:

```
kubectl delete deployment myapp
```

Delete a service:

```
kubectl delete svc myapp-service
```

Delete everything in the namespace:

```
kubectl delete all --all
```

---

## 7. Checking Existing Services

List all services:

```
kubectl get svc
```

Example output:

```
NAME             TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
hello            NodePort    10.96.120.55    <none>        80:31234/TCP   10m
myapp-service    NodePort    10.96.34.12     <none>        80:30080/TCP   5m
```

Delete a specific service:

```
kubectl delete svc hello
```

---

## 8. Switching Between Minikube and AKS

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

Check the current context:

```
kubectl config current-context
```

---

## 9. Stopping and Resetting Minikube

Stop cluster:

```
minikube stop
```

Delete Minikube:

```
minikube delete
```







# Kubernetes Deployment – Full Summary

## 📦 What Is a Deployment?

A **Deployment** manages Pods in Kubernetes.  
It provides:

- Creation and management of Pods
- Maintaining a desired number of replicas
- Self-healing (if a Pod dies, a new one is created)
- Rolling updates (update without downtime)
- Rollbacks (go back to previous version easily)

---

## 🧩 Deployment Structure

### 1. `apiVersion` and `kind`

```
apiVersion: apps/v1
kind: Deployment
```

Defines the object type: a Deployment.

---

### 2. `metadata`

```
metadata:
  name: myapp-deployment
```

This is the **name of the Deployment**, not the Pod name and not the label.

---

### 3. `spec`

The core of the Deployment.

#### ✔ `replicas`

```
replicas: 2
```

How many Pods to run.

---

#### ✔ `selector`

```
selector:
  matchLabels:
    app: myapp
```

Defines **which Pods belong to this Deployment**.  
Any Pod containing the label `app: myapp` will be managed by it.

**Must match the labels in the template.**

---

#### ✔ `template`

Defines **how Pods should be created**.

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

##### The template contains:

### 🟦 A) `metadata.labels`

Labels that Kubernetes uses to identify Pods.  
These labels must match the selector.

### 🟩 B) `spec` (Pod spec)

Defines what runs inside the Pod:

- containers
- image
- ports
- environment variables (env)
- resources (CPU / memory)
- readiness & liveness probes
- volumes
- commands/args
- securityContext
- initContainers
- affinity / tolerations
- service account
- and more…

This is the **recipe** for building Pods.

---

## 🧠 Why Do We Need Both `selector` and `template`?

Because:

- `selector` = which Pods to manage  
- `template` = how to create the Pods  

If they don’t match →  
the Deployment doesn't recognize its own Pods →  
Kubernetes may keep creating Pods endlessly.

---

## 🔍 Deployment Behavior

- If a Pod fails → a new one is created  
- Updating the image → triggers a rolling update  
- Changing replicas → scales Pods up/down  
- Rollback example:

```
kubectl rollout undo deployment myapp-deployment
```

---

## 🧪 Applying a Deployment

```
kubectl apply -f myapp-deployment.yaml
```

Check status:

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

All Pods created by it will be removed automatically.

---

## TL;DR (Short Version)

- Deployment = Pod manager
- selector = which Pods belong to it
- template = how Pods should look
- Labels in template **must match** selector
- metadata.name = Deployment name (does **not** need to match label)
- template.spec = container configs (image, ports, env…)
