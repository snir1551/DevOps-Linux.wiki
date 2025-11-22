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