# Debugging Pods & Containers

## 1. Get Pod Name

```
kubectl get pods
```

---

## 2. Enter a Pod

```
kubectl exec -it <pod-name> -- sh
```

Example:

```
kubectl exec -it myapp-deployment-7447b89fcb-5r5vx -- sh
```

---

## 3. Useful Commands Inside Pod

### Files & directories
```
ls
ls -la
pwd
```

### Processes
```
ps aux
```

### Environment variables
```
printenv
```

### Linux info
```
cat /etc/os-release
```

### View configuration
```
cat /etc/nginx/nginx.conf
```

### Networking
```
curl localhost
curl 127.0.0.1
```

### Logs inside container
```
cat /var/log/nginx/access.log
cat /var/log/nginx/error.log
```

---

## 4. Logs from Outside

```
kubectl logs <pod-name>
kubectl logs <pod-name> -c <container-name>
```

---

## 5. Troubleshooting Rollouts

```
kubectl rollout status deployment myapp-deployment
kubectl rollout history deployment myapp-deployment
kubectl rollout undo deployment myapp-deployment
```