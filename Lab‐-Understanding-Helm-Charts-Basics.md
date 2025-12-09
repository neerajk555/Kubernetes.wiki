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

## Step 8: Customize and Update

### 8.1: Change Settings

Let's change from 2 replicas to 4 replicas.

**Edit `simple-webapp/values.yaml`:**
```yaml
replicaCount: 4  # Changed from 2 to 4
```

---

### 8.2: Upgrade the Release

```bash
helm upgrade my-website simple-webapp
```

**What happened?**
Helm updated your deployment with the new settings!

---

### 8.3: Verify the Upgrade

```bash
kubectl get pods
```

**You should now see 4 pods instead of 2!**

**Check history:**
```bash
helm history my-website
```

You'll see:
- Revision 1: Install
- Revision 2: Upgrade

---

## Step 9: Rollback (Undo Changes)

### 9.1: Rollback to Previous Version

Made a mistake? Easy! Just rollback:

```bash
helm rollback my-website 1
```

This goes back to revision 1 (when you had 2 replicas).

---

### 9.2: Verify Rollback

```bash
kubectl get pods
```

**Back to 2 pods!**

**This is super powerful** - you can undo changes with one command!

---

## Step 10: Use Public Helm Charts

You don't always need to create charts. You can use existing ones!

### 10.1: Add a Chart Repository

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

This adds the Bitnami repository (like an app store).

---

### 10.2: Search for Charts

```bash
helm search repo nginx
```

You'll see ready-made nginx charts!

---

### 10.3: Install a Public Chart

```bash
helm install my-nginx bitnami/nginx
```

**That's it!** nginx is installed with one command!

---

## Step 11: Clean Up

### 11.1: Uninstall Your Releases

```bash
helm uninstall my-website
```

This removes everything Helm created for that release.

**Verify it's gone:**
```bash
kubectl get all
```

---

### 11.2: Uninstall Other Releases

```bash
helm uninstall my-nginx
```

---

## Essential Helm Commands (Quick Reference)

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