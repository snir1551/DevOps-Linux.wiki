# Minikube Setup & Basics

## 1. Start Minikube

```
minikube start --driver=docker
```

Verify the cluster:

```
kubectl get nodes
```

---

## 2. Viewing Cluster Resources

```
kubectl get pods
kubectl get namespaces
kubectl get svc
```

---

## 3. Running a Simple Pod

```
kubectl run hello --image=nginx --port=80
kubectl get pods
kubectl delete pod hello
```

---

## 4. Exposing a Pod With a Service

```
kubectl expose pod hello --type=NodePort --port=80
kubectl get svc
minikube service hello --url
kubectl delete svc hello
```

---

## 5. Switching Between Minikube and AKS

```
kubectl config get-contexts
kubectl config use-context minikube
kubectl config use-context aks-cluster-dev
kubectl config current-context
```

---

## 6. Stop / Reset Minikube

```
minikube stop
minikube delete
```