# Helm Chart Lab Exercise - Node.js Web Application

## Overview
In this lab, you'll learn the basics of Helm charts by creating a simple Node.js web application running on Ubuntu. You'll deploy it with 3 replicas to understand how Helm manages Kubernetes applications.

## Prerequisites
- Kubernetes cluster (Minikube, Docker Desktop, K3s, or any K8s cluster)
- Helm 3 installed
- kubectl configured
- Basic understanding of Kubernetes concepts
- Terminal/command line access (works on Linux, Mac, or Windows)

## What You'll Learn
- How to create a Helm chart from scratch
- Understanding Helm chart structure
- Using templates and values
- Deploying applications with Helm
- Managing releases

---

## Step 1: Verify Prerequisites

First, verify that Helm and kubectl are installed:

```bash
# Check Helm version
helm version

# Check kubectl
kubectl version --client

# Check cluster connection
kubectl cluster-info
```

---

## Step 2: Create Your First Helm Chart

Create a new Helm chart called `nodejs-webapp-chart`:

```bash
# Create the chart
helm create nodejs-webapp-chart

# Navigate into the chart directory
cd nodejs-webapp-chart
```

**What just happened?**
- Helm created a directory structure with all necessary files for a chart
- This includes templates, values, and metadata files

**Explore the structure:**
```bash
# View the chart structure (Linux/Mac)
tree

# Or on Windows
tree /F

# Or simply list files
ls -la
```

You should see:
```
nodejs-webapp-chart/
├── Chart.yaml          # Chart metadata
├── values.yaml         # Default configuration values
├── charts/             # Dependencies (empty for now)
└── templates/          # Kubernetes manifest templates
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── ...
```

---

## Step 3: Understand Chart.yaml

Open `Chart.yaml` and modify it:

```yaml
apiVersion: v2
name: nodejs-webapp-chart
description: A beginner-friendly Helm chart for Node.js web application on Ubuntu
type: application
version: 1.0.0
appVersion: "1.0"
keywords:
  - nodejs
  - webapp
  - ubuntu
maintainers:
  - name: Your Name
    email: yourname@example.com
```

**Key Fields Explained:**
- `apiVersion`: Helm chart API version (v2 for Helm 3)
- `name`: Chart name (must match directory name)
- `description`: What your chart does
- `version`: Chart version (increments when you change the chart)
- `appVersion`: Version of the application being deployed

---

## Step 4: Configure values.yaml

Replace the contents of `values.yaml` with the following:

```yaml
# Default values for nodejs-webapp-chart
# This file contains configuration that can be overridden

replicaCount: 3

image:
  repository: ubuntu
  pullPolicy: IfNotPresent
  tag: "22.04"

imagePullSecrets: []
nameOverride: ""
fullnameOverride: "nodejs-webapp-ubuntu"

# Node.js application configuration
app:
  name: nodejs-webapp-ubuntu
  port: 3000
  nodeVersion: "18.x"

service:
  type: ClusterIP
  port: 80
  targetPort: 3000
  name: nodejs-webapp-service

# Resource limits
resources:
  limits:
    cpu: 200m
    memory: 256Mi
  requests:
    cpu: 100m
    memory: 128Mi

# Pod annotations
podAnnotations:
  description: "Node.js web application running on Ubuntu"

# Pod security context
podSecurityContext: {}

securityContext: {}

# Node selector
nodeSelector: {}

# Tolerations
tolerations: []

# Affinity rules
affinity: {}
```

**Important Values Explained:**
- `replicaCount: 3` - We'll run 3 pod replicas
- `image.repository: ubuntu` - Using Ubuntu as base image
- `image.tag: "22.04"` - Ubuntu 22.04 LTS
- `app.port: 3000` - Node.js will listen on port 3000
- `service.type: ClusterIP` - Internal service type
- `resources` - CPU and memory limits for safety

---

## Step 5: Create the Deployment Template

Navigate to `templates/deployment.yaml` and replace its contents:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "nodejs-webapp-chart.fullname" . }}
  labels:
    {{- include "nodejs-webapp-chart.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "nodejs-webapp-chart.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      annotations:
        {{- toYaml .Values.podAnnotations | nindent 8 }}
      labels:
        {{- include "nodejs-webapp-chart.selectorLabels" . | nindent 8 }}
    spec:
      containers:
      - name: {{ .Values.app.name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
        command: ["/bin/bash"]
        args:
          - "-c"
          - |
            # Update package list
            apt-get update
            
            # Install Node.js
            apt-get install -y curl
            curl -fsSL https://deb.nodesource.com/setup_{{ .Values.app.nodeVersion }} | bash -
            apt-get install -y nodejs
            
            # Create app directory
            mkdir -p /app
            
            # Create a simple Node.js application
            cat > /app/server.js << 'EOFJS'
            const http = require('http');
            const os = require('os');
            
            const PORT = {{ .Values.app.port }};
            const hostname = os.hostname();
            
            const server = http.createServer((req, res) => {
              res.statusCode = 200;
              res.setHeader('Content-Type', 'text/html');
              
              const response = `
                <!DOCTYPE html>
                <html>
                <head>
                  <title>Node.js on Ubuntu - Helm Chart</title>
                  <style>
                    body {
                      font-family: Arial, sans-serif;
                      max-width: 800px;
                      margin: 50px auto;
                      padding: 20px;
                      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
                      color: white;
                    }
                    .container {
                      background: rgba(255, 255, 255, 0.1);
                      padding: 30px;
                      border-radius: 10px;
                      backdrop-filter: blur(10px);
                    }
                    h1 { color: #fff; text-align: center; }
                    .info { 
                      background: rgba(255, 255, 255, 0.2);
                      padding: 15px;
                      margin: 10px 0;
                      border-radius: 5px;
                    }
                    .label { font-weight: bold; color: #ffd700; }
                  </style>
                </head>
                <body>
                  <div class="container">
                    <h1>🚀 Node.js Web App on Ubuntu</h1>
                    <h2 style="text-align: center;">Deployed with Helm Chart</h2>
                    <div class="info">
                      <p><span class="label">Pod Hostname:</span> ${hostname}</p>
                      <p><span class="label">Node.js Version:</span> ${process.version}</p>
                      <p><span class="label">Platform:</span> ${os.platform()}</p>
                      <p><span class="label">Architecture:</span> ${os.arch()}</p>
                      <p><span class="label">Uptime:</span> ${process.uptime().toFixed(2)} seconds</p>
                      <p><span class="label">Request URL:</span> ${req.url}</p>
                      <p><span class="label">Request Method:</span> ${req.method}</p>
                      <p><span class="label">Timestamp:</span> ${new Date().toISOString()}</p>
                    </div>
                    <p style="text-align: center; margin-top: 20px;">
                      <em>Refresh the page to see load balancing across {{ .Values.replicaCount }} replicas!</em>
                    </p>
                  </div>
                </body>
                </html>
              `;
              
              res.end(response);
              console.log(`[${new Date().toISOString()}] Request from ${req.socket.remoteAddress} - ${req.method} ${req.url}`);
            });
            
            server.listen(PORT, '0.0.0.0', () => {
              console.log(`Server running at http://0.0.0.0:${PORT}/`);
              console.log(`Pod: ${hostname}`);
              console.log(`Node.js version: ${process.version}`);
            });
            EOFJS
            
            # Run the server
            cd /app
            node server.js
        ports:
        - name: http
          containerPort: {{ .Values.app.port }}
          protocol: TCP
        resources:
          {{- toYaml .Values.resources | nindent 10 }}
```

**Template Features Explained:**
- `{{ .Values.replicaCount }}` - Uses value from values.yaml
- `{{ include "nodejs-webapp-chart.fullname" . }}` - Uses helper template for naming
- The command installs Node.js on Ubuntu and creates a web server
- The app shows pod hostname to demonstrate load balancing
- Resources are templated for easy configuration

---

## Step 6: Create the Service Template

Edit `templates/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.service.name }}
  labels:
    {{- include "nodejs-webapp-chart.labels" . | nindent 4 }}
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: {{ .Values.service.targetPort }}
      protocol: TCP
      name: http
  selector:
    {{- include "nodejs-webapp-chart.selectorLabels" . | nindent 4 }}
```

**Service Explained:**
- Exposes pods on port 80 (maps to container port 3000)
- Type ClusterIP makes it accessible within cluster
- Selector matches the deployment pods

---

## Step 7: Clean Up Unnecessary Files

Remove files we don't need for this basic lab:

```bash
# Remove ingress template (we're using ClusterIP, not exposing externally)
# On Linux/Mac:
rm templates/ingress.yaml templates/hpa.yaml templates/serviceaccount.yaml templates/httproute.yaml templates/NOTES.txt

# On Windows:
# del templates\ingress.yaml
# del templates\hpa.yaml
# del templates\serviceaccount.yaml
# del templates\httproute.yaml
# del templates\NOTES.txt
```

---

## Step 8: Validate Your Chart

Before deploying, validate the chart for errors:

```bash
# Lint the chart (checks for issues)
helm lint .

# Dry-run to see what would be deployed
helm install nodejs-webapp-ubuntu-release . --dry-run --debug
```

**What to look for:**
- No errors in lint output
- The dry-run shows correct values substituted
- Check replica count is 3
- Verify image is ubuntu:22.04

---

## Step 9: Deploy the Helm Chart

Now deploy your application:

```bash
# Install the chart
helm install nodejs-webapp-ubuntu-release .

# You should see output like:
# NAME: nodejs-webapp-ubuntu-release
# LAST DEPLOYED: ...
# NAMESPACE: default
# STATUS: deployed
```

**What's happening:**
- Helm creates a release named `nodejs-webapp-ubuntu-release`
- It deploys all resources defined in templates
- A deployment with 3 replicas is created
- A service is created to access the pods

---

## Step 10: Verify the Deployment

Check that everything is running:

```bash
# List Helm releases
helm list

# Check deployment status
kubectl get deployments

# Check pods (should see 3 replicas)
kubectl get pods

# Check the service
kubectl get services

# Get detailed information
kubectl describe deployment nodejs-webapp-ubuntu
```

**Expected output:**
- 3 pods in Running state (may take 2-3 minutes as they install Node.js)
- 1 service (nodejs-webapp-service)
- Deployment with 3/3 ready replicas

---

## Step 11: Monitor Pod Startup

Since the pods need to install Node.js, monitor the startup:

```bash
# Watch pods come up
kubectl get pods -w

# Check logs of a specific pod (replace POD_NAME with actual pod name)
kubectl logs POD_NAME

# You should see:
# - apt-get installing packages
# - Node.js installation
# - Server starting message
```

**Wait until all 3 pods are Running and Ready (1/1)**

---

## Step 12: Test the Application

Access your application:

```bash
# Port-forward to access the service locally
kubectl port-forward service/nodejs-webapp-service 8080:80

# Open browser to: http://localhost:8080
# Or use curl
curl http://localhost:8080
```

**What you'll see:**
- A colorful web page with pod information
- Pod hostname (unique for each replica)
- Node.js version
- System information

**Test Load Balancing:**
- Refresh the page multiple times
- Notice the Pod Hostname changes
- This shows Kubernetes load balancing across 3 replicas!

---

## Step 13: Upgrade the Release

Let's modify the replica count and upgrade:

```bash
# Upgrade with different replica count
helm upgrade nodejs-webapp-ubuntu-release . --set replicaCount=5

# Check that 5 pods are now running
kubectl get pods
```

**Upgrade Features:**
- Changes are applied without downtime
- Helm tracks revision history
- You can rollback if needed

---

## Step 14: View Helm Release History

```bash
# View release history
helm history nodejs-webapp-ubuntu-release

# You should see:
# REVISION  UPDATED                   STATUS      CHART                      APP VERSION
# 1         ...                       superseded  nodejs-webapp-chart-1.0.0  1.0
# 2         ...                       deployed    nodejs-webapp-chart-1.0.0  1.0
```

---

## Step 15: Rollback (If Needed)

Practice rolling back to previous version:

```bash
# Rollback to revision 1 (3 replicas)
helm rollback nodejs-webapp-ubuntu-release 1

# Verify pods are back to 3
kubectl get pods

# Check history again
helm history nodejs-webapp-ubuntu-release
```

---

## Step 16: Customize Values with Override File

Create a custom values file `custom-values.yaml`:

```yaml
replicaCount: 4

resources:
  limits:
    cpu: 300m
    memory: 512Mi
  requests:
    cpu: 150m
    memory: 256Mi

app:
  name: nodejs-webapp-custom
```

Apply it:

```bash
# Upgrade with custom values
helm upgrade nodejs-webapp-ubuntu-release . -f custom-values.yaml

# Verify changes
kubectl get pods
kubectl describe deployment nodejs-webapp-ubuntu
```

---

## Step 17: Template Rendering (Advanced)

See what Helm generates before deploying:

```bash
# Render templates with current values
helm template nodejs-webapp-ubuntu-release .

# Render with custom values
helm template nodejs-webapp-ubuntu-release . -f custom-values.yaml

# Save rendered templates to file
helm template nodejs-webapp-ubuntu-release . > rendered-manifests.yaml
```

**This is useful for:**
- Debugging template issues
- Understanding what will be deployed
- Comparing different configurations

---

## Step 18: Package the Chart

Package your chart for distribution:

```bash
# Navigate to parent directory
cd ..

# Package the chart
helm package nodejs-webapp-chart

# You'll get: nodejs-webapp-chart-1.0.0.tgz

# View the package
ls -lh nodejs-webapp-chart-1.0.0.tgz  # Linux/Mac
# dir nodejs-webapp-chart-1.0.0.tgz   # Windows
```

**This creates a distributable archive that can be:**
- Shared with team members
- Published to a Helm repository
- Versioned and stored

---

## Step 19: Clean Up Resources

When done, remove everything:

```bash
# Uninstall the release
helm uninstall nodejs-webapp-ubuntu-release

# Verify removal
kubectl get pods
kubectl get services

# Check Helm releases (should be empty)
helm list
```

---

## Step 20: Understanding What You've Learned

Congratulations! You've learned:

### ✅ Helm Basics
- Chart structure and organization
- Chart.yaml metadata
- values.yaml configuration
- Template syntax and functions

### ✅ Deployment Patterns
- Multi-replica deployments
- Service creation and networking
- Resource management
- Configuration management

### ✅ Helm Operations
- Installing releases
- Upgrading applications
- Rolling back changes
- Packaging charts

### ✅ Kubernetes Integration
- How Helm generates Kubernetes manifests
- Template variables and values
- Label selectors and naming conventions

---

## Common Issues and Troubleshooting

### Pods Stuck in Pending
```bash
kubectl describe pod POD_NAME
# Check for resource constraints or scheduling issues
```

### Pods in CrashLoopBackOff
```bash
kubectl logs POD_NAME
# Check application logs for errors
# Node.js installation might have failed
```

### Service Not Accessible
```bash
kubectl get endpoints nodejs-webapp-service
# Verify endpoints match running pods
```

### Helm Lint Errors
```bash
helm lint . --debug
# Read error messages carefully
# Check YAML indentation
```

---

## Next Steps and Advanced Topics

Once comfortable with basics, explore:

1. **Dependencies**: Add chart dependencies (databases, caches)
2. **Hooks**: Use Helm hooks for pre/post install tasks
3. **ConfigMaps/Secrets**: Externalize configuration
4. **Ingress**: Expose application externally
5. **Custom Values**: Environment-specific configurations
6. **Helm Repositories**: Publish charts to repositories
7. **Chart Testing**: Automated chart testing
8. **Monitoring**: Add Prometheus annotations

---

## Additional Practice Exercises

### Exercise 1: Modify the Application
- Change the welcome message in the Node.js code
- Upgrade the release
- Verify changes are reflected

### Exercise 2: Add Environment Variables
- Add environment variables in values.yaml
- Use them in the deployment template
- Access them in the Node.js application

### Exercise 3: Change Service Type
- Change service type to NodePort
- Access the application without port-forward
- Observe the differences

### Exercise 4: Resource Limits
- Experiment with different resource limits
- Observe pod scheduling behavior
- Understand resource management

---

## Quick Reference Commands

```bash
# Create chart
helm create CHART_NAME

# Validate chart
helm lint .

# Install chart
helm install RELEASE_NAME .

# Upgrade release
helm upgrade RELEASE_NAME .

# Rollback release
helm rollback RELEASE_NAME REVISION

# Uninstall release
helm uninstall RELEASE_NAME

# List releases
helm list

# Get release history
helm history RELEASE_NAME

# Package chart
helm package CHART_NAME

# Template rendering
helm template RELEASE_NAME .
```

---

## Summary

This lab provided hands-on experience with:
- Creating a Helm chart from scratch
- Deploying a Node.js application on Ubuntu
- Managing replicas and services
- Using Helm for application lifecycle management
- Understanding templates and values
- Practicing upgrades and rollbacks

**Key Takeaway**: Helm simplifies Kubernetes deployments by providing templating, versioning, and release management - making it easier to deploy and manage applications at scale.

Happy Helm charting! 🎉
