## Overview
In this lab, you'll learn how to create a Kubernetes Deployment that manages 3 replicas of nginx Pods. This is a fundamental concept that takes you beyond individual Pods into production-ready application management.

## What is a Deployment?
A **Deployment** is a Kubernetes controller that manages a set of identical Pods. It provides:
- ✅ **Automatic Pod management** - Creates and maintains desired number of replicas
- ✅ **Self-healing** - Automatically replaces failed Pods
- ✅ **Rolling updates** - Update applications with zero downtime
- ✅ **Rollback capability** - Revert to previous versions
- ✅ **Scaling** - Easily scale up or down
- 🎯 **Production-ready** - The standard way to run applications in Kubernetes

## Why Use Deployments Instead of Pods?
- **Pods are ephemeral** - If they die, they're gone
- **Deployments are resilient** - Automatically recreate failed Pods
- **Manual scaling is tedious** - Deployments handle it automatically
- **Updates are risky** - Deployments provide safe rolling updates

## Prerequisites
- Kubernetes cluster (minikube, kind, or any K8s cluster)
- kubectl CLI installed and configured
- Basic understanding of Pods and YAML syntax

---

## Lab Architecture

```
┌────────────────────────────────────────────────────────┐
│              Kubernetes Cluster                         │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │         Deployment Controller                     │  │
│  │      (nginx-web-deployment)                       │  │
│  │      Desired Replicas: 3                          │  │
│  └────────────────┬─────────────────────────────────┘  │
│                   │                                    │
│                   │ Creates & Manages                  │
│                   │                                    │
│       ┌───────────┼───────────┐                        │
│       │           │           │                        │
│       ▼           ▼           ▼                        │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐                  │
│  │ Pod 1   │ │ Pod 2   │ │ Pod 3   │                  │
│  │ nginx   │ │ nginx   │ │ nginx   │                  │
│  │ :latest │ │ :latest │ │ :latest │                  │
│  └─────────┘ └─────────┘ └─────────┘                  │
│                                                         │
│  All Pods have identical labels:                       │
│  app=nginx-web, tier=frontend                          │
└────────────────────────────────────────────────────────┘
```

---

## Lab Steps

### Step 1: Verify Your Kubernetes Cluster

Check your cluster is ready:

```bash
kubectl cluster-info
```

**Check available resources:**
```bash
kubectl get nodes
kubectl get all
```

**Expected Output:**
Your nodes should be in "Ready" status.

---

### Step 2: Create the Deployment Manifest

Create a file named `nginx-web-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-web-deployment
  labels:
    app: nginx-web
    environment: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-web
  template:
    metadata:
      labels:
        app: nginx-web
        tier: frontend
    spec:
      containers:
      - name: nginx-web-container
        image: nginx:latest
        ports:
        - containerPort: 80
          name: http
```

**Understanding the Deployment Manifest:**

#### Metadata Section
```yaml
metadata:
  name: nginx-web-deployment  # Unique deployment name
  labels:
    app: nginx-web           # Labels for the Deployment object
    environment: production
```

#### Spec Section - Deployment Configuration
```yaml
spec:
  replicas: 3  # Number of Pod replicas to maintain
```

#### Selector Section - How Deployment Finds Pods
```yaml
  selector:
    matchLabels:
      app: nginx-web  # MUST match template.metadata.labels
```

**💡 Critical:** The selector tells the Deployment which Pods it manages!

#### Template Section - Pod Blueprint
```yaml
  template:
    metadata:
      labels:
        app: nginx-web    # MUST match selector.matchLabels
        tier: frontend
```

The `template` section is essentially a Pod spec. The Deployment uses this template to create Pods.

#### Container Section
```yaml
    spec:
      containers:
      - name: nginx-web-container
        image: nginx:latest
        ports:
        - containerPort: 80
          name: http
```

**The Key Relationship:**
```
selector.matchLabels (app: nginx-web)
         ↓
    MUST MATCH
         ↓
template.metadata.labels (app: nginx-web)
```

If these don't match, you'll get an error!

---

### Step 3: Apply the Deployment

Create the Deployment:

```bash
kubectl apply -f nginx-web-deployment.yaml
```

**Expected Output:**
```
deployment.apps/nginx-web-deployment created
```

**What just happened?**
1. Deployment controller read your manifest
2. Created a ReplicaSet (automatic - you'll see this)
3. ReplicaSet created 3 Pods based on the template
4. All Pods are now being scheduled and started

---

### Step 4: Verify the Deployment

Check the Deployment status:

```bash
kubectl get deployments
```

**or shorter:**
```bash
kubectl get deploy
```

**Expected Output:**
```
NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
nginx-web-deployment   3/3     3            3           30s
```

**Understanding the columns:**
- `READY: 3/3` - 3 Pods are ready out of 3 desired
- `UP-TO-DATE: 3` - 3 Pods are at the latest version
- `AVAILABLE: 3` - 3 Pods are available to serve traffic
- `AGE: 30s` - Deployment created 30 seconds ago

**If you see `0/3` or `1/3`:**
Wait a moment - Kubernetes is pulling images and starting Pods.

**Watch in real-time:**
```bash
kubectl get deployments --watch
```

Press `Ctrl+C` to exit.

---

### Step 5: View the ReplicaSet

Deployments create ReplicaSets automatically:

```bash
kubectl get replicasets
```

**or shorter:**
```bash
kubectl get rs
```

**Expected Output:**
```
NAME                              DESIRED   CURRENT   READY   AGE
nginx-web-deployment-7d9c8b5f6d   3         3         3       1m
```

**Understanding ReplicaSets:**
- The name includes a hash: `nginx-web-deployment-7d9c8b5f6d`
- The hash represents the Pod template version
- `DESIRED: 3` - Should have 3 Pods
- `CURRENT: 3` - Currently has 3 Pods
- `READY: 3` - All 3 are ready

**💡 Note:** You rarely interact with ReplicaSets directly - manage Deployments instead!

---

### Step 6: View the Pods

See the individual Pods created:

```bash
kubectl get pods
```

**Expected Output:**
```
NAME                                    READY   STATUS    RESTARTS   AGE
nginx-web-deployment-7d9c8b5f6d-4xm2p   1/1     Running   0          2m
nginx-web-deployment-7d9c8b5f6d-9kzrn   1/1     Running   0          2m
nginx-web-deployment-7d9c8b5f6d-xw7jt   1/1     Running   0          2m
```

**Notice:**
- Each Pod name: `<deployment-name>-<replicaset-hash>-<random-suffix>`
- All 3 have `STATUS: Running`
- All have the same age (created together)

**Get more details:**
```bash
kubectl get pods -o wide
```

**Expected Output:**
```
NAME                                    READY   STATUS    RESTARTS   AGE   IP           NODE
nginx-web-deployment-7d9c8b5f6d-4xm2p   1/1     Running   0          3m    10.244.0.5   node1
nginx-web-deployment-7d9c8b5f6d-9kzrn   1/1     Running   0          3m    10.244.0.6   node1
nginx-web-deployment-7d9c8b5f6d-xw7jt   1/1     Running   0          3m    10.244.0.7   node1
```

**Show labels:**
```bash
kubectl get pods --show-labels
```

All Pods share the same labels: `app=nginx-web,tier=frontend`

---

### Step 7: Describe the Deployment

Get detailed Deployment information:

```bash
kubectl describe deployment nginx-web-deployment
```

**Key information to look for:**

```
Name:                   nginx-web-deployment
Namespace:              default
CreationTimestamp:      ...
Labels:                 app=nginx-web
                        environment=production
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=nginx-web
Replicas:               3 desired | 3 updated | 3 total | 3 available
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=nginx-web
           tier=frontend
  Containers:
   nginx-web-container:
    Image:        nginx:latest
    Port:         80/TCP
    Environment:  <none>
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  3m    deployment-controller  Scaled up replica set nginx-web-deployment-7d9c8b5f6d to 3
```

**Important fields:**
- `Replicas: 3 desired | 3 updated | 3 total | 3 available`
- `StrategyType: RollingUpdate` - How updates are performed
- `Events:` - Shows what happened during deployment

---

### Step 8: Test Self-Healing - Delete a Pod

One of the most powerful features of Deployments is self-healing!

**First, note current Pods:**
```bash
kubectl get pods
```

**Delete one Pod (replace with actual Pod name):**
```bash
kubectl delete pod nginx-web-deployment-7d9c8b5f6d-4xm2p
```

**Expected Output:**
```
pod "nginx-web-deployment-7d9c8b5f6d-4xm2p" deleted
```

**Immediately check Pods again:**
```bash
kubectl get pods
```

**Expected Output:**
```
NAME                                    READY   STATUS              RESTARTS   AGE
nginx-web-deployment-7d9c8b5f6d-4xm2p   1/1     Terminating         0          5m
nginx-web-deployment-7d9c8b5f6d-9kzrn   1/1     Running             0          5m
nginx-web-deployment-7d9c8b5f6d-abc123  0/1     ContainerCreating   0          1s
nginx-web-deployment-7d9c8b5f6d-xw7jt   1/1     Running             0          5m
```

**What happened?**
1. You deleted one Pod
2. Deployment noticed: "I have 2 Pods but need 3!"
3. Deployment immediately created a new Pod
4. Total is maintained at 3 replicas

**Wait a moment and check again:**
```bash
kubectl get pods
```

**Now you'll see:**
```
NAME                                    READY   STATUS    RESTARTS   AGE
nginx-web-deployment-7d9c8b5f6d-9kzrn   1/1     Running   0          6m
nginx-web-deployment-7d9c8b5f6d-abc123  1/1     Running   0          30s
nginx-web-deployment-7d9c8b5f6d-xw7jt   1/1     Running   0          6m
```

**🎉 Self-healing in action!** The Deployment automatically replaced the deleted Pod.

**Watch it happen in real-time:**
```bash
kubectl get pods --watch
```

Then in another terminal, delete a Pod. You'll see the replacement happen live!

---

### Step 9: Scale the Deployment Up

Easily increase the number of replicas:

**Method 1: Using kubectl scale command**
```bash
kubectl scale deployment nginx-web-deployment --replicas=5
```

**Expected Output:**
```
deployment.apps/nginx-web-deployment scaled
```

**Verify:**
```bash
kubectl get deployment nginx-web-deployment
```

**Expected Output:**
```
NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
nginx-web-deployment   5/5     5            5           10m
```

**Check the Pods:**
```bash
kubectl get pods
```

**Expected Output:**
```
NAME                                    READY   STATUS    RESTARTS   AGE
nginx-web-deployment-7d9c8b5f6d-9kzrn   1/1     Running   0          11m
nginx-web-deployment-7d9c8b5f6d-abc123  1/1     Running   0          5m
nginx-web-deployment-7d9c8b5f6d-def456  1/1     Running   0          10s
nginx-web-deployment-7d9c8b5f6d-ghi789  1/1     Running   0          10s
nginx-web-deployment-7d9c8b5f6d-xw7jt   1/1     Running   0          11m
```

Now you have 5 Pods! 🚀

---

### Step 10: Scale the Deployment Down

Reduce the number of replicas:

```bash
kubectl scale deployment nginx-web-deployment --replicas=2
```

**Verify:**
```bash
kubectl get pods
```

**Expected Output:**
```
NAME                                    READY   STATUS        RESTARTS   AGE
nginx-web-deployment-7d9c8b5f6d-9kzrn   1/1     Running       0          12m
nginx-web-deployment-7d9c8b5f6d-abc123  1/1     Terminating   0          6m
nginx-web-deployment-7d9c8b5f6d-def456  1/1     Terminating   0          1m
nginx-web-deployment-7d9c8b5f6d-ghi789  1/1     Terminating   0          1m
nginx-web-deployment-7d9c8b5f6d-xw7jt   1/1     Running       0          12m
```

Kubernetes is terminating 3 Pods to reach the desired state of 2.

**Wait a moment:**
```bash
kubectl get pods
```

**Now:**
```
NAME                                    READY   STATUS    RESTARTS   AGE
nginx-web-deployment-7d9c8b5f6d-9kzrn   1/1     Running   0          13m
nginx-web-deployment-7d9c8b5f6d-xw7jt   1/1     Running   0          13m
```

Only 2 Pods remain.

---

### Step 11: Scale Back to 3 Replicas (Using Manifest)

**Method 2: Edit the manifest file and reapply**

Edit `nginx-web-deployment.yaml` and ensure:
```yaml
spec:
  replicas: 3
```

**Reapply:**
```bash
kubectl apply -f nginx-web-deployment.yaml
```

**Expected Output:**
```
deployment.apps/nginx-web-deployment configured
```

**Verify:**
```bash
kubectl get deployment nginx-web-deployment
```

**Expected Output:**
```
NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
nginx-web-deployment   3/3     3            3           15m
```

**💡 Best Practice:** Always update the manifest file and apply it. This keeps your infrastructure as code!

---

### Step 12: View All Resources Created by Deployment

See everything related to your Deployment:

```bash
kubectl get all -l app=nginx-web
```

**Expected Output:**
```
NAME                                        READY   STATUS    RESTARTS   AGE
pod/nginx-web-deployment-7d9c8b5f6d-9kzrn   1/1     Running   0          16m
pod/nginx-web-deployment-7d9c8b5f6d-abc123  1/1     Running   0          2m
pod/nginx-web-deployment-7d9c8b5f6d-xw7jt   1/1     Running   0          16m

NAME                                              DESIRED   CURRENT   READY   AGE
replicaset.apps/nginx-web-deployment-7d9c8b5f6d   3         3         3       16m

NAME                                   READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx-web-deployment   3/3     3            3           16m
```

This shows:
- 3 Pods
- 1 ReplicaSet
- 1 Deployment

All created from your single Deployment manifest!

---

### Step 13: Update the Nginx Version (Rolling Update)

Let's update nginx to a specific version:

**Edit `nginx-web-deployment.yaml`:**
```yaml
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-web
  template:
    metadata:
      labels:
        app: nginx-web
        tier: frontend
    spec:
      containers:
      - name: nginx-web-container
        image: nginx:1.25.3  # Changed from nginx:latest
        ports:
        - containerPort: 80
          name: http
```

**Apply the change:**
```bash
kubectl apply -f nginx-web-deployment.yaml
```

**Expected Output:**
```
deployment.apps/nginx-web-deployment configured
```

**Watch the rolling update:**
```bash
kubectl rollout status deployment nginx-web-deployment
```

**Expected Output:**
```
Waiting for deployment "nginx-web-deployment" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "nginx-web-deployment" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "nginx-web-deployment" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "nginx-web-deployment" rollout to finish: 1 old replicas are pending termination...
deployment "nginx-web-deployment" successfully rolled out
```

**What happened?**
1. Created new ReplicaSet with nginx:1.25.3
2. Gradually replaced old Pods with new ones
3. Maintained availability throughout (rolling update)
4. Old ReplicaSet scaled down to 0

**Check ReplicaSets:**
```bash
kubectl get rs
```

**Expected Output:**
```
NAME                              DESIRED   CURRENT   READY   AGE
nginx-web-deployment-7d9c8b5f6d   0         0         0       20m
nginx-web-deployment-8c7f9d6e5a   3         3         3       2m
```

Old ReplicaSet (7d9c8b5f6d): 0 Pods
New ReplicaSet (8c7f9d6e5a): 3 Pods

**Verify the image:**
```bash
kubectl get pods -o jsonpath='{.items[0].spec.containers[0].image}'
```

**Expected Output:**
```
nginx:1.25.3
```

---

### Step 14: View Rollout History

Kubernetes keeps track of Deployment revisions:

```bash
kubectl rollout history deployment nginx-web-deployment
```

**Expected Output:**
```
deployment.apps/nginx-web-deployment
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

**To see details of a specific revision:**
```bash
kubectl rollout history deployment nginx-web-deployment --revision=1
```

**To add meaningful change-cause (best practice):**
```bash
kubectl annotate deployment nginx-web-deployment kubernetes.io/change-cause="Updated to nginx 1.25.3"
```

**Check history again:**
```bash
kubectl rollout history deployment nginx-web-deployment
```

**Now you'll see:**
```
REVISION  CHANGE-CAUSE
1         <none>
2         Updated to nginx 1.25.3
```

---

### Step 15: Rollback to Previous Version

If something goes wrong, rollback easily:

```bash
kubectl rollout undo deployment nginx-web-deployment
```

**Expected Output:**
```
deployment.apps/nginx-web-deployment rolled back
```

**Watch the rollback:**
```bash
kubectl rollout status deployment nginx-web-deployment
```

**Verify the image:**
```bash
kubectl get pods -o jsonpath='{.items[0].spec.containers[0].image}'
```

**Expected Output:**
```
nginx:latest
```

We're back to the original version!

**Check ReplicaSets:**
```bash
kubectl get rs
```

**Expected Output:**
```
NAME                              DESIRED   CURRENT   READY   AGE
nginx-web-deployment-7d9c8b5f6d   3         3         3       25m
nginx-web-deployment-8c7f9d6e5a   0         0         0       7m
```

The old ReplicaSet is reused! Kubernetes is smart.

**Rollback to a specific revision:**
```bash
kubectl rollout undo deployment nginx-web-deployment --to-revision=2
```

---

### Step 16: Pause and Resume Deployments

Useful when making multiple changes:

**Pause the Deployment:**
```bash
kubectl rollout pause deployment nginx-web-deployment
```

**Expected Output:**
```
deployment.apps/nginx-web-deployment paused
```

**Make multiple changes without triggering updates:**
```bash
kubectl set image deployment/nginx-web-deployment nginx-web-container=nginx:1.26.0
kubectl set resources deployment/nginx-web-deployment -c nginx-web-container --limits=cpu=200m,memory=512Mi
```

**Resume to apply all changes at once:**
```bash
kubectl rollout resume deployment nginx-web-deployment
```

**Expected Output:**
```
deployment.apps/nginx-web-deployment resumed
```

**Watch the update:**
```bash
kubectl rollout status deployment nginx-web-deployment
```

---

### Step 17: View Deployment in Different Formats

**YAML format:**
```bash
kubectl get deployment nginx-web-deployment -o yaml
```

**JSON format:**
```bash
kubectl get deployment nginx-web-deployment -o json
```

**Get specific fields:**
```bash
# Get replica count
kubectl get deployment nginx-web-deployment -o jsonpath='{.spec.replicas}'

# Get container image
kubectl get deployment nginx-web-deployment -o jsonpath='{.spec.template.spec.containers[0].image}'

# Get labels
kubectl get deployment nginx-web-deployment -o jsonpath='{.metadata.labels}'
```

**Export current configuration:**
```bash
kubectl get deployment nginx-web-deployment -o yaml > nginx-web-deployment-backup.yaml
```

---

### Step 18: Access the Deployment (Create a Service)

Deployments need Services for access. Create `nginx-web-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-web-service
spec:
  type: NodePort
  selector:
    app: nginx-web
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
    nodePort: 30100
```

**Apply it:**
```bash
kubectl apply -f nginx-web-service.yaml
```

**Get the service:**
```bash
kubectl get service nginx-web-service
```

**Test from within cluster:**
```bash
kubectl run test-pod --image=curlimages/curl --rm -it --restart=Never -- curl http://nginx-web-service
```

**Access externally:**
```bash
# Get node IP
kubectl get nodes -o wide

# Access via browser
http://<NODE-IP>:30100
```

---

### Step 19: Monitor Deployment Status

**Get current status:**
```bash
kubectl get deployment nginx-web-deployment
```

**Detailed status:**
```bash
kubectl describe deployment nginx-web-deployment
```

**Watch in real-time:**
```bash
kubectl get deployment nginx-web-deployment --watch
```

**Check rollout status:**
```bash
kubectl rollout status deployment nginx-web-deployment
```

**View events:**
```bash
kubectl get events --sort-by='.lastTimestamp' | grep nginx-web-deployment
```

---

### Step 20: Clean Up Resources

**Delete the Service:**
```bash
kubectl delete service nginx-web-service
```

**Delete the Deployment:**
```bash
kubectl delete deployment nginx-web-deployment
```

**or delete using manifest:**
```bash
kubectl delete -f nginx-web-deployment.yaml
kubectl delete -f nginx-web-service.yaml
```

**Verify deletion:**
```bash
kubectl get deployments
kubectl get pods
kubectl get rs
```

**Everything should be gone!**

**💡 Note:** Deleting a Deployment automatically deletes its ReplicaSets and Pods.

---

## Common Issues and Troubleshooting

### Issue 1: Deployment Not Creating Pods

**Symptom:**
```
NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
nginx-web-deployment   0/3     0            0           2m
```

**Check:**
```bash
kubectl describe deployment nginx-web-deployment
```

**Common causes:**
- Label mismatch between selector and template
- Invalid image name
- Insufficient cluster resources
- Image pull errors

**Solution:**
```bash
# Check events
kubectl get events --sort-by='.lastTimestamp'

# Check ReplicaSet
kubectl describe rs -l app=nginx-web

# Check Pods
kubectl get pods -l app=nginx-web
kubectl describe pod <pod-name>
```

### Issue 2: Selector Mismatch Error

**Error:**
```
The Deployment "nginx-web-deployment" is invalid: spec.template.metadata.labels: Invalid value: map[string]string{"app":"nginx"}: `selector` does not match template `labels`
```

**Cause:** `selector.matchLabels` doesn't match `template.metadata.labels`

**Solution:**
Ensure these match:
```yaml
selector:
  matchLabels:
    app: nginx-web  # Must match template labels

template:
  metadata:
    labels:
      app: nginx-web  # Must match selector
```

### Issue 3: ImagePullBackOff

**Symptom:**
```bash
kubectl get pods
```
Shows `ImagePullBackOff` status.

**Solution:**
```bash
# Check the exact error
kubectl describe pod <pod-name>

# Common fixes:
# 1. Verify image name is correct
# 2. Check image exists in registry
# 3. Check internet connectivity
# 4. Add imagePullSecrets if private registry
```

### Issue 4: Pods Not Self-Healing

**Check if Deployment manages the Pod:**
```bash
# Look for owner reference
kubectl get pod <pod-name> -o yaml | grep -A 5 ownerReferences
```

Should show the ReplicaSet as owner.

### Issue 5: Rolling Update Stuck

**Check:**
```bash
kubectl rollout status deployment nginx-web-deployment
kubectl describe deployment nginx-web-deployment
```

**Common causes:**
- Insufficient resources
- New Pods failing health checks
- Image pull errors

**Force restart:**
```bash
kubectl rollout restart deployment nginx-web-deployment
```

---

## Deployment Strategies Explained

### RollingUpdate (Default)
Gradually replaces old Pods with new ones.

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1  # Max Pods down during update
      maxSurge: 1        # Max extra Pods during update
```

**Pros:** Zero downtime
**Cons:** Both versions run simultaneously

### Recreate Strategy
Deletes all old Pods before creating new ones.

```yaml
spec:
  strategy:
    type: Recreate
```

**Pros:** Simple, no version mixing
**Cons:** Downtime during update

---

## Best Practices

### 1. Always Use Specific Image Tags
❌ **Bad:**
```yaml
image: nginx:latest
```

✅ **Good:**
```yaml
image: nginx:1.25.3
```

### 2. Set Resource Requests and Limits
```yaml
containers:
- name: nginx-web-container
  image: nginx:1.25.3
  resources:
    requests:
      memory: "64Mi"
      cpu: "250m"
    limits:
      memory: "128Mi"
      cpu: "500m"
```

### 3. Add Health Checks
```yaml
containers:
- name: nginx-web-container
  image: nginx:1.25.3
  livenessProbe:
    httpGet:
      path: /
      port: 80
    initialDelaySeconds: 30
    periodSeconds: 10
  readinessProbe:
    httpGet:
      path: /
      port: 80
    initialDelaySeconds: 5
    periodSeconds: 5
```

### 4. Use Labels Consistently
```yaml
metadata:
  labels:
    app: nginx-web
    version: v1
    environment: production
```

### 5. Document Changes
```bash
kubectl apply -f deployment.yaml --record
kubectl annotate deployment nginx-web-deployment kubernetes.io/change-cause="Updated to version 1.25.3"
```

---

## Quick Reference Commands

| Command | Description |
|---------|-------------|
| `kubectl apply -f <file>` | Create/update deployment |
| `kubectl get deployments` or `kubectl get deploy` | List deployments |
| `kubectl describe deployment <name>` | Detailed deployment info |
| `kubectl get rs` | List ReplicaSets |
| `kubectl scale deployment <name> --replicas=<n>` | Scale deployment |
| `kubectl rollout status deployment <name>` | Watch rollout progress |
| `kubectl rollout history deployment <name>` | View rollout history |
| `kubectl rollout undo deployment <name>` | Rollback to previous version |
| `kubectl rollout restart deployment <name>` | Restart all pods |
| `kubectl rollout pause deployment <name>` | Pause rollout |
| `kubectl rollout resume deployment <name>` | Resume rollout |
| `kubectl delete deployment <name>` | Delete deployment |
| `kubectl get all -l app=<label>` | Get all resources by label |
| `kubectl set image deployment/<name> <container>=<image>` | Update image |

---

## Practice Exercises

### Exercise 1: Create Custom Deployment
Create a deployment named `my-web-app-deployment` with:
- 5 replicas
- nginx:1.26.0
- Labels: `app: my-web-app, tier: frontend`

### Exercise 2: Scale and Update
1. Scale to 7 replicas
2. Update to nginx:alpine
3. Rollback to previous version
4. Scale back to 3 replicas

### Exercise 3: Add Resource Limits
Modify your deployment to include:
- Memory request: 128Mi
- Memory limit: 256Mi
- CPU request: 100m
- CPU limit: 200m

### Exercise 4: Implement Health Checks
Add liveness and readiness probes to your deployment.

### Exercise 5: Blue-Green Deployment
Create two deployments (blue and green) and practice switching traffic using a Service selector.

---

## Understanding Deployment vs ReplicaSet vs Pod

| Feature | Pod | ReplicaSet | Deployment |
|---------|-----|------------|------------|
| **Self-healing** | ❌ No | ✅ Yes | ✅ Yes |
| **Scaling** | ❌ Manual only | ✅ Yes | ✅ Yes |
| **Rolling updates** | ❌ No | ❌ No | ✅ Yes |
| **Rollback** | ❌ No | ❌ No | ✅ Yes |
| **Version history** | ❌ No | ❌ No | ✅ Yes |
| **Use case** | Testing/debugging | (Don't use directly) | Production apps |

**💡 Always use Deployments for production workloads!**

---

## What's Next?

After mastering Deployments, explore:

1. **StatefulSets** - For stateful applications (databases)
2. **DaemonSets** - Run on all nodes (monitoring agents)
3. **Jobs and CronJobs** - Batch and scheduled tasks
4. **ConfigMaps** - Externalize configuration
5. **Secrets** - Manage sensitive data
6. **Horizontal Pod Autoscaler** - Auto-scale based on metrics
7. **Ingress** - HTTP routing and load balancing
8. **Helm** - Package manager for Kubernetes

---

## Additional Resources

- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Deployment Strategies](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy)
- [Updating a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)
- [Rolling Back a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-back-a-deployment)

---

## Summary

Congratulations! 🎉 You've successfully:

- ✅ Created a Deployment managing 3 nginx replicas
- ✅ Understood Deployment, ReplicaSet, and Pod relationships
- ✅ Tested self-healing by deleting Pods
- ✅ Scaled Deployments up and down
- ✅ Performed rolling updates
- ✅ Rolled back to previous versions
- ✅ Monitored rollout status
- ✅ Learned Deployment best practices

**Key Takeaways:**
- **Deployments are production-ready** - Use them instead of bare Pods
- **Self-healing is automatic** - Deleted Pods are recreated
- **Scaling is simple** - Just change replica count
- **Updates are safe** - Rolling updates with automatic rollback
- **Declarative management** - Define desired state, Kubernetes handles the rest

You now understand how to manage production-ready applications in Kubernetes using Deployments! 🚀
