## What is Helm? (In Simple Terms)

Imagine you want to install Microsoft Word on your computer. You don't manually copy files one by one, right? You download an installer and click "Install". 

**Helm does the same thing for Kubernetes applications!**

### Real-World Analogy

**Without Helm (The Hard Way):**
```
You want to deploy a website with 3 servers + 1 load balancer
↓
You write 5 different YAML files manually
↓
You run: kubectl apply -f file1.yaml
         kubectl apply -f file2.yaml
         kubectl apply -f file3.yaml
         kubectl apply -f file4.yaml
         kubectl apply -f file5.yaml
↓
Want to change something? Edit all 5 files again!
```

**With Helm (The Easy Way):**
```
You want to deploy a website with 3 servers + 1 load balancer
↓
You run: helm install my-website nginx-chart
↓
Done! Everything is installed
↓
Want to change something? Edit 1 settings file and run: helm upgrade
```

### Key Terms Explained Simply

| Term | What It Means | Real-World Example |
|------|---------------|-------------------|
| **Chart** | A package containing everything to install an app | Like a .exe installer or .dmg file |
| **Release** | A running instance of a chart | Like Microsoft Word installed on your computer |
| **Values** | Settings you can customize | Like choosing "Install Location" or "Language" during installation |
| **Template** | A blueprint with blanks to fill in | Like a form letter where you fill in the name |
| **Repository** | A place to store and share charts | Like the Apple App Store or Google Play Store |

## Why Should You Use Helm?

### Problem Without Helm

Let's say you deploy a simple web application. You need:

1. **deployment.yaml** - Tells Kubernetes to run your app
2. **service.yaml** - Makes your app accessible
3. **configmap.yaml** - Stores configuration
4. **secret.yaml** - Stores passwords
5. **ingress.yaml** - Routes traffic to your app

**Issues:**
- 😫 If app name changes, you edit ALL 5 files
- 😫 Want a test environment? Copy all 5 files and rename everything
- 😫 Made a mistake? Hard to undo
- 😫 Want to share with a colleague? Send 5 files + instructions

### Solution With Helm

With Helm, you have:
- ✅ **One command to install** everything
- ✅ **One file** (`values.yaml`) to change settings
- ✅ **One command to update** or rollback
- ✅ **One package** to share with others

## What You Need Before Starting

- ✅ Kubernetes cluster running (minikube, Docker Desktop, or any K8s cluster)
- ✅ kubectl installed and working
- ✅ Helm 3 installed (we'll show you how)
- ✅ A text editor (VS Code, Notepad++, or any editor)

**Don't worry if you're new to Kubernetes!** This guide explains everything step by step.

---

## Part 1: Installing Helm (Getting Started)

### Step 1: Check Your Kubernetes Cluster

Before installing Helm, let's make sure Kubernetes is running.

**Run this command:**
```bash
kubectl get nodes
```

**What you should see:**
```
NAME       STATUS   ROLES    AGE   VERSION
minikube   Ready    master   5d    v1.28.0
```

**What this means:**
- ✅ `Ready` = Your Kubernetes is working
- ❌ If you see an error = Start your Kubernetes cluster first

**Troubleshooting:**
```bash
# If using minikube
minikube start

# If using Docker Desktop
# Open Docker Desktop → Settings → Kubernetes → Enable Kubernetes
```

---

### Step 2: Install Helm on Your Computer

Helm is just a program (like kubectl). Let's install it!

**For Windows (using Chocolatey):**
```powershell
choco install kubernetes-helm
```

**For Windows (manual download):**
1. Go to https://github.com/helm/helm/releases
2. Download `helm-v3.x.x-windows-amd64.zip`
3. Extract and add to PATH

**For Mac:**
```bash
brew install helm
```

**For Linux:**
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

---

### Step 3: Verify Helm is Installed

**Run this:**
```bash
helm version
```

**You should see something like:**
```
version.BuildInfo{Version:"v3.13.0", GitCommit:"...", GitTreeState:"clean"}
```

**Simple check:**
```bash
helm version --short
```
Should show: `v3.13.0` (or similar)

**If you see this, you're ready!** ✅

---

## Part 2: Understanding Helm Charts (The Core Concept)

Before we create anything, let's understand what a Helm chart actually contains.

### What's Inside a Helm Chart?

Think of a Helm chart like a recipe box:

```
📦 my-app-chart/              ← The recipe box
├── 📄 Chart.yaml             ← Recipe card (info about the recipe)
├── 📄 values.yaml            ← Ingredients list (settings)
├── 📁 templates/             ← Cooking instructions (K8s files)
│   ├── deployment.yaml       ← How to run the app
│   ├── service.yaml          ← How to expose the app
│   └── configmap.yaml        ← App configuration
└── 📁 charts/                ← Sub-recipes (dependencies)
```

### Each File Explained

#### 1. Chart.yaml - The Recipe Card
This tells Helm about your chart.

**Example:**
```yaml
name: my-website           # Chart name
version: 1.0.0            # Chart version
description: A simple website
appVersion: "1.0"         # The app version inside
```

**Think of it as:** The label on a box telling you what's inside.

---

#### 2. values.yaml - The Ingredients List
This has all the settings you can change.

**Example:**
```yaml
# How many copies of the app to run
replicas: 3

# Which container image to use
image: nginx:1.25

# How to make it accessible
servicePort: 80
```

**Think of it as:** A recipe that says "2 cups flour" - you can change it to "3 cups" if you want.

---

#### 3. templates/ - The Cooking Instructions
These are Kubernetes YAML files with "blanks" to fill in.

**Regular Kubernetes YAML (hardcoded):**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-website
spec:
  replicas: 3           # ← Hardcoded!
```

**Helm Template (flexible):**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicas }}    # ← Fills in from values.yaml!
```

**What happens:**
1. Helm reads `values.yaml`: `replicas: 3`
2. Helm sees template: `{{ .Values.replicas }}`
3. Helm replaces it with: `replicas: 3`

**Magic!** Change `values.yaml` once, and all templates update automatically!

---

### Visual Example: How Helm Works

```
┌─────────────────────────────────────────────────┐
│  values.yaml (Settings)                         │
│  ─────────────────────────────                  │
│  appName: my-store                              │
│  replicas: 5                                    │
│  port: 8080                                     │
└─────────────────────────────────────────────────┘
                    │
                    ↓ Helm reads this
                    │
┌─────────────────────────────────────────────────┐
│  templates/deployment.yaml (Blueprint)          │
│  ────────────────────────────────────────       │
│  name: {{ .Values.appName }}                    │
│  replicas: {{ .Values.replicas }}               │
│  containerPort: {{ .Values.port }}              │
└─────────────────────────────────────────────────┘
                    │
                    ↓ Helm replaces {{ }} with values
                    │
┌─────────────────────────────────────────────────┐
│  Final Kubernetes YAML (Actual deployment)      │
│  ───────────────────────────────────────────    │
│  name: my-store                                 │
│  replicas: 5                                    │
│  containerPort: 8080                            │
└─────────────────────────────────────────────────┘
                    │
                    ↓ kubectl apply
                    │
           🚀 App Running!
```
---

## Part 3: Creating Your First Helm Chart (Hands-On)

### Step 1: Create a Working Folder

Let's organize our work. Open your terminal and run:

```bash
# Create a folder for Helm practice
mkdir helm-beginner
cd helm-beginner
```

**What this does:**
- Creates a new folder called `helm-beginner`
- Moves into that folder

**Windows users:** You can also create this folder in File Explorer and open terminal there.

---

### Step 2: Create Your First Chart

Now, let's create a Helm chart! Run this command:

```bash
helm create my-first-app
```

**What just happened?**
Helm created a complete chart structure for you! Let's look at it.

**Check what was created:**
```bash
# Windows
dir my-first-app

# Mac/Linux
ls -la my-first-app
```

**You'll see:**
```
my-first-app/
├── Chart.yaml          ← Info about your chart
├── values.yaml         ← Settings you can change  
├── charts/             ← Empty folder (for dependencies)
└── templates/          ← Kubernetes YAML files
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── serviceaccount.yaml
    ├── hpa.yaml
    ├── _helpers.tpl
    ├── NOTES.txt
    └── tests/
```

**Don't panic!** That's a lot of files. We'll simplify this soon.

---

### Step 3: Look Inside the Important Files

#### File 1: Chart.yaml (The Info Card)

**Let's read it:**
```bash
# Windows
type my-first-app\Chart.yaml

# Mac/Linux
cat my-first-app/Chart.yaml
```

**You'll see:**
```yaml
apiVersion: v2                    # Helm version (don't change this)
name: my-first-app                # Your chart's name
description: A Helm chart for Kubernetes
type: application                 # Type of chart
version: 0.1.0                    # Chart version (increase when you update)
appVersion: "1.16.0"              # Version of the app inside
```

**Understanding each line:**
- `name` - What your chart is called
- `version` - The chart version (like software version 1.0, 2.0, etc.)
- `appVersion` - The actual application version (like nginx 1.25)

**When to change these:**
- Change `version` when you modify the chart
- Change `appVersion` when you upgrade the app inside

---

#### File 2: values.yaml (The Settings File - MOST IMPORTANT!)

This file controls EVERYTHING! Let's look at it:

```bash
# Windows
type my-first-app\values.yaml

# Mac/Linux
cat my-first-app/values.yaml
```

**You'll see a lot of settings. Here are the key ones:**

```yaml
# Number of copies of your app to run
replicaCount: 1

# Container image settings
image:
  repository: nginx          # Which app to run
  pullPolicy: IfNotPresent
  tag: ""                   # Version (empty = use appVersion from Chart.yaml)

# Service settings (how to access your app)
service:
  type: ClusterIP          # How to expose (ClusterIP, NodePort, LoadBalancer)
  port: 80                 # Port number
```

**What each setting does:**

| Setting | What It Means | Example Values |
|---------|---------------|----------------|
| `replicaCount` | How many copies of your app run | `1`, `3`, `5` |
| `image.repository` | Which Docker image to use | `nginx`, `redis`, `mysql` |
| `image.tag` | Image version | `"1.25"`, `"latest"` |
| `service.type` | How to expose your app | `ClusterIP`, `NodePort`, `LoadBalancer` |
| `service.port` | Port number | `80`, `8080`, `3000` |

**Think of values.yaml as a settings menu in a video game** - you adjust settings here, and the game (your app) behaves accordingly!

---

### Step 4: Simplify the Chart (Beginner-Friendly Version)

The default chart has too many files. Let's keep only what we need for learning!

#### Delete Extra Files

```bash
# Go into the templates folder
cd my-first-app/templates

# Windows - Delete files we don't need yet
del ingress.yaml
del hpa.yaml
del serviceaccount.yaml
rmdir /s /q tests

# Mac/Linux - Delete files we don't need yet
rm ingress.yaml hpa.yaml serviceaccount.yaml
rm -rf tests/

# Go back to parent folder
cd ..
```

**What we kept:**
- ✅ `deployment.yaml` - Runs your app
- ✅ `service.yaml` - Makes your app accessible
- ✅ `_helpers.tpl` - Helper functions (don't touch this yet)
- ✅ `NOTES.txt` - Instructions shown after install

**Now your chart is simpler and easier to understand!**

---

### Step 5: Customize values.yaml (Make It Yours!)

Let's create a simple, easy-to-understand `values.yaml` file.

**Open `my-first-app/values.yaml` in a text editor and replace EVERYTHING with this:**

```yaml
# ============================================
# MY FIRST HELM CHART - SIMPLE SETTINGS
# ============================================

# How many copies of the app should run?
# More replicas = more reliability (if one crashes, others keep running)
replicaCount: 2

# Which container image to use?
image:
  repository: nginx        # We're using nginx (a simple web server)
  tag: "1.25"             # Version 1.25 (specific version is better than "latest")
  pullPolicy: IfNotPresent

# How should people access your app?
service:
  type: NodePort          # NodePort = accessible from outside the cluster
  port: 80                # App listens on port 80
  nodePort: 30100         # External port to access the app

# Resource limits (how much CPU and memory)
resources:
  limits:
    cpu: 100m             # Maximum 0.1 CPU core
    memory: 128Mi         # Maximum 128 MB RAM
  requests:
    cpu: 50m              # Minimum 0.05 CPU core
    memory: 64Mi          # Minimum 64 MB RAM
```

**Save the file!**

**Understanding the settings:**

**replicaCount: 2**
- Kubernetes will run 2 copies of your app
- If one crashes, the other keeps running
- Think of it like having 2 cashiers at a store instead of 1

**image.repository: nginx**
- nginx is a simple web server (perfect for learning)
- It's like saying "install Google Chrome" instead of "install a browser"

**service.type: NodePort**
- `ClusterIP` = Only accessible inside Kubernetes (like a private room)
- `NodePort` = Accessible from outside (like a public door)
- `LoadBalancer` = Fancy external access (costs money in cloud)

**nodePort: 30100**
- You'll access your app at `http://localhost:30100`
- NodePort must be between 30000-32767

**resources**
- Prevents your app from eating all server resources
- Like setting a maximum speed on a car

---

### Step 6: Understanding Templates (The Magic Part)

Let's look at how templates use the values from `values.yaml`.

**Open `my-first-app/templates/deployment.yaml`** and look for these lines:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

**What does `{{ .Values.replicaCount }}` mean?**

1. `{{ }}` - This is a placeholder (Helm fills it in)
2. `.Values` - Look in the `values.yaml` file
3. `.replicaCount` - Get the `replicaCount` value

**So:**
- You set `replicaCount: 2` in `values.yaml`
- Helm sees `{{ .Values.replicaCount }}`
- Helm replaces it with `replicas: 2`

**More examples in deployment.yaml:**

```yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```
**Becomes:** `image: "nginx:1.25"`

**Breaking it down:**
- `.Values.image.repository` → `nginx`
- `.Values.image.tag` → `1.25`
- Combined with `:` → `nginx:1.25`

**This is why Helm is powerful!** Change one file (`values.yaml`), and all templates update automatically!

---

### Step 7: Test Your Chart (Dry Run - No Installation)

Before actually installing, let's see what Helm will create.

**Run this command:**
```bash
# Make sure you're in helm-beginner folder
cd ..
helm install test-run my-first-app --dry-run --debug
```

**What this command does:**
- `helm install` - Install command
- `test-run` - Name for this installation (you choose this)
- `my-first-app` - The chart to install
- `--dry-run` - Don't actually install, just show what would happen
- `--debug` - Show detailed output

**You'll see a LOT of output!** Look for these sections:

```yaml
# DEPLOYMENT
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-run-my-first-app
spec:
  replicas: 2                    # ← From your values.yaml!
  template:
    spec:
      containers:
      - name: my-first-app
        image: "nginx:1.25"      # ← From your values.yaml!
```

```yaml
# SERVICE
apiVersion: v1
kind: Service
metadata:
  name: test-run-my-first-app
spec:
  type: NodePort                 # ← From your values.yaml!
  ports:
  - port: 80
    nodePort: 30100              # ← From your values.yaml!
```

**See the magic?** Your `values.yaml` settings were inserted into the templates!

---

### Step 8: Install Your Chart For Real!

Now let's actually install it!

```bash
helm install my-website my-first-app
```

**What this does:**
- `my-website` - The name of your installation (release name)
- `my-first-app` - The chart to install

**You'll see:**
```
NAME: my-website
LAST DEPLOYED: Tue Dec 10 10:30:00 2024
NAMESPACE: default
STATUS: deployed
REVISION: 1
```

**Success!** Your app is now running on Kubernetes!

---

### Step 9: Check What Was Created

**See all Helm releases:**
```bash
helm list
```

**Output:**
```
NAME        NAMESPACE  REVISION  STATUS    CHART              APP VERSION
my-website  default    1         deployed  my-first-app-0.1.0 1.16.0
```

**Check Kubernetes resources:**
```bash
kubectl get all
```

**You'll see:**
```
NAME                                      READY   STATUS    RESTARTS   AGE
pod/my-website-my-first-app-xxxxx-zzz1   1/1     Running   0          1m
pod/my-website-my-first-app-xxxxx-zzz2   1/1     Running   0          1m

NAME                              TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
service/my-website-my-first-app   NodePort   10.96.100.200   <none>        80:30100/TCP   1m

NAME                                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-website-my-first-app   2/2     2            2           1m
```

**What you're seeing:**
- 2 pods (because `replicaCount: 2`)
- 1 service (to access the pods)
- 1 deployment (manages the pods)

---

### Step 10: Access Your Application

**If using minikube:**
```bash
minikube service my-website-my-first-app
```

**If using Docker Desktop or direct Kubernetes:**

Open your browser and go to:
```
http://localhost:30100
```

**You should see the nginx welcome page!** 🎉

**Congratulations!** You just deployed your first Helm chart!
---

## Part 4: Modifying and Upgrading Your App

### Step 1: Make a Change to Your App

Let's say your app is getting popular and you need more copies running!

**Edit `my-first-app/values.yaml`:**

Change this line:
```yaml
replicaCount: 2
```

To this:
```yaml
replicaCount: 4
```

**Save the file.**

**What you just did:** Decided to run 4 copies instead of 2.

---

### Step 2: Upgrade Your Release

Now let's apply the change to your running app:

```bash
helm upgrade my-website my-first-app
```

**What this command does:**
- `helm upgrade` - Update an existing installation
- `my-website` - The release name (what you installed earlier)
- `my-first-app` - The chart with your changes

**You'll see:**
```
Release "my-website" has been upgraded. Happy Helming!
NAME: my-website
LAST DEPLOYED: Tue Dec 10 10:45:00 2024
NAMESPACE: default
STATUS: deployed
REVISION: 2         ← Notice: This increased from 1 to 2!
```

---

### Step 3: Verify the Upgrade

**Check the pods:**
```bash
kubectl get pods
```

**You should now see 4 pods instead of 2!**

```
NAME                                      READY   STATUS    RESTARTS   AGE
pod/my-website-my-first-app-xxxxx-zzz1   1/1     Running   0          15m
pod/my-website-my-first-app-xxxxx-zzz2   1/1     Running   0          15m
pod/my-website-my-first-app-xxxxx-zzz3   1/1     Running   0          30s  ← NEW!
pod/my-website-my-first-app-xxxxx-zzz4   1/1     Running   0          30s  ← NEW!
```

**Check the revision history:**
```bash
helm history my-website
```

**You'll see:**
```
REVISION  UPDATED                   STATUS      CHART              DESCRIPTION
1         Tue Dec 10 10:30:00 2024  superseded  my-first-app-0.1.0 Install complete
2         Tue Dec 10 10:45:00 2024  deployed    my-first-app-0.1.0 Upgrade complete
```

**What this shows:**
- Revision 1 = Your initial install (2 replicas)
- Revision 2 = Your upgrade (4 replicas)

**Helm keeps track of every change!** This is important for rollbacks.

---

### Step 4: Make More Changes (Multiple Settings)

Let's change multiple settings at once!

**Edit `my-first-app/values.yaml` and make these changes:**

```yaml
# Increase replicas again
replicaCount: 3        # Down from 4 to 3

# Change the nginx version
image:
  repository: nginx
  tag: "1.26"          # Changed from "1.25" to "1.26"
  pullPolicy: IfNotPresent

# Change port
service:
  type: NodePort
  port: 80
  nodePort: 30200      # Changed from 30100 to 30200
```

**Upgrade again:**
```bash
helm upgrade my-website my-first-app
```

**Check what changed:**
```bash
# Check pods (should be 3 now)
kubectl get pods

# Check service (should show port 30200)
kubectl get svc
```

**Access your app at the new port:**
```
http://localhost:30200
```

---

## Part 5: Rolling Back Changes (Undo Mistakes!)

### The Problem

What if you made a mistake? What if the new version has a bug? 

**Good news:** Helm can undo changes instantly!

---

### Step 1: Check Revision History

```bash
helm history my-website
```

**You'll see all your changes:**
```
REVISION  UPDATED                   STATUS      CHART              DESCRIPTION
1         Tue Dec 10 10:30:00 2024  superseded  my-first-app-0.1.0 Install complete
2         Tue Dec 10 10:45:00 2024  superseded  my-first-app-0.1.0 Upgrade complete
3         Tue Dec 10 11:00:00 2024  deployed    my-first-app-0.1.0 Upgrade complete
```

---

### Step 2: Rollback to a Previous Version

Let's say revision 3 has a problem. Let's go back to revision 2!

```bash
helm rollback my-website 2
```

**What this does:**
- Goes back to revision 2
- Restores all settings from that revision
- Creates a NEW revision (revision 4) with revision 2's settings

**You'll see:**
```
Rollback was a success! Happy Helming!
```

---

### Step 3: Verify the Rollback

**Check the history:**
```bash
helm history my-website
```

**Now you'll see:**
```
REVISION  UPDATED                   STATUS      CHART              DESCRIPTION
1         Tue Dec 10 10:30:00 2024  superseded  my-first-app-0.1.0 Install complete
2         Tue Dec 10 10:45:00 2024  superseded  my-first-app-0.1.0 Upgrade complete
3         Tue Dec 10 11:00:00 2024  superseded  my-first-app-0.1.0 Upgrade complete
4         Tue Dec 10 11:10:00 2024  deployed    my-first-app-0.1.0 Rollback to 2
```

**Check the resources:**
```bash
# Should be back to 4 replicas (from revision 2)
kubectl get pods

# Should be back to port 30100 (from revision 2)
kubectl get svc
```

**Everything is back to how it was in revision 2!** ✅

---

### Understanding Rollback

```
Timeline of Changes:
───────────────────

Revision 1: 2 replicas, nginx:1.25, port 30100
             ↓
Revision 2: 4 replicas, nginx:1.25, port 30100  ← We rolled back to this
             ↓
Revision 3: 3 replicas, nginx:1.26, port 30200  ← Had a problem!
             ↓
Revision 4: 4 replicas, nginx:1.25, port 30100  ← Rollback (same as revision 2)
```

**Why is this amazing?**
- Made a mistake? One command fixes it!
- No need to remember old settings
- Helm remembers everything for you

---

## Part 6: Using Existing Helm Charts (Don't Reinvent the Wheel!)

You don't always need to create charts from scratch. Thousands of pre-made charts exist!

### Step 1: Understanding Helm Repositories

Think of Helm repositories like app stores:

- **Artifact Hub** = Like Google Play Store (search for any chart)
- **Bitnami** = Popular charts (nginx, mysql, wordpress, etc.)
- **Stable** = Community charts

---

### Step 2: Add a Chart Repository

Let's add the Bitnami repository:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

**You'll see:**
```
"bitnami" has been added to your repositories
```

**What you just did:** Added a "store" where you can download charts.

---

### Step 3: Update Repository Information

```bash
helm repo update
```

**This is like "refresh" on an app store** - gets the latest chart versions.

---

### Step 4: Search for Charts

Let's search for nginx charts:

```bash
helm search repo nginx
```

**You'll see many results:**
```
NAME                    CHART VERSION  APP VERSION  DESCRIPTION
bitnami/nginx           15.0.0         1.25.3       NGINX is a web server
bitnami/nginx-ingress   9.0.0          1.9.0        NGINX Ingress Controller
...
```

---

### Step 5: Install a Public Chart

Let's install nginx from Bitnami:

```bash
helm install bitnami-nginx bitnami/nginx
```

**That's it!** In ONE command, you get:
- A production-ready nginx server
- All configurations done for you
- Best practices included

**Check what was installed:**
```bash
kubectl get all
```

**You'll see pods, services, deployments - all created automatically!**

---

### Step 6: Customize a Public Chart

Public charts also use `values.yaml`! You can customize them.

**See what options are available:**
```bash
helm show values bitnami/nginx
```

**You'll see HUNDREDS of settings!** Don't worry, you don't need to change all of them.

**Install with custom settings:**
```bash
helm install my-custom-nginx bitnami/nginx --set replicaCount=3 --set service.type=NodePort
```

**What `--set` does:**
- Overrides values without editing files
- Great for quick changes
- Perfect for scripts and automation

---

### Step 7: Clean Up Public Charts

**Uninstall the Bitnami nginx:**
```bash
helm uninstall bitnami-nginx
```

**Verify it's gone:**
```bash
kubectl get all
```

---

## Part 7: Cleaning Up Your Environment

### Uninstall Everything

Let's clean up what we created:

```bash
# Uninstall your first chart
helm uninstall my-website

# Verify it's gone
kubectl get all
```

**You should see:**
```
No resources found in default namespace.
```

**Everything is cleaned up!**

---

## Part 8: Essential Helm Commands (Your Cheat Sheet)

### Chart Management Commands

| Task | Command | Example |
|------|---------|---------|
| Create new chart | `helm create <name>` | `helm create my-app` |
| Check chart for errors | `helm lint <chart>` | `helm lint my-app` |
| Package chart into .tgz | `helm package <chart>` | `helm package my-app` |
| Test without installing | `helm install <name> <chart> --dry-run` | `helm install test my-app --dry-run` |

### Installation & Upgrade Commands

| Task | Command | Example |
|------|---------|---------|
| Install a chart | `helm install <name> <chart>` | `helm install web my-app` |
| Install with custom values | `helm install <name> <chart> --set key=value` | `helm install web my-app --set replicas=5` |
| Upgrade installation | `helm upgrade <name> <chart>` | `helm upgrade web my-app` |
| Install or upgrade | `helm upgrade --install <name> <chart>` | `helm upgrade --install web my-app` |

### Information Commands

| Task | Command | Example |
|------|---------|---------|
| List all installations | `helm list` | `helm list` |
| Show release history | `helm history <name>` | `helm history web` |
| Get release status | `helm status <name>` | `helm status web` |
| Show values used | `helm get values <name>` | `helm get values web` |
| Show all release info | `helm get all <name>` | `helm get all web` |

### Rollback & Uninstall Commands

| Task | Command | Example |
|------|---------|---------|
| Rollback to previous version | `helm rollback <name>` | `helm rollback web` |
| Rollback to specific version | `helm rollback <name> <revision>` | `helm rollback web 2` |
| Uninstall release | `helm uninstall <name>` | `helm uninstall web` |

### Repository Commands

| Task | Command | Example |
|------|---------|---------|
| Add repository | `helm repo add <name> <url>` | `helm repo add bitnami https://charts.bitnami.com/bitnami` |
| List repositories | `helm repo list` | `helm repo list` |
| Update repositories | `helm repo update` | `helm repo update` |
| Remove repository | `helm repo remove <name>` | `helm repo remove bitnami` |
| Search in repositories | `helm search repo <keyword>` | `helm search repo mysql` |

---

## Part 9: Understanding Template Syntax (Going Deeper)

### Basic Template Syntax

#### 1. Accessing Values

```yaml
# In values.yaml
appName: my-store
replicas: 3
image:
  name: nginx
  version: "1.25"
```

```yaml
# In template
name: {{ .Values.appName }}           # → my-store
replicas: {{ .Values.replicas }}      # → 3
image: {{ .Values.image.name }}:{{ .Values.image.version }}  # → nginx:1.25
```

**The dot (.) means:** "Start here and navigate"
- `.Values` = Go to values.yaml
- `.Chart` = Go to Chart.yaml
- `.Release` = Get release information

---

#### 2. Built-in Objects

```yaml
# Chart information
{{ .Chart.Name }}         # Chart name from Chart.yaml
{{ .Chart.Version }}      # Chart version
{{ .Chart.AppVersion }}   # App version

# Release information
{{ .Release.Name }}       # Name you gave when installing
{{ .Release.Namespace }}  # Kubernetes namespace
{{ .Release.Service }}    # Always "Helm"

# Kubernetes information
{{ .Capabilities.KubeVersion }}  # Kubernetes version
```

**Example usage:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-service    # If release name is "web", becomes "web-service"
  namespace: {{ .Release.Namespace }}  # Uses the namespace where it's installed
```

---

#### 3. Conditionals (If Statements)

**Basic if:**
```yaml
{{- if .Values.enableFeature }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
{{- end }}
```

**What this does:**
- If `enableFeature: true` in values.yaml → Creates ConfigMap
- If `enableFeature: false` → Doesn't create anything

**If-else:**
```yaml
service:
  type: {{ if .Values.production }}LoadBalancer{{ else }}NodePort{{ end }}
```

**What this does:**
- If `production: true` → type: LoadBalancer
- If `production: false` → type: NodePort

**Comparing values:**
```yaml
{{- if eq .Values.service.type "NodePort" }}
  nodePort: {{ .Values.service.nodePort }}
{{- end }}
```

**Operators:**
- `eq` = equals
- `ne` = not equals
- `lt` = less than
- `gt` = greater than
- `and` = both true
- `or` = either true

---

#### 4. Default Values

```yaml
image: {{ .Values.image.tag | default "latest" }}
```

**What this does:**
- If `image.tag` is set in values.yaml → use that value
- If not set → use "latest"

**Another example:**
```yaml
replicas: {{ .Values.replicas | default 1 }}
```

---

#### 5. Quotes and Strings

```yaml
# Force quotes around value
name: {{ .Values.name | quote }}

# If name: hello in values.yaml
# Becomes: name: "hello"
```

**Why use quote?**
- Some values MUST be strings (like version numbers)
- `version: 1.0` → Kubernetes sees as number
- `version: "1.0"` → Kubernetes sees as string

---

#### 6. Including Files

```yaml
{{- include "my-app.labels" . | nindent 4 }}
```

**What this does:**
- Calls a template defined in `_helpers.tpl`
- Includes the result here
- `nindent 4` = indent by 4 spaces

**Where labels are defined** (`_helpers.tpl`):
```yaml
{{- define "my-app.labels" -}}
app: {{ .Chart.Name }}
version: {{ .Chart.Version }}
{{- end }}
```

---

### Real-World Template Example

**values.yaml:**
```yaml
environment: production
replicas: 5
database:
  enabled: true
  host: mysql.example.com
  port: 3306
```

**Template:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-deployment
  labels:
    env: {{ .Values.environment }}
spec:
  replicas: {{ .Values.replicas }}
  template:
    spec:
      containers:
      - name: app
        env:
        {{- if .Values.database.enabled }}
        - name: DB_HOST
          value: {{ .Values.database.host | quote }}
        - name: DB_PORT
          value: {{ .Values.database.port | quote }}
        {{- end }}
```

**Result after Helm processes it:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
  labels:
    env: production
spec:
  replicas: 5
  template:
    spec:
      containers:
      - name: app
        env:
        - name: DB_HOST
          value: "mysql.example.com"
        - name: DB_PORT
          value: "3306"
```

---

## Part 10: Common Mistakes & How to Fix Them

### Mistake 1: Forgetting Quotes

❌ **Wrong:**
```yaml
version: {{ .Values.version }}
```

If `version: 1.0` in values.yaml, Kubernetes gets `version: 1` (number, not string)

✅ **Right:**
```yaml
version: {{ .Values.version | quote }}
```

Result: `version: "1.0"` (string)

---

### Mistake 2: Wrong Indentation

❌ **Wrong:**
```yaml
{{- include "my-app.labels" . }}
```

Result: Labels appear with no indentation (syntax error)

✅ **Right:**
```yaml
{{- include "my-app.labels" . | nindent 4 }}
```

Result: Labels are properly indented by 4 spaces

---

### Mistake 3: Using `latest` Tag

❌ **Wrong:**
```yaml
image:
  tag: latest
```

**Problem:** `latest` changes without warning, can break your app

✅ **Right:**
```yaml
image:
  tag: "1.25.3"
```

**Always use specific versions!**

---

### Mistake 4: No Resource Limits

❌ **Wrong:**
```yaml
# No resources defined
```

**Problem:** Pod can use all server memory/CPU, crashing other apps

✅ **Right:**
```yaml
resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi
```

---

### Mistake 5: Hardcoded Values in Templates

❌ **Wrong:**
```yaml
# In template
replicas: 3
image: nginx:1.25
```

**Problem:** Can't customize without editing template

✅ **Right:**
```yaml
# In template
replicas: {{ .Values.replicas }}
image: {{ .Values.image.repository }}:{{ .Values.image.tag }}

# In values.yaml
replicas: 3
image:
  repository: nginx
  tag: "1.25"
```

---

### Mistake 6: Not Testing Before Installing

❌ **Wrong:**
```bash
# Directly install without checking
helm install my-app ./chart
```

**Problem:** Might have errors, fails after partial installation

✅ **Right:**
```bash
# Always test first!
helm lint ./chart
helm install my-app ./chart --dry-run --debug
# If everything looks good:
helm install my-app ./chart
```

---

## Part 11: Debugging Helm Charts

### Problem: Chart Won't Install

**Symptoms:**
```
Error: INSTALLATION FAILED: template: my-app/templates/deployment.yaml:10:15: 
executing "my-app/templates/deployment.yaml" at <.Values.replicas>: 
nil pointer evaluating interface {}.replicas
```

**What this means:** Looking for `.Values.replicas` but it doesn't exist in values.yaml

**Solution:**
```bash
# Check your values.yaml has the required field
# Add: replicas: 3
```

---

### Problem: Template Rendering Errors

**Debug templates locally:**
```bash
# See what Helm will generate (without installing)
helm template my-app ./chart

# See specific file
helm template my-app ./chart -s templates/deployment.yaml

# With debug output
helm template my-app ./chart --debug
```

---

### Problem: Can't Access Application

**Step 1: Check if pods are running**
```bash
kubectl get pods
```

**Possible states:**
- `Running` ✅ - Good!
- `Pending` ⚠️ - Waiting for resources
- `CrashLoopBackOff` ❌ - App keeps crashing
- `ImagePullBackOff` ❌ - Can't download image

**Step 2: Check logs**
```bash
kubectl logs <pod-name>
```

**Step 3: Describe pod (see events)**
```bash
kubectl describe pod <pod-name>
```

---

### Problem: Values Not Applied

**Check what values were actually used:**
```bash
helm get values my-app

# Show all values (including defaults)
helm get values my-app --all
```

**Check the actual manifest that was created:**
```bash
helm get manifest my-app
```

---

### Problem: Release Stuck

**List all releases (including failed ones):**
```bash
helm list --all
```

**If stuck in failed state:**
```bash
# Uninstall (even if failed)
helm uninstall my-app

# Fresh install
helm install my-app ./chart
```

---

## Part 12: Best Practices for Production

### 1. Version Everything

```yaml
# Chart.yaml
version: 1.2.3        # Increment this when chart changes
appVersion: "2.5.0"   # Increment this when app changes
```

**Versioning rules:**
- `1.0.0 → 1.0.1` - Bug fixes (patch)
- `1.0.0 → 1.1.0` - New features (minor)
- `1.0.0 → 2.0.0` - Breaking changes (major)

---

### 2. Document Your Values

```yaml
# values.yaml

# =====================================================
# APPLICATION SETTINGS
# =====================================================

# Number of pod replicas (1-10 recommended)
# More replicas = better reliability but more resources
replicaCount: 3

# Container image configuration
image:
  # Docker image repository
  repository: nginx
  
  # Image tag - ALWAYS use specific versions, never "latest"
  # Check https://hub.docker.com/_/nginx for versions
  tag: "1.25.3"
  
  # Pull policy (IfNotPresent recommended for specific tags)
  pullPolicy: IfNotPresent
```

---

### 3. Use Probes (Health Checks)

```yaml
# In deployment template
containers:
- name: app
  livenessProbe:
    httpGet:
      path: /health
      port: 8080
    initialDelaySeconds: 30
    periodSeconds: 10
    
  readinessProbe:
    httpGet:
      path: /ready
      port: 8080
    initialDelaySeconds: 5
    periodSeconds: 5
```

**What these do:**
- `livenessProbe` - Restarts container if app crashes
- `readinessProbe` - Doesn't send traffic until app is ready

---

### 4. Set Resource Limits

```yaml
# In deployment template
resources:
  # What you guarantee the pod will have
  requests:
    cpu: 100m       # 0.1 CPU core
    memory: 128Mi   # 128 megabytes
    
  # Maximum the pod can use
  limits:
    cpu: 500m       # 0.5 CPU core
    memory: 512Mi   # 512 megabytes
```

**Why important:**
- Prevents one app from using all resources
- Kubernetes can better schedule pods
- Cluster stays stable

---

### 5. Use Secrets for Sensitive Data

❌ **Never do this:**
```yaml
# values.yaml
database:
  password: "super-secret-password"  # ← ANYONE CAN SEE THIS!
```

✅ **Do this instead:**
```yaml
# Create a secret manually
kubectl create secret generic db-secret --from-literal=password=super-secret-password

# Reference it in template
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-secret
      key: password
```

---

### 6. Use Multiple Values Files

**Structure:**
```
my-chart/
├── values.yaml              ← Default values
├── values-dev.yaml          ← Development overrides
├── values-staging.yaml      ← Staging overrides
└── values-production.yaml   ← Production overrides
```

**Install with specific values:**
```bash
# Development
helm install my-app ./chart -f values-dev.yaml

# Production
helm install my-app ./chart -f values-production.yaml
```

**Example values-production.yaml:**
```yaml
replicaCount: 5
resources:
  limits:
    cpu: 1000m
    memory: 2Gi
environment: production
```

---

## Part 13: What You've Learned! 🎓

### Concepts Mastered

✅ **What Helm is** - A package manager for Kubernetes
✅ **Charts** - Packages containing Kubernetes resources
✅ **Values** - Customizable settings
✅ **Templates** - Blueprints with placeholders
✅ **Releases** - Installed instances of charts
✅ **Repositories** - Places to find and share charts

### Skills Gained

✅ Install Helm on your computer
✅ Create a new Helm chart
✅ Customize values.yaml
✅ Install charts to Kubernetes
✅ Upgrade running applications
✅ Rollback to previous versions
✅ Use public charts from repositories
✅ Debug issues
✅ Apply best practices

### Commands You Know

✅ `helm create` - Create new chart
✅ `helm install` - Install chart
✅ `helm upgrade` - Update installation
✅ `helm rollback` - Undo changes
✅ `helm uninstall` - Remove installation
✅ `helm list` - Show installed charts
✅ `helm repo add` - Add chart repository

---

## Part 14: Next Steps (Advanced Topics)

After mastering the basics, explore:

### 1. Chart Dependencies
Include other charts in your chart (like databases).

```yaml
# Chart.yaml
dependencies:
- name: postgresql
  version: 12.0.0
  repository: https://charts.bitnami.com/bitnami
```

### 2. Helm Hooks
Run jobs before/after install or upgrade.

```yaml
# job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  annotations:
    "helm.sh/hook": pre-install    # Runs before install
```

### 3. Chart Testing
Automated testing of your charts.

```bash
helm test my-app
```

### 4. Helmfile
Manage multiple Helm releases declaratively.

### 5. ArgoCD
GitOps-style deployment with Helm charts.

### 6. Custom Repositories
Host your own chart repository (ChartMuseum, Harbor).

---

## Part 15: Helpful Resources

### Official Documentation
- [Helm Official Docs](https://helm.sh/docs/) - Complete reference
- [Chart Best Practices](https://helm.sh/docs/chart_best_practices/) - How to write good charts
- [Chart Template Guide](https://helm.sh/docs/chart_template_guide/) - Template syntax reference

### Finding Charts
- [Artifact Hub](https://artifacthub.io/) - Search thousands of charts
- [Bitnami Charts](https://github.com/bitnami/charts) - Production-ready charts

### Community
- [Helm GitHub](https://github.com/helm/helm) - Source code and issues
- [Helm Slack](https://kubernetes.slack.com) - Get help from community

---

## Summary: The Big Picture

### Without Helm (Traditional Way)
```
1. Write deployment.yaml
2. Write service.yaml  
3. Write configmap.yaml
4. Write secret.yaml
5. Write ingress.yaml
   ↓
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f ingress.yaml
   ↓
Want to update? Edit all files and reapply
Want to rollback? Good luck remembering old values
Want different environments? Copy all files
```

### With Helm (Modern Way)
```
1. Create chart once
2. Customize values.yaml
   ↓
helm install my-app ./chart
   ↓
Everything deployed!
   ↓
Want to update? helm upgrade
Want to rollback? helm rollback
Want different environments? Use different values files
```

### Key Advantages

| Feature | Without Helm | With Helm |
|---------|--------------|-----------|
| **Install** | 5+ commands | 1 command |
| **Update** | Edit multiple files | Edit 1 file, run upgrade |
| **Rollback** | Manual, error-prone | 1 command, automatic |
| **Sharing** | Send multiple files | Send 1 package |
| **Versioning** | Manual tracking | Automatic history |
| **Reusability** | Copy-paste | Template system |

---

## Congratulations! 🎉

You've completed the Helm beginner's guide! You now understand:

- ✅ How Helm works
- ✅ How to create and customize charts
- ✅ How to manage applications with Helm
- ✅ How to troubleshoot issues
- ✅ Best practices for production

**You're ready to use Helm in real projects!**

Keep practicing, start small, and gradually tackle more complex scenarios. The Helm community is friendly and helpful if you get stuck.

**Happy Helming!** ⎈

| What You Want | Command |
|---------------|---------|
| Create new chart | `helm create my-chart` |
| Check chart for errors | `helm lint my-chart` |
| See what will be created | `helm install my-app my-chart --dry-run` |
| Install chart | `helm install my-app my-chart` |
| List installed apps | `helm list` |
| Upgrade app | `helm upgrade my-app my-chart` |
| Rollback | `helm rollback my-app` |
| Uninstall | `helm uninstall my-app` |
| View history | `helm history my-app` |
| Add repo | `helm repo add name url` |
| Search charts | `helm search repo keyword` |

---

## Helm Best Practices

### 1. Chart Structure
✅ **DO:**
- Keep templates simple and readable
- Use semantic versioning for charts
- Document values.yaml with comments
- Include NOTES.txt with helpful instructions

❌ **DON'T:**
- Put complex logic in templates
- Use hardcoded values in templates
- Forget to update Chart version

### 2. Values Management
✅ **DO:**
```yaml
# values.yaml
# Number of pod replicas (1-10 recommended)
replicaCount: 3

# Container image settings
image:
  repository: nginx  # Docker image repository
  tag: "1.25.3"     # Image tag (use specific versions)
```

❌ **DON'T:**
```yaml
# Bad: No comments, unclear purpose
r: 3
img: nginx:latest
```

### 3. Template Best Practices
✅ **DO:**
```yaml
# Use default for fallback values
image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"

# Quote strings
name: {{ .Values.app.name | quote }}

# Use helpers for reusable logic
{{- include "webapp-chart.labels" . | nindent 4 }}
```

❌ **DON'T:**
```yaml
# Bad: No defaults, no quotes
image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
name: {{ .Values.app.name }}
```

### 4. Security
✅ **DO:**
- Use Secrets for sensitive data
- Set resource limits
- Use specific image tags (not `latest`)
- Enable security context

❌ **DON'T:**
- Put passwords in values.yaml
- Use privileged containers
- Run as root

### 5. Version Management
✅ **DO:**
```yaml
# Chart.yaml
version: 1.2.3      # Chart version
appVersion: "1.25.3" # App version
```

- Increment patch (1.2.3 → 1.2.4) for bug fixes
- Increment minor (1.2.3 → 1.3.0) for new features
- Increment major (1.2.3 → 2.0.0) for breaking changes

---

## Common Helm Commands Reference

| Command | Description |
|---------|-------------|
| **Chart Management** | |
| `helm create <name>` | Create new chart |
| `helm package <chart>` | Package chart into .tgz |
| `helm lint <chart>` | Validate chart |
| `helm template <chart>` | Render templates locally |
| **Release Management** | |
| `helm install <name> <chart>` | Install chart |
| `helm upgrade <name> <chart>` | Upgrade release |
| `helm rollback <name> <revision>` | Rollback release |
| `helm uninstall <name>` | Uninstall release |
| `helm list` | List releases |
| `helm status <name>` | Release status |
| `helm history <name>` | Release history |
| **Release Information** | |
| `helm get all <name>` | Get all release info |
| `helm get values <name>` | Get values |
| `helm get manifest <name>` | Get manifest |
| `helm get notes <name>` | Get notes |
| **Repository Management** | |
| `helm repo add <name> <url>` | Add repository |
| `helm repo list` | List repositories |
| `helm repo update` | Update repositories |
| `helm search repo <keyword>` | Search repositories |
| `helm search hub <keyword>` | Search Artifact Hub |
| **Advanced** | |
| `helm install --dry-run --debug` | Test installation |
| `helm install -f <values.yaml>` | Use custom values file |
| `helm install --set key=value` | Override single value |
| `helm dependency update` | Update chart dependencies |

---

## Troubleshooting Common Issues

### Issue 1: Template Rendering Errors

**Symptom:**
```
Error: template: webapp-chart/templates/deployment.yaml:10:15: executing...
```

**Solution:**
```bash
# Debug templates
helm template webapp-chart --debug

# Check specific template
helm template webapp-chart -s templates/deployment.yaml
```

### Issue 2: Values Not Applied

**Check actual values:**
```bash
helm get values <release-name>

# With defaults
helm get values <release-name> --all
```

### Issue 3: Release Not Found

**List all releases (including failed):**
```bash
helm list --all

# In all namespaces
helm list -A
```

### Issue 4: Chart Dependencies Not Found

**Update dependencies:**
```bash
helm dependency update webapp-chart
helm dependency build webapp-chart
```

### Issue 5: Installation Fails

**Check Kubernetes events:**
```bash
kubectl get events --sort-by='.lastTimestamp'

# Describe pods
kubectl get pods
kubectl describe pod <pod-name>
```

---

## Practice Exercises

### Exercise 1: Add Health Checks
Add liveness and readiness probes to the deployment template.

### Exercise 2: Multi-Environment Support
Create separate values files for dev, staging, and production.

### Exercise 3: Add Ingress
Create an ingress template with conditional rendering.

### Exercise 4: Create a Library Chart
Build a helper chart that other charts can use.

### Exercise 5: Chart Dependencies
Add a dependency (like Redis or MySQL) to your chart.

---

## Real-World Helm Use Cases

### 1. Microservices Deployment
Package each microservice as a Helm chart with consistent structure.

### 2. Environment Promotion
Use same chart with different values files for dev/staging/prod.

### 3. Application Marketplace
Share charts in company repository for team reuse.

### 4. CI/CD Integration
Automate deployments using `helm upgrade --install`.

### 5. Multi-Tenant Applications
Use Helm releases to deploy isolated instances per customer.

---

## What's Next?

After mastering Helm basics, explore:

1. **Chart Dependencies** - Include sub-charts (databases, caches)
2. **Helmfile** - Declarative way to deploy multiple charts
3. **Chart Testing** - Automated testing with chart-testing tool
4. **Custom Repositories** - Host your own Helm repository
5. **Helm Hooks** - Pre/post install/upgrade hooks
6. **Helm Plugins** - Extend Helm functionality
7. **ArgoCD** - GitOps with Helm
8. **Chart Museum** - Chart repository server

---

## Additional Resources

- [Official Helm Documentation](https://helm.sh/docs/)
- [Helm Charts Best Practices](https://helm.sh/docs/chart_best_practices/)
- [Artifact Hub](https://artifacthub.io/) - Discover charts
- [Helm GitHub Repository](https://github.com/helm/helm)
- [Chart Template Guide](https://helm.sh/docs/chart_template_guide/)

---

## Understanding How Helm Works (Simple Explanation)

### The Template System

Helm uses **placeholders** in YAML files:

**Before (regular Kubernetes):**
```yaml
replicas: 3
```

**With Helm (template):**
```yaml
replicas: {{ .Values.replicaCount }}
```

**What this means:**
- Write `{{ .Values.replicaCount }}` in template
- Set `replicaCount: 3` in values.yaml
- Helm replaces the placeholder with `3`

**Why is this useful?**
- Change one value file
- All templates update automatically
- No copy-pasting across multiple files!

---

### Common Template Syntax

```yaml
# Get a value from values.yaml
{{ .Values.something }}

# Get chart info
{{ .Chart.Name }}
{{ .Chart.Version }}

# Get release info  
{{ .Release.Name }}
{{ .Release.Namespace }}

# Conditional (if statement)
{{- if .Values.enabled }}
  # This only appears if enabled is true
{{- end }}
```

---

## Customizing Charts with --set

You can change values without editing files!

**Example:**
```bash
helm install my-app simple-webapp --set replicaCount=5
```

This overrides the value in values.yaml.

**Multiple values:**
```bash
helm install my-app simple-webapp \
  --set replicaCount=5 \
  --set service.nodePort=30500
```

**Great for:**
- Quick testing
- CI/CD pipelines
- Different environments

---

## Helm Best Practices (Keep It Simple!)

### 1. Always Use Specific Versions
❌ Bad:
```yaml
image:
  tag: latest
```

✅ Good:
```yaml
image:
  tag: "1.25"
```

### 2. Add Comments to values.yaml
✅ Good:
```yaml
# Number of nginx pods (1-10 recommended)
replicaCount: 2
```

### 3. Test Before Installing
```bash
# Always do this first!
helm install my-app simple-webapp --dry-run
```

### 4. Use Descriptive Release Names
```bash
# Clear and meaningful
helm install prod-website simple-webapp
helm install dev-api simple-webapp
```

---

## Common Issues and Quick Fixes

### Problem: "Chart not found"
**Fix:** Make sure you're in the right directory
```bash
# You should be in the parent folder, not inside the chart
cd my-helm-lab
helm install my-app simple-webapp
```

### Problem: Values not updating
**Fix:** Upgrade the release after changing values.yaml
```bash
helm upgrade my-website simple-webapp
```

### Problem: Can't access the website
**Fix:** Check service type and port
```bash
kubectl get svc
# Look for NodePort number
```

### Problem: Release already exists
**Fix:** Uninstall first, or use upgrade
```bash
helm uninstall my-website
# Then install again
```

---

## What You've Learned

✅ Helm is a package manager for Kubernetes
✅ Charts contain templates + values
✅ Install apps with one command
✅ Update/rollback easily
✅ Share charts with others
✅ Use public charts from repositories

---

## Next Steps (After Mastering the Basics)

Once you're comfortable with these basics, you can explore:

1. **Creating Custom Templates** - Add more Kubernetes resources
2. **Chart Dependencies** - Include databases, caches
3. **Helm Hooks** - Run jobs before/after install
4. **Custom Repositories** - Share charts with your team
5. **CI/CD Integration** - Automate deployments

---

## Helpful Resources

- [Official Helm Docs](https://helm.sh/docs/) - When you're ready for more
- [Artifact Hub](https://artifacthub.io/) - Find public charts
- [Helm GitHub](https://github.com/helm/helm) - Source code and examples

---

## Summary - The Big Picture

**Without Helm:**
- Write 5+ YAML files manually
- Copy/paste to create variations
- Hard to track versions
- Difficult to rollback

**With Helm:**
- One command to install
- Change values.yaml to customize
- Track every version
- Rollback with one command

**Think of Helm as:**
- 📦 Package manager (like apt, npm)
- 🔧 Configuration manager
- 📝 Template engine
- ⏮️ Version control

**You've now:**
- Created your first chart
- Installed and upgraded releases
- Rolled back changes
- Used public charts

**Congratulations! You understand Helm basics!** 🎉

Keep practicing with simple apps, and you'll be a Helm expert in no time!