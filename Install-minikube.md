# Install Minikube (Windows + Chocolatey)

## 1. Install Kubernetes CLI and Minikube

```
choco install -y kubernetes-cli
choco install -y minikube
```

## 2. Start Minikube Using Docker

```
minikube start --driver=docker
```

## 3. Verify That Minikube Is Running

```
kubectl get nodes
```

## 4. List All Kubernetes Contexts

```
kubectl config get-contexts
```

## 5. Switch to Minikube

```
kubectl config use-context minikube
```

## 6. Switch to AKS Cluster (example: aks-cluster-dev)

```
kubectl config use-context aks-cluster-dev
```