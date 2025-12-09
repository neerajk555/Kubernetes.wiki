# Kubernetes Lab - Helm Charts Made Simple

## Overview
In this beginner-friendly lab, you'll learn Helm basics by creating a simple nginx web application. We'll start with the basics and build up step by step.

## What is Helm?
Think of Helm as an **app store for Kubernetes**. Just like you install apps on your phone, Helm helps you install applications on Kubernetes.

### Simple Concepts:
- **Chart** = A package (like an app installer)
- **Release** = An installed app
- **Values** = Settings you can change

### Why Use Helm?
Instead of writing 5 different YAML files for one application, Helm lets you:
- ✅ Install with one command
- ✅ Change settings easily
- ✅ Update or rollback with one command
- ✅ Share your application with others

## What You Need
- Kubernetes cluster running (minikube is perfect for learning)
- kubectl installed
- Helm 3 installed (we'll show you how)

---

## What We'll Build

A simple nginx website that you can:
1. Install with one command
2. Customize (change replicas, ports, etc.)
3. Update or rollback easily

```
Helm Chart
    ↓
   Install
    ↓
Nginx Running (3 pods + 1 service)
```

---

## Step 1: Install Helm

### 1.1: Check Kubernetes is Running

```bash
kubectl get nodes
```

You should see your node(s) ready.

---

### 1.2: Install Helm

**Windows:**
```powershell
choco install kubernetes-helm
```

**Linux:**
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

**Mac:**
```bash
brew install helm
```

---

### 1.3: Verify Helm Works

```bash
helm version --short
```

You should see something like: `v3.13.0`

That's it! Helm is ready.

---

## Part 2: Understanding Helm Chart Structure

### Step 4: Create Your First Helm Chart

**Create a directory for your chart:**
```bash
mkdir helm-labs
cd helm-labs
```

**Create a new chart:**
```bash
helm create webapp-chart
```
---

## Step 2: Create Your First Chart

### 2.1: Create a Working Folder

```bash
mkdir my-helm-lab
cd my-helm-lab
```

---

### 2.2: Create the Chart

```bash
helm create simple-webapp
```

**What happened?**
Helm created a folder called `simple-webapp` with everything you need!

---

### 2.3: Look at What Was Created

```bash
# Windows
dir simple-webapp

# Linux/Mac
ls simple-webapp
```

You'll see:
- **Chart.yaml** - Info about your chart
- **values.yaml** - Settings you can change
- **templates/** - Where the Kubernetes files liveyaml
apiVersion: v2
name: webapp-chart
description: A Helm chart for Kubernetes
type: application
version: 0.1.0
appVersion: "1.16.0"
```

**Understanding Chart.yaml:**

- `apiVersion: v2` - Helm 3 API version
- `name: webapp-chart` - Chart name (unique identifier)
- `description` - Human-readable description
- `type: application` - Chart type (application or library)
---

## Step 3: Understand the Important Files

### 3.1: Chart.yaml - Basic Information

This file tells Helm about your chart.

**Look at it:**
```bash
# Windows
type simple-webapp\Chart.yaml

# Linux/Mac
cat simple-webapp/Chart.yaml
```

**Key parts:**
- `name:` - Your chart's name
- `version:` - Chart version (increase when you update the chart)
- `appVersion:` - The app version inside (like nginx version)

**Don't worry about changing this yet!**

---

### 3.2: values.yaml - The Settings File

This is the **MOST IMPORTANT** file. It has all the settings you can change!

**Look at it:**
```bash
# Windows
type simple-webapp\values.yaml

# Linux/Mac  
cat simple-webapp/values.yaml
```

**Key settings you'll see:**
- `replicaCount: 1` - How many pods to run
- `image: nginx` - Which container to use
- `service: type: ClusterIP` - How to expose it

**This is where you customize your app!**

---

### 3.3: Templates Folder - The Magic Happens Here

The `templates/` folder has Kubernetes YAML files with **placeholders**.

**Example:** Instead of hardcoding `replicas: 3`, templates use `replicas: {{ .Values.replicaCount }}`

This means:
- Change `replicaCount` in values.yaml
- Helm automatically updates all templates!

**Cool, right?** One change, everything updates!
- _helpers.tpl
- NOTES.txt

---

### Step 9: Customize Chart.yaml

**Edit `webapp-chart/Chart.yaml`:**

```yaml
apiVersion: v2
name: webapp-chart
description: A simple Helm chart for learning - nginx web application
type: application
version: 1.0.0
appVersion: "1.25.3"
maintainers:
  - name: Your Name
    email: your.email@example.com
keywords:
  - nginx
  - web
  - demo
```

**What we changed:**
- Updated version to `1.0.0`
- Changed appVersion to `1.25.3` (nginx version)
- Added maintainer information
- Added keywords for searchability

---

### Step 10: Customize values.yaml

**Replace `webapp-chart/values.yaml` with:**

```yaml
# Default values for webapp-chart

# Number of pod replicas
replicaCount: 3

# Container image configuration
image:
---

## Step 4: Simplify the Chart (Clean Up)

The default chart has too many files. Let's keep it simple!

### 4.1: Delete Extra Files We Don't Need

```bash
# Windows
cd simple-webapp\templates
del hpa.yaml
del ingress.yaml
del serviceaccount.yaml
rmdir /s /q tests
---

## Step 5: Customize the Settings

### 5.1: Edit values.yaml - Make It Simple

**Open `simple-webapp/values.yaml` in a text editor and replace everything with this simple version:**

```yaml
# How many nginx pods to run
replicaCount: 2

# Which container image to use
image:
  repository: nginx
  tag: "1.25"

# How to expose the service
service:
  type: NodePort
  port: 80
  nodePort: 30100
```

**That's it! Super simple:**
- 2 nginx pods
- Using nginx version 1.25
- Accessible on port 30100

**Save the file!**
image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
```
- Constructs image: `nginx:1.25.3`
- Uses Chart.AppVersion if tag not specified

```yaml
resources:
  {{- toYaml .Values.resources | nindent 10 }}
```
- Converts resources section from values.yaml to YAML
- Indents by 10 spaces for proper formatting

```yaml
env:
- name: ENVIRONMENT
  value: {{ .Values.app.environment }}
```
- Sets environment variables using our custom values

---

### Step 12: Simplify service.yaml Template

**Replace `webapp-chart/templates/service.yaml` with:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "webapp-chart.fullname" . }}-service
  labels:
    app: {{ .Values.app.name }}
    chart: {{ .Chart.Name }}-{{ .Chart.Version }}
spec:
  type: {{ .Values.service.type }}
  ports:
  - port: {{ .Values.service.port }}
    targetPort: http
    protocol: TCP
    name: http
    {{- if eq .Values.service.type "NodePort" }}
    nodePort: {{ .Values.service.nodePort }}
    {{- end }}
  selector:
    app: {{ .Values.app.name }}
```

---

## Step 6: Install Your Chart!

### 6.1: Check the Chart is Valid

Before installing, make sure there are no errors:

```bash
helm lint simple-webapp
```

**Expected:** `1 chart(s) linted, 0 chart(s) failed`

If you see errors, double-check your values.yaml file.

---

### 6.2: See What Will Be Created (Dry Run)

This shows you what Kubernetes files Helm will create, WITHOUT actually creating them:

```bash
helm install my-website simple-webapp --dry-run
```

**You'll see:**
- A Deployment with 2 replicas
- A Service with NodePort 30100

**The `{{ }}` placeholders are replaced with actual values!**

---

### 6.3: Actually Install It!

Now let's really install it:

```bash
helm install my-website simple-webapp
```

**Expected Output:**
```
NAME: my-website
LAST DEPLOYED: ...
NAMESPACE: default
STATUS: deployed
REVISION: 1
```

**What just happened?**
Helm created:
- 1 Deployment
- 2 Nginx Pods
- 1 Service

All from your chart!
      containers:
      - name: {{ .Chart.Name }}-container
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
        ports:
        - name: http
          containerPort: 80
          protocol: TCP
        resources:
          {{- toYaml .Values.resources | nindent 10 }}
        env:
        - name: ENVIRONMENT
          value: {{ .Values.app.environment }}
        - name: APP_NAME
          value: {{ .Values.app.name }}
        volumeMounts:
        - name: html-config
          mountPath: /usr/share/nginx/html
      volumes:
      - name: html-config
        configMap:
          name: {{ include "webapp-chart.fullname" . }}-config
          items:
          - key: index.html
            path: index.html
```

---

### Step 15: Customize NOTES.txt

**Replace `webapp-chart/templates/NOTES.txt` with:**

```
🎉 Congratulations! Your {{ .Chart.Name }} has been deployed!

Release Name: {{ .Release.Name }}
Namespace: {{ .Release.Namespace }}
Chart Version: {{ .Chart.Version }}
App Version: {{ .Chart.AppVersion }}

Your application is running with {{ .Values.replicaCount }} replica(s).

To access your application:

{{- if eq .Values.service.type "NodePort" }}

1. Get the Node IP:
   
   kubectl get nodes -o wide

2. Access the application:
   
   http://<NODE-IP>:{{ .Values.service.nodePort }}

   Or on localhost (if using minikube):
   
   minikube service {{ include "webapp-chart.fullname" . }}-service

{{- else if eq .Values.service.type "LoadBalancer" }}

1. Get the LoadBalancer IP:
   
   kubectl get svc {{ include "webapp-chart.fullname" . }}-service

2. Access at: http://<EXTERNAL-IP>:{{ .Values.service.port }}

{{- else }}

1. Port-forward to access locally:
   
   kubectl port-forward svc/{{ include "webapp-chart.fullname" . }}-service 8080:{{ .Values.service.port }}

2. Access at: http://localhost:8080

{{- end }}

To view your resources:
  kubectl get all -l app={{ .Values.app.name }}

To upgrade this release:
  helm upgrade {{ .Release.Name }} webapp-chart

To rollback:
  helm rollback {{ .Release.Name }}

To uninstall:
  helm uninstall {{ .Release.Name }}

Happy Helming! ⎈
```

**NOTES.txt Features:**
- Displayed after installation
- Uses template syntax
- Provides helpful post-install instructions
- Conditional content based on service type

---

## Part 4: Validating and Testing the Chart

### Step 16: Validate Chart Syntax

**Lint the chart (checks for errors):**
```bash
helm lint webapp-chart
```

**Expected Output:**
```
==> Linting webapp-chart
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

**Fix any errors before proceeding!**

---

### Step 17: Dry Run - See Generated Manifests

**Render templates without installing:**
```bash
helm template webapp-chart
```

**This shows the actual Kubernetes YAML that will be created!**

**Save to a file for inspection:**
```bash
helm template webapp-chart > generated-manifests.yaml
```

**View the generated manifests:**
```bash
# Windows
type generated-manifests.yaml

# Linux/Mac
cat generated-manifests.yaml
```

**You'll see:**
- All `{{ }}` replaced with actual values
- ConfigMap with your HTML
- Deployment with 3 replicas
- Service with NodePort 30200

---

### Step 18: Debug Template Rendering

**Debug specific values:**
```bash
helm template webapp-chart --debug
```

**Show values that will be used:**
```bash
helm show values webapp-chart
```

**Expected Output:** (your values.yaml content)

---

## Part 5: Installing the Chart

### Step 19: Install Your First Helm Release

**Install the chart:**
```bash
helm install webapp-release webapp-chart
```

**Expected Output:**
```
NAME: webapp-release
LAST DEPLOYED: Mon Dec  9 10:30:00 2025
NAMESPACE: default
STATUS: deployed
REVISION: 1
NOTES:
🎉 Congratulations! Your webapp-chart has been deployed!
...
(Your NOTES.txt content)
```

**What just happened?**
1. Helm rendered all templates with values
2. Created Kubernetes resources
3. Named this release `webapp-release`
4. Displayed NOTES.txt

---

### Step 20: Verify the Installation

**List Helm releases:**
```bash
helm list
```

**Expected Output:**
```
NAME            NAMESPACE  REVISION  UPDATED                                  STATUS    CHART              APP VERSION
webapp-release  default    1         2025-12-09 10:30:00.000000000 +0000 UTC  deployed  webapp-chart-1.0.0 1.25.3
```

**Check Kubernetes resources:**
```bash
kubectl get all -l app=webapp-demo
```

**Expected Output:**
```
NAME                                                  READY   STATUS    RESTARTS   AGE
pod/webapp-release-webapp-chart-deployment-xxxxx-1    1/1     Running   0          1m
pod/webapp-release-webapp-chart-deployment-xxxxx-2    1/1     Running   0          1m
pod/webapp-release-webapp-chart-deployment-xxxxx-3    1/1     Running   0          1m

NAME                                           TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
service/webapp-release-webapp-chart-service    NodePort   10.100.50.100   <none>        80:30200/TCP   1m

NAME                                                 READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/webapp-release-webapp-chart-deployment   3/3     3            3           1m

NAME                                                        DESIRED   CURRENT   READY   AGE
replicaset.apps/webapp-release-webapp-chart-deployment-xxx  3         3         3       1m
```

**Check ConfigMap:**
```bash
kubectl get configmap -l app=webapp-demo
```

---

### Step 21: Access Your Application

**Get Node IP:**
```bash
kubectl get nodes -o wide
```

**For Minikube:**
```bash
minikube service webapp-release-webapp-chart-service
```

**Or port-forward:**
```bash
kubectl port-forward svc/webapp-release-webapp-chart-service 8080:80
```

**Open browser:** `http://localhost:8080`

**You should see your custom HTML page with:**
- "Hello from Helm Chart!"
- Application: webapp-demo
- Environment: production
- Chart: webapp-chart v1.0.0
- App Version: 1.25.3
- Replicas: 3

🎉 **Success!** Your Helm chart is working!

---

## Part 6: Working with Helm Releases

### Step 22: Override Values During Installation

**Create a custom values file `custom-values.yaml`:**

```yaml
replicaCount: 5

app:
  name: custom-webapp
  environment: development
  customMessage: "Welcome to Custom Configuration!"

service:
  nodePort: 30300
```

**Install with custom values:**
```bash
helm install custom-release webapp-chart -f custom-values.yaml
```

**Or override individual values:**
```bash
helm install override-release webapp-chart --set replicaCount=2 --set app.environment=staging
```

**Check the deployment:**
```bash
kubectl get deployment -l app=custom-webapp
```

**Expected:** 5 replicas!

---

### Step 23: Upgrade a Release

**Modify `values.yaml` in webapp-chart:**
Change `replicaCount: 3` to `replicaCount: 4`

**Upgrade the release:**
```bash
helm upgrade webapp-release webapp-chart
```

**Expected Output:**
```
Release "webapp-release" has been upgraded. Happy Helming!
NAME: webapp-release
LAST DEPLOYED: Mon Dec  9 10:35:00 2025
NAMESPACE: default
STATUS: deployed
REVISION: 2
...
```

**Notice: REVISION: 2** - this is the second version!

**Verify the change:**
```bash
kubectl get deployment webapp-release-webapp-chart-deployment
```

**Expected:**
```
NAME                                      READY   UP-TO-DATE   AVAILABLE   AGE
webapp-release-webapp-chart-deployment    4/4     4            4           5m
```

Now you have 4 replicas!

---

### Step 24: View Release History

**Check revision history:**
```bash
helm history webapp-release
```

**Expected Output:**
```
REVISION  UPDATED                   STATUS      CHART              APP VERSION  DESCRIPTION
1         Mon Dec 9 10:30:00 2025   superseded  webapp-chart-1.0.0 1.25.3       Install complete
2         Mon Dec 9 10:35:00 2025   deployed    webapp-chart-1.0.0 1.25.3       Upgrade complete
```

---

### Step 25: Rollback a Release

**Rollback to revision 1:**
```bash
helm rollback webapp-release 1
```

**Expected Output:**
```
Rollback was a success! Happy Helming!
```

**Verify:**
```bash
kubectl get deployment webapp-release-webapp-chart-deployment
```

**Expected:**
```
READY   UP-TO-DATE   AVAILABLE
3/3     3            3
```

Back to 3 replicas!

**Check history:**
```bash
helm history webapp-release
```

**Expected Output:**
```
REVISION  UPDATED                   STATUS      CHART              APP VERSION  DESCRIPTION
1         Mon Dec 9 10:30:00 2025   superseded  webapp-chart-1.0.0 1.25.3       Install complete
2         Mon Dec 9 10:35:00 2025   superseded  webapp-chart-1.0.0 1.25.3       Upgrade complete
3         Mon Dec 9 10:37:00 2025   deployed    webapp-chart-1.0.0 1.25.3       Rollback to 1
```

**Revision 3 is a rollback to revision 1!**

---

### Step 26: Get Release Details

**Get all information about a release:**
```bash
helm get all webapp-release
```

**Get just the values:**
```bash
helm get values webapp-release
```

**Get just the manifest:**
```bash
helm get manifest webapp-release
```

**Get notes:**
```bash
helm get notes webapp-release
```

---

### Step 27: Package the Chart

**Create a chart archive (.tgz file):**
```bash
helm package webapp-chart
```

**Expected Output:**
```
Successfully packaged chart and saved it to: webapp-chart-1.0.0.tgz
```

**This creates a distributable chart file!**

**You can now share this file or upload to a chart repository.**

---

### Step 28: Install from Package

**Install using the packaged chart:**
```bash
helm install packaged-release webapp-chart-1.0.0.tgz
```

**Works the same as installing from directory!**

---

## Part 7: Working with Helm Repositories

### Step 29: Add a Public Helm Repository

**Add the Bitnami repository:**
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

**Expected Output:**
```
"bitnami" has been added to your repositories
```

**List repositories:**
```bash
helm repo list
```

**Expected Output:**
```
NAME    URL
bitnami https://charts.bitnami.com/bitnami
```

---

### Step 30: Search for Charts

**Search in repository:**
```bash
helm search repo nginx
```

**Expected Output:**
```
NAME                    CHART VERSION  APP VERSION  DESCRIPTION
bitnami/nginx           15.4.4         1.25.3       NGINX Open Source is a web server...
bitnami/nginx-ingress   9.9.3          1.9.5        Ingress controller for Kubernetes...
```

**Search all Artifact Hub:**
```bash
helm search hub wordpress
```

---

### Step 31: Update Repository Information

**Update repository indexes:**
```bash
helm repo update
```

**Expected Output:**
```
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "bitnami" chart repository
Update Complete. ⎈Happy Helming!⎈
```

---

### Step 32: Install a Chart from Repository

**Install nginx from Bitnami:**
```bash
helm install my-nginx bitnami/nginx --set service.type=NodePort
```

**List releases:**
```bash
helm list
```

**You'll see both your custom chart and the Bitnami chart!**

---

## Part 8: Advanced Helm Features

### Step 33: Using Template Functions

**Common Helm template functions:**

**Edit `webapp-chart/templates/configmap.yaml` and add:**

```yaml
  # String functions
  uppercase-name: {{ .Values.app.name | upper | quote }}
  lowercase-env: {{ .Values.app.environment | lower | quote }}
  
  # Default function
  image-tag: {{ .Values.image.tag | default "latest" | quote }}
  
  # String operations
  trimmed-message: {{ .Values.app.customMessage | trim | quote }}
  
  # Date functions
  install-date: {{ now | date "2006-01-02" | quote }}
  
  # Conditional
  is-production: {{ if eq .Values.app.environment "production" }}"yes"{{ else }}"no"{{ end }}
```

**Common functions:**
- `upper` / `lower` - Case conversion
- `default` - Provide default value
- `trim` - Remove whitespace
- `quote` - Add quotes
- `now` - Current timestamp
- `date` - Format date

---

### Step 34: Using Named Templates (_helpers.tpl)

**View `webapp-chart/templates/_helpers.tpl`:**

**Add custom helper:**

```yaml
{{/*
Create a fully qualified app name.
*/}}
{{- define "webapp-chart.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/*
Common labels
*/}}
{{- define "webapp-chart.labels" -}}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version }}
app.kubernetes.io/name: {{ include "webapp-chart.fullname" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "webapp-chart.selectorLabels" -}}
app.kubernetes.io/name: {{ include "webapp-chart.fullname" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

**Using helpers in templates:**
```yaml
labels:
  {{- include "webapp-chart.labels" . | nindent 4 }}
```

---

### Step 35: Conditional Template Blocks

**Create `webapp-chart/templates/secret.yaml`:**

```yaml
{{- if .Values.database.enabled }}
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "webapp-chart.fullname" . }}-db-secret
  labels:
    {{- include "webapp-chart.labels" . | nindent 4 }}
type: Opaque
data:
  username: {{ .Values.database.username | b64enc | quote }}
  password: {{ .Values.database.password | b64enc | quote }}
{{- end }}
```

**Add to values.yaml:**
```yaml
database:
  enabled: false
  username: admin
  password: secretpassword
```

**The secret is only created if `database.enabled: true`!**

---

### Step 36: Using range for Loops

**Add to values.yaml:**
```yaml
environments:
  - name: development
    replicas: 1
  - name: staging
    replicas: 2
  - name: production
    replicas: 3
```

**Example template with loop:**
```yaml
{{- range .Values.environments }}
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .name }}-config
data:
  environment: {{ .name }}
  replicas: {{ .replicas | quote }}
{{- end }}
```

**This creates 3 ConfigMaps, one for each environment!**

---

## Part 9: Testing and Debugging

### Step 37: Dry Run Installation

**Test without actually installing:**
```bash
helm install test-release webapp-chart --dry-run --debug
```

**This shows:**
- All rendered templates
- Values being used
- Any errors in templates
- **Nothing is created in the cluster!**

---

### Step 38: Template Debugging

**Render specific template:**
```bash
helm template webapp-chart -s templates/deployment.yaml
```

**Test with custom values:**
```bash
helm template webapp-chart -f custom-values.yaml
```

**Set values on command line:**
```bash
helm template webapp-chart --set replicaCount=10
```

---

### Step 39: Validate Chart

**Full validation:**
```bash
helm lint webapp-chart --strict
```

**Check for best practices:**
```bash
helm lint webapp-chart --with-subcharts
```

---

## Part 10: Cleanup and Best Practices

### Step 40: Uninstall Releases

**Uninstall a release:**
```bash
helm uninstall webapp-release
```

**Expected Output:**
```
release "webapp-release" uninstalled
```

**Verify resources are deleted:**
```bash
kubectl get all -l app=webapp-demo
```

**Uninstall all test releases:**
```bash
helm uninstall custom-release
helm uninstall override-release
helm uninstall packaged-release
helm uninstall my-nginx
```

**List to confirm:**
```bash
helm list
```

Should be empty!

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

## Summary

Congratulations! 🎉 You've successfully:

- ✅ Installed and configured Helm
- ✅ Created a complete Helm chart from scratch
- ✅ Understood chart structure (Chart.yaml, values.yaml, templates)
- ✅ Learned template syntax and functions
- ✅ Deployed applications using Helm
- ✅ Managed releases (install, upgrade, rollback)
- ✅ Worked with Helm repositories
- ✅ Used custom values and overrides
- ✅ Debugged and validated charts
- ✅ Packaged and distributed charts

**Key Takeaways:**
- **Helm = Package Manager for Kubernetes**
- **Charts = Reusable application packages**
- **Templates = DRY principle for Kubernetes manifests**
- **Values = Configuration separation from code**
- **Releases = Deployed instances of charts**
- **Repositories = Share and discover charts**

You now have the foundation to create, manage, and deploy production-ready applications using Helm! 🚀

**Remember:** Helm makes Kubernetes deployments repeatable, versionable, and shareable. It's an essential tool for any Kubernetes workflow!
