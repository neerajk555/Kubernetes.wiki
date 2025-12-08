## Overview
In this lab, you'll learn how to create a basic Kubernetes Pod running nginx using a manifest file. This is a beginner-friendly guide that will walk you through each step.

## What is a Pod?
A Pod is the smallest deployable unit in Kubernetes. It represents a single instance of a running process in your cluster and can contain one or more containers.

## Prerequisites
- Kubernetes cluster (minikube, kind, or any K8s cluster)
- kubectl CLI installed and configured
- Basic understanding of YAML syntax

---

## Lab Steps

### Step 1: Verify Your Kubernetes Cluster

First, let's make sure your Kubernetes cluster is running and accessible.

```bash
kubectl cluster-info
```

**Expected Output:**
You should see information about your Kubernetes control plane and services.

```bash
kubectl get nodes
```

**Expected Output:**
You should see at least one node in "Ready" status.

---

### Step 2: Create a Working Directory

Create a directory to organize your lab files.

```bash
# Windows (cmd)
mkdir k8s-lab
cd k8s-lab

# Linux/Mac
mkdir -p k8s-lab
cd k8s-lab
```

---

### Step 3: Create the Pod Manifest File

Create a new file named `nginx-pod.yaml` with the following content:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    environment: learning
spec:
  containers:
  - name: nginx-container
    image: nginx:latest
    ports:
    - containerPort: 80
```

**Understanding the Manifest:**

- `apiVersion: v1` - The API version for Pod resources
- `kind: Pod` - Specifies that we're creating a Pod
- `metadata:` - Contains information about the Pod
  - `name: nginx-pod` - The name of our Pod
  - `labels:` - Key-value pairs to organize and select objects
- `spec:` - Defines the desired state of the Pod
  - `containers:` - List of containers in the Pod
    - `name: nginx-container` - Name of the container
    - `image: nginx:latest` - Docker image to use
    - `ports:` - Ports to expose from the container
      - `containerPort: 80` - nginx listens on port 80

---

### Step 4: Apply the Manifest File

Now, let's create the Pod in your Kubernetes cluster:

```bash
kubectl apply -f nginx-pod.yaml
```

**Expected Output:**
```
pod/nginx-pod created
```

**What just happened?**
The `kubectl apply` command reads your YAML file and creates the resources defined in it on your Kubernetes cluster.

---

### Step 5: Verify the Pod is Running

Check the status of your Pod:

```bash
kubectl get pods
```

**Expected Output:**
```
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          30s
```

**Status Meanings:**
- `ContainerCreating` - Kubernetes is pulling the image and starting the container
- `Running` - The Pod is up and running
- `Error` or `CrashLoopBackOff` - Something went wrong (check logs)

**To watch the Pod status in real-time:**
```bash
kubectl get pods -w
```
(Press Ctrl+C to exit watch mode)

---

### Step 6: Get Detailed Pod Information

View detailed information about your Pod:

```bash
kubectl describe pod nginx-pod
```

**What to look for:**
- Pod IP address
- Container status
- Events (shows what happened during Pod creation)
- Image pull status

---

### Step 7: View Pod Logs

Check the nginx container logs:

```bash
kubectl logs nginx-pod
```

**Expected Output:**
You should see nginx startup logs.

**For continuous log streaming:**
```bash
kubectl logs -f nginx-pod
```
(Press Ctrl+C to stop)

---

### Step 8: Access the Nginx Pod

There are several ways to access your nginx Pod:

#### Option A: Port Forwarding (Easiest for testing)

```bash
kubectl port-forward pod/nginx-pod 8080:80
```

Now open your browser and navigate to: `http://localhost:8080`

You should see the "Welcome to nginx!" page.

**Press Ctrl+C in the terminal to stop port forwarding.**

#### Option B: Execute Commands Inside the Pod

```bash
kubectl exec nginx-pod -- curl localhost:80
```

**Expected Output:**
HTML content of the nginx welcome page.

#### Option C: Interactive Shell Access

```bash
kubectl exec -it nginx-pod -- /bin/bash
```

This opens an interactive bash shell inside the container. You can explore the container filesystem.

To exit: type `exit` and press Enter.

---

### Step 9: View the Pod YAML from Kubernetes

See how Kubernetes stores your Pod configuration:

```bash
kubectl get pod nginx-pod -o yaml
```

**Notice:**
Kubernetes adds many additional fields that you didn't specify in your original manifest.

**To see it in JSON format:**
```bash
kubectl get pod nginx-pod -o json
```

---

### Step 10: Update Pod Labels

You can add or modify labels on a running Pod:

```bash
kubectl label pod nginx-pod version=1.0
```

**Verify the label was added:**
```bash
kubectl get pod nginx-pod --show-labels
```

---

### Step 11: Filter Pods by Labels

List Pods with specific labels:

```bash
kubectl get pods -l app=nginx
```

```bash
kubectl get pods -l environment=learning
```

---

### Step 12: Clean Up

When you're done, delete the Pod:

```bash
kubectl delete pod nginx-pod
```

**Expected Output:**
```
pod "nginx-pod" deleted
```

**Verify deletion:**
```bash
kubectl get pods
```

**Alternative deletion methods:**
```bash
# Delete using the manifest file
kubectl delete -f nginx-pod.yaml

# Delete all pods with a specific label
kubectl delete pods -l app=nginx
```

---

## Common Issues and Troubleshooting

### Issue 1: Pod Status is "ImagePullBackOff"
**Cause:** Kubernetes cannot pull the Docker image.

**Solution:**
- Check your internet connection
- Verify the image name is correct
- Check if you need to authenticate to a private registry

### Issue 2: Pod Status is "CrashLoopBackOff"
**Cause:** The container starts but immediately crashes.

**Solution:**
```bash
kubectl logs nginx-pod
kubectl describe pod nginx-pod
```
Review logs and events to identify the issue.

### Issue 3: Pod is Stuck in "Pending" Status
**Cause:** No node has enough resources to run the Pod.

**Solution:**
```bash
kubectl describe pod nginx-pod
```
Look at the Events section for scheduling issues.

---

## Quick Reference Commands

| Command | Description |
|---------|-------------|
| `kubectl apply -f <file>` | Create/update resources from a file |
| `kubectl get pods` | List all Pods |
| `kubectl get pod <name>` | Get specific Pod |
| `kubectl describe pod <name>` | Show detailed Pod information |
| `kubectl logs <pod-name>` | View Pod logs |
| `kubectl logs -f <pod-name>` | Stream Pod logs |
| `kubectl exec <pod> -- <command>` | Execute command in Pod |
| `kubectl exec -it <pod> -- /bin/bash` | Interactive shell |
| `kubectl port-forward pod/<name> <local>:<remote>` | Forward port to local machine |
| `kubectl delete pod <name>` | Delete a Pod |
| `kubectl get pods -o wide` | List Pods with more details |
| `kubectl get pods --watch` | Watch Pod status changes |

---

## Practice Exercises

### Exercise 1: Create a Custom Nginx Pod
Modify the manifest to:
- Change the Pod name to `my-web-server`
- Add a label `tier: frontend`
- Use a specific nginx version: `nginx:1.21`

### Exercise 2: Multiple Containers (Advanced)
Try creating a Pod with two containers - this is called a "multi-container Pod" or "sidecar pattern."

### Exercise 3: Resource Limits
Add resource requests and limits to your Pod:
```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"
  limits:
    memory: "128Mi"
    cpu: "500m"
```

---

## Next Steps

After mastering basic Pods, explore:
1. **Deployments** - Manage multiple replicas of Pods
2. **Services** - Expose Pods to network traffic
3. **ConfigMaps** - Externalize configuration
4. **Secrets** - Manage sensitive information
5. **Health Checks** - Add liveness and readiness probes

---

## Additional Resources

- [Official Kubernetes Pods Documentation](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [YAML Syntax Guide](https://yaml.org/spec/1.2/spec.html)

---

## Summary

Congratulations! 🎉 You've successfully:
- ✅ Created a Pod manifest file
- ✅ Deployed a Pod to Kubernetes
- ✅ Verified Pod status and health
- ✅ Accessed the application running in the Pod
- ✅ Viewed logs and executed commands
- ✅ Cleaned up resources

You now understand the basics of Kubernetes Pods and how to work with manifest files!
