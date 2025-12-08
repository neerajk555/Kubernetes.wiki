## Overview
In this lab, you'll learn how to create a basic nginx Pod and expose it internally within your Kubernetes cluster using a ClusterIP Service. This is perfect for beginners who want to understand how Pods communicate with each other in Kubernetes.

## What is a ClusterIP Service?
A **ClusterIP Service** is the default Kubernetes Service type. It exposes the Pod on an internal IP address within the cluster. This means:
- ✅ Other Pods in the cluster can access it
- ❌ It's NOT accessible from outside the cluster
- 🎯 Perfect for internal microservices communication

## Prerequisites
- Kubernetes cluster (minikube, kind, or any K8s cluster)
- kubectl CLI installed and configured
- Basic understanding of YAML syntax

---

## Lab Architecture

```
┌─────────────────────────────────────────┐
│         Kubernetes Cluster              │
│                                         │
│  ┌──────────────┐    ┌──────────────┐  │
│  │  nginx-pod   │◄───│   Service    │  │
│  │  (Pod)       │    │  (ClusterIP) │  │
│  │  Port: 80    │    │  Port: 80    │  │
│  └──────────────┘    └──────────────┘  │
│                            ▲            │
│                            │            │
│                      ┌──────────────┐   │
│                      │  Test Pod    │   │
│                      │  (Client)    │   │
│                      └──────────────┘   │
└─────────────────────────────────────────┘
```

---

## Lab Steps

### Step 1: Verify Your Kubernetes Cluster

Make sure your cluster is ready:

```bash
kubectl cluster-info
kubectl get nodes
```

**Expected Output:**
You should see your nodes in "Ready" status.

---

### Step 2: Create the Nginx Pod Manifest

Create a file named `nginx-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    tier: backend
spec:
  containers:
  - name: nginx-container
    image: nginx:latest
    ports:
    - containerPort: 80
      name: http
```

**Understanding the Manifest:**

- `metadata.labels` - Labels are crucial! The Service will use these to find the Pod
  - `app: nginx` - Application identifier
  - `tier: backend` - Categorizes the Pod
- `spec.containers.ports`
  - `containerPort: 80` - nginx listens on port 80
  - `name: http` - Optional name for the port (good practice)

**💡 Key Point:** Labels are how Services discover and route traffic to Pods!

---

### Step 3: Create the ClusterIP Service Manifest

Create a file named `nginx-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

**Understanding the Service Manifest:**

- `type: ClusterIP` - Creates an internal cluster IP (default type)
- `selector:` - How the Service finds Pods
  - `app: nginx` - Matches Pods with label `app=nginx`
- `ports:` - Port configuration
  - `port: 80` - Port exposed by the Service
  - `targetPort: 80` - Port on the Pod container
  - `protocol: TCP` - Network protocol

**How it works:**
```
External Request → Service (port 80) → Pod (targetPort 80)
```

---

### Step 4: Deploy the Pod

Apply the Pod manifest:

```bash
kubectl apply -f nginx-pod.yaml
```

**Expected Output:**
```
pod/nginx-pod created
```

**Verify the Pod is running:**
```bash
kubectl get pods
```

**Expected Output:**
```
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          10s
```

**Get more details:**
```bash
kubectl get pods -o wide
```

Note the Pod's IP address - you'll see it's an internal cluster IP.

---

### Step 5: Deploy the ClusterIP Service

Apply the Service manifest:

```bash
kubectl apply -f nginx-service.yaml
```

**Expected Output:**
```
service/nginx-service created
```

**Verify the Service:**
```bash
kubectl get services
```

**Expected Output:**
```
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
kubernetes      ClusterIP   10.96.0.1       <none>        443/TCP   5d
nginx-service   ClusterIP   10.100.200.50   <none>        80/TCP    5s
```

**Alternative command:**
```bash
kubectl get svc
```
(`svc` is short for `service`)

---

### Step 6: Inspect the Service Details

Get detailed information about the Service:

```bash
kubectl describe service nginx-service
```

**What to look for:**

```
Name:              nginx-service
Namespace:         default
Labels:            <none>
Annotations:       <none>
Selector:          app=nginx
Type:              ClusterIP
IP:                10.100.200.50
Port:              <unset>  80/TCP
TargetPort:        80/TCP
Endpoints:         172.17.0.5:80
```

**Key Fields:**
- `Selector: app=nginx` - How it finds Pods
- `IP: 10.100.200.50` - The ClusterIP (internal IP)
- `Endpoints: 172.17.0.5:80` - The actual Pod IP and port
- `Type: ClusterIP` - Service type

---

### Step 7: Check Service Endpoints

Verify the Service found your Pod:

```bash
kubectl get endpoints nginx-service
```

**Expected Output:**
```
NAME            ENDPOINTS         AGE
nginx-service   172.17.0.5:80     2m
```

**What are Endpoints?**
Endpoints are the actual IP addresses and ports of Pods that match the Service selector. If this is empty, your Service can't find any matching Pods!

---

### Step 8: Test the Service (Method 1 - From Another Pod)

Create a temporary test Pod to access the Service:

```bash
kubectl run test-pod --image=busybox --rm -it --restart=Never -- sh
```

**This command:**
- Creates a temporary Pod named `test-pod`
- Uses the `busybox` image (lightweight Linux)
- `--rm` - Automatically deletes the Pod when you exit
- `-it` - Interactive terminal
- `-- sh` - Runs a shell

**Inside the test Pod, run:**

```sh
wget -qO- http://nginx-service
```

**or**

```sh
wget -qO- http://nginx-service.default.svc.cluster.local
```

**Expected Output:**
You'll see the HTML of the nginx welcome page!

**Understanding the DNS names:**
- `nginx-service` - Short name (works within same namespace)
- `nginx-service.default` - Service name + namespace
- `nginx-service.default.svc.cluster.local` - Fully qualified domain name (FQDN)

**To exit the test Pod:**
```sh
exit
```

---

### Step 9: Test the Service (Method 2 - Using ClusterIP)

Get the ClusterIP address:

```bash
kubectl get service nginx-service -o jsonpath='{.spec.clusterIP}'
```

Create another test Pod and curl the IP directly:

```bash
kubectl run test-pod --image=curlimages/curl --rm -it --restart=Never -- sh
```

**Inside the Pod:**
```sh
curl http://<CLUSTER-IP>
```

Replace `<CLUSTER-IP>` with the IP from the previous command (e.g., `10.100.200.50`).

**Type `exit` to leave the Pod.**

---

### Step 10: Test the Service (Method 3 - Port Forwarding)

For testing from your local machine:

```bash
kubectl port-forward service/nginx-service 8080:80
```

**Now open your browser:**
Navigate to `http://localhost:8080`

You should see the "Welcome to nginx!" page.

**💡 Note:** Port forwarding is for testing only. In production, use proper ingress or LoadBalancer services for external access.

**Press Ctrl+C to stop port forwarding.**

---

### Step 11: View Service and Pod Labels

Understanding how the Service finds the Pod:

**Check Pod labels:**
```bash
kubectl get pod nginx-pod --show-labels
```

**Expected Output:**
```
NAME        READY   STATUS    RESTARTS   AGE   LABELS
nginx-pod   1/1     Running   0          5m    app=nginx,tier=backend
```

**Check what Pods the Service selects:**
```bash
kubectl get pods -l app=nginx
```

This shows all Pods with the label `app=nginx` - these are the Pods the Service will route traffic to.

---

### Step 12: Test Service Discovery with nslookup

Create a test Pod with DNS tools:

```bash
kubectl run test-dns --image=busybox --rm -it --restart=Never -- sh
```

**Inside the Pod, test DNS resolution:**

```sh
nslookup nginx-service
```

**Expected Output:**
```
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local

Name:      nginx-service
Address 1: 10.100.200.50 nginx-service.default.svc.cluster.local
```

This confirms Kubernetes DNS is working and the Service is discoverable!

**Type `exit` to leave.**

---

### Step 13: Scale by Adding More Pods

Let's see how Services work with multiple Pods. Create a second nginx Pod:

Create `nginx-pod-2.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod-2
  labels:
    app: nginx
    tier: backend
spec:
  containers:
  - name: nginx-container
    image: nginx:latest
    ports:
    - containerPort: 80
```

**Apply it:**
```bash
kubectl apply -f nginx-pod-2.yaml
```

**Check endpoints again:**
```bash
kubectl get endpoints nginx-service
```

**Expected Output:**
```
NAME            ENDPOINTS                     AGE
nginx-service   172.17.0.5:80,172.17.0.6:80   10m
```

Now you have TWO endpoints! The Service will load balance between them.

---

### Step 14: View Service in YAML Format

See the complete Service configuration:

```bash
kubectl get service nginx-service -o yaml
```

**To save it to a file:**
```bash
kubectl get service nginx-service -o yaml > nginx-service-backup.yaml
```

---

### Step 15: Create All Resources in One File (Advanced)

You can combine both Pod and Service in one file using `---` separator:

Create `nginx-complete.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    tier: backend
spec:
  containers:
  - name: nginx-container
    image: nginx:latest
    ports:
    - containerPort: 80
      name: http
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

**Apply both resources at once:**
```bash
kubectl apply -f nginx-complete.yaml
```

---

### Step 16: Monitor Service Traffic (Optional)

Watch the Service in real-time:

```bash
kubectl get service nginx-service --watch
```

**In another terminal, describe the Service repeatedly:**
```bash
kubectl describe service nginx-service
```

---

### Step 17: Clean Up Resources

Delete the Service:

```bash
kubectl delete service nginx-service
```

Delete the Pods:

```bash
kubectl delete pod nginx-pod
kubectl delete pod nginx-pod-2
```

**Or delete everything using the manifest files:**
```bash
kubectl delete -f nginx-pod.yaml
kubectl delete -f nginx-service.yaml
```

**Or delete using the combined file:**
```bash
kubectl delete -f nginx-complete.yaml
```

**Verify deletion:**
```bash
kubectl get pods
kubectl get services
```

---

## Common Issues and Troubleshooting

### Issue 1: Service Has No Endpoints

**Symptom:**
```bash
kubectl get endpoints nginx-service
```
Shows no endpoints or `<none>`.

**Cause:** Service selector doesn't match any Pod labels.

**Solution:**
```bash
# Check Service selector
kubectl get service nginx-service -o jsonpath='{.spec.selector}'

# Check Pod labels
kubectl get pods --show-labels

# Make sure they match!
```

### Issue 2: Cannot Access Service from Test Pod

**Symptom:** `wget` or `curl` fails with connection timeout.

**Possible Causes:**
1. Pod not running: `kubectl get pods`
2. Service not created: `kubectl get services`
3. Network policy blocking traffic
4. Pod not ready: `kubectl describe pod nginx-pod`

**Solution:**
```bash
kubectl describe service nginx-service
kubectl describe pod nginx-pod
kubectl logs nginx-pod
```

### Issue 3: DNS Resolution Not Working

**Symptom:** `nslookup nginx-service` fails.

**Cause:** CoreDNS (Kubernetes DNS) may not be running.

**Solution:**
```bash
kubectl get pods -n kube-system | grep dns
```

Ensure CoreDNS pods are running.

---

## Understanding Port Configuration

This is often confusing for beginners. Let's clarify:

| Field | Location | Description | Example |
|-------|----------|-------------|---------|
| `containerPort` | Pod spec | Port the container listens on | 80 |
| `targetPort` | Service spec | Port on the Pod to forward to | 80 |
| `port` | Service spec | Port the Service exposes | 80 |
| Local port | port-forward | Port on your local machine | 8080 |

**Traffic flow example:**
```
Your app → Service (port: 80) → Pod (targetPort: 80) → Container (containerPort: 80)
```

**For different ports:**
```yaml
# Container listens on 8080
containerPort: 8080

# Service exposes on port 80 but forwards to 8080
port: 80
targetPort: 8080
```

---

## Quick Reference Commands

| Command | Description |
|---------|-------------|
| `kubectl apply -f <file>` | Create/update resources |
| `kubectl get services` or `kubectl get svc` | List all services |
| `kubectl get endpoints` | List service endpoints |
| `kubectl describe service <name>` | Detailed service info |
| `kubectl get svc <name> -o yaml` | Service YAML output |
| `kubectl port-forward service/<name> <local>:<remote>` | Forward service port |
| `kubectl delete service <name>` | Delete a service |
| `kubectl get pods -l <label>` | Get pods by label selector |
| `kubectl get svc -o wide` | List services with more details |

---

## Key Concepts Summary

### Labels and Selectors
- **Labels** on Pods: Metadata to identify and group Pods
- **Selectors** on Services: Query to find matching Pods
- They MUST match for the Service to route traffic

### Service Types Quick Comparison

| Type | Description | Use Case |
|------|-------------|----------|
| **ClusterIP** | Internal IP only | Internal microservices |
| **NodePort** | Opens port on all nodes | Development/testing |
| **LoadBalancer** | External load balancer | Production external access |
| **ExternalName** | DNS CNAME record | External service mapping |

---

## Practice Exercises

### Exercise 1: Change Service Port
Modify the Service to expose port 8080 but still forward to port 80 on the Pod.

**Hint:** Change the `port` field but keep `targetPort` as 80.

### Exercise 2: Add More Labels
Add additional labels to your Pod and update the Service selector to use multiple labels.

```yaml
selector:
  app: nginx
  tier: backend
```

### Exercise 3: Create a Different Service
Create a second Service that selects the same Pod but exposes it on a different port.

### Exercise 4: Session Affinity
Research and add `sessionAffinity: ClientIP` to your Service. What does this do?

---

## What's Next?

After mastering ClusterIP Services, explore:

1. **NodePort Services** - Expose services on node ports
2. **LoadBalancer Services** - External access with cloud load balancers
3. **Ingress Controllers** - HTTP routing and SSL termination
4. **Deployments** - Manage multiple Pod replicas automatically
5. **Network Policies** - Control traffic between Pods
6. **Service Mesh** - Advanced traffic management (Istio, Linkerd)

---

## Additional Resources

- [Kubernetes Services Documentation](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Service Types](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types)
- [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Connecting Applications with Services](https://kubernetes.io/docs/concepts/services-networking/connect-applications-service/)

---

## Summary

Congratulations! 🎉 You've successfully:

- ✅ Created an nginx Pod with proper labels
- ✅ Created a ClusterIP Service to expose the Pod internally
- ✅ Understood how labels and selectors connect Services to Pods
- ✅ Tested the Service using multiple methods
- ✅ Explored Service DNS and endpoints
- ✅ Learned about Service port configurations
- ✅ Scaled to multiple Pods behind one Service

You now understand how Kubernetes Services enable internal communication between Pods using ClusterIP!

**Remember:** ClusterIP is for internal cluster communication. For external access, you'll need NodePort, LoadBalancer, or Ingress.
