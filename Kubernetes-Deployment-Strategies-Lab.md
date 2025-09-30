Learn and practice three core Kubernetes deployment strategies:
1. Rolling Updates
2. Blue/Green Deployments
3. Canary Deployments

This single lab guide is self‑contained. Copy/paste the manifests as needed. You do NOT need any pre-created directory structure; everything can be run from your current working directory.

---
## 0. Prerequisites & Setup (Ubuntu)

### 0.1 Required Tools Installation

First, ensure you have the necessary tools installed on Ubuntu:

```bash
# Update package list
sudo apt update

# Install curl and wget (usually pre-installed)
sudo apt install -y curl wget

# Install kubectl if not already installed
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Verify kubectl installation
kubectl version --client

# Install watch utility (helpful for monitoring)
sudo apt install -y watch

# Optional: Install jq for JSON processing
sudo apt install -y jq
```

### 0.2 Kubernetes Cluster Options

Choose one of these options for your Kubernetes cluster:

**Option A: Minikube (Recommended for local testing)**
```bash
# Install minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start minikube
minikube start --driver=docker
# Or if you prefer VirtualBox: minikube start --driver=virtualbox
```

**Option B: Kind (Kubernetes in Docker)**
```bash
# Install kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

# Create a cluster
kind create cluster --name lab-cluster
```

**Option C: Use existing cluster** (AKS, EKS, GKE, etc.)
```bash
# Configure kubectl context for your cloud cluster
# Example for AKS:
# az aks get-credentials --resource-group myResourceGroup --name myCluster
```

### 0.3 Verify Cluster Access

```bash
# Check cluster info
kubectl cluster-info

# Verify nodes are ready
kubectl get nodes

# Check current context
kubectl config current-context

# List all contexts (if you have multiple)
kubectl config get-contexts
```

### 0.4 Create Lab Namespace

```bash
# Delete existing namespace if it exists (ignore errors if not found)
kubectl delete namespace deploy-strategies-lab --ignore-not-found=true

# Create fresh namespace
kubectl create namespace deploy-strategies-lab

# Set as default namespace for current session
kubectl config set-context --current --namespace=deploy-strategies-lab

# Verify namespace creation
kubectl get namespaces | grep deploy-strategies-lab
```

### 0.5 Optional: Create Lab Directory

```bash
# Create a working directory for lab files
mkdir -p ~/k8s-deployment-lab
cd ~/k8s-deployment-lab

# All subsequent commands assume you're in this directory
```

**You're ready to proceed if:**
- `kubectl get nodes` shows Ready nodes
- `kubectl config current-context` shows your cluster
- Current namespace is `deploy-strategies-lab`

---
## 1. Rolling Update Strategy

### 1.1 Concept & Theory

**What is a Rolling Update?**
A Rolling Update is like renovating a hotel while guests are still staying there. Instead of closing the entire hotel (causing downtime), you renovate rooms one by one. Guests can still stay in the other rooms while renovations happen.

In Kubernetes terms:
- **Old version** = current running application
- **New version** = updated application you want to deploy
- **Pods** = individual instances of your application
- **ReplicaSet** = manages a group of identical Pods

**How it works step-by-step:**
1. You have 4 Pods running version 1 (v1) of your app
2. Kubernetes creates 1 new Pod with version 2 (v2)
3. Once the v2 Pod is ready, Kubernetes terminates 1 v1 Pod
4. This process repeats until all Pods are running v2
5. The old ReplicaSet (managing v1 Pods) scales down to 0
6. The new ReplicaSet (managing v2 Pods) scales up to 4

**Key Configuration Parameters:**

- **`maxUnavailable`**: Maximum number of Pods that can be unavailable during the update
  - Example: If set to 1 and you have 4 Pods, at least 3 must always be running
  - This ensures your app stays available during updates

- **`maxSurge`**: Maximum number of extra Pods created temporarily during update
  - Example: If set to 1 and you have 4 Pods, you might temporarily have 5 Pods
  - This speeds up the update but uses more resources temporarily

**Real-world analogy:**
Think of upgrading software on computers in an office:
- **Rolling Update**: Upgrade computers one by one while others keep working
- **Downtime approach**: Turn off all computers, upgrade them, then turn back on

**Pros:**
- ✅ Zero (or near-zero) downtime - users don't notice the update
- ✅ Simple to use - it's the default strategy in Kubernetes
- ✅ Automatic rollback capability if something goes wrong
- ✅ Built-in health checking before proceeding

**Cons:**
- ❌ Both old and new versions run simultaneously (version mixing)
- ❌ Rollback takes time (another rolling update in reverse)
- ❌ Can be problematic for database schema changes
- ❌ Not suitable for breaking changes between versions

**When to use Rolling Updates:**
- ✅ Web applications and APIs (stateless services)
- ✅ Bug fixes and minor feature updates
- ✅ When you have multiple replicas of your application
- ✅ When backward compatibility exists between versions

**When to avoid Rolling Updates:**
- ❌ Database migrations with breaking schema changes
- ❌ Applications that can't handle mixed versions
- ❌ When you need instant, atomic switches
- ❌ Single-replica applications (no redundancy)

### 1.2 Base Manifest (Version v1)
Save as `rolling-deploy-v1.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-rolling
spec:
  replicas: 4
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: web-rolling
  template:
    metadata:
      labels:
        app: web-rolling
        version: v1
    spec:
      containers:
        - name: web
          image: nginx:1.25.1
          ports:
            - containerPort: 80
          env:
            - name: APP_VERSION
              value: "v1"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 15
```

Create a Service (ClusterIP + optional NodePort for access):
Save as `rolling-service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-rolling-svc
spec:
  selector:
    app: web-rolling
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
```

### 1.2.1 Deploy Version 1 (Understanding the Manifest)

**What we're creating:**
- A **Deployment** that manages our application Pods
- A **Service** that provides a stable network endpoint to access our Pods

**Key concepts explained:**

- **`replicas: 4`** - We want 4 identical copies of our app running
- **`strategy.type: RollingUpdate`** - Use rolling update strategy (not recreate)
- **`maxUnavailable: 1`** - At most 1 Pod can be down during update
- **`maxSurge: 1`** - At most 1 extra Pod can exist during update
- **`selector.matchLabels`** - How the Deployment finds its Pods
- **`readinessProbe`** - Kubernetes checks if Pod is ready to receive traffic
- **`livenessProbe`** - Kubernetes checks if Pod is healthy (restart if not)

Create the manifest files:

```bash
# Create the deployment manifest
cat > rolling-deploy-v1.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-rolling
spec:
  replicas: 4
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: web-rolling
  template:
    metadata:
      labels:
        app: web-rolling
        version: v1
    spec:
      containers:
        - name: web
          image: nginx:1.25.1
          ports:
            - containerPort: 80
          env:
            - name: APP_VERSION
              value: "v1"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 15
EOF

# Create the service manifest
cat > rolling-service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-rolling-svc
spec:
  selector:
    app: web-rolling
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
EOF
```

Apply and monitor (Step-by-step explanation):

```bash
# Step 1: Apply the manifests (tell Kubernetes what we want)
kubectl apply -f rolling-deploy-v1.yaml
kubectl apply -f rolling-service.yaml

# What happens now:
# - Kubernetes creates a Deployment object
# - Deployment creates a ReplicaSet
# - ReplicaSet creates 4 Pods
# - Service starts routing traffic to ready Pods

# Step 2: Watch pods come up in real-time (press Ctrl+C to exit)
kubectl get pods -l app=web-rolling -w

# What you'll see:
# - Pods start in "Pending" state (being scheduled)
# - Move to "ContainerCreating" (image being pulled)
# - Move to "Running" (container started, health checks passing)

# Alternative: Use watch command (refreshes every 2 seconds)
watch -n 2 'kubectl get pods -l app=web-rolling'

# Step 3: Check deployment status (waits until rollout completes)
kubectl rollout status deployment/web-rolling

# Step 4: Verify all pods are ready and see their details
kubectl get pods -l app=web-rolling -o wide

# What to look for in the output:
# - STATUS: Should be "Running"  
# - READY: Should show "1/1" (1 container ready out of 1)
# - AGE: How long the Pod has been running
# - NODE: Which cluster node the Pod is running on
```

### 1.2.2 Test the Service (Understanding Service Networking)

**Why testing is important:**
- Verify that the Service correctly routes traffic to Pods
- Confirm that our application is accessible
- Understand how Kubernetes networking works

**Service concepts explained:**
- **ClusterIP** - Internal IP address only accessible within the cluster
- **Endpoints** - List of Pod IPs that the Service routes traffic to
- **Service Discovery** - Using service name instead of IP addresses

```bash
# Method 1: Test service connectivity using a temporary Pod
# This creates a Pod, runs wget command, then deletes the Pod
kubectl run curl-test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web-rolling-svc

# Explanation of the command:
# --rm: Delete Pod after command finishes
# -it: Interactive terminal
# --restart=Never: Don't restart if Pod fails
# wget -qO-: Download content and output to terminal

# Method 2: More verbose test to see full HTTP response
kubectl run curl-test --rm -it --image=busybox:1.36 --restart=Never -- wget -O- http://web-rolling-svc

# Method 3: Check service endpoints (shows which Pod IPs receive traffic)
kubectl get endpoints web-rolling-svc

# What you should see:
# - ENDPOINTS column shows IP addresses of your 4 Pods
# - Each IP corresponds to a running Pod
# - Service load-balances requests across these IPs

# Method 4: Verify Service configuration
kubectl describe service web-rolling-svc

# Look for:
# - Selector: app=web-rolling (matches Pod labels)
# - Endpoints: Should list 4 Pod IPs and port 80
# - Port: 80 (service port) -> 80 (Pod port)

# OPTIONAL: Port-forward for testing from your local machine
kubectl port-forward svc/web-rolling-svc 8080:80 &

# Now you can test from your Ubuntu terminal:
curl http://localhost:8080

# Stop port-forward when done:
pkill -f "port-forward"
```

**Understanding the networking:**
1. **Service Name Resolution**: `web-rolling-svc` resolves to the Service's ClusterIP
2. **Load Balancing**: Service randomly routes requests to one of the 4 Pods
3. **Health Checking**: Only ready Pods receive traffic (readinessProbe ensures this)

### 1.3 Perform Rolling Update to v2
Two common approaches:
A. Edit file and re-apply.
B. Use `kubectl set image`.

**Approach A (Preferred - Declarative):** Create new manifest file

```bash
# Create the v2 deployment manifest (note the image and env changes)
cat > rolling-deploy-v2.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-rolling
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: web-rolling
  template:
    metadata:
      labels:
        app: web-rolling
        version: v2
    spec:
      containers:
        - name: web
          image: nginx:1.25.2
          ports:
            - containerPort: 80
          env:
            - name: APP_VERSION
              value: "v2"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 15
EOF
```

**Approach B (Imperative):** Use kubectl set image

```bash
# Alternative: Direct image update command
# kubectl set image deployment/web-rolling web=nginx:1.25.2
```

### 1.3.1 Execute Rolling Update (Understanding What Happens)

**What happens during a rolling update:**
1. **New ReplicaSet Created**: Kubernetes creates a new ReplicaSet for v2
2. **Gradual Scaling**: Old ReplicaSet scales down while new ReplicaSet scales up
3. **Health Checks**: Each new Pod must pass readiness checks before receiving traffic
4. **Traffic Shifting**: Service automatically routes to new Pods as they become ready

```bash
# Step 1: Apply the v2 deployment (this triggers the rolling update)
kubectl apply -f rolling-deploy-v2.yaml

# What Kubernetes does internally:
# 1. Detects change in Pod template (nginx:1.25.1 → nginx:1.25.2)
# 2. Creates new ReplicaSet for v2 Pods
# 3. Starts 1 new v2 Pod (maxSurge=1)
# 4. Once v2 Pod is ready, terminates 1 v1 Pod (maxUnavailable=1)
# 5. Repeats until all Pods are v2

# Step 2: Monitor the rollout status (waits for completion)
kubectl rollout status deployment/web-rolling --timeout=300s

# Step 3: Watch the rolling update in real-time (OPEN IN SEPARATE TERMINAL)
watch -n 1 'kubectl get pods -l app=web-rolling -o wide'

# What you'll observe in the watch output:
# - Old Pods (v1) gradually terminating (STATUS: Terminating)
# - New Pods (v2) being created (STATUS: ContainerCreating → Running)
# - Total Pod count briefly exceeds 4 due to maxSurge
# - AGE column shows new Pods are younger than old ones

# Step 4: Check ReplicaSets (shows old and new side by side)
kubectl get rs -l app=web-rolling

# Expected output explanation:
# - 2 ReplicaSets: one for v1 (DESIRED=0) and one for v2 (DESIRED=4)
# - Old ReplicaSet scaled down but preserved for rollback
# - New ReplicaSet managing all current Pods

# Step 5: Detailed view of the rollout process
kubectl describe deployment web-rolling

# Key sections to examine:
# - Replicas: Shows current vs desired replica counts
# - StrategyType: Confirms RollingUpdate
# - Events: Shows step-by-step rollout actions
# - Conditions: Shows rollout success/failure status
```

**Key metrics during rolling update:**
- **Available Replicas**: Pods ready to serve traffic (should never drop below 3)
- **Updated Replicas**: Pods running the new version
- **Ready Replicas**: Pods that passed readiness checks

### 1.3.2 Test During Rollout

Open a **second terminal** and run:

```bash
# Set namespace context in new terminal
kubectl config set-context --current --namespace=deploy-strategies-lab

# Generate continuous traffic to observe zero-downtime
for i in {1..20}; do
    echo "Request $i:"
    kubectl run curl-test-$i --rm -i --image=busybox:1.36 --restart=Never -- wget -qO- http://web-rolling-svc 2>/dev/null | head -1
    sleep 2
done

# Alternative: More intensive test
for i in {1..50}; do
    kubectl run curl-test --rm -i --image=busybox:1.36 --restart=Never -- wget -qO- http://web-rolling-svc >/dev/null 2>&1 && echo "Success $i" || echo "Failed $i"
    sleep 1
done
```

**Expected behavior:** All requests succeed (no 5xx errors), demonstrating zero-downtime deployment.

### 1.4 Rollback Process

```bash
# List rollout history (shows previous revisions)
kubectl rollout history deployment/web-rolling

# Get detailed info about specific revision
kubectl rollout history deployment/web-rolling --revision=1
kubectl rollout history deployment/web-rolling --revision=2

# Rollback to previous version (immediate)
kubectl rollout undo deployment/web-rolling

# Monitor rollback progress
kubectl rollout status deployment/web-rolling

# Verify rollback succeeded
kubectl get pods -l app=web-rolling -o wide
kubectl describe deployment web-rolling | grep Image

# Alternative: Rollback to specific revision
# kubectl rollout undo deployment/web-rolling --to-revision=1
```

### 1.5 Key Verification Commands

```bash
# Comprehensive deployment status
kubectl describe deployment web-rolling

# View ReplicaSets (old and new)
kubectl get rs -l app=web-rolling -o wide

# Pod details with node placement
kubectl get pods -l app=web-rolling -o wide

# Check deployment events
kubectl get events --field-selector involvedObject.name=web-rolling --sort-by='.lastTimestamp'

# View deployment in YAML format
kubectl get deployment web-rolling -o yaml

# Resource usage (if metrics-server installed)
kubectl top pods -l app=web-rolling

# Service endpoints
kubectl get endpoints web-rolling-svc -o wide
```

### 1.5.1 Rolling Update Cleanup

```bash
# Clean up this section (keep namespace for next exercises)
kubectl delete deployment web-rolling
kubectl delete service web-rolling-svc

# Verify cleanup
kubectl get all -l app=web-rolling
```

### 1.6 When to Use / Avoid
Use for: stateless web/API services. Avoid for: large schema-breaking changes requiring synchronized switch.

---
## 2. Blue/Green Deployment Strategy

### 2.1 Concept & Theory

**What is Blue/Green Deployment?**
Imagine you have two identical restaurants (Blue and Green). Blue is currently serving customers, while Green is being prepared with a new menu. Once Green is ready and tested, you instantly redirect all customers from Blue to Green. If there are any issues with Green, you can immediately send customers back to Blue.

**How it works in Kubernetes:**
1. **BLUE Environment**: Current production version serving all traffic
2. **GREEN Environment**: New version deployed in parallel (isolated)
3. **Testing Phase**: Validate GREEN thoroughly without affecting users
4. **Traffic Switch**: Atomic switch - all traffic instantly moves from BLUE to GREEN
5. **Rollback Ready**: BLUE environment kept running for instant rollback if needed

**The "Pointer" Concept:**
- **Service Selector**: Acts like a traffic director's pointer
- **Points to BLUE**: `selector: {app: web-blue}` - all traffic goes to blue Pods
- **Points to GREEN**: `selector: {app: web-green}` - all traffic goes to green Pods
- **Switch**: Change selector instantly redirects all traffic

**Real-world analogy:**
Think of a highway with two parallel routes:
- **Blue Route**: Currently open to traffic (production)
- **Green Route**: Being prepared and tested (new version)
- **Traffic Director**: Controls which route cars use (Kubernetes Service)
- **Switch**: Traffic director instantly redirects all cars to Green route
- **Rollback**: If Green route has issues, instantly redirect back to Blue

**Detailed Process:**
1. **Deploy GREEN**: Create identical infrastructure with new version
2. **Test GREEN**: Validate functionality without production traffic
3. **Switch Traffic**: Change Service selector (atomic operation)
4. **Monitor**: Watch GREEN handle production traffic
5. **Cleanup**: Remove BLUE environment once GREEN is stable

**Pros:**
- ✅ **Instant rollback** - just flip the pointer back
- ✅ **Zero downtime** - switch is atomic (milliseconds)
- ✅ **Full validation** - test complete environment before switch
- ✅ **Risk reduction** - new version fully tested in production-like setup
- ✅ **Clean separation** - old and new versions completely isolated

**Cons:**
- ❌ **Double resources** - running two full environments simultaneously
- ❌ **Cost intensive** - requires 2x compute, memory, storage during deployment
- ❌ **Database complexity** - need strategy for data migrations
- ❌ **State management** - external state (databases, files) must be handled carefully

**When to use Blue/Green:**
- ✅ Critical applications requiring instant rollback capability
- ✅ Major version updates with significant changes
- ✅ Applications with external dependencies that need full testing
- ✅ When you can afford temporary resource doubling
- ✅ Stateless applications or those with externalized state

**When to avoid Blue/Green:**
- ❌ Resource-constrained environments
- ❌ Applications tightly coupled with databases
- ❌ Frequent small updates (overhead not justified)
- ❌ Complex data migration scenarios

### 2.2 Deploy BLUE (current prod)
`blue-deploy.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-blue
  template:
    metadata:
      labels:
        app: web-blue
        color: blue
    spec:
      containers:
        - name: web
          image: nginx:1.25.1
          ports:
            - containerPort: 80
          env:
            - name: COLOR
              value: blue
```
Service pointing to BLUE:
`bluegreen-service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-bg-svc
spec:
  selector:
    app: web-blue
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
```
### 2.2.1 Create and Deploy BLUE Environment

```bash
# Create blue deployment manifest
cat > blue-deploy.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-blue
  template:
    metadata:
      labels:
        app: web-blue
        color: blue
    spec:
      containers:
        - name: web
          image: nginx:1.25.1
          ports:
            - containerPort: 80
          env:
            - name: COLOR
              value: blue
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
EOF

# Create service pointing to blue
cat > bluegreen-service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-bg-svc
spec:
  selector:
    app: web-blue
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
EOF
```

Deploy and verify:
```bash
# Apply blue environment
kubectl apply -f blue-deploy.yaml
kubectl apply -f bluegreen-service.yaml

# Wait for blue pods to be ready
kubectl rollout status deployment/web-blue

# Verify blue deployment
kubectl get pods -l app=web-blue -o wide
kubectl get svc web-bg-svc

# Test blue environment
kubectl run curl-blue --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web-bg-svc
```

### 2.3 Deploy GREEN (new version) in Parallel
`green-deploy.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-green
  template:
    metadata:
      labels:
        app: web-green
        color: green
    spec:
      containers:
        - name: web
          image: nginx:1.25.2
          ports:
            - containerPort: 80
          env:
            - name: COLOR
              value: green
```
### 2.3.1 Create and Deploy GREEN Environment

```bash
# Create green deployment manifest
cat > green-deploy.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-green
  template:
    metadata:
      labels:
        app: web-green
        color: green
    spec:
      containers:
        - name: web
          image: nginx:1.25.2
          ports:
            - containerPort: 80
          env:
            - name: COLOR
              value: green
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
EOF
```

Deploy and verify GREEN (isolated from production traffic):
```bash
# Apply green deployment
kubectl apply -f green-deploy.yaml

# Wait for green pods to be ready
kubectl rollout status deployment/web-green

# Verify green pods (should not receive main traffic yet)
kubectl get pods -l app=web-green -o wide

# Check that main service still points to blue
kubectl describe service web-bg-svc | grep Endpoints
```

### 2.3.2 Test GREEN Environment Separately

```bash
# Create temporary test service for green only
cat > web-green-test.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-green-test
spec:
  selector:
    app: web-green
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
EOF

# Apply and test green environment
kubectl apply -f web-green-test.yaml

# Test green environment (should work)
kubectl run curl-green --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web-green-test

# Verify main service still goes to blue
kubectl run curl-main --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web-bg-svc

# At this point: Blue=live, Green=ready but isolated
```

### 2.4 Traffic Switch (Blue → Green) - The Critical Moment

**Understanding the Atomic Switch:**
This is the most important part of Blue/Green deployment. We're changing where ALL production traffic goes in a single operation.

**What "Atomic" means:**
- **Atomic** = All-or-nothing operation that completes instantly
- Either ALL traffic goes to Blue OR ALL traffic goes to Green
- No partial state where some traffic goes to each
- Switch happens in milliseconds

**The Service Selector Magic:**
- Service uses `selector` to find Pods to send traffic to
- Changing selector instantly changes traffic destination
- Kubernetes immediately updates internal routing tables
- No DNS changes or cache clearing needed

```bash
# BEFORE switch: Verify current state (Blue is serving traffic)
echo "=== BEFORE SWITCH - BLUE IS LIVE ==="
kubectl get endpoints web-bg-svc -o wide
kubectl describe service web-bg-svc | grep Selector

# What you should see:
# - Endpoints: Shows 3 IP addresses (Blue Pods)
# - Selector: app=web-blue

# THE CRITICAL MOMENT: Atomic switch to Green
echo "=== EXECUTING ATOMIC SWITCH ==="
kubectl patch service web-bg-svc -p '{"spec":{"selector":{"app":"web-green"}}}'

# What just happened:
# 1. kubectl sent JSON patch to Kubernetes API
# 2. Service controller updated selector from "web-blue" to "web-green"  
# 3. kube-proxy updated iptables rules on all nodes
# 4. ALL traffic now routes to Green Pods
# 5. Blue Pods no longer receive any traffic

# AFTER switch: Verify new endpoints immediately
echo "=== AFTER SWITCH - GREEN IS NOW LIVE ==="
kubectl get endpoints web-bg-svc -o wide
kubectl describe service web-bg-svc | grep Selector

# What you should see now:
# - Endpoints: Shows 3 NEW IP addresses (Green Pods)
# - Selector: app=web-green
# - Change happened instantly

# Verify the switch worked
echo "=== VERIFICATION ==="
echo "Blue Pods (should receive no traffic):"
kubectl get pods -l app=web-blue -o wide

echo "Green Pods (should receive all traffic):"
kubectl get pods -l app=web-green -o wide
```

**What happens behind the scenes:**
1. **API Server**: Records the selector change
2. **Service Controller**: Updates Service endpoints list  
3. **kube-proxy**: Updates network rules on every node
4. **iptables/IPVS**: Routes traffic to new Pod IPs
5. **DNS**: Service name still resolves to same ClusterIP (no DNS change needed)

### 2.4.1 Validate Traffic Switch

```bash
# Test that traffic now goes to green
for i in {1..10}; do
    echo "Test $i:"
    kubectl run curl-test --rm -i --image=busybox:1.36 --restart=Never -- wget -qO- http://web-bg-svc 2>/dev/null | head -1
    sleep 1
done

# Alternative: Rapid-fire test to confirm consistency
for i in {1..20}; do
    kubectl run curl-test --rm -i --image=busybox:1.36 --restart=Never -- wget -qO- http://web-bg-svc >/dev/null 2>&1 && echo "Success $i" || echo "Failed $i"
done
```

**Expected Result:** All traffic now flows to green pods. Switch should be instantaneous with no downtime.

### 2.5 Rollback (if needed)

If issues are detected with GREEN, instant rollback:

```bash
# INSTANT ROLLBACK: Revert service selector to blue
kubectl patch service web-bg-svc -p '{"spec":{"selector":{"app":"web-blue"}}}'

# Verify rollback
kubectl get endpoints web-bg-svc -o wide
kubectl describe service web-bg-svc | grep Selector

# Test that traffic returns to blue
kubectl run curl-rollback --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web-bg-svc

# Switch back to green when ready (for demo)
kubectl patch service web-bg-svc -p '{"spec":{"selector":{"app":"web-green"}}}'
```

### 2.6 Post Switch Cleanup

After confirming GREEN is stable:

```bash
# Wait for confidence period (in production, this might be hours/days)
echo "In production: monitor GREEN for confidence period..."
sleep 10  # Simulated confidence period

# Clean up blue deployment (no longer needed)
kubectl delete deployment web-blue
kubectl delete service web-green-test

# Verify only green remains
kubectl get deployments,services -l color=green
kubectl get deployments,services | grep blue  # Should return nothing

# Final verification
kubectl get all -o wide
```

### 2.6.1 Blue/Green Cleanup

```bash
# Clean up blue/green resources
kubectl delete deployment web-green
kubectl delete service web-bg-svc

# Remove manifest files
rm -f blue-deploy.yaml green-deploy.yaml bluegreen-service.yaml web-green-test.yaml

# Verify cleanup
kubectl get all
```

### 2.7 When to Use / Avoid
Use when: need instant switch & pre-prod verification. Avoid when: infra cost prohibits duplicate environments.

---
## 3. Canary Deployment Strategy

### 3.1 Concept & Theory

**What is Canary Deployment?**
The name comes from "canary in a coal mine" - miners used canaries to detect dangerous gases because canaries are more sensitive and would show distress first, warning miners of danger.

In software deployment, a "canary" is a small group of users who get the new version first. If the canary users experience problems, we know the new version has issues before it affects all users.

**How it works in Kubernetes:**
1. **Stable Version**: Most users continue using the current version (e.g., 90%)
2. **Canary Version**: Small percentage of users get the new version (e.g., 10%)
3. **Monitor**: Watch metrics, logs, and user feedback from canary users
4. **Progressive Rollout**: Gradually increase canary percentage (10% → 50% → 100%)
5. **Rollback**: If issues detected, quickly scale canary to 0%

**Traffic Distribution in Kubernetes:**
Kubernetes doesn't have built-in percentage-based routing. Instead, it uses **Pod-based load balancing**:
- Service distributes traffic evenly across ALL Pods
- 9 Stable Pods + 1 Canary Pod = ~10% canary traffic
- 5 Stable Pods + 5 Canary Pods = ~50% canary traffic

**Real-world analogy:**
Imagine testing a new recipe in a restaurant:
- **Traditional approach**: Change the entire menu at once (high risk)
- **Canary approach**: Offer new dish to a few tables first
- **Monitor**: Watch reactions, get feedback
- **Scale up**: If positive, offer to more tables gradually
- **Full rollout**: Eventually replace old dish entirely
- **Rollback**: If customers don't like it, remove immediately

**Detailed Process Flow:**
```
┌─ 90% Stable (v1) ──┐    ┌─ 50% Stable (v1) ──┐    ┌─ 0% Stable (v1) ───┐
│  10% Canary (v2) ──┤ →  │  50% Canary (v2) ──┤ →  │ 100% Canary (v2) ──┤
└─────────────────────┘    └─────────────────────┘    └─────────────────────┘
    Phase 1: Test             Phase 2: Expand          Phase 3: Complete
```

**Key Concepts Explained:**

**1. Blast Radius**: How many users affected if something goes wrong
- 10% canary = only 10% of users affected by issues
- 100% deployment = all users affected by issues

**2. Progressive Confidence**: Gradually building trust in new version
- Start small (10%) to minimize risk
- Increase gradually (50%) as confidence grows
- Full deployment (100%) when proven stable

**3. Monitoring Requirements**: Canary success depends on good observability
- **Error rates**: Are canary users experiencing more errors?
- **Response times**: Is the new version slower?
- **Business metrics**: Are conversions/sales affected?
- **User feedback**: Are users reporting issues?

**Pros:**
- ✅ **Minimal blast radius** - issues affect only small user subset
- ✅ **Early problem detection** - catch issues before full rollout
- ✅ **Gradual confidence building** - risk increases incrementally
- ✅ **Real user feedback** - test with actual production traffic
- ✅ **Fast rollback** - simply scale canary Pods to 0
- ✅ **Data-driven decisions** - metrics guide rollout progression

**Cons:**
- ❌ **Monitoring complexity** - requires sophisticated observability
- ❌ **Slower rollouts** - takes longer than other strategies
- ❌ **Version mixing** - two versions running simultaneously
- ❌ **User experience inconsistency** - some users see different features
- ❌ **Debugging complexity** - need to identify which version caused issues

**Traffic Distribution Methods:**

**1. Basic Kubernetes (Pod-based)**:
- 9 stable + 1 canary = ~10% canary traffic
- Simple but not precise (could be 8%-12% depending on load balancing)

**2. Advanced (Ingress/Service Mesh)**:
- NGINX Ingress: `nginx.ingress.kubernetes.io/canary-weight: "10"`
- Istio: VirtualService with weighted routing
- Linkerd: TrafficSplit resource
- These provide exact percentage control

**When to use Canary Deployments:**
- ✅ Critical applications where failures are costly
- ✅ Consumer-facing applications with many users
- ✅ When you have good monitoring and alerting
- ✅ Major feature releases or significant changes
- ✅ Applications where gradual rollout is acceptable

**When to avoid Canary Deployments:**
- ❌ Internal tools with few users
- ❌ Applications without good monitoring
- ❌ Emergency bug fixes requiring immediate deployment
- ❌ Breaking changes that can't coexist with old versions
- ❌ Environments where mixed versions cause problems

### 3.2 Stable Base (v1)
`canary-stable.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: web-canary
      track: stable
  template:
    metadata:
      labels:
        app: web-canary
        track: stable
        version: v1
    spec:
      containers:
        - name: web
          image: nginx:1.25.1
          ports:
            - containerPort: 80
```

### 3.3 Canary Version (v2) Initial 10%
`canary-v2-10.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web-canary
      track: canary
  template:
    metadata:
      labels:
        app: web-canary
        track: canary
        version: v2
    spec:
      containers:
        - name: web
          image: nginx:1.25.2
          ports:
            - containerPort: 80
```
Shared Service:
`canary-service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-canary-svc
spec:
  selector:
    app: web-canary
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
```
### 3.2.1 Deploy Stable Base and Initial Canary

```bash
# Create stable deployment (v1) - 9 replicas
cat > canary-stable.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: web-canary
      track: stable
  template:
    metadata:
      labels:
        app: web-canary
        track: stable
        version: v1
    spec:
      containers:
        - name: web
          image: nginx:1.25.1
          ports:
            - containerPort: 80
          env:
            - name: VERSION
              value: "v1-stable"
EOF

# Create canary deployment (v2) - 1 replica initially
cat > canary-v2-10.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web-canary
      track: canary
  template:
    metadata:
      labels:
        app: web-canary
        track: canary
        version: v2
    spec:
      containers:
        - name: web
          image: nginx:1.25.2
          ports:
            - containerPort: 80
          env:
            - name: VERSION
              value: "v2-canary"
EOF

# Create shared service (serves both stable and canary)
cat > canary-service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-canary-svc
spec:
  selector:
    app: web-canary  # Matches both stable and canary pods
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
EOF
```

Deploy initial canary setup:
```bash
# Apply all canary manifests
kubectl apply -f canary-stable.yaml
kubectl apply -f canary-v2-10.yaml
kubectl apply -f canary-service.yaml

# Wait for deployments to be ready
kubectl rollout status deployment/web-stable
kubectl rollout status deployment/web-canary

# Verify pod distribution
kubectl get pods -l app=web-canary -o wide
echo "Expected: 10 total pods (9 stable + 1 canary = ~10% canary traffic)"

# Check service endpoints
kubectl get endpoints web-canary-svc -o wide
```

### 3.4 Generate Traffic & Observe Distribution

**Understanding Traffic Distribution:**
In Kubernetes, Services use **round-robin load balancing** by default. This means:
- Traffic is distributed evenly across all healthy Pods
- 10 Pods total (9 stable + 1 canary) = approximately 10% canary traffic
- Each request has a 1-in-10 chance of hitting the canary Pod

**Why "approximately"?**
- Load balancing isn't perfectly even in real-time
- Network conditions and Pod readiness can affect distribution
- Small sample sizes may show variation (e.g., 8-12% instead of exactly 10%)

Test the 10% canary traffic distribution:

```bash
# Calculate expected distribution
echo "=== Traffic Distribution Theory ==="
STABLE_PODS=$(kubectl get pods -l track=stable --no-headers | wc -l)
CANARY_PODS=$(kubectl get pods -l track=canary --no-headers | wc -l)
TOTAL_PODS=$((STABLE_PODS + CANARY_PODS))
CANARY_PERCENT=$((CANARY_PODS * 100 / TOTAL_PODS))

echo "Stable pods: $STABLE_PODS"
echo "Canary pods: $CANARY_PODS"  
echo "Total pods: $TOTAL_PODS"
echo "Expected canary traffic: ${CANARY_PERCENT}%"
echo ""

# Verify Service endpoints include both stable and canary Pods
echo "=== Service Endpoints Verification ==="
kubectl get endpoints web-canary-svc -o wide
echo "^ Should show 10 IP addresses (9 stable + 1 canary)"
echo ""

# Show current pod distribution with labels
echo "=== Current Pod Distribution ==="
kubectl get pods -l app=web-canary --show-labels

echo ""
echo "=== Testing Traffic Distribution ==="
echo "Generating 50 requests to observe load balancing..."

# Method 1: Generate traffic and observe (background jobs for speed)
for i in {1..50}; do
    kubectl run curl-test-$i --rm -i --image=busybox:1.36 --restart=Never -- wget -qO- http://web-canary-svc >/dev/null 2>&1 &
    if [ $((i % 10)) -eq 0 ]; then
        echo "Sent $i requests..."
    fi
    sleep 0.1
done

# Wait for all background requests to complete
wait
echo "All 50 requests completed"
echo ""

# Method 2: In production, you would monitor using:
echo "=== Production Monitoring (What you'd use in real scenarios) ==="
echo "✅ Application Performance Monitoring (APM) tools:"
echo "   - New Relic, DataDog, Grafana, etc."
echo "✅ Application logs showing version numbers"  
echo "✅ Metrics collectors (Prometheus) tracking request counts per version"
echo "✅ Distributed tracing to follow requests through system"
echo ""

echo "=== Limitation of this Demo ==="
echo "⚠️  nginx doesn't show version info in responses"
echo "⚠️  In real applications, you'd:"
echo "   - Include version numbers in HTTP headers/responses"
echo "   - Log version info in application logs"
echo "   - Use monitoring tools to track version distribution"
echo "   - Set up alerts for error rate differences between versions"
```

**Real-world Monitoring Examples:**

**Application-level monitoring:**
```bash
# Your app might return version info like this:
curl -H "X-Canary-Debug: true" http://web-canary-svc/health
# Response: {"version": "v2-canary", "status": "healthy"}
```

**Prometheus metrics example:**
```
http_requests_total{version="stable"} 450
http_requests_total{version="canary"} 50
# Shows 50/500 = 10% canary traffic
```

**Log analysis example:**
```bash
# Count requests by version in application logs
kubectl logs -l track=stable | grep "GET /" | wc -l    # Stable requests
kubectl logs -l track=canary | grep "GET /" | wc -l    # Canary requests
```

### 3.5 Increase Canary Share to 50%

Simulate successful 10% phase and increase canary traffic:

```bash
echo "=== 10% Canary Phase: SUCCESS (simulated) ==="
echo "Metrics look good, proceeding to 50% canary..."

# Scale up canary to 5 replicas
kubectl scale deployment web-canary --replicas=5
kubectl rollout status deployment/web-canary

# Check new distribution (35.7% canary)
kubectl get deploy web-stable web-canary
echo "Current: 5 canary / (9 stable + 5 canary) = ~35.7% canary"

# To achieve true 50/50, scale down stable too
kubectl scale deployment web-stable --replicas=5
kubectl rollout status deployment/web-stable

# Verify 50/50 split
kubectl get deploy web-stable web-canary
echo "New: 5 canary / (5 stable + 5 canary) = 50% canary"

# Test the new distribution
STABLE_PODS=$(kubectl get pods -l track=stable --no-headers | wc -l)
CANARY_PODS=$(kubectl get pods -l track=canary --no-headers | wc -l)
TOTAL_PODS=$((STABLE_PODS + CANARY_PODS))
CANARY_PERCENT=$((CANARY_PODS * 100 / TOTAL_PODS))

echo "=== 50% Canary Distribution ==="
echo "Stable pods: $STABLE_PODS"
echo "Canary pods: $CANARY_PODS"
echo "Canary traffic: ${CANARY_PERCENT}%"
```

### 3.6 Full Promotion (100% Canary)

After successful 50% phase, promote to full canary:

```bash
echo "=== 50% Canary Phase: SUCCESS (simulated) ==="
echo "All metrics healthy, promoting to 100% canary..."

# Option 1: Scale stable to 0 (keep deployment for quick rollback)
kubectl scale deployment web-stable --replicas=0
kubectl get deploy web-stable web-canary

# Verify 100% canary traffic
kubectl get pods -l app=web-canary --show-labels
echo "Now 100% traffic goes to canary (v2)"

# Test full canary
for i in {1..5}; do
    echo "Test $i: $(kubectl run curl-test --rm -i --image=busybox:1.36 --restart=Never -- wget -qO- http://web-canary-svc 2>/dev/null | head -1)"
done

# Optional: Rename canary to stable (production best practice)
# kubectl patch deployment web-canary -p '{"spec":{"selector":{"matchLabels":{"track":"stable"}},"template":{"metadata":{"labels":{"track":"stable"}}}}}'
```

### 3.7 Rollback Scenario

Simulate discovering an issue and rolling back:

```bash
echo "=== SIMULATING CANARY ROLLBACK ==="
echo "Issue detected in canary! Rolling back..."

# Fast rollback: Scale canary to 0
kubectl scale deployment web-canary --replicas=0

# Scale stable back up to handle all traffic
kubectl scale deployment web-stable --replicas=9
kubectl rollout status deployment/web-stable

# Verify rollback
kubectl get deploy web-stable web-canary
kubectl get pods -l app=web-canary --show-labels

echo "Rollback complete - all traffic back to stable v1"

# Test that traffic goes to stable
for i in {1..3}; do
    kubectl run curl-test --rm -i --image=busybox:1.36 --restart=Never -- wget -qO- http://web-canary-svc >/dev/null 2>&1 && echo "Success $i" || echo "Failed $i"
done

# Optional: Delete failed canary completely
# kubectl delete deployment web-canary
```

### 3.8 Advanced: Precise Traffic with Ingress (Optional)

For more precise traffic control, you can use ingress controllers:

```bash
# Example: NGINX Ingress Controller canary annotations (conceptual)
cat > nginx-canary-example.yaml << 'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: canary-ingress
  annotations:
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "10"  # Exactly 10%
    nginx.ingress.kubernetes.io/canary-by-header: "canary"
spec:
  ingressClassName: nginx
  rules:
  - host: myapp.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-canary-svc
            port:
              number: 80
EOF

# This requires NGINX Ingress Controller to be installed
# Installation: kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml

echo "NGINX Ingress example created (requires ingress controller to use)"
```

### 3.8.1 Canary Cleanup

```bash
# Clean up canary resources
kubectl delete deployment web-stable web-canary
kubectl delete service web-canary-svc

# Remove manifest files
rm -f canary-stable.yaml canary-v2-10.yaml canary-service.yaml nginx-canary-example.yaml

# Verify cleanup
kubectl get all
```

### 3.9 When to Use / Avoid
Use when: need progressive exposure & telemetry. Avoid when: lack of monitoring, or extremely latency-sensitive immediate switch needed.

---
## 4. Comparison Summary
| Aspect | Rolling | Blue/Green | Canary |
|--------|---------|------------|--------|
| Downtime | Minimal | None (switch atomic) | None (gradual) |
| Resource Overhead | Low | High (double) | Moderate (extra canary subset) |
| Rollback Speed | Moderate (another rollout) | Instant (switch back) | Fast (scale down canary) |
| Risk Exposure | Medium (all users gradually) | High (all users instantly) | Low (subset first) |
| Complexity | Low | Medium | Medium-High (needs monitoring) |

---
## 5. Observability & Monitoring (Essential for Production)

### 5.1 Why Observability Matters

**For Rolling Updates:**
- Monitor deployment progress and health
- Detect failed rollouts early
- Ensure zero-downtime during updates

**For Blue/Green:**
- Validate Green environment before switch
- Monitor traffic switch success
- Quick detection of post-switch issues

**For Canary:**
- **CRITICAL** - Success depends entirely on good monitoring
- Compare metrics between stable and canary versions
- Make data-driven decisions about rollout progression

### 5.2 Basic Kubernetes Monitoring

```bash
# View Pod labels (essential for understanding deployments)
kubectl get pods --show-labels

# Resource usage (requires metrics-server)
kubectl top pods --sort-by=cpu
kubectl top nodes

# Pod status and events
kubectl get pods -o wide
kubectl describe pod <pod-name>

# Deployment status and history
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>

# Service endpoints (verify traffic routing)
kubectl get endpoints <service-name> -o wide

# Recent events in namespace
kubectl get events --sort-by=.lastTimestamp
```

### 5.3 Production Monitoring Stack

**Essential Tools for Production Deployments:**

**1. Metrics Collection:**
```bash
# Prometheus + Grafana setup (conceptual)
# - Prometheus scrapes metrics from applications
# - Grafana creates dashboards and alerts
# - Alert Manager sends notifications

# Key metrics to monitor:
# - Request rate (requests per second)
# - Error rate (percentage of failed requests)  
# - Response time (latency percentiles)
# - Resource usage (CPU, memory)
```

**2. Application Metrics Example:**
```yaml
# Your application should expose metrics like:
http_requests_total{method="GET",status="200",version="v1"} 1500
http_requests_total{method="GET",status="500",version="v1"} 10
http_request_duration_seconds{version="v1",quantile="0.95"} 0.2

http_requests_total{method="GET",status="200",version="v2"} 150  
http_requests_total{method="GET",status="500",version="v2"} 5
http_request_duration_seconds{version="v2",quantile="0.95"} 0.18
```

**3. Canary Decision Framework:**
```bash
# Promote canary if:
# ✅ Error rate ≤ stable version error rate
# ✅ 95th percentile latency ≤ stable + 10%
# ✅ No increase in timeout errors
# ✅ Business metrics remain stable

# Rollback canary if:
# ❌ Error rate > 2x stable version
# ❌ Latency > stable + 50%  
# ❌ New error types appear
# ❌ Business metrics decline
```

### 5.4 Deployment-Specific Monitoring

**Rolling Update Monitoring:**
```bash
# Watch deployment progress
watch -n 2 'kubectl get pods -l app=myapp -o wide'

# Monitor service availability during rollout  
while true; do
  kubectl run test --rm -i --image=busybox --restart=Never -- wget -qO- http://myapp-svc >/dev/null && echo "✅ $(date)" || echo "❌ $(date)"
  sleep 1
done
```

**Blue/Green Monitoring:**
```bash
# Before switch: verify both environments healthy
kubectl run test-blue --rm -i --image=busybox --restart=Never -- wget -qO- http://blue-test-svc
kubectl run test-green --rm -i --image=busybox --restart=Never -- wget -qO- http://green-test-svc

# After switch: monitor for issues
kubectl get endpoints production-svc -o wide  # Should show Green IPs
```

**Canary Monitoring:**
```bash
# Monitor Pod distribution
kubectl get pods -l app=myapp --show-labels | grep -c "stable"
kubectl get pods -l app=myapp --show-labels | grep -c "canary"

# Simple health check comparison
echo "Testing stable version:"
kubectl run test-stable --rm -i --image=busybox --restart=Never -- wget -qO- http://stable-test-svc

echo "Testing canary version:"  
kubectl run test-canary --rm -i --image=busybox --restart=Never -- wget -qO- http://canary-test-svc
```

### 5.5 Alerting Strategy

**Critical Alerts (immediate response):**
- Deployment stuck/failed
- Error rate spike during rollout
- Complete service unavailability
- Rollback required

**Warning Alerts (investigate soon):**
- Slow rollout progress
- Increased latency during deployment
- Resource usage spikes
- Canary metrics degradation

**Example Alert Rules:**
```yaml
# Prometheus alerting rules example
groups:
- name: deployment_alerts
  rules:
  - alert: DeploymentStuck
    expr: kube_deployment_status_replicas != kube_deployment_status_replicas_available
    for: 10m
    
  - alert: CanaryErrorRateHigh  
    expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
    for: 2m
```

### 5.6 Logging Best Practices

```bash
# Structure logs for easy parsing
# ✅ Good: {"timestamp": "2024-01-01T12:00:00Z", "level": "INFO", "version": "v2", "msg": "Request processed"}
# ❌ Bad: "Jan 1 12:00:00 - Request processed"

# Include deployment metadata in logs
kubectl logs -l app=myapp | grep '"version":"v2"' | wc -l

# Centralized logging (conceptual)
# - ELK Stack (Elasticsearch, Logstash, Kibana)
# - Fluentd/Fluent Bit for log collection
# - Structured logging in JSON format
```

**Key takeaway:** In production, observability isn't optional—it's what makes deployment strategies safe and reliable!

---
## 6. Final Lab Cleanup

### 6.1 Complete Resource Cleanup

```bash
# Method 1: Delete entire namespace (recommended)
kubectl delete namespace deploy-strategies-lab --timeout=300s

# Method 2: If you want to keep namespace but clean everything
# kubectl delete all --all -n deploy-strategies-lab

# Reset kubectl context to default
kubectl config set-context --current --namespace=default

# Verify cleanup
kubectl get namespaces | grep deploy-strategies-lab  # Should return nothing

# Clean up local files
cd ~/k8s-deployment-lab
rm -f *.yaml
ls -la  # Should be empty
```

### 6.2 Optional: Cluster Cleanup

If you used minikube or kind for this lab:

```bash
# Minikube cleanup
minikube stop
minikube delete

# Kind cleanup
kind delete cluster --name lab-cluster

# Verify
docker ps  # Should show no kubernetes containers
```

---
## 7. Troubleshooting
| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| Pods Pending | Insufficient cluster resources | Scale cluster / reduce replicas |
| Rollout hangs | Readiness probe failing | `kubectl describe pod <name>`; fix probe path/port |
| Service no endpoints | Selector mismatch | Compare `spec.selector` with Pod labels |
| Rollback not working | Using `kubectl apply` without change | Use `kubectl rollout history` to confirm revisions |
| Uneven canary traffic | Small sample size | Increase total requests or adjust replicas |

**Diagnostic Commands:**
```bash
# Detailed deployment info
kubectl describe deployment <name>

# Pod logs
kubectl logs <pod-name>
kubectl logs -f <pod-name>  # Follow logs

# Recent events
kubectl get events --sort-by=.lastTimestamp --namespace=deploy-strategies-lab

# Resource status
kubectl get all -o wide

# Node status
kubectl get nodes -o wide
kubectl describe node <node-name>

# Debugging network issues
kubectl run debug --rm -it --image=busybox:1.36 --restart=Never -- /bin/sh
# Then inside pod: wget -qO- http://service-name
```

**Quick Fixes:**
```bash
# Force delete stuck pods
kubectl delete pod <pod-name> --grace-period=0 --force

# Restart deployment (rolling restart)
kubectl rollout restart deployment/<name>

# Scale to 0 and back up
kubectl scale deployment <name> --replicas=0
kubectl scale deployment <name> --replicas=3

# Check resource quotas
kubectl describe quota -n deploy-strategies-lab
kubectl top nodes  # If metrics-server available
```

---
## 8. Extension Ideas
- Add an Ingress and real HTTP app printing version.
- Automate canary promotion with Argo Rollouts or Flagger.
- Add Prometheus metrics gating (error rate threshold).
- Integrate CI pipeline applying manifests.

---
## 9. Quick Decision Guide
| Need | Choose |
|------|--------|
| Simplicity & minimal config | Rolling |
| Fast rollback & full pre-prod test | Blue/Green |
| Gradual risk exposure & metrics-based gates | Canary |

---
## 10. Key kubectl Commands Cheat Sheet

### 10.1 Essential Commands (Ubuntu)
```bash
# Apply/Create resources
kubectl apply -f <file>
kubectl create -f <file>

# Get resources
kubectl get deploy,rs,pods,svc -o wide
kubectl get all --show-labels
kubectl get pods -l app=myapp -w  # Watch mode

# Deployments
kubectl rollout status deployment/<name> --timeout=300s
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
kubectl rollout restart deployment/<name>

# Scaling
kubectl scale deployment <name> --replicas=<n>
kubectl autoscale deployment <name> --min=2 --max=10 --cpu-percent=80

# Services and networking
kubectl patch service <svc> -p '{"spec":{"selector":{"app":"new-app"}}}'
kubectl port-forward svc/<service> <local-port>:<service-port>
kubectl expose deployment <name> --port=80 --type=ClusterIP

# Debugging
kubectl describe <resource> <name>
kubectl logs <pod> -f --previous
kubectl exec -it <pod> -- /bin/bash
kubectl get events --sort-by=.lastTimestamp
```

### 10.2 Advanced Commands
```bash
# Resource management
kubectl top pods --sort-by=cpu
kubectl top nodes
kubectl describe quota
kubectl get limitrange

# Batch operations
kubectl delete pods -l app=myapp
kubectl get pods --field-selector=status.phase=Running
kubectl get pods -o jsonpath='{.items[*].metadata.name}'

# Configuration
kubectl config view
kubectl config get-contexts
kubectl config use-context <context>
kubectl config set-context --current --namespace=<ns>
```

---
## 11. Glossary
| Term | Definition |
|------|------------|
| ReplicaSet | Maintains stable set of replica Pods.| 
| Readiness Probe | Determines if Pod is ready to accept traffic. |
| Liveness Probe | Determines if container should be restarted. |
| Surge | Temporary extra Pods during RollingUpdate. |
| Canary | Small initial subset of new version Pods. |

---
## 12. Learning Summary & Next Steps

### 12.1 What You've Learned

**Core Concepts Mastered:**
- ✅ **Rolling Updates**: Gradual replacement maintaining availability
- ✅ **Blue/Green**: Atomic traffic switching between environments  
- ✅ **Canary**: Progressive exposure with risk mitigation
- ✅ **Kubernetes Networking**: Services, selectors, and endpoints
- ✅ **Deployment Management**: Rollouts, rollbacks, and scaling

**Key Skills Developed:**
- Reading and writing Kubernetes manifests
- Using kubectl for deployment operations
- Monitoring deployments in real-time
- Understanding traffic routing and load balancing
- Troubleshooting deployment issues

### 12.2 Decision Framework

**Quick Reference - When to Use Each Strategy:**

| Scenario | Strategy | Reason |
|----------|----------|---------|
| Regular bug fixes & minor updates | **Rolling Update** | Simple, low-risk, minimal resources |
| Critical app requiring instant rollback | **Blue/Green** | Zero-downtime switch, immediate rollback |
| Major feature with uncertain user impact | **Canary** | Gradual exposure, data-driven decisions |
| Breaking changes in APIs | **Blue/Green** | Complete environment isolation |
| Resource-constrained environment | **Rolling Update** | No extra resource requirements |
| High-traffic consumer application | **Canary** | Minimize blast radius of issues |

### 12.3 Production Readiness Checklist

Before using these strategies in production, ensure you have:

**Infrastructure Requirements:**
- [ ] Sufficient cluster resources for your chosen strategy
- [ ] Health checks (readiness & liveness probes) configured
- [ ] Resource limits and requests defined
- [ ] Multiple replicas for high availability

**Monitoring & Observability:**
- [ ] Application metrics collection (Prometheus/similar)
- [ ] Centralized logging (ELK stack/similar)
- [ ] Alerting rules for deployment failures
- [ ] Dashboards for monitoring deployments
- [ ] Runbooks for common issues

**Automation & Process:**
- [ ] CI/CD pipeline integration
- [ ] Automated testing before deployments
- [ ] Approval processes for production changes
- [ ] Rollback procedures documented and tested
- [ ] Post-deployment verification steps

### 12.4 Advanced Topics to Explore

**1. GitOps & Advanced Deployment Tools:**
```bash
# Argo Rollouts - Advanced deployment strategies
# Features: Canary analysis, automatic rollbacks, metric-based decisions
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# Flagger - Progressive delivery operator
# Features: Automated canary deployments with Istio/Linkerd integration
```

**2. Service Mesh Integration:**
```bash
# Istio - Advanced traffic management
# Features: Precise traffic splitting, circuit breakers, security policies

# Linkerd - Lightweight service mesh  
# Features: Traffic splitting, observability, automatic mTLS
```

**3. Advanced Monitoring:**
```bash
# Jaeger - Distributed tracing
# Track requests across microservices during deployments

# Prometheus + Grafana - Metrics & alerting
# Monitor deployment success rates and performance metrics
```

### 12.5 Common Production Patterns

**1. Staged Rollouts:**
```
Development → Staging → Canary (10%) → Canary (50%) → Full Production
```

**2. Feature Flags + Canary:**
```
Deploy code with feature flags → Canary deployment → Enable features gradually
```

**3. Database Migrations:**
```
Blue/Green: Backward-compatible schema changes first
Rolling: Forward-only migrations with careful planning
```

### 12.6 Troubleshooting Experience

**What You Can Now Debug:**
- Stuck deployments and rollout failures
- Service routing issues and endpoint problems
- Pod scheduling and resource constraints
- Health check failures preventing updates
- Traffic distribution problems in canary deployments

**Commands You've Mastered:**
```bash
kubectl rollout status/history/undo
kubectl describe deployment/pod/service
kubectl get pods/rs/endpoints -o wide
kubectl patch service (for Blue/Green switches)
kubectl scale deployment (for canary adjustments)
```

### 12.7 Real-World Application

**Your Next Steps:**
1. **Start Small**: Use rolling updates for non-critical applications
2. **Add Monitoring**: Implement basic metrics and logging
3. **Graduate to Canary**: For customer-facing applications
4. **Master Blue/Green**: For critical systems requiring instant rollback
5. **Automate**: Integrate with CI/CD pipelines
6. **Scale Up**: Apply to microservices architectures

### 12.8 Keep Learning

**Recommended Resources:**
- **Kubernetes Documentation**: Official deployment strategies guide
- **CNCF Projects**: Argo, Flagger, Istio for advanced scenarios
- **Books**: "Kubernetes Up & Running", "Site Reliability Engineering"
- **Practice**: Set up monitoring in your test environments
- **Community**: Join Kubernetes Slack channels for real-world experiences

---

**Congratulations!** 🎉

You've completed a comprehensive hands-on exploration of Kubernetes deployment strategies. You now have the foundation to safely deploy applications in production environments with confidence.

Remember: **The best deployment strategy is the one you can monitor, understand, and rollback quickly when needed.**

Happy Shipping! 🚀
