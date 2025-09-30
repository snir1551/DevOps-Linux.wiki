# Kubernetes (K8s)

Kubernetes (short: **K8s**) is an open-source platform for managing and running containerized applications.  
You can think of it as an “operating system for the cloud” – it automatically organizes, runs, and maintains your containers.

---

## What does it actually do?
1. **Container management** – Kubernetes takes your containers (like those built with Docker) and makes sure they run properly on your servers.  
2. **Scaling** – If traffic grows, Kubernetes can start more replicas of your app; when traffic is low, it shuts them down to save resources.  
3. **Self-healing** – If a container crashes, Kubernetes will automatically restart it.  
4. **Load balancing** – Distributes requests across replicas so the app stays stable and fast.  
5. **Configuration and secrets management** – Lets you securely store passwords, API keys, and config files.  

---

## Key Concepts
- **Pod** – The smallest unit of deployment. Usually holds one container, or a few tightly coupled containers.  
- **Node** – A server (physical or virtual) where Pods run.  
- **Cluster** – A group of Nodes managed together.  
- **Deployment** – Defines how Pods should run (number of replicas, update strategy, etc.).  
- **Service** – A stable endpoint to access Pods, even if the underlying Pods change.  

---

## Why use Kubernetes?
- Simplifies managing large systems with many services.  
- Saves time and money by automating routine tasks.  
- Ensures consistency across dev, test, and production environments.  
- Very popular in DevOps and cloud environments (AWS, Azure, Google Cloud, etc. all offer managed Kubernetes services).  


### Example YAML (Deployment)

```
apiVersion: apps/v1        # Tells Kubernetes which API version this object uses
kind: Deployment           # The type of resource we are creating (here: Deployment)
metadata:                  # Metadata = information about the resource
  name: my-app             # The name of this Deployment (must be unique in the namespace)
  labels:                  # Labels = tags used to organize and select resources
    app: my-app            # A label with key "app" and value "my-app"
spec:                      # Specification = what we want Kubernetes to create and manage
  replicas: 3              # Run 3 identical copies (replicas) of the Pod
  selector:                # How Kubernetes finds which Pods belong to this Deployment
    matchLabels:           # Match Pods that have the following labels:
      app: my-app          # Only Pods with label "app: my-app" are managed
  template:                # Template for the Pods that this Deployment will create
    metadata:              # Metadata for each Pod
      labels:              # Labels to attach to each Pod
        app: my-app        # Each Pod will get this label
    spec:                  # Pod specification (what’s inside the Pod)
      containers:          # List of containers that will run inside the Pod
      - name: my-app-container   # The container’s name (internal reference)
        image: nginx:latest      # The Docker image to use (here: Nginx latest version)
        ports:                   # Ports that the container exposes
        - containerPort: 80      # This container listens on port 80 (HTTP)

```

1. apiVersion – Defines which API version to use (e.g., v1, apps/v1).

2. kind – Specifies the type of resource (Pod, Service, Deployment, etc.).

3. metadata – Contains identifying data like the resource name and labels.

4. spec – Describes the desired state (replicas, container image, ports, etc.).