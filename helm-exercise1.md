# Helm Basics: Simple Step-by-Step Tutorial

**For Ubuntu with Minikube** | **Time: 30 minutes** | **Level: Beginner**

Learn Helm fundamentals through a practical example: deploying a simple web app.

---

## Prerequisites

✅ Ubuntu OS  
✅ Minikube installed  
🔧 We'll install Helm together

---

## Step 1: Install Helm

```bash
# Install Helm using snap (easiest method)
sudo snap install helm --classic

# Verify installation
helm version
```

---

## Step 2: Start Minikube and Add Repos

```bash
# Start minikube if not running
minikube start

# Verify kubectl works
kubectl get nodes

# Add a popular Helm repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

---

## Step 3: Create Your First Chart

```bash
# Create a new directory and chart
mkdir helm-tutorial && cd helm-tutorial
helm create my-app

# See what was created
ls -la my-app/
```

**What you got:**
- `Chart.yaml` - chart info (name, version)
- `values.yaml` - configuration settings
- `templates/` - Kubernetes YAML templates

---

## Step 4: Look at the Default Templates

```bash
# See the generated Kubernetes YAML (without deploying)
helm template my-app ./my-app

# Look at just the main files
cat my-app/values.yaml
cat my-app/Chart.yaml
```

The default chart creates:
- A **Deployment** (runs your app pods)
- A **Service** (networking to reach your app)  
- A **ServiceAccount** (permissions)

---

## Step 5: Customize the App

Let's make it deploy a simple web server with custom content.

**Edit the values file:**

```bash
nano my-app/values.yaml
```

**Change these values:**

```yaml
# Find and change the image section:
image:
  repository: nginx
  tag: "1.25"
  pullPolicy: IfNotPresent

# Find and change:
service:
  type: NodePort  # Change from ClusterIP to NodePort
  port: 80

# Add this anywhere (new configuration):
appName: "My First Helm App"
environment: "tutorial"
```

---

## Step 6: Create a Custom ConfigMap

Let's add some custom content for our web server.

```bash
# Create a simple HTML page template
cat > my-app/templates/configmap.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "my-app.fullname" . }}-html
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
data:
  index.html: |
    <!DOCTYPE html>
    <html>
    <head>
        <title>{{ .Values.appName }}</title>
        <style>
            body { font-family: Arial; text-align: center; margin-top: 50px; }
            h1 { color: #2196F3; }
        </style>
    </head>
    <body>
        <h1>{{ .Values.appName }}</h1>
        <p>Environment: {{ .Values.environment }}</p>
        <p>Chart: {{ .Chart.Name }} v{{ .Chart.Version }}</p>
        <p>Release: {{ .Release.Name }}</p>
        <p>Deployed with Helm! 🎉</p>
    </body>
    </html>
EOF
```

**Update the deployment to use this HTML:**

```bash
# Edit the deployment template
nano my-app/templates/deployment.yaml
```

**Find the `containers:` section and add a volume mount (around line 35-40):**

**IMPORTANT:** The `volumes` section must be at the same indentation level as `containers`, under `spec.template.spec`.

```yaml
    apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "my-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      {{- with .Values.podAnnotations }}
      annotations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      labels:
        {{- include "my-app.selectorLabels" . | nindent 8 }}
    spec:
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      serviceAccountName: {{ include "my-app.serviceAccountName" . }}
      securityContext:
        {{- toYaml .Values.podSecurityContext | nindent 8 }}
      containers:
        - name: {{ .Chart.Name }}
          securityContext:
            {{- toYaml .Values.securityContext | nindent 12 }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
          livenessProbe:
            httpGet:
              path: /
              port: http
          readinessProbe:
            httpGet:
              path: /
              port: http
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          volumeMounts:
            - name: html-volume
              mountPath: /usr/share/nginx/html
      volumes:
        - name: html-volume
          configMap:
            name: {{ include "my-app.fullname" . }}-html
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.affinity }}
      affinity:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.tolerations }}
      tolerations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
```

---

## Step 6.5: Fix Common Volume Mount Issues

**⚠️ COMMON ERROR:** If you get `"Warning: unknown field \"spec.volumes\""` or `"Not found: html-volume"`, it means the volumes section is incorrectly indented.

**The Problem:** The `volumes` section must be at the **same indentation level** as `containers`, not nested inside it.

**WRONG (causes errors):**
```yaml
      containers:
        - name: my-app
          volumeMounts:
            - name: html-volume
              mountPath: /usr/share/nginx/html
  volumes:  # ❌ Wrong level - too far left
    - name: html-volume
```

**CORRECT:**
```yaml
      containers:
        - name: my-app
          volumeMounts:
            - name: html-volume
              mountPath: /usr/share/nginx/html
      volumes:  # ✅ Correct level - same as containers
        - name: html-volume
          configMap:
            name: {{ include "my-app.fullname" . }}-html
```

**Quick Fix:** Check your `my-app/templates/deployment.yaml` file and ensure the `volumes:` section starts at column 7 (same as `containers:`).

---

## Step 7: Test Your Chart

```bash
# Check for syntax errors
helm lint ./my-app

# Preview what will be deployed (without actually deploying)
helm template my-app ./my-app
```

Look for your ConfigMap and the volume mount in the output.

---

## Step 8: Deploy to Minikube

```bash
# Create a namespace
kubectl create namespace demo

# Install your chart
helm install my-first-app ./my-app --namespace demo

# Check what was created
kubectl get all -n demo
kubectl get configmap -n demo
```

---

## Step 9: Access Your App

```bash
# Get the NodePort service port
kubectl get svc -n demo

# Get minikube IP and access the app
minikube service my-first-app-my-app --namespace demo --url

# Or use port-forward (alternative method)
kubectl port-forward svc/my-first-app-my-app 8080:80 -n demo
```

Open the URL shown (or http://localhost:8080 if using port-forward) in your browser. You should see your custom HTML page!

---

## Step 10: Update Your App (Helm Upgrade)

Let's change something and upgrade:

```bash
# Change a value
helm upgrade my-first-app ./my-app \
  --namespace demo \
  --set appName="Updated Helm App" \
  --set environment="production"

# Check the history
helm history my-first-app -n demo

# Refresh your browser - you should see the changes
```

---

## Step 11: Rollback (If Needed)

```bash
# If something goes wrong, rollback to previous version
helm rollback my-first-app 1 -n demo

# Check status
helm status my-first-app -n demo
```

---

## Step 12: Helm Chart Values

Understanding values hierarchy:

```bash
# See all values used in your deployment
helm get values my-first-app -n demo

# See all values (including defaults)
helm get values my-first-app -n demo --all

# Install with custom values file
echo 'appName: "From Values File"
environment: "staging"' > custom-values.yaml

helm upgrade my-first-app ./my-app -f custom-values.yaml -n demo
```

---

## Step 13: Add a Dependency (Optional)

Let's add Redis as a dependency:

```bash
# Add dependency to Chart.yaml
cat >> my-app/Chart.yaml << 'EOF'

dependencies:
  - name: redis
    version: "18.1.5"
    repository: https://charts.bitnami.com/bitnami
EOF

# Download the dependency
helm dependency update ./my-app

# Upgrade with Redis included
helm upgrade my-first-app ./my-app -n demo
```

Check what was added:
```bash
kubectl get all -n demo | grep redis
```

---

## Step 14: Cleanup

```bash
# Remove your release
helm uninstall my-first-app -n demo

# Remove namespace
kubectl delete namespace demo

# Verify cleanup
helm list -A
```

---

## What You Learned

✅ **Created** a Helm chart from scratch  
✅ **Customized** values.yaml configuration  
✅ **Added** custom templates (ConfigMap)  
✅ **Deployed** to Kubernetes with `helm install`  
✅ **Updated** apps with `helm upgrade`  
✅ **Managed** release history and rollbacks  
✅ **Used** template functions like `{{ .Values.appName }}`  
✅ **Added** dependencies (Redis subchart)  

## Next Steps

- Try the official [Helm documentation](https://helm.sh/docs/)
- Explore more template functions and helpers
- Learn about Helm hooks for advanced deployment workflows
- Practice with different chart types (databases, monitoring, etc.)

**Key Commands to Remember:**
```bash
helm create <name>          # Create new chart
helm lint <chart>           # Check for issues  
helm template <chart>       # Preview YAML
helm install <name> <chart> # Deploy
helm upgrade <name> <chart> # Update
helm rollback <name> <rev>  # Undo changes
helm uninstall <name>       # Remove
```