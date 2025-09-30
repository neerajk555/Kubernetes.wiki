Learn and practice the essential workload primitives in Kubernetes:
1. Pod
2. ReplicaSet
3. Deployment
4. StatefulSet
5. DaemonSet

This lab is intentionally self‑contained. You can run every command from your current working directory. No extra folder structure is required. Windows `cmd.exe` friendly commands are provided (replace with PowerShell or Bash equivalents if desired).

---
## 0. Prerequisites & Complete Setup (Ubuntu)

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

# Verify minikube is running
minikube status
```

**Option B: Kind (Kubernetes in Docker)**
```bash
# Install kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

# Create a cluster
kind create cluster --name core-objects-lab

# Verify kind cluster
kind get clusters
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

**You should see output like:**
```
NAME                 STATUS   ROLES           AGE   VERSION
minikube             Ready    control-plane   1m    v1.28.3
```
All nodes should show `Ready` status.

### 0.4 Create Lab Namespace & Working Directory

We'll isolate objects in their own namespace so cleanup is easy.

```bash
# Delete existing namespace if it exists (ignore errors if not found)
kubectl delete namespace core-objects-lab --ignore-not-found=true

# Create fresh namespace
kubectl create namespace core-objects-lab

# Set as default namespace for current session
kubectl config set-context --current --namespace=core-objects-lab

# Verify namespace creation
kubectl get namespace core-objects-lab
```

**Expected output:**
```
NAME               STATUS   AGE
core-objects-lab   Active   5s
```

### 0.5 Create Lab Working Directory

```bash
# Create a working directory for lab files
mkdir -p ~/k8s-core-objects-lab
cd ~/k8s-core-objects-lab

# Verify you're in the right directory
pwd
# Should show: /home/your-username/k8s-core-objects-lab

# All subsequent commands assume you're in this directory
```

**You're ready to proceed if:**
- `kubectl get nodes` shows Ready nodes
- `kubectl config current-context` shows your cluster
- Current namespace is `core-objects-lab`
- You're in the `~/k8s-core-objects-lab` directory

---
## 1. Pod – The Smallest Deployable Unit

### 1.1 Concept & Why Pods Matter

**What is a Pod?**
A Pod is the smallest deployable unit in Kubernetes. Think of it as a "wrapper" around your application containers. It's like a shared apartment where containers live together.

**Key Pod Characteristics:**
- **One or more containers**: Usually just one, but sometimes helper containers (called "sidecar" containers)
- **Shared network**: All containers in a Pod share the same IP address and can communicate via `localhost`
- **Shared storage**: Containers can share files through mounted volumes
- **Scheduled together**: All containers in a Pod always run on the same physical machine (node)
- **Live and die together**: If the Pod is deleted, all containers inside are deleted

**Real-world analogy:**
Think of a Pod like a shared apartment:
- The apartment = Pod
- Roommates = containers
- They share the same address (IP), utilities (network), and storage space (volumes)
- If the landlord evicts the apartment, all roommates have to leave together

**Why not just use containers directly?**
- Kubernetes needs to manage networking, storage, and scheduling
- Pods provide a consistent way to handle these concerns
- Multiple containers in a Pod can work together closely (like a web server + log collector)

**When do you use Pods directly?**
- **Testing and learning** (like this lab)
- **One-off tasks** or debugging
- **In production**: Almost never directly - you use higher-level objects like Deployments

**Production reality:**
In real applications, you create Deployments, StatefulSets, or other controllers that create and manage Pods for you. But understanding Pods is essential because everything else builds on this concept.

### 1.2 Create Simple Pod Manifest

**Understanding Kubernetes Manifests**
A "manifest" is a YAML file that describes what you want Kubernetes to create. Think of it like a recipe or blueprint. You tell Kubernetes "I want this", and it makes it happen.

**Step 1: Create the Pod manifest file**
```bash
# Create pod-simple.yaml using cat (heredoc)
# This creates a file with multiple lines of content
cat > pod-simple.yaml << 'EOF'
apiVersion: v1          # Which version of Kubernetes API to use
kind: Pod              # What type of object we're creating
metadata:              # Information ABOUT the Pod
  name: hello-pod      # What to call this Pod (must be unique in namespace)
  labels:              # Tags we can use to find/group this Pod later
    app: hello         # Label: app=hello (useful for Services and selectors)
spec:                  # The DESIRED state - what we want the Pod to look like
  containers:          # List of containers to run in this Pod
    - name: web        # Name of the container (must be unique within Pod)
      image: nginx:1.25.1   # Docker image to run (nginx web server)
      ports:           # Which ports the container uses
        - containerPort: 80  # nginx serves web traffic on port 80
      env:             # Environment variables for the container
        - name: MESSAGE
          value: "Hello from a Pod"
      readinessProbe:  # How Kubernetes checks if container is ready for traffic
        httpGet:       # Make HTTP request to check health
          path: /      # Check the root path "/"
          port: 80     # On port 80
        initialDelaySeconds: 5   # Wait 5 seconds before first check
        periodSeconds: 10        # Check every 10 seconds
      livenessProbe:   # How Kubernetes checks if container is healthy
        httpGet:       # Make HTTP request to check health
          path: /      # Check the root path "/"
          port: 80     # On port 80
        initialDelaySeconds: 15  # Wait 15 seconds before first check
        periodSeconds: 20        # Check every 20 seconds
EOF

# Verify the file was created
ls -la pod-simple.yaml
echo "Content of the Pod manifest:"
cat pod-simple.yaml
```

**Let's understand each part:**

**`apiVersion: v1`**: 
- Tells Kubernetes which API version to use
- Different objects use different versions
- `v1` is the stable version for basic objects like Pods

**`kind: Pod`**: 
- Specifies what type of Kubernetes object this is
- Could be Pod, Deployment, Service, etc.

**`metadata`**: 
- Information about the object (name, labels, annotations)
- `name`: Must be unique within the namespace
- `labels`: Key-value pairs for organizing and selecting objects

**`spec`**: 
- The desired specification - what you want
- For Pods, this means which containers to run and how

**Health Probes Explained:**
- **readinessProbe**: "Is this container ready to receive traffic?"
  - If fails, Kubernetes removes it from Services (no traffic sent)
  - If passes, container can receive requests
- **livenessProbe**: "Is this container healthy and working?"
  - If fails, Kubernetes restarts the container
  - If passes, container keeps running

**Step 2: Apply and inspect the Pod**
```bash
# Apply the manifest (create the Pod)
kubectl apply -f pod-simple.yaml
# This tells Kubernetes: "Read my YAML file and create what I described"

# Watch the Pod come up in real-time (press Ctrl+C to exit)
kubectl get pods -w
# The -w flag means "watch" - you'll see status changes live

# Alternative: Wait for Pod to be ready (more automated)
kubectl wait --for=condition=Ready pod/hello-pod --timeout=60s
# This command waits up to 60 seconds for the Pod to be Ready

# Get basic Pod information
kubectl get pods
# Shows: NAME, READY, STATUS, RESTARTS, AGE

# Get detailed Pod information with more columns
kubectl get pods -o wide
# Shows additional info: IP, NODE (which machine it's running on)

# Get VERY detailed information (great for troubleshooting)
kubectl describe pod hello-pod
# Shows events, conditions, and full configuration

# Check what the application is logging
kubectl logs hello-pod
# Shows what nginx is writing to stdout/stderr

# Follow logs in real-time (like "tail -f")
kubectl logs -f hello-pod
# Press Ctrl+C to stop following
```

**Understanding Pod Lifecycle States:**
1. **Pending**: Kubernetes accepted the Pod but hasn't created containers yet
   - Usually downloading the container image
   - Or waiting for a node with enough resources
2. **ContainerCreating**: Pulling the image and starting containers
3. **Running**: At least one container is running
4. **Succeeded**: All containers completed successfully (for jobs/one-time tasks)
5. **Failed**: At least one container failed
6. **Unknown**: Can't determine Pod state (usually network issues)

**What you should see:**
```
NAME        READY   STATUS    RESTARTS   AGE   IP           NODE
hello-pod   1/1     Running   0          30s   10.244.0.5   minikube
```

**Interpreting the output:**
- **NAME**: hello-pod (what we named it)
- **READY**: 1/1 (1 out of 1 containers ready)
- **STATUS**: Running (Pod is working)
- **RESTARTS**: 0 (container hasn't crashed)
- **AGE**: 30s (how long it's been running)
- **IP**: 10.244.0.5 (internal cluster IP address)
- **NODE**: minikube (which node it's running on)

### 1.3 Interact with the Pod

**Execute commands inside the Pod:**
```bash
# Run a single command inside the container
kubectl exec hello-pod -- ls -la /usr/share/nginx/html

# Get an interactive shell (nginx uses /bin/bash)
kubectl exec -it hello-pod -- /bin/bash

# Inside the Pod shell, you can explore:
# ls -la /usr/share/nginx/html/
# cat /etc/nginx/nginx.conf
# ps aux
# curl localhost
# exit  # to leave the shell
```

**Test the web server:**
```bash
# Method 1: Port-forward to access from your Ubuntu machine
kubectl port-forward pod/hello-pod 8080:80 &
# Test from another terminal: curl http://localhost:8080
# Kill port-forward: pkill -f "port-forward"

# Method 2: Test from within cluster using temporary Pod
kubectl run curl-test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://$(kubectl get pod hello-pod -o jsonpath='{.status.podIP}')

# Method 3: Check if nginx is serving properly
kubectl exec hello-pod -- curl -s localhost
```

**Clean up the Pod:**
```bash
# Delete the Pod
kubectl delete -f pod-simple.yaml

# Verify it's gone
kubectl get pods
```

### 1.4 Key Takeaways
- Pods are ephemeral: if this Pod dies, it isn't automatically recreated because no controller owns it.
- Labels (`app: hello`) are metadata used later by Services and controllers.

---
## 2. ReplicaSet – Ensures a Stable Set of Replicas

### 2.1 Concept & Why ReplicaSets Are Important

**What is a ReplicaSet?**
A ReplicaSet is like a "Pod manager" whose job is simple: **keep N identical Pods running at all times**. It's the Kubernetes equivalent of "I want exactly 3 copies of my application running, no matter what happens."

**The Problem ReplicaSets Solve:**
Imagine you have a web application running in one Pod:
- ❌ If that Pod crashes → Your website goes down
- ❌ If the node (server) fails → Your website goes down  
- ❌ If you need to handle more traffic → One Pod might not be enough

**How ReplicaSets Help:**
- ✅ **High Availability**: If one Pod dies, others keep serving traffic
- ✅ **Self-Healing**: Crashed Pods are automatically replaced
- ✅ **Load Distribution**: Multiple Pods can handle more requests
- ✅ **Zero-Downtime Updates**: Can update Pods gradually (with Deployments)

**Real-world analogy:**
Think of a ReplicaSet like a restaurant manager:
- **Goal**: Always have 3 waiters on duty
- **Monitoring**: Constantly checks how many waiters are working
- **Action**: If a waiter calls in sick, immediately hire a replacement
- **Rules**: All waiters must be trained the same way (identical Pods)

**How ReplicaSets Work:**
1. **Desired State**: "I want 3 Pods running with these specifications"
2. **Current State**: "Right now I have 2 Pods running"  
3. **Action**: "I need to create 1 more Pod to match my desired state"
4. **Continuous Monitoring**: Always checking and fixing differences

**Key Components of a ReplicaSet:**
- **replicas**: How many identical Pods you want
- **selector**: How to identify which Pods belong to this ReplicaSet
- **template**: The blueprint for creating new Pods

**When do you use ReplicaSets directly?**
- **Learning**: Understanding how Kubernetes works (like this lab)
- **Simple scenarios**: Basic applications that don't need updates
- **In production**: Almost never directly - you use Deployments instead

**Why use Deployments instead?**
Deployments create and manage ReplicaSets for you, plus they add:
- Rolling updates (gradual updates without downtime)
- Rollback capabilities (undo bad updates)  
- Update history (track changes over time)

### 2.2 Create ReplicaSet Manifest

**Step 1: Create the ReplicaSet manifest**
```bash
# Create replicaset.yaml
cat > replicaset.yaml << 'EOF'
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: hello-rs
  labels:
    app: hello-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hello-rs
  template:
    metadata:
      labels:
        app: hello-rs
        tier: frontend
    spec:
      containers:
        - name: web
          image: nginx:1.25.1
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
          resources:
            requests:
              memory: "64Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "100m"
EOF

# Verify the file
cat replicaset.yaml
```

**Step 2: Apply and observe the ReplicaSet**
```bash
# Apply the ReplicaSet
kubectl apply -f replicaset.yaml

# Watch Pods being created
watch -n 2 'kubectl get pods -l app=hello-rs -o wide'
# Press Ctrl+C when all 3 Pods are Running

# Check ReplicaSet status
kubectl get rs hello-rs -o wide

# Get detailed ReplicaSet information
kubectl describe rs hello-rs

# List Pods with their labels
kubectl get pods -l app=hello-rs --show-labels
```

**Step 3: Test self-healing by deleting a Pod**
```bash
# Get Pod names
kubectl get pods -l app=hello-rs

# Delete one Pod (replace <POD_NAME> with actual name)
FIRST_POD=$(kubectl get pods -l app=hello-rs -o jsonpath='{.items[0].metadata.name}')
echo "Deleting Pod: $FIRST_POD"
kubectl delete pod $FIRST_POD

# Watch replacement Pod being created
kubectl get pods -l app=hello-rs -w
# Press Ctrl+C after new Pod is Running

# Verify we still have 3 Pods
kubectl get pods -l app=hello-rs
```

**Expected behavior:** The ReplicaSet immediately creates a new Pod to replace the deleted one.

### 2.3 CRITICAL CONCEPT: Selector vs Template

**Understanding the Selector-Template Relationship:**
This is one of the most important concepts in Kubernetes, and getting it wrong is a common beginner mistake.

**The Rule:**
`selector.matchLabels` must EXACTLY match `template.metadata.labels`

**Why this matters:**
- **selector.matchLabels**: "These are the Pods I manage"  
- **template.metadata.labels**: "When I create new Pods, give them these labels"
- If they don't match, the ReplicaSet can't find or manage its own Pods!

**What happens if they don't match:**
```yaml
# ❌ BROKEN EXAMPLE - DON'T DO THIS
spec:
  selector:
    matchLabels:
      app: hello-rs        # ReplicaSet looks for Pods with app=hello-rs
  template:
    metadata:
      labels:
        app: different-name  # But creates Pods with app=different-name
```

**Result**: 
- ReplicaSet creates Pods with `app=different-name`
- ReplicaSet looks for Pods with `app=hello-rs`
- ReplicaSet can't find its own Pods
- ReplicaSet thinks no Pods exist, creates more Pods infinitely!

**Correct example:**
```yaml
# ✅ CORRECT EXAMPLE
spec:
  selector:
    matchLabels:
      app: hello-rs        # ReplicaSet looks for app=hello-rs
  template:
    metadata:
      labels:
        app: hello-rs       # Creates Pods with app=hello-rs ← MATCHES!
```

**Memory trick:**
"The ReplicaSet must be able to find the Pods it creates. If it creates Pods with label X, it must search for label X."

### 2.4 Scale the ReplicaSet

**Scale up to 5 replicas:**
```bash
# Scale the ReplicaSet
kubectl scale rs/hello-rs --replicas=5

# Watch the new Pods being created
kubectl get pods -l app=hello-rs -w
# Press Ctrl+C when all 5 Pods are Running

# Verify scaling
kubectl get rs hello-rs
kubectl get pods -l app=hello-rs -o wide
```

**Scale down to 2 replicas:**
```bash
# Scale down
kubectl scale rs/hello-rs --replicas=2

# Watch Pods being terminated
kubectl get pods -l app=hello-rs -w
# Press Ctrl+C when only 2 Pods remain

# Check final state
kubectl get rs hello-rs
kubectl get pods -l app=hello-rs
```

**Clean up ReplicaSet:**
```bash
# Delete the ReplicaSet (this deletes all Pods too)
kubectl delete rs hello-rs

# Verify cleanup
kubectl get pods -l app=hello-rs
kubectl get rs
```

### 2.5 Key Takeaways
- ReplicaSet = self-healing for stateless Pods.
- No rollout strategy built-in (that's why Deployment exists).

---
## 3. Deployment – Declarative Updates for Pods & ReplicaSets

### 3.1 Concept & Why Deployments Are Essential

**What is a Deployment?**
A Deployment is like a "ReplicaSet manager" that adds intelligence for updating applications safely. It's the most commonly used object in production Kubernetes.

**The Problem Deployments Solve:**
With just ReplicaSets:
- ❌ To update your app, you must manually delete old Pods and create new ones
- ❌ This causes downtime (no Pods running during the switch)
- ❌ If the new version is broken, you can't easily go back
- ❌ No history of changes

**What Deployments Add:**
- ✅ **Rolling Updates**: Update Pods gradually (always some running)
- ✅ **Zero Downtime**: Users never notice the update
- ✅ **Automatic Rollbacks**: Instantly undo bad updates  
- ✅ **Change History**: Track what changed and when
- ✅ **Declarative**: Just describe what you want, Kubernetes figures out how

**Real-world analogy:**
Think of updating an office building's elevators:
- **ReplicaSet approach**: Shut down all elevators, replace them, turn back on (downtime!)
- **Deployment approach**: Replace elevators one by one while others keep working (no downtime!)

**How Deployments Work - The Magic Behind the Scenes:**
1. **You have**: Deployment → ReplicaSet A (running 3 Pods with v1.0)
2. **You update**: Change image to v2.0 in Deployment
3. **Deployment creates**: New ReplicaSet B (for v2.0 Pods)
4. **Rolling update process**:
   - ReplicaSet B creates 1 Pod with v2.0
   - When v2.0 Pod is ready, ReplicaSet A deletes 1 v1.0 Pod  
   - Repeat until all Pods are v2.0
5. **Final state**: Deployment → ReplicaSet B (3 Pods with v2.0), ReplicaSet A (0 Pods, kept for rollback)

**Deployment Hierarchy:**
```
Deployment (manages updates)
    ↓
ReplicaSet (manages Pod replicas)  
    ↓
Pods (run your application)
```

**Key Deployment Features:**
- **Declarative**: Describe desired state, Kubernetes handles the "how"
- **Rolling Updates**: Configurable update strategies (how many Pods to update at once)
- **Rollbacks**: Instantly return to any previous version
- **Pausing/Resuming**: Stop an update midway if needed
- **History**: Track all changes with revision numbers

**When to use Deployments:**
- ✅ **Production applications** (99% of the time)
- ✅ **Stateless applications** (web servers, APIs, microservices)
- ✅ **When you need updates** without downtime
- ✅ **When you might need rollbacks**

### 3.2 Create Your First Deployment - Understanding Every Detail

**Step 1: Create deployment-v1.yaml with comprehensive explanations**

```bash
# Create the initial deployment manifest
cat > deployment-v1.yaml << 'EOF'
apiVersion: apps/v1      # API version for Deployments
kind: Deployment         # We're creating a Deployment (not a Pod or ReplicaSet)
metadata:
  name: web-deploy       # Name of our Deployment
  labels:
    app: web-deploy      # Labels for the Deployment itself (organizational)
spec:
  replicas: 3            # How many identical Pods we want running
  
  # 🔧 UPDATE STRATEGY CONFIGURATION
  revisionHistoryLimit: 5     # Keep history of last 5 deployments (for rollbacks)
  strategy:                   # How to handle updates
    type: RollingUpdate       # Update Pods gradually (vs. Recreate which kills all then creates)
    rollingUpdate:
      maxUnavailable: 1       # Max 1 Pod can be down during update
      maxSurge: 1            # Max 1 extra Pod can exist during update
  
  # 🎯 SELECTOR - How Deployment finds its Pods
  selector:
    matchLabels:
      app: web-deploy    # Must match the labels in template below!
  
  # 📝 POD TEMPLATE - What each Pod should look like
  template:
    metadata:
      labels:
        app: web-deploy  # CRITICAL: Must match selector above
        version: v1      # Extra label to track version (useful for debugging)
    spec:
      containers:
        - name: web
          image: nginx:1.25.1    # Docker image (we'll update this later)
          ports:
            - containerPort: 80  # Container listens on port 80
          
          # 🌍 ENVIRONMENT VARIABLES
          env:
            - name: APP_VERSION
              value: "v1"        # Helps us track which version is running
          
          # 🏥 HEALTH CHECKS
          readinessProbe:        # "Is container ready for traffic?"
            httpGet:
              path: /            # Check root path
              port: 80
            initialDelaySeconds: 2   # Wait 2 seconds before first check
            periodSeconds: 5         # Check every 5 seconds
          livenessProbe:         # "Is container still healthy?"
            httpGet:
              path: /            # Check root path  
              port: 80
            initialDelaySeconds: 10  # Wait 10 seconds before first check
            periodSeconds: 15        # Check every 15 seconds
          
          # 💻 RESOURCE LIMITS (Important for production!)
          resources:
            requests:            # Minimum resources guaranteed
              memory: "64Mi"     # Guaranteed 64MB RAM
              cpu: "50m"         # Guaranteed 0.05 CPU cores (50 millicores)
            limits:              # Maximum resources allowed
              memory: "128Mi"    # Never use more than 128MB RAM  
              cpu: "100m"        # Never use more than 0.1 CPU cores
EOF

# Verify the manifest
cat deployment-v1.yaml
```

EOF
```

**📖 Understanding Each Configuration Section:**

**🎯 Update Strategy Deep Dive:**
- **`revisionHistoryLimit: 5`**: Keeps history of last 5 deployments for rollbacks
- **`type: RollingUpdate`**: Updates Pods gradually (alternative: `Recreate` kills all first)
- **`maxUnavailable: 1`**: At most 1 Pod can be down during updates
- **`maxSurge: 1`**: At most 1 extra Pod can exist during updates

**Example Rolling Update Process:**
```
Initial: [Pod1] [Pod2] [Pod3]           (3 running)
Step 1:  [Pod1] [Pod2] [Pod3] [Pod4*]   (4 total: 3 old + 1 new)
Step 2:  [Pod2] [Pod3] [Pod4*] [Pod5*]  (4 total: 2 old + 2 new)  
Step 3:  [Pod3] [Pod4*] [Pod5*] [Pod6*] (4 total: 1 old + 3 new)
Final:   [Pod4*] [Pod5*] [Pod6*]        (3 new running)
* = new version
```

**💻 Resource Limits Explained:**
- **requests**: "Please reserve this much for me" (guaranteed minimum)
- **limits**: "Never let me use more than this" (hard ceiling)
- **CPU units**: 1000m = 1 CPU core, 100m = 0.1 cores
- **Memory units**: Mi = Mebibytes, Gi = Gibibytes

**Step 2: Deploy and monitor the magic happening**

```bash
# Apply the deployment
kubectl apply -f deployment-v1.yaml

# Monitor deployment progress (watch it create everything)
kubectl rollout status deployment/web-deploy --timeout=300s

# 👀 Watch the creation process in real-time (run in separate terminal)
watch -n 2 'kubectl get pods -l app=web-deploy -o wide'

# Check what was created
kubectl get deployments -o wide
kubectl get rs -l app=web-deploy        # ReplicaSet created by Deployment
kubectl get pods -l app=web-deploy --show-labels

# Get detailed deployment information
kubectl describe deployment web-deploy
```

**🎉 What you should see:**
```
NAME         READY   UP-TO-DATE   AVAILABLE   AGE
web-deploy   3/3     3            3           1m
```

**📊 Understanding the output:**
- **READY**: 3/3 means 3 out of 3 desired Pods are ready and healthy
- **UP-TO-DATE**: 3 Pods have the current template version  
- **AVAILABLE**: 3 Pods are available to serve traffic
- **AGE**: How long since the Deployment was created

**Step 3: Explore the hierarchy Kubernetes created**

```bash
# Show the relationship: Deployment → ReplicaSet → Pods
echo "🎯 === DEPLOYMENT (Top Level Manager) ==="
kubectl get deployment web-deploy -o wide

echo "📋 === REPLICASET (Created by Deployment) ==="  
kubectl get rs -l app=web-deploy -o wide

echo "🚀 === PODS (Created by ReplicaSet) ==="
kubectl get pods -l app=web-deploy -o wide

# 🔗 Show ownership chain (who owns what)
echo "🔗 === OWNERSHIP REFERENCES ==="
kubectl describe deployment web-deploy | grep -A2 "NewReplicaSet"
kubectl get rs -l app=web-deploy -o jsonpath='{.items[0].metadata.ownerReferences[0].name}'
```

**🧠 Understanding the Naming Pattern:**
```
Deployment:  web-deploy
ReplicaSet:  web-deploy-[template-hash]    # Hash changes when template changes
Pods:        web-deploy-[template-hash]-[pod-hash]   # Each Pod gets unique hash
```

**Example:**
```
web-deploy                    <- Deployment
web-deploy-7d4b979f6d        <- ReplicaSet  
web-deploy-7d4b979f6d-abc123 <- Pod 1
web-deploy-7d4b979f6d-def456 <- Pod 2  
web-deploy-7d4b979f6d-ghi789 <- Pod 3
```

### 3.3 Create a Service for the Deployment

**Step 1: Create service manifest**
```bash
# Create service.yaml
cat > service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  labels:
    app: web-deploy
spec:
  type: ClusterIP
  selector:
    app: web-deploy
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
EOF

# Verify the manifest
cat service.yaml
```

**Step 2: Apply and inspect the Service**
```bash
# Apply the service
kubectl apply -f service.yaml

# Check service details
kubectl get service web-svc -o wide
kubectl describe service web-svc

# Verify service endpoints (should show 3 Pod IPs)
kubectl get endpoints web-svc -o wide

# Show the connection between Service and Pods
echo "=== Service Selector ==="
kubectl get service web-svc -o jsonpath='{.spec.selector}'
echo ""

echo "=== Pod Labels (should match selector) ==="
kubectl get pods -l app=web-deploy --show-labels
```

**Expected output for endpoints:**
```
NAME      ENDPOINTS                                 AGE
web-svc   10.244.0.10:80,10.244.0.11:80,10.244.0.12:80   1m
```

**Step 3: Test Service connectivity**
```bash
# Get Service IP
SERVICE_IP=$(kubectl get service web-svc -o jsonpath='{.spec.clusterIP}')
echo "Service IP: $SERVICE_IP"

# Test connectivity using temporary Pod
kubectl run curl-test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web-svc

# Alternative: Test with service IP directly
kubectl run curl-test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://$SERVICE_IP

# Test DNS resolution
kubectl run dns-test --rm -it --image=busybox:1.36 --restart=Never -- nslookup web-svc
```

### 3.4 Advanced Service Testing

**Comprehensive connectivity testing:**
```bash
# Test 1: Basic connectivity
echo "=== Test 1: Basic Service Connectivity ==="
kubectl run curl-test-1 --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web-svc

# Test 2: Multiple requests to observe load balancing
echo "=== Test 2: Load Balancing (5 requests) ==="
for i in {1..5}; do
  echo "Request $i:"
  kubectl run curl-test-$i --rm -i --image=busybox:1.36 --restart=Never -- wget -qO- http://web-svc 2>/dev/null | head -1
  sleep 1
done

# Test 3: Continuous monitoring (run in background)
echo "=== Test 3: Continuous Monitoring ==="
(for i in {1..20}; do
  kubectl run health-check --rm -i --image=busybox:1.36 --restart=Never -- wget -qO- http://web-svc >/dev/null 2>&1 && echo "$(date): SUCCESS" || echo "$(date): FAILED"
  sleep 2
done) &
HEALTH_PID=$!

# Let it run for a moment
sleep 10
kill $HEALTH_PID 2>/dev/null

# Test 4: Port forwarding to access from Ubuntu directly
echo "=== Test 4: Port Forwarding ==="
kubectl port-forward svc/web-svc 8080:80 &
PORT_FORWARD_PID=$!

# Wait for port-forward to establish
sleep 3

# Test from Ubuntu
echo "Testing from Ubuntu localhost..."
curl -s http://localhost:8080 | head -5

# Clean up port-forward
kill $PORT_FORWARD_PID
```

**(If connectivity test hangs initially, readiness probes may still be warming up - wait 30 seconds and retry)**

### 3.5 Perform a Rolling Update (v2)

**Step 1: Create updated deployment manifest**
```bash
# Create deployment-v2.yaml (updated image and version label)
cat > deployment-v2.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deploy
  labels:
    app: web-deploy
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: web-deploy
  template:
    metadata:
      labels:
        app: web-deploy
        version: v2
    spec:
      containers:
        - name: web
          image: nginx:1.25.2  # Updated image version
          ports:
            - containerPort: 80
          env:
            - name: APP_VERSION
              value: "v2"  # Updated environment variable
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 2
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 15
          resources:
            requests:
              memory: "64Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "100m"
EOF

# Show the differences between v1 and v2
echo "=== Differences between v1 and v2 ==="
echo "Image: nginx:1.25.1 → nginx:1.25.2"
echo "Version label: v1 → v2"
echo "APP_VERSION env: v1 → v2"
```

**Step 2: Execute rolling update with monitoring**

*Open a second terminal and run this to watch the rollout:*
```bash
# Terminal 2: Watch Pods during rollout
watch -n 1 'kubectl get pods -l app=web-deploy -o wide'
```

*In your main terminal:*
```bash
# Apply the v2 deployment (triggers rolling update)
kubectl apply -f deployment-v2.yaml

# Monitor rollout status
kubectl rollout status deployment/web-deploy --timeout=300s

# Check deployment history
kubectl rollout history deployment/web-deploy

# Verify new ReplicaSet was created
kubectl get rs -l app=web-deploy -o wide
```

**Step 3: Observe the rolling update process**
```bash
# Check both old and new ReplicaSets
echo "=== ReplicaSet Status ==="
kubectl get rs -l app=web-deploy

# Check Pod details to see the update
echo "=== Pod Details ==="
kubectl get pods -l app=web-deploy --show-labels

# Verify the image was updated
echo "=== Container Images ==="
kubectl get pods -l app=web-deploy -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'

# Check deployment events
kubectl describe deployment web-deploy | tail -20
```

**Expected behavior during rolling update:**
1. New ReplicaSet created with v2 Pods
2. One v2 Pod created (maxSurge=1)
3. Once v2 Pod is Ready, one v1 Pod terminated (maxUnavailable=1)
4. Process repeats until all Pods are v2
5. Old ReplicaSet scaled to 0 but preserved for rollback

### 3.6 View Rollout History & Perform Rollback

**Step 1: Examine rollout history**
```bash
# View rollout history
kubectl rollout history deployment/web-deploy

# Get detailed info about specific revisions
echo "=== Revision 1 Details ==="
kubectl rollout history deployment/web-deploy --revision=1

echo "=== Revision 2 Details ==="
kubectl rollout history deployment/web-deploy --revision=2

# Check current deployment status
kubectl get deployment web-deploy -o wide
```

**Step 2: Perform rollback to previous version**
```bash
# Start watching Pods in another terminal
# watch -n 1 'kubectl get pods -l app=web-deploy -o wide'

# Rollback to previous revision
kubectl rollout undo deployment/web-deploy

# Monitor rollback progress
kubectl rollout status deployment/web-deploy

# Verify rollback completed
kubectl get pods -l app=web-deploy --show-labels

# Check that we're back to v1
kubectl get pods -l app=web-deploy -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'
```

**Step 3: Rollback to specific revision**
```bash
# Apply v2 again for demo
kubectl apply -f deployment-v2.yaml
kubectl rollout status deployment/web-deploy

# View updated history
kubectl rollout history deployment/web-deploy

# Rollback to specific revision (revision 1)
kubectl rollout undo deployment/web-deploy --to-revision=1

# Monitor the targeted rollback
kubectl rollout status deployment/web-deploy

# Verify we're on the target revision
kubectl describe deployment web-deploy | grep Image
```

**Clean up deployment resources:**
```bash
# Delete deployment and service
kubectl delete -f deployment-v2.yaml
kubectl delete -f service.yaml

# Verify cleanup
kubectl get deployments,services,pods -l app=web-deploy
```

### 3.7 Key Takeaways
- Deployment abstracts ReplicaSet lifecycle.
- Rolling updates give near zero downtime.
- Rollback simply targets a previous ReplicaSet revision.

---
## 4. StatefulSet – Ordered, Stable Identity & Storage

### 4.1 Concept & Why StatefulSets Are Special

**What is a StatefulSet?**
A StatefulSet is like a "special Deployment" for applications that need to remember who they are and maintain state between restarts. While Deployments treat all Pods as identical and replaceable, StatefulSets give each Pod a unique, persistent identity.

**The Problem StatefulSets Solve:**
**Deployments assume your app is "stateless":**
- ❌ Pod names are random (`web-deploy-abc123-xyz789`)
- ❌ When Pod restarts, it gets a completely new identity
- ❌ No persistent storage attached to specific Pods
- ❌ Pods can start/stop in any order

**This breaks applications like databases that need:**
- ✅ **Predictable names**: "I am database-0, always database-0"
- ✅ **Stable network identity**: Other Pods can find me at a consistent address
- ✅ **Persistent storage**: My data survives Pod restarts and reschedules
- ✅ **Ordered operations**: Start database-0, wait, then start database-1, etc.

**Real-world analogy:**
**Deployment = Hotel rooms**: Guests are identical, any room works, rooms are cleaned and reset between stays
**StatefulSet = Apartments**: Each resident has a specific address, personal belongings stay put, neighbors know exactly who lives where

**When to use StatefulSets:**

**✅ Perfect for:**
- **Databases**: PostgreSQL, MySQL, MongoDB (need persistent data)
- **Distributed systems**: Kafka, Zookeeper, Cassandra (need stable identities)  
- **Leader/follower apps**: Where one Pod is the "leader" and others are "followers"
- **Apps that store data**: Any app that writes important data to disk

**❌ Don't use for:**
- **Web servers**: nginx, Apache (stateless, any server works the same)
- **APIs**: REST services (don't need to remember previous requests)
- **Workers**: Job processors that don't store data
- **Microservices**: Most cloud-native apps are designed to be stateless

**StatefulSet Guarantees:**

1. **Ordered Deployment**: Pods created in sequence (0, then 1, then 2...)
2. **Ordered Scaling**: When scaling up, Pods created in order
3. **Ordered Deletion**: When scaling down, Pods deleted in reverse order  
4. **Stable Network Identity**: Pod `web-0` always gets the same DNS name
5. **Persistent Storage**: Pod `web-0` always gets the same storage volume

**StatefulSet vs Deployment:**

| Feature | Deployment | StatefulSet |
|---------|------------|-------------|
| Pod names | Random (`app-abc123-xyz`) | Ordered (`app-0`, `app-1`) |
| Storage | Shared or none | Individual persistent volumes |
| Scaling | Parallel (all at once) | Sequential (one by one) |
| Updates | Rolling (random order) | Rolling (ordered) |
| Use case | Stateless apps | Stateful apps |

**Examples of StatefulSet Use Cases:**
- **Database cluster**: PostgreSQL primary + replicas
- **Message queue**: Kafka brokers with persistent message storage
- **Monitoring**: Prometheus with persistent metrics data
- **File systems**: Distributed storage systems like Ceph

### 4.2 Headless Service - The Foundation for StatefulSet DNS

**Why Do StatefulSets Need a Headless Service?**

**The Problem:**
Regular Services give you one IP address for all Pods:
```
Normal Service: web-svc.default.svc.cluster.local → Load balances to any Pod
```

**What StatefulSets need:**
Each Pod needs its own predictable DNS name:
```
web-0.web-stateful-h.default.svc.cluster.local → Always Pod web-0
web-1.web-stateful-h.default.svc.cluster.local → Always Pod web-1
```

**What is a "Headless" Service?**
- **Regular Service**: Has a `clusterIP` that load-balances traffic
- **Headless Service**: `clusterIP: None` - no load balancing, direct Pod access
- **Purpose**: Provides DNS names for individual Pods, not load balancing

**Real-world analogy:**
- **Regular Service**: Hotel front desk (one number, they route your call to any available room)
- **Headless Service**: Apartment directory (each apartment has its own direct phone number)

**Create the Headless Service:**

```bash
cat > statefulset-service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-stateful-h     # This name becomes part of Pod DNS names
  labels:
    app: web-stateful
spec:
  clusterIP: None          # 🔑 HEADLESS: No cluster IP assigned
  selector:
    app: web-stateful      # Matches StatefulSet Pod labels
  ports:
    - port: 80            # Port the service exposes
      name: http          # Named port (helpful for multi-port services)
EOF
```

**📖 Understanding Headless Service Configuration:**

**`clusterIP: None`**: 
- This is what makes it "headless"
- No virtual IP address is assigned
- DNS returns individual Pod IPs instead of one service IP

**`selector: app: web-stateful`**:
- Must match the labels in your StatefulSet Pods
- Service will create DNS records for matching Pods

**DNS Names Created:**
When you have StatefulSet `web-stateful` with headless service `web-stateful-h`:
```
Pod web-stateful-0 → web-stateful-0.web-stateful-h.default.svc.cluster.local
Pod web-stateful-1 → web-stateful-1.web-stateful-h.default.svc.cluster.local
Pod web-stateful-2 → web-stateful-2.web-stateful-h.default.svc.cluster.local
```

**Pattern: `<pod-name>.<service-name>.<namespace>.svc.cluster.local`**

**Apply the headless service:**
```bash
kubectl apply -f statefulset-service.yaml

# Verify it was created as headless (no CLUSTER-IP)
kubectl get service web-stateful-h
# Should show: CLUSTER-IP = None

kubectl describe service web-stateful-h
```

### 4.3 Create StatefulSet Manifest

**Step 1: Create StatefulSet manifest**
```bash
# Create statefulset.yaml
cat > statefulset.yaml << 'EOF'
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web-stateful
  labels:
    app: web-stateful
spec:
  serviceName: web-stateful-h  # Must match headless service name
  replicas: 2
  selector:
    matchLabels:
      app: web-stateful
  template:
    metadata:
      labels:
        app: web-stateful
    spec:
      containers:
        - name: web
          image: nginx:1.25.1
          ports:
            - containerPort: 80
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
          volumeMounts:
            - name: web-storage
              mountPath: /usr/share/nginx/html
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
          resources:
            requests:
              memory: "64Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "100m"
  volumeClaimTemplates:
    - metadata:
        name: web-storage
      spec:
        accessModes: [ "ReadWriteOnce" ]
        resources:
          requests:
            storage: 1Gi
        # Note: Uses default StorageClass (adjust if needed)
EOF

# Verify the manifest
cat statefulset.yaml
```

**Step 2: Deploy StatefulSet and supporting service**
```bash
# Apply headless service first (required by StatefulSet)
kubectl apply -f statefulset-service.yaml

# Apply StatefulSet
kubectl apply -f statefulset.yaml

# Watch ordered Pod creation
echo "=== Watching StatefulSet Pod Creation (ordered) ==="
kubectl get statefulset web-stateful -w &
WATCH_PID=$!

# Watch in detailed mode
watch -n 2 'echo "=== StatefulSet Status ==="; kubectl get sts web-stateful; echo "=== Pods ==="; kubectl get pods -l app=web-stateful -o wide; echo "=== PVCs ==="; kubectl get pvc'
# Press Ctrl+C when both Pods are Running

# Kill background watch
kill $WATCH_PID 2>/dev/null
```

**Step 3: Verify StatefulSet characteristics**
```bash
# Check Pod naming (should be web-stateful-0, web-stateful-1)
echo "=== Pod Names (should be ordered) ==="
kubectl get pods -l app=web-stateful

# Check Persistent Volume Claims (one per Pod)
echo "=== Persistent Volume Claims ==="
kubectl get pvc

# Check Pod DNS names
echo "=== Pod DNS Resolution ==="
kubectl run dns-test --rm -it --image=busybox:1.36 --restart=Never -- nslookup web-stateful-0.web-stateful-h.core-objects-lab.svc.cluster.local
```

**Expected Pod naming order:**
1. `web-stateful-0` created first
2. `web-stateful-1` created after `web-stateful-0` is Ready
3. Each Pod gets its own PVC: `web-storage-web-stateful-0`, `web-storage-web-stateful-1`

### 4.4 Test Stable Identity & Persistent Storage

**Step 1: Write unique data to each Pod**
```bash
# Write unique content to web-stateful-0
kubectl exec -it web-stateful-0 -- /bin/bash -c "echo 'Hello from StatefulSet Pod 0 - Persistent Data!' > /usr/share/nginx/html/index.html"

# Write unique content to web-stateful-1  
kubectl exec -it web-stateful-1 -- /bin/bash -c "echo 'Hello from StatefulSet Pod 1 - Persistent Data!' > /usr/share/nginx/html/index.html"

# Verify each Pod serves its unique content
echo "=== Testing Pod 0 Content ==="
kubectl exec web-stateful-0 -- curl -s localhost

echo "=== Testing Pod 1 Content ==="
kubectl exec web-stateful-1 -- curl -s localhost

# Test via headless service (should reach specific Pods)
kubectl run curl-test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web-stateful-0.web-stateful-h
kubectl run curl-test --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web-stateful-1.web-stateful-h
```

**Step 2: Test persistent identity by deleting and recreating Pod**
```bash
# Note current Pod details
echo "=== Before Deletion ==="
kubectl get pods -l app=web-stateful -o wide

# Delete web-stateful-0
kubectl delete pod web-stateful-0

# Watch recreation (same name, same PVC)
echo "=== Watching Pod Recreation ==="
kubectl get pods -l app=web-stateful -w
# Press Ctrl+C when web-stateful-0 is Running again

# Verify the Pod got the same PVC and data persisted
echo "=== After Recreation - Testing Persistence ==="
kubectl exec web-stateful-0 -- curl -s localhost

# Check PVC binding (should be same PVC)
echo "=== PVC Status ==="
kubectl get pvc -l app=web-stateful
```

**Step 3: Demonstrate ordered operations**
```bash
# Check current Pod ages
kubectl get pods -l app=web-stateful -o wide

# Scale up to 3 replicas (should create web-stateful-2)
kubectl scale sts web-stateful --replicas=3

# Watch ordered creation
kubectl get pods -l app=web-stateful -w
# Press Ctrl+C when web-stateful-2 is Running

# Verify ordered creation and PVC creation
echo "=== All Pods ==="
kubectl get pods -l app=web-stateful

echo "=== All PVCs ==="
kubectl get pvc -l app=web-stateful

# Scale down to 1 (should delete web-stateful-2 first, then web-stateful-1)
kubectl scale sts web-stateful --replicas=1

# Watch ordered deletion
kubectl get pods -l app=web-stateful -w
# Press Ctrl+C when only web-stateful-0 remains
```

**Key observations:**
- Pods maintain stable identity (same name) across restarts
- Each Pod gets its own persistent storage
- Data persists even when Pod is deleted and recreated
- Scaling follows strict ordering (0, 1, 2... for up; 2, 1, 0... for down)

### 4.5 Scale & Observe Order
```
kubectl scale statefulset/web-stateful --replicas=3
kubectl get pods -l app=web-stateful
```
A new Pod `web-stateful-2` appears. If you scale down, highest ordinal is removed first.

### 4.6 Key Takeaways
- Each Pod has its own PVC.
- Stable DNS & identity.
- Ordered operations guarantee sequence.

---
## 5. DaemonSet – One Pod Per Node Pattern

### 5.1 Concept & Why DaemonSets Are Essential

**What is a DaemonSet?**
A DaemonSet is like having a "maintenance crew member" stationed at every building in a city. It ensures that exactly one copy of a specific Pod runs on every node (or selected nodes) in your Kubernetes cluster.

**The Problem DaemonSets Solve:**

**Other workload types focus on "how many replicas":**
- **Deployment**: "I want 3 web servers" (could all end up on 1 node)
- **StatefulSet**: "I want 3 databases" (specific identity, but location doesn't matter)
- **ReplicaSet**: "I want 5 workers" (just total count matters)

**DaemonSets focus on "where the Pods run":**
- ✅ "I want exactly 1 log collector **on every node**"
- ✅ "I want 1 monitoring agent **per server**"
- ✅ "I want 1 security scanner **on each machine**"

**Real-world analogies:**

**🏢 Office Building Analogy:**
- **Deployment**: "Hire 3 security guards" (they might all work the same shift/floor)
- **DaemonSet**: "Put 1 fire extinguisher on every floor" (coverage everywhere)

**🚗 Car Analogy:**
- **Deployment**: "I need 4 wheels" (just the total count)
- **DaemonSet**: "I need 1 wheel at each corner" (specific placement matters)

**When to use DaemonSets:**

**✅ Perfect for node-level services:**
- **📊 Monitoring**: Collect metrics from each node (CPU, memory, disk)
- **📝 Logging**: Collect logs from all containers on each node
- **🔒 Security**: Run security scanners/agents on every server
- **🌐 Networking**: CNI plugins, load balancer components
- **💾 Storage**: Storage drivers, backup agents
- **🔧 System utilities**: Node maintenance, cleanup jobs

**❌ Don't use for:**
- **Web applications**: Users don't care which node serves them
- **Databases**: Usually want specific placement, not everywhere
- **Batch jobs**: Run once and complete
- **APIs**: Need specific number of replicas, not node coverage

**DaemonSet Behavior:**

**Automatic Node Coverage:**
```
3-node cluster = 3 DaemonSet Pods (1 per node)
5-node cluster = 5 DaemonSet Pods (1 per node)
Add node = Automatic Pod creation on new node
Remove node = Automatic Pod cleanup
```

**Node Selectors & Tolerations:**
- **Node Selectors**: "Only run on nodes with SSD storage"
- **Tolerations**: "Run on tainted nodes that other Pods avoid"
- **Target specific nodes**: Linux-only, GPU nodes, edge devices, etc.

**Common DaemonSet Examples:**

1. **Log Collection (Fluent Bit)**:
   ```
   Every node → 1 Fluent Bit Pod → Collects logs → Ships to central logging
   ```

2. **Node Monitoring (Node Exporter)**:
   ```
   Every node → 1 Node Exporter Pod → Exposes metrics → Scraped by Prometheus
   ```

3. **Network Policy (Calico)**:
   ```
   Every node → 1 Calico Pod → Enforces network rules → Secures communications
   ```

4. **Storage (CSI drivers)**:
   ```
   Every node → 1 Storage driver Pod → Mounts volumes → Enables persistent storage
   ```

**DaemonSet vs Other Workloads:**

| Feature | Deployment | StatefulSet | DaemonSet |
|---------|------------|-------------|-----------|
| **Replica count** | Fixed number | Fixed number | 1 per node (automatic) |
| **Placement** | Anywhere | Anywhere | Specific nodes |
| **Scaling** | Manual replicas | Manual replicas | Automatic with cluster |
| **Use case** | Stateless apps | Stateful apps | Node-level services |
| **Example** | Web servers | Databases | Log collectors |

### 5.2 Create Your First DaemonSet - Node Information Collector

**What we're building:**
A simple monitoring DaemonSet that runs on every node and reports node information. This simulates real-world tools like log collectors or monitoring agents.

**Step 1: Create a comprehensive DaemonSet manifest**

```bash
# Create daemonset.yaml
cat > daemonset.yaml << 'EOF'
apiVersion: apps/v1     # API version for DaemonSets
kind: DaemonSet         # We're creating a DaemonSet
metadata:
  name: node-info       # DaemonSet name
  labels:
    app: node-info      # Labels for the DaemonSet itself
    tier: monitoring    # Organizational label (monitoring tier)
spec:
  # 🎯 SELECTOR - How DaemonSet finds its Pods
  selector:
    matchLabels:
      app: node-info    # Must match template labels below!
  
  # 📝 POD TEMPLATE - What each Pod should look like  
  template:
    metadata:
      labels:
        app: node-info      # CRITICAL: Must match selector above
        tier: monitoring    # Additional organizational label
    spec:
      containers:
        - name: info
          image: busybox:1.36    # Lightweight Linux container
          
          # 🔧 COMMAND CONFIGURATION
          command: ["/bin/sh", "-c"]    # Run shell with script
          args:
            - |
              while true; do 
                echo "$(date): Node: $(hostname) | Uptime: $(uptime)"
                echo "Node $(hostname) is running DaemonSet pod $(printenv HOSTNAME)"
                echo "Pod IP: $POD_IP | Node: $NODE_NAME"
                echo "---"
                sleep 30
              done
          
          # 🌍 ENVIRONMENT VARIABLES (Get info from Kubernetes API)
          env:
            - name: NODE_NAME          # Get the node name this Pod is on
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
            - name: POD_IP            # Get this Pod's IP address
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
          
          # 💻 RESOURCE LIMITS (Very low - this is a monitoring tool)
          resources:
            requests:                 # Minimum guaranteed resources
              memory: "32Mi"          # 32MB RAM minimum
              cpu: "10m"             # 0.01 CPU cores minimum (very light)
            limits:                   # Maximum allowed resources
              memory: "64Mi"          # Never use more than 64MB RAM
              cpu: "50m"             # Never use more than 0.05 CPU cores
      
      # 🏷️  TOLERATIONS - Allow running on all nodes (even control plane)
      tolerations:
        # Allow scheduling on control-plane nodes (master nodes)
        - key: node-role.kubernetes.io/control-plane
          operator: Exists          # If this taint exists, tolerate it
          effect: NoSchedule        # Allow scheduling despite NoSchedule taint
        - key: node-role.kubernetes.io/master  # Legacy master taint
          operator: Exists
          effect: NoSchedule
EOF
```

**📖 Understanding DaemonSet-Specific Configuration:**

**🚫 No `replicas` field:**
- DaemonSets don't have `replicas: 3` like Deployments
- Kubernetes automatically creates 1 Pod per eligible node
- Replicas = Number of nodes in cluster

**🏷️  Tolerations Explained:**
- **Problem**: Control plane nodes have "taints" that repel normal Pods
- **Solution**: "Tolerations" allow Pods to run on tainted nodes anyway
- **Why needed**: In single-node clusters (like Minikube), the only node is the control plane

**Taint = "Keep away" sign on a node**
**Toleration = "I'm allowed despite the sign"**

**🌍 Field References:**
```yaml
env:
  - name: NODE_NAME
    valueFrom:
      fieldRef:
        fieldPath: spec.nodeName    # Get node name from Pod's spec
```
This injects Kubernetes metadata as environment variables - very useful for monitoring tools!

**💻 Resource Requests vs Limits:**
- **requests**: "Please reserve this minimum for me"
- **limits**: "Never let me exceed this maximum" 
- **Low values**: DaemonSets should be lightweight (they run on every node!)

**Step 2: Apply and observe the DaemonSet behavior**
EOF

# Verify the manifest
cat daemonset.yaml
```

**Step 2: Deploy and inspect DaemonSet**
```bash
# Apply the DaemonSet
kubectl apply -f daemonset.yaml

# Check DaemonSet status
kubectl get daemonsets -o wide

# Wait for Pods to be created
kubectl rollout status daemonset/node-info

# Get detailed DaemonSet information
kubectl describe daemonset node-info

# Check Pods distribution across nodes
echo "=== DaemonSet Pods Distribution ==="
kubectl get pods -l app=node-info -o wide

# Check how many nodes we have
echo "=== Cluster Nodes ==="
kubectl get nodes

# Verify one Pod per node
NODE_COUNT=$(kubectl get nodes --no-headers | wc -l)
POD_COUNT=$(kubectl get pods -l app=node-info --no-headers | wc -l)
echo "Nodes: $NODE_COUNT, DaemonSet Pods: $POD_COUNT"

if [ $NODE_COUNT -eq $POD_COUNT ]; then
    echo "✅ SUCCESS: One Pod per node as expected"
else
    echo "⚠️  Note: Pod count doesn't match node count (may be due to taints/tolerations)"
fi
```

**Step 3: Test DaemonSet behavior**
```bash
# Check logs from all DaemonSet Pods
echo "=== Logs from all DaemonSet Pods ==="
for pod in $(kubectl get pods -l app=node-info -o jsonpath='{.items[*].metadata.name}'); do
    echo "--- Logs from $pod ---"
    kubectl logs $pod --tail=2
    echo ""
done

# Alternative: View logs from all Pods at once
kubectl logs -l app=node-info --tail=1 --prefix=true
```

### 5.3 Monitor DaemonSet Logs and Behavior

**View logs from all Pods (Ubuntu bash style):**
```bash
# Method 1: Loop through all DaemonSet Pods
echo "=== Recent logs from all DaemonSet Pods ==="
for pod in $(kubectl get pods -l app=node-info -o jsonpath='{.items[*].metadata.name}'); do
    echo "📋 Pod: $pod (Node: $(kubectl get pod $pod -o jsonpath='{.spec.nodeName}'))"
    kubectl logs $pod --tail=3
    echo "---"
done

# Method 2: Use kubectl logs with label selector (newer kubectl versions)
echo "=== All DaemonSet logs with pod prefix ==="
kubectl logs -l app=node-info --tail=2 --prefix=true

# Method 3: Follow logs from all Pods in real-time
echo "=== Following logs from all Pods (press Ctrl+C to stop) ==="
kubectl logs -l app=node-info -f --prefix=true
```

**Test DaemonSet scaling with node changes:**
```bash
# Note: This simulation shows what would happen with real nodes
echo "=== Current DaemonSet Status ==="
kubectl get daemonset node-info
kubectl get pods -l app=node-info -o wide

# If using minikube, you can add nodes (for demonstration)
if command -v minikube &> /dev/null; then
    echo "=== Minikube Multi-node Demo (optional) ==="
    echo "To see DaemonSet scaling, you could run:"
    echo "minikube node add --worker"
    echo "Then watch: kubectl get pods -l app=node-info -w"
    echo "New Pod would automatically appear on the new node"
fi

# Show DaemonSet update behavior
echo "=== Testing DaemonSet Update ==="
kubectl patch daemonset node-info -p '{"spec":{"template":{"spec":{"containers":[{"name":"info","image":"busybox:1.36","command":["/bin/sh","-c"],"args":["while true; do echo \"UPDATED: Node $(hostname) at $(date)\"; sleep 30; done"]}]}}}}'

# Watch update process
kubectl rollout status daemonset/node-info

# Check updated logs
sleep 5
kubectl logs -l app=node-info --tail=2 --prefix=true
```

**Clean up DaemonSet:**
```bash
# Delete the DaemonSet
kubectl delete -f daemonset.yaml

# Verify all Pods are removed
kubectl get pods -l app=node-info
```

### 5.4 Key Takeaways
- Scales automatically as nodes are added/removed.
- No rolling surges: updates replace Pods node by node.

---
## 6. Object Comparison Summary
| Feature | Pod | ReplicaSet | Deployment | StatefulSet | DaemonSet |
|---------|-----|------------|-----------|-------------|-----------|
| Self-heals | No | Yes | Yes (via RS) | Yes | Yes |
| Rolling Updates | N/A | Manual | Yes | Ordered | Yes (sequential) |
| Stable Identity | No | No | No | Yes | Per node |
| Persistent Storage | Manual | Manual | Manual | Per Pod PVC | Rare |
| One-per-node | No | No | No | No | Yes |
| Use Case | Debug/test | Simple stateless | Standard stateless apps | Databases, clustered apps | Node agents |

---
## 7. Troubleshooting Guide

### 7.1 Common Issues and Solutions

**Pod stuck in Pending state:**
```bash
# Check Pod details for scheduling issues
kubectl describe pod <pod-name>

# Look for these common issues in the Events section:
# - "Insufficient cpu/memory" → Node resource constraints
# - "No nodes available" → No schedulable nodes
# - "PVC not bound" → Storage provisioning issues

# Check node resources
kubectl top nodes  # If metrics-server installed
kubectl describe nodes

# Check resource requests vs limits
kubectl describe pod <pod-name> | grep -A5 -B5 "Requests\|Limits"
```

**Pod stuck in ContainerCreating:**
```bash
# Check Pod events
kubectl describe pod <pod-name>

# Common causes:
# - Image pull issues: "Failed to pull image"
# - Volume mounting issues: "Unable to mount volumes"
# - Network issues: CNI plugin problems

# Check if image exists and is pullable
kubectl run test-image --rm -it --image=<same-image> --restart=Never -- echo "Image OK"

# For PVC issues
kubectl get pvc
kubectl describe pvc <pvc-name>
```

**Service not accessible:**
```bash
# Check Service configuration
kubectl get service <service-name> -o wide
kubectl describe service <service-name>

# Verify endpoints exist
kubectl get endpoints <service-name>

# If no endpoints, check selector matches Pod labels
kubectl get service <service-name> -o jsonpath='{.spec.selector}'
kubectl get pods --show-labels

# Test connectivity from within cluster
kubectl run debug-pod --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://<service-name>
```

### 7.2 Diagnostic Commands Reference

**Comprehensive status check:**
```bash
# Get overview of all resources
kubectl get all -o wide

# Check recent events (last 1 hour)
kubectl get events --sort-by=.lastTimestamp --field-selector type!=Normal

# Check resource usage (if metrics-server available)
kubectl top pods --sort-by=cpu
kubectl top nodes
```

**Pod-specific diagnostics:**
```bash
# Detailed Pod information
kubectl describe pod <pod-name>

# Pod logs (current and previous if restarted)
kubectl logs <pod-name>
kubectl logs <pod-name> --previous

# Follow logs in real-time
kubectl logs -f <pod-name>

# Execute commands in Pod for debugging
kubectl exec -it <pod-name> -- /bin/bash
kubectl exec <pod-name> -- ps aux
kubectl exec <pod-name> -- netstat -tulpn
```

**Deployment/StatefulSet diagnostics:**
```bash
# Check rollout status
kubectl rollout status deployment/<name>
kubectl rollout status statefulset/<name>

# View rollout history
kubectl rollout history deployment/<name>

# Detailed controller information
kubectl describe deployment <name>
kubectl describe statefulset <name>
kubectl describe daemonset <name>

# Check associated ReplicaSets
kubectl get rs -l app=<app-label>
```

### 7.3 Quick Fixes for Common Problems

**Force delete stuck Pod:**
```bash
kubectl delete pod <pod-name> --grace-period=0 --force
```

**Restart deployment (rolling restart):**
```bash
kubectl rollout restart deployment/<name>
```

**Scale to zero and back (hard reset):**
```bash
kubectl scale deployment <name> --replicas=0
kubectl scale deployment <name> --replicas=3
```

**Check and fix namespace context:**
```bash
# Check current namespace
kubectl config view --minify | grep namespace

# Switch to correct namespace
kubectl config set-context --current --namespace=core-objects-lab
```

**Debug network connectivity:**
```bash
# Create debug Pod for network testing
kubectl run netshoot --rm -it --image=nicolaka/netshoot --restart=Never -- /bin/bash

# Inside netshoot pod:
# nslookup <service-name>
# curl <service-name>:80
# ping <pod-ip>
```

### 7.4 Understanding Error Messages

**Common error patterns and meanings:**

| Error Message | Meaning | Solution |
|---------------|---------|----------|
| `ImagePullBackOff` | Can't download container image | Check image name/tag, registry access |
| `CrashLoopBackOff` | Container keeps crashing | Check logs: `kubectl logs <pod>` |
| `Pending` | Pod can't be scheduled | Check resources, node capacity, PVC binding |
| `CreateContainerError` | Container creation failed | Check image, environment variables, volumes |
| `InvalidImageName` | Image name is malformed | Verify image name format |
| `FailedMount` | Volume mounting failed | Check PVC status, StorageClass |

**Deployment-specific errors:**
| Error | Meaning | Solution |
|-------|---------|----------|
| `ProgressDeadlineExceeded` | Rollout took too long | Check Pod issues, increase timeout |
| `ReplicaSetCreateError` | Can't create ReplicaSet | Check deployment spec, RBAC permissions |
| `InvalidSelector` | Selector doesn't match template | Ensure selector matches Pod labels |

### 7.5 Advanced Debugging Techniques

**Debug with temporary privileged Pod:**
```bash
# Create privileged debug Pod (for node-level debugging)
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: debug-node
spec:
  hostNetwork: true
  hostPID: true
  containers:
  - name: debug
    image: busybox:1.36
    command: ["/bin/sh", "-c", "sleep 3600"]
    securityContext:
      privileged: true
    volumeMounts:
    - name: host
      mountPath: /host
  volumes:
  - name: host
    hostPath:
      path: /
EOF

# Access node filesystem
kubectl exec -it debug-node -- chroot /host /bin/bash

# Clean up when done
kubectl delete pod debug-node
```

**Monitor resource usage over time:**
```bash
# Watch resource usage (requires metrics-server)
watch -n 5 'kubectl top pods --sort-by=cpu'

# Monitor Pod creation/deletion
kubectl get pods -w

# Track events in real-time
kubectl get events -w
```

---
## 8. Complete Lab Cleanup

### 8.1 Clean Up Individual Resources (Optional)

If you want to clean up step by step:
```bash
# Navigate to lab directory
cd ~/k8s-core-objects-lab

# Delete any remaining resources
kubectl delete -f statefulset.yaml --ignore-not-found=true
kubectl delete -f statefulset-service.yaml --ignore-not-found=true

# Check for any remaining resources
kubectl get all -n core-objects-lab

# Delete any PVCs (StatefulSet PVCs don't auto-delete)
kubectl delete pvc --all -n core-objects-lab

# Verify everything is clean
kubectl get all,pvc -n core-objects-lab
```

### 8.2 Complete Namespace Cleanup (Recommended)

```bash
# Delete the entire namespace (fastest and most thorough)
kubectl delete namespace core-objects-lab --timeout=300s

# This deletes ALL resources in the namespace including:
# - Pods, Deployments, ReplicaSets, StatefulSets, DaemonSets
# - Services, ConfigMaps, Secrets
# - PersistentVolumeClaims (but not PersistentVolumes if using dynamic provisioning)

# Wait for namespace deletion to complete
kubectl get namespace core-objects-lab
# Should return: Error from server (NotFound)
```

### 8.3 Reset kubectl Context

```bash
# Reset to default namespace
kubectl config set-context --current --namespace=default

# Verify context reset
kubectl config view --minify | grep namespace

# Clean up local files
cd ~/k8s-core-objects-lab
ls -la
rm -f *.yaml

# Remove the lab directory
cd ~
rmdir k8s-core-objects-lab

# Verify cleanup
ls -la ~/k8s-core-objects-lab
# Should return: No such file or directory
```

### 8.4 Optional: Cluster Cleanup

If you created a temporary cluster for this lab:

**For Minikube:**
```bash
# Stop minikube
minikube stop

# Delete minikube cluster (if you want to remove it completely)
minikube delete

# Verify
minikube status
# Should show: Profile "minikube" not found
```

**For Kind:**
```bash
# Delete kind cluster
kind delete cluster --name core-objects-lab

# Verify
kind get clusters
# Should not show core-objects-lab cluster
```

### 8.5 Verification Commands

```bash
# Verify no resources remain
kubectl get all --all-namespaces | grep core-objects

# Check no PVCs remain (if using dynamic provisioning)
kubectl get pvc --all-namespaces

# Verify context is reset
kubectl config current-context
kubectl get namespace
```

**You have successfully completed the Kubernetes Core Objects Lab! 🎉**

---
## 9. Extra Challenges (Optional)
1. Add a readiness probe to the StatefulSet.
2. Add resource requests/limits to all containers.
3. Use a nodeSelector in the DaemonSet to target only Linux nodes (if mixed OS cluster).
4. Create a second Deployment and expose both behind separate Services; test with busybox.
5. Explore a RollingUpdate strategy for the DaemonSet (edit image) and watch the sequence.

---
## 10. Glossary
- Pod: Smallest deployable compute unit in Kubernetes.
- ReplicaSet: Ensures a specified number of pod replicas are running.
- Deployment: Higher-level controller managing ReplicaSets for declarative updates.
- StatefulSet: Manages stateful applications needing stable identity and storage.
- DaemonSet: Ensures a Pod copy runs on (selected) nodes.
- Headless Service: Service without a cluster IP used for direct DNS-based Pod discovery.
- PVC (PersistentVolumeClaim): Request for storage by a user/application.
- Rollout: Process of applying changes to Pods managed by a controller.

---
## 11. Quick Reference Command Cheat Sheet

### 11.1 Essential Commands (Ubuntu)

**Resource Management:**
```bash
# Get overview of all resources
kubectl get all -o wide
kubectl get all --show-labels

# Get specific resources
kubectl get pods,svc,deploy -o wide
kubectl get pods -l app=myapp --show-labels

# Apply/Create resources
kubectl apply -f myfile.yaml
kubectl apply -f . # Apply all YAML files in directory
kubectl create -f myfile.yaml

# Delete resources
kubectl delete -f myfile.yaml
kubectl delete pod <pod-name>
kubectl delete all -l app=myapp
```

**Pod Operations:**
```bash
# Pod information
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl get pod <pod-name> -o yaml

# Pod logs
kubectl logs <pod-name>
kubectl logs <pod-name> --previous  # Previous container logs
kubectl logs -f <pod-name>  # Follow logs
kubectl logs -l app=myapp --tail=10  # Logs from all pods with label

# Execute commands in Pods
kubectl exec <pod-name> -- <command>
kubectl exec -it <pod-name> -- /bin/bash
kubectl exec <pod-name> -c <container> -- <command>  # Multi-container pods

# Port forwarding
kubectl port-forward pod/<pod-name> 8080:80
kubectl port-forward svc/<service-name> 8080:80
```

**Deployment Operations:**
```bash
# Deployment status
kubectl get deployments -o wide
kubectl describe deployment <name>
kubectl rollout status deployment/<name> --timeout=300s

# Rollout management
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
kubectl rollout undo deployment/<name> --to-revision=2
kubectl rollout restart deployment/<name>

# Scaling
kubectl scale deployment <name> --replicas=5
kubectl autoscale deployment <name> --min=2 --max=10 --cpu-percent=70
```

**StatefulSet Operations:**
```bash
# StatefulSet status
kubectl get statefulset -o wide
kubectl describe statefulset <name>

# Scaling (ordered)
kubectl scale statefulset <name> --replicas=3

# Check associated PVCs
kubectl get pvc -l app=<statefulset-label>
```

**DaemonSet Operations:**
```bash
# DaemonSet status
kubectl get daemonsets -o wide
kubectl describe daemonset <name>

# Update DaemonSet
kubectl rollout status daemonset/<name>
kubectl rollout history daemonset/<name>
```

**Service and Networking:**
```bash
# Service information
kubectl get services -o wide
kubectl describe service <name>
kubectl get endpoints <service-name>

# Expose deployments
kubectl expose deployment <name> --port=80 --type=ClusterIP
kubectl expose deployment <name> --port=80 --type=NodePort
kubectl expose deployment <name> --port=80 --type=LoadBalancer

# Service manipulation
kubectl patch service <name> -p '{"spec":{"selector":{"app":"new-app"}}}'
```

### 11.2 Debugging and Monitoring

**Troubleshooting:**
```bash
# Events and logs
kubectl get events --sort-by=.lastTimestamp
kubectl get events --field-selector involvedObject.name=<resource-name>
kubectl describe <resource-type> <resource-name>

# Resource usage (requires metrics-server)
kubectl top nodes
kubectl top pods --sort-by=cpu
kubectl top pods --sort-by=memory

# Network debugging
kubectl run debug --rm -it --image=busybox:1.36 --restart=Never -- /bin/sh
kubectl run netshoot --rm -it --image=nicolaka/netshoot --restart=Never -- /bin/bash
```

**Watching Resources:**
```bash
# Watch resources in real-time
kubectl get pods -w
kubectl get pods -l app=myapp -w
watch -n 2 'kubectl get pods -o wide'

# Monitor rollouts
kubectl rollout status deployment/<name> --watch=true
```

### 11.3 Configuration and Context

**Context Management:**
```bash
# View configuration
kubectl config view
kubectl config current-context
kubectl config get-contexts

# Switch context/namespace
kubectl config use-context <context-name>
kubectl config set-context --current --namespace=<namespace>

# Create namespace
kubectl create namespace <name>
kubectl delete namespace <name>
```

**Resource Descriptions:**
```bash
# Get API information
kubectl api-resources
kubectl api-versions
kubectl explain pod
kubectl explain pod.spec.containers
```

### 11.4 Useful Aliases (Add to ~/.bashrc)

```bash
# Add these aliases for faster kubectl usage
alias k='kubectl'
alias kg='kubectl get'
alias kd='kubectl describe'
alias ka='kubectl apply'
alias kdel='kubectl delete'
alias kl='kubectl logs'
alias kex='kubectl exec'
alias kpf='kubectl port-forward'

# Usage examples after aliases:
# k get pods
# kd pod mypod
# kl -f mypod
# kex -it mypod -- /bin/bash
```

### 11.5 JSON/YAML Output and Filtering

```bash
# JSON output with jq filtering
kubectl get pods -o json | jq '.items[].metadata.name'
kubectl get pods -o json | jq '.items[] | select(.status.phase=="Running") | .metadata.name'

# YAML output
kubectl get pod <name> -o yaml
kubectl get deployment <name> -o yaml > backup.yaml

# JSONPath queries
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods -o jsonpath='{.items[*].status.podIP}'
kubectl get nodes -o jsonpath='{.items[*].status.nodeInfo.kernelVersion}'

# Custom columns
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName
```

### 11.6 Batch Operations

```bash
# Apply multiple files
kubectl apply -f ./manifests/

# Delete all resources with label
kubectl delete all -l app=myapp

# Get resources across all namespaces
kubectl get pods --all-namespaces
kubectl get pods -A  # Short form

# Filter by field selectors
kubectl get pods --field-selector=status.phase=Running
kubectl get pods --field-selector=spec.nodeName=node1
```

---
### End of Lab
You've now touched every core workload primitive. Continue by exploring Services (ClusterIP vs NodePort vs LoadBalancer), ConfigMaps, Secrets, and Ingress for a fuller picture of Kubernetes app delivery.
