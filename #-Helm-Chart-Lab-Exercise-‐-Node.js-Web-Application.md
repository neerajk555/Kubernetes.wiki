# Helm Chart Lab Exercise - Node.js Web Application

## Overview
In this lab, you'll learn the basics of Helm charts by creating a simple Node.js web application running on Ubuntu. You'll deploy it with 3 replicas to understand how Helm manages Kubernetes applications.

## Prerequisites
- Kubernetes cluster (Minikube, Docker Desktop, K3s, or any K8s cluster)
- Helm 3 installed
- kubectl configured
- Basic understanding of Kubernetes concepts
- Ubuntu OS with terminal access
- Note: Some commands may require `sudo` depending on your setup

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
# View the chart structure
tree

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
            curl -fsSL https://deb.nodesource.com/setup_18.x | bash -
            apt-get install -y nodejs
            
            # Create app directory
            mkdir -p /app
            
            # Create index.html file
            cat > /app/index.html << 'EOFHTML'
            <!DOCTYPE html>
            <html>
            <head>
              <title>Node.js on Ubuntu - Helm Chart</title>
              <meta charset="UTF-8">
              <meta name="viewport" content="width=device-width, initial-scale=1.0">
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
                .pod-info { font-family: monospace; color: #00ff00; }
              </style>
            </head>
            <body>
              <div class="container">
                <h1> Node.js Web App on Ubuntu</h1>
                <h2 style="text-align: center;">Deployed with Helm Chart</h2>
                <div class="info">
                  <p><span class="label">Pod Hostname:</span> <span class="pod-info" id="hostname">Loading...</span></p>
                  <p><span class="label">Node.js Version:</span> <span id="nodeversion">Loading...</span></p>
                  <p><span class="label">Platform:</span> <span id="platform">Loading...</span></p>
                  <p><span class="label">Architecture:</span> <span id="arch">Loading...</span></p>
                  <p><span class="label">Uptime:</span> <span id="uptime">Loading...</span></p>
                  <p><span class="label">Current Time:</span> <span id="timestamp">Loading...</span></p>
                  <p><span class="label">Request Count:</span> <span id="reqcount">Loading...</span></p>
                </div>
                <p style="text-align: center; margin-top: 20px;">
                  <em>Refresh the page to see load balancing across {{ .Values.replicaCount }} replicas!</em>
                </p>
                <div style="text-align: center; margin-top: 20px;">
                  <button onclick="location.reload()" style="padding: 10px 20px; font-size: 16px; cursor: pointer; background: #667eea; color: white; border: none; border-radius: 5px;">
                    🔄 Refresh
                  </button>
                </div>
              </div>
              <script>
                fetch('/api/info')
                  .then(res => res.json())
                  .then(data => {
                    document.getElementById('hostname').textContent = data.hostname;
                    document.getElementById('nodeversion').textContent = data.nodeVersion;
                    document.getElementById('platform').textContent = data.platform;
                    document.getElementById('arch').textContent = data.arch;
                    document.getElementById('uptime').textContent = data.uptime + ' seconds';
                    document.getElementById('timestamp').textContent = data.timestamp;
                    document.getElementById('reqcount').textContent = data.requestCount;
                  })
                  .catch(err => console.error('Error fetching data:', err));
              </script>
            </body>
            </html>
            EOFHTML
            
            # Create a simple Node.js application
            cat > /app/server.js << 'EOFJS'
            const http = require('http');
            const fs = require('fs');
            const os = require('os');
            const path = require('path');
            
            const PORT = {{ .Values.app.port }};
            const hostname = os.hostname();
            let requestCount = 0;
            
            const server = http.createServer((req, res) => {
              requestCount++;
              
              // Serve index.html for root path
              if (req.url === '/' || req.url === '/index.html') {
                fs.readFile(path.join(__dirname, 'index.html'), (err, data) => {
                  if (err) {
                    res.statusCode = 500;
                    res.setHeader('Content-Type', 'text/plain');
                    res.end('Error loading index.html');
                    return;
                  }
                  res.statusCode = 200;
                  res.setHeader('Content-Type', 'text/html');
                  res.end(data);
                });
              }
              // API endpoint for dynamic data
              else if (req.url === '/api/info') {
                res.statusCode = 200;
                res.setHeader('Content-Type', 'application/json');
                const info = {
                  hostname: hostname,
                  nodeVersion: process.version,
                  platform: os.platform(),
                  arch: os.arch(),
                  uptime: process.uptime().toFixed(2),
                  timestamp: new Date().toISOString(),
                  requestCount: requestCount
                };
                res.end(JSON.stringify(info));
              }
              // 404 for other paths
              else {
                res.statusCode = 404;
                res.setHeader('Content-Type', 'text/plain');
                res.end('Not Found');
              }
              
              console.log(`[${new Date().toISOString()}] ${req.method} ${req.url} - Pod: ${hostname} - Count: ${requestCount}`);
            });
            
            server.listen(PORT, '0.0.0.0', () => {
              console.log(`Server running at http://0.0.0.0:${PORT}/`);
              console.log(`Pod: ${hostname}`);
              console.log(`Node.js version: ${process.version}`);
              console.log(`Serving index.html from /app/index.html`);
            });
            EOFJS
            
            # Run the server
            cd /app
            node server.js
        ports:
        - name: http
          containerPort: {{ .Values.app.port }}
          protocol: TCP
        readinessProbe:
          httpGet:
            path: /
            port: {{ .Values.app.port }}
          initialDelaySeconds: 60
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        livenessProbe:
          httpGet:
            path: /
            port: {{ .Values.app.port }}
          initialDelaySeconds: 90
          periodSeconds: 15
          timeoutSeconds: 5
          failureThreshold: 3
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
rm templates/ingress.yaml templates/hpa.yaml templates/serviceaccount.yaml templates/httproute.yaml templates/NOTES.txt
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
kubectl logs POD_NAME -f

# You should see:
# - apt-get installing packages
# - Node.js installation
# - Server starting message: "Server running at http://0.0.0.0:3000/"
```

**⚠️ IMPORTANT: This takes 2-3 minutes! Wait until all 3 pods show READY 1/1**

The pods need to:
1. Download and install Ubuntu packages (~30 seconds)
2. Install Node.js from NodeSource (~60 seconds)
3. Start the Node.js server (~5 seconds)
4. Pass the readiness probe (~60 seconds after server starts)

```bash
# Keep checking until you see 1/1 in the READY column
kubectl get pods

# Expected output when ready:
# NAME                                    READY   STATUS    RESTARTS   AGE
# nodejs-webapp-ubuntu-xxxxxxxxxx-xxxxx   1/1     Running   0          3m
# nodejs-webapp-ubuntu-xxxxxxxxxx-xxxxx   1/1     Running   0          3m
# nodejs-webapp-ubuntu-xxxxxxxxxx-xxxxx   1/1     Running   0          3m

# If you still see 0/1 after 3 minutes, check logs:
kubectl logs POD_NAME
# Look for "Server running at http://0.0.0.0:3000/"
```

---

## Step 12: Test the Application

**⚠️ CRITICAL: Before attempting port-forward, ensure ALL pods show 1/1 READY status!**

```bash
# Run this command first - ALL pods MUST show 1/1 in READY column
kubectl get pods

# If any pod shows 0/1, the container isn't ready yet. DO NOT port-forward!
# Wait and check logs:
kubectl logs POD_NAME -f

# Wait for "Server running at http://0.0.0.0:3000/" in the logs
# Then wait another 60 seconds for the readiness probe to succeed
```

Once all pods show **1/1 READY**, access your application:

```bash
# Port-forward to access the service locally
kubectl port-forward service/nodejs-webapp-service 8080:80 &

# Or run without background mode (blocks terminal):
# kubectl port-forward service/nodejs-webapp-service 8080:80
```

**Important Notes:**
- If you use `&`, the port-forward runs in background and you can continue using the terminal
- Without `&`, the command blocks - keep that terminal open
- Open your browser to: http://localhost:8080
- Or use: `curl http://localhost:8080`

**Troubleshooting if localhost:8080 doesn't work:**

1. **🔴 Connection Refused Error - Pod Not Ready (MOST COMMON!):**
   ```bash
   # THIS IS YOUR ERROR! The container isn't ready yet.
   # Check if pods show 1/1 in the READY column
   kubectl get pods
   
   # If you see 0/1, the server hasn't started or passed health checks
   # Example of NOT ready:
   # nodejs-webapp-ubuntu-xxxxxxxxxx-xxxxx   0/1     Running   0          1m
   
   # Check the logs to see startup progress:
   kubectl logs POD_NAME -f
   
   # Wait for ALL of these messages:
   # 1. "Get:1 http://deb.nodesource.com/node_18.x..." (Node.js installing)
   # 2. "Server running at http://0.0.0.0:3000/" (Server started)
   # 3. Then wait 60 more seconds for readiness probe
   
   # DO NOT attempt port-forward until you see 1/1 READY!
   ```

2. **Check if pods are ready:**
   ```bash
   kubectl get pods
   # All pods MUST show 1/1 READY and Running status
   # If showing 0/1, WAIT LONGER - installation takes 2-3 minutes!
   
   # Check readiness by describing the pod:
   kubectl describe pod POD_NAME
   # Look for "Ready: True" in the Conditions section
   ```

3. **Port-forward directly to a pod (if service forwarding fails):**
   ```bash
   # First, make absolutely sure the pod is READY (1/1)
   kubectl get pods
   
   # Get a specific pod name, then forward directly to it
   kubectl port-forward POD_NAME 8080:3000
   
   # Then visit http://localhost:8080
   
   # To stop port-forward running in background, find the process:
   ps aux | grep port-forward
   # Then kill it: kill <PID>
   ```

4. **Check if port 8080 is already in use:**
   ```bash
   # Check which process is using port 8080
   sudo lsof -i :8080
   # Or use netstat
   sudo netstat -tulpn | grep 8080
   
   # Try a different port if 8080 is busy
   kubectl port-forward service/nodejs-webapp-service 9090:80
   # Then visit http://localhost:9090
   ```

5. **Verify service endpoints:**
   ```bash
   kubectl get endpoints nodejs-webapp-service
   # Should show IP addresses of the pods (only if pods are READY!)
   # If endpoints list is empty or shows <none>, pods aren't ready yet
   
   # Example good output:
   # NAME                      ENDPOINTS                                      AGE
   # nodejs-webapp-service     10.1.0.5:3000,10.1.0.6:3000,10.1.0.7:3000     5m
   ```

**What you'll see when it works:**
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
ls -lh nodejs-webapp-chart-1.0.0.tgz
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
