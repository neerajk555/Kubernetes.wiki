# Helm Charts: Comprehensive Exercise

A detailed step‑by‑step tutorial to master Helm templates, `values.yaml`, chart dependencies, hooks, and the complete release lifecycle. All commands are tailored for Ubuntu/Linux environments.

**Estimated time:Example: add a label that's always lowercased and quoted. In `hello-demo/templates/configmap.yaml` under `metadata.labels`, add another label:* 60–120 minutes | **Difficulty:** Beginner → Advanced

## What you'll build
By the end of this exerciAdd Redis as a dependency using Bitnami's chart. Edit `hello-demo/Chart.yaml` and append under the top-level `dependencies:`:e, you'll have created a complete Helm chart with:
- Custom templates using values and functions
- External dependencies (Redis subchart)
- Lifecycle hooks for automation
- Tests and validation
- Production-ready packaging

---

## Prerequisites

### Required Tools
- **Kubernetes cluster** (local or remote). Popular options:
  - **Minikube** - lightweight local cluster
  - **Kind** - Kubernetes in Docker
  - **MicroK8s** - Ubuntu's lightweight K8s
  - **Docker Desktop** - if using Docker Desktop
  - **Managed K8s** - EKS, GKE, AKS for cloud environments

### Installation on Ubuntu

Install kubectl and Helm:

```bash
# Method 1: Using snap (easiest)
sudo snap install kubectl --classic
sudo snap install helm --classic

# Method 2: Using apt (more control)
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update && sudo apt-get install helm
```

**Optional: Install a local cluster (if you don't have one)**

```bash
# Option A: Minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube start

# Option B: Kind (Kubernetes in Docker)
go install sigs.k8s.io/kind@v0.20.0  # or download binary
kind create cluster --name helm-demo

# Option C: MicroK8s (Ubuntu native)
sudo snap install microk8s --classic
sudo microk8s enable dns dashboard storage
alias kubectl="microk8s kubectl"  # or: sudo microk8s config > ~/.kube/config
```

### Verify Installation

```bash
kubectl version --client
helm version
kubectl cluster-info  # Verify cluster connectivity
```

**Add Helm repositories** (we'll use these for dependencies):

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add stable https://charts.helm.sh/stable
helm repo update
helm repo list  # Verify repos were added
```

**Verify cluster context** (ensure you're pointing to the right cluster):

```bash
kubectl config current-context
kubectl get nodes  # Should show your cluster nodes
```

---

## Step 0: Create and Inspect a New Chart

### Understanding Chart Structure

Helm charts are packages of Kubernetes manifests organized in a specific directory structure. Think of a chart as a "template" for deploying applications to Kubernetes.

```bash
mkdir helm-lab && cd helm-lab
helm create hello-demo
```

**What was created:** Let's explore the generated structure:

```bash
tree hello-demo/  # Install tree if needed: sudo apt install tree
```

The chart contains:

- **`Chart.yaml`** — Chart metadata (name, version, description, dependencies)
- **`values.yaml`** — Default configuration values that feed into templates
- **`templates/`** — Kubernetes manifest templates that use Go templating
  - **`_helpers.tpl`** — Reusable template functions and definitions
  - **`deployment.yaml`** — Pod deployment template
  - **`service.yaml`** — Service (networking) template  
  - **`serviceaccount.yaml`** — RBAC service account
  - **`ingress.yaml`** — External access routing (optional)
  - **`hpa.yaml`** — Horizontal Pod Autoscaler (optional)
  - **`NOTES.txt`** — Post-install instructions shown to users
  - **`tests/`** — Test pod definitions

### Dry-run: Render Templates Locally

Before deploying anything, let's see what Kubernetes YAML would be generated:

```bash
helm template hello-demo ./hello-demo
```

**What's happening:** Helm processes the templates in `templates/` using values from `values.yaml` and outputs valid Kubernetes manifests. This is called "rendering" or "templating."

**Key insight:** `helm template` never touches your cluster—it's purely local rendering for inspection and debugging.

Let's examine specific parts:

```bash
# View just the deployment manifest
helm template hello-demo ./hello-demo | grep -A 20 "kind: Deployment"

# See what values are being used
cat hello-demo/values.yaml
```

---

## Step 1: Values and Templates - Making Charts Configurable

### Understanding Values

The `values.yaml` file is the **configuration interface** for your chart. It defines default values that templates can reference, making charts reusable across different environments (dev, staging, prod) without modifying the templates themselves.

**Edit the values file:**

```bash
# Open in your preferred editor
nano hello-demo/values.yaml  # or vim, code, etc.
```

**Make these key changes:**

1. **Set explicit image tag** (for reproducible deployments):
2. **Add custom application configuration**:

```yaml
# Find the image section and modify:
image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: "1.25.5"  # Explicit version instead of ""

# Add these new top-level configuration values:
greeting: "Hello from Helm!"
environment: "development" 
debug: true
```

### Creating Custom Templates

Templates use **Go template syntax** with Helm-specific functions. Let's create a ConfigMap to demonstrate how values flow into templates.

**Create a new template:**

```bash
cat > hello-demo/templates/configmap.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "hello-demo.fullname" . }}-config
  labels:
    {{- include "hello-demo.labels" . | nindent 4 }}
data:
  greeting: {{ .Values.greeting | quote }}
  environment: {{ .Values.environment | quote }}
  debug: {{ .Values.debug | quote }}
  # Demonstrate built-in values
  chart-name: {{ .Chart.Name | quote }}
  chart-version: {{ .Chart.Version | quote }}
  release-name: {{ .Release.Name | quote }}
  namespace: {{ .Release.Namespace | quote }}
EOF
```

### Understanding Template Syntax

- **`{{ .Values.greeting }}`** — Access values from values.yaml
- **`{{ include "hello-demo.fullname" . }}`** — Call helper templates from `_helpers.tpl`
- **`{{ .Chart.Name }}`** — Built-in chart metadata
- **`{{ .Release.Name }}`** — Runtime release information  
- **`| quote`** — Template function (pipe) that safely quotes strings
- **`{{- ... }}`** — Trim whitespace (left side)
- **`| nindent 4`** — Add newline + 4-space indent

### Test Your Changes

**Render and inspect the new ConfigMap:**

```bash
helm template hello-demo ./hello-demo
```

Look for the ConfigMap section in the output. You should see your custom values rendered.

**Override values at runtime** (without editing files):

```bash
# Single value override
helm template hello-demo ./hello-demo --set greeting="Hi from command line"

# Multiple overrides
helm template hello-demo ./hello-demo \
  --set greeting="Production Ready" \
  --set environment="production" \
  --set debug=false

# Override nested values
helm template hello-demo ./hello-demo --set image.tag="1.26.0"
```

**Advanced: Use a values file override:**

```bash
cat > override-values.yaml << 'EOF'
greeting: "Staging Environment"
environment: "staging"
image:
  tag: "1.25.5-alpine"
EOF

helm template hello-demo ./hello-demo -f override-values.yaml
```

---

## 2) Template functions and helpers

Helm uses the Go template language. You can use functions and pipelines for safety and formatting.

Example: add a label that’s always lowercased and quoted. In `hello-demo\templates\configmap.yaml` under `metadata.labels`, add another label:

```yaml
  custom: {{ .Values.greeting | lower | quote }}
```

Another example: create or reuse a helper in `_helpers.tpl`:

```gotemplate
{{- define "hello-demo.greeting" -}}
{{- if .Values.greeting -}}
{{ .Values.greeting | quote }}
{{- else -}}
"Hello"
{{- end -}}
{{- end -}}
```

Then reference it in your ConfigMap data:

```yaml
  greeting: {{ include "hello-demo.greeting" . }}
```

Render to verify changes:

```bash
helm template hello-demo ./hello-demo
```

### Advanced Template Functions and Helpers

**Add advanced labels and functions to your ConfigMap:**

```bash
# Enhance the ConfigMap with advanced template features
cat > hello-demo/templates/configmap.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "hello-demo.fullname" . }}-config
  labels:
    {{- include "hello-demo.labels" . | nindent 4 }}
    # Advanced function examples:
    custom-greeting: {{ .Values.greeting | lower | replace " " "-" | quote }}
    env-uppercase: {{ .Values.environment | upper | quote }}
    chart-hash: {{ printf "%s-%s" .Chart.Name .Chart.Version | sha256sum | trunc 8 | quote }}
data:
  greeting: {{ .Values.greeting | quote }}
  
  # Conditional configuration
  {{- if .Values.debug }}
  debug-mode: "enabled"
  log-level: "debug"
  {{- else }}
  debug-mode: "disabled"
  log-level: "info"
  {{- end }}
  
  # Loop through custom configuration (add to values.yaml)
  {{- if .Values.appConfig }}
  {{- range $key, $value := .Values.appConfig }}
  app-{{ $key }}: {{ $value | quote }}
  {{- end }}
  {{- end }}
EOF
```

**Add configuration data for the loop:**

```bash
cat >> hello-demo/values.yaml << 'EOF'

# Custom app configuration for demonstration
appConfig:
  database_url: "postgresql://localhost:5432/myapp"
  cache_ttl: "3600"
  feature_flags: "new_ui,advanced_search"
EOF
```

**Validate your templates:**

```bash
helm lint ./hello-demo
helm template hello-demo ./hello-demo --debug
```

---

## Step 3: Release Lifecycle - Install, Upgrade, Rollback

### Understanding Helm Releases

A **release** is an instance of a chart deployed to a Kubernetes cluster. Each release has:
- **Name** (unique per namespace)
- **Revision history** (for rollbacks)
- **Status** (deployed, failed, pending, etc.)
- **Values** (configuration at time of deployment)

### Install Your First Release

**Create a namespace and install:**

```bash
kubectl create namespace demo
helm install web1 ./hello-demo --namespace demo
```

**What happened behind the scenes:**
1. Helm rendered all templates using values.yaml
2. Created Kubernetes resources in the `demo` namespace
3. Stored release metadata as Kubernetes secrets
4. Set release status to `deployed` (if successful)

**Check release status and get post-install notes:**

```bash
helm status web1 -n demo
```

The output shows:
- Release info (name, namespace, status, revision)
- Resources created
- Custom NOTES.txt content

**List all releases and their history:**

```bash
helm list -n demo
helm history web1 -n demo
```

Typical Helm release phases and states you’ll encounter:

- install → resources created, status transitions to `deployed` if successful
- upgrade → modifies resources, bumps revision
- rollback → reverts to a previous revision
- uninstall → deletes release resources and marks it as uninstalled
- transient states: `pending-install`, `pending-upgrade`, `superseded`, `failed`

**Check what was created:**

```bash
kubectl get all -n demo
kubectl get configmap -n demo
```

**Port-forward to test the service:**

```bash
# Find the service name
kubectl get svc -n demo

# Forward port 8080 to the nginx service
kubectl port-forward svc/web1-hello-demo 8080:80 -n demo
```

**Test in another terminal:**

```bash
curl http://localhost:8080/
# Or browse to http://localhost:8080/
```

Press `Ctrl+C` to stop port-forwarding.

---

## Step 4: Upgrade and Rollback Strategy

### Understanding Upgrades

Helm upgrades allow you to modify deployed applications by changing values, updating templates, or upgrading to new chart versions. Each upgrade creates a new **revision** that can be rolled back.

**Make a change to trigger an upgrade:**

```bash
# Edit values.yaml to increase replicas
sed -i 's/replicaCount: 1/replicaCount: 2/' hello-demo/values.yaml

# Or edit manually with nano/vim:
# nano hello-demo/values.yaml
```

**Perform the upgrade:**

```bash
helm upgrade web1 ./hello-demo -n demo
```

**What happened:**
1. Helm computed the difference between current and desired state
2. Applied only the necessary changes to Kubernetes resources  
3. Created revision 2 of the release
4. Marked revision 1 as `superseded`

**Check the upgrade:**

```bash
helm history web1 -n demo
kubectl get pods -n demo  # Should see 2 pods now
```

### Rollback Strategy

If an upgrade causes issues, you can rollback to any previous revision:

**Simulate a problematic upgrade:**

```bash
# Make a bad change
helm upgrade web1 ./hello-demo -n demo --set image.tag=nonexistent-tag
```

**Check the failure:**

```bash
helm status web1 -n demo
kubectl get pods -n demo  # Should see ImagePullBackOff
```

**Rollback to previous working revision:**

```bash
# Rollback to revision 2 (before the bad change)
helm rollback web1 2 -n demo

# Verify the rollback
helm status web1 -n demo
kubectl get pods -n demo  # Should be working again
```

**Advanced rollback options:**

```bash
# Rollback and see what changed
helm rollback web1 2 -n demo --dry-run

# Rollback with custom timeout
helm rollback web1 2 -n demo --timeout=300s
```

---

## 5) Chart dependencies (subcharts)

Add Redis as a dependency using Bitnami’s chart. Edit `hello-demo\Chart.yaml` and append under the top-level `dependencies:`:

```yaml
dependencies:
  - name: redis
    version: "^19.0.0"
    repository: https://charts.bitnami.com/bitnami
```

Then fetch/update dependencies (this populates `hello-demo/charts/`):

```bash
helm dependency update ./hello-demo
```

By default, the subchart will be enabled. You can control it from `values.yaml` (parent chart) with the subchart key. For example, create or edit this section to toggle features:

```yaml
redis:
  architecture: standalone
  auth:
    enabled: false
```

Render and install with the dependency included:

```bash
helm template web1 ./hello-demo
helm upgrade --install web1 ./hello-demo -n demo
```

To disable the Redis subchart entirely from the command line:

```bash
helm upgrade --install web1 ./hello-demo -n demo --set redis.enabled=false
```

Notes:
- Subcharts expose their values under their own key (here `redis:`). Parent `values.yaml` can override them.
- Use `helm show values bitnami/redis` to discover configurable values (requires `helm repo add bitnami ...` as shown in prerequisites).

---

## 6) Hooks (pre-install, post-install, etc.)

Add a simple hook that runs a Kubernetes Job before install. Create `hello-demo/templates/hook-preinstall-job.yaml`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "hello-demo.fullname" . }}-preinstall
  labels:
    {{- include "hello-demo.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": pre-install
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    metadata:
      labels:
        {{- include "hello-demo.selectorLabels" . | nindent 8 }}
    spec:
      restartPolicy: Never
      containers:
        - name: say-hello
          image: busybox:1.36
          command: ["/bin/sh", "-c", "echo Pre-install hook ran! && sleep 1"]
```

Reinstall to trigger the hook (uninstall first to exercise pre-install):

```bash
helm uninstall web1 -n demo
helm install web1 ./hello-demo -n demo
```

Confirm the Job ran:

```bash
kubectl get jobs -n demo
kubectl logs job/web1-hello-demo-preinstall -n demo
```

Hook types you can use: `pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`, `pre-delete`, `post-delete`, `test`, etc.

Hook delete policies: `before-hook-creation`, `hook-succeeded`, `hook-failed`.

---

## 7) Testing and notes output

- NOTES: The `templates/NOTES.txt` file prints helpful info after install/upgrade. Customize it to show URLs, credentials, or next steps.
- Tests: Charts can define test pods annotated with `helm.sh/hook: test`. You can then run:

```bash
helm test web1 -n demo
```

---

## Step 8: Cleanup

```bash
helm uninstall web1 -n demo
kubectl delete namespace demo

# Clean up any remaining resources
kubectl get pv | grep demo  # Check for persistent volumes
```

---

## Step 9: Advanced Helm Concepts

### Chart Packaging and Distribution

**Package your chart for sharing:**

```bash
# Lint before packaging
helm lint ./hello-demo

# Create a versioned package
helm package ./hello-demo

# This creates hello-demo-0.1.0.tgz
ls -la *.tgz
```

**Install from package:**

```bash
helm install web2 ./hello-demo-0.1.0.tgz -n demo
```

### Helm Diff (Plugin)

Install the diff plugin to preview changes before upgrading:

```bash
helm plugin install https://github.com/databus23/helm-diff

# Preview what would change
helm diff upgrade web1 ./hello-demo -n demo --set greeting="Updated greeting"

# Then apply if satisfied
helm upgrade web1 ./hello-demo -n demo --set greeting="Updated greeting"
```

### Schema Validation

**Create a values schema** (`hello-demo/values.schema.json`):

```bash
cat > hello-demo/values.schema.json << 'EOF'
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "greeting": {
      "type": "string",
      "minLength": 1
    },
    "environment": {
      "type": "string",
      "enum": ["development", "staging", "production"]
    },
    "debug": {
      "type": "boolean"
    },
    "replicaCount": {
      "type": "integer",
      "minimum": 1,
      "maximum": 10
    }
  },
  "required": ["greeting", "environment"]
}
EOF
```

**Test schema validation:**

```bash
# This should pass
helm install --dry-run --debug web-test ./hello-demo -n demo

# This should fail validation
helm install --dry-run --debug web-test ./hello-demo -n demo --set environment=invalid
```

### Working with Files

**Template files from the chart directory:**

```bash
# Create a config file to template
mkdir -p hello-demo/config
cat > hello-demo/config/app.properties << 'EOF'
database.url={{ .Values.appConfig.database_url }}
cache.ttl={{ .Values.appConfig.cache_ttl }}
debug={{ .Values.debug }}
EOF

# Create a template that uses Files functions
cat > hello-demo/templates/app-config.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "hello-demo.fullname" . }}-app-config
data:
  app.properties: |
{{ .Files.Get "config/app.properties" | indent 4 }}
  
  # Include all files from config/ directory
  {{- range $path, $content := .Files.Glob "config/*" }}
  {{ base $path }}: |
{{ $content | indent 4 }}
  {{- end }}
EOF
```

---

## Step 10: Production Best Practices

### Security and RBAC

**Add a proper ServiceAccount with RBAC:**

```bash
cat > hello-demo/templates/rbac.yaml << 'EOF'
{{- if .Values.rbac.create }}
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: {{ include "hello-demo.fullname" . }}
  namespace: {{ .Release.Namespace }}
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: {{ include "hello-demo.fullname" . }}
  namespace: {{ .Release.Namespace }}
subjects:
- kind: ServiceAccount
  name: {{ include "hello-demo.serviceAccountName" . }}
  namespace: {{ .Release.Namespace }}
roleRef:
  kind: Role
  name: {{ include "hello-demo.fullname" . }}
  apiGroup: rbac.authorization.k8s.io
{{- end }}
EOF
```

**Add RBAC values:**

```bash
cat >> hello-demo/values.yaml << 'EOF'

rbac:
  create: true
EOF
```

### Multi-Environment Values

**Create environment-specific values files:**

```bash
# Production values
cat > values-production.yaml << 'EOF'
greeting: "Welcome to Production"
environment: "production"
debug: false
replicaCount: 3

image:
  tag: "1.25.5"

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 128Mi
EOF

# Staging values  
cat > values-staging.yaml << 'EOF'
greeting: "Staging Environment"
environment: "staging" 
debug: true
replicaCount: 2

image:
  tag: "1.25.5-rc"
EOF
```

**Deploy to different environments:**

```bash
# Deploy to staging
helm upgrade --install web-staging ./hello-demo -f values-staging.yaml -n staging --create-namespace

# Deploy to production
helm upgrade --install web-prod ./hello-demo -f values-production.yaml -n production --create-namespace
```

### Chart Testing with Helm Test

**Create a comprehensive test:**

```bash
cat > hello-demo/templates/tests/test-connection.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "hello-demo.fullname" . }}-test"
  labels:
    {{- include "hello-demo.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
    "helm.sh/hook-weight": "1"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  restartPolicy: Never
  containers:
    - name: wget
      image: busybox:1.36
      command: ['wget']
      args: ['{{ include "hello-demo.fullname" . }}:{{ .Values.service.port }}']
    - name: config-test
      image: busybox:1.36  
      command: ['/bin/sh']
      args:
        - -c
        - |
          echo "Testing configuration..."
          if [ "{{ .Values.environment }}" = "production" ]; then
            echo "Production environment detected ✓"
          else
            echo "Non-production environment: {{ .Values.environment }} ✓"
          fi
EOF
```

**Run tests:**

```bash
helm test web1 -n demo
helm test web1 -n demo --logs  # See detailed output
```

---

## Comprehensive Troubleshooting Guide (Ubuntu)

### Common Issues and Solutions

**Template rendering errors:**

```bash
# Debug template rendering
helm template hello-demo ./hello-demo --debug

# Check specific template
helm template hello-demo ./hello-demo --show-only templates/configmap.yaml

# Validate YAML syntax
helm lint ./hello-demo --strict
```

**Release management issues:**

```bash
# Check release status
helm status web1 -n demo

# See detailed release history
helm history web1 -n demo

# Get release values (what was actually installed)
helm get values web1 -n demo

# Get all release information
helm get all web1 -n demo
```

**Kubernetes resource debugging:**

```bash
# Check pod status and logs
kubectl get pods -n demo
kubectl describe pod <pod-name> -n demo
kubectl logs <pod-name> -n demo

# Check events for issues
kubectl get events -n demo --sort-by='.lastTimestamp'

# Debug service networking
kubectl get svc -n demo
kubectl describe svc web1-hello-demo -n demo

# Test DNS resolution
kubectl run test-pod --rm -it --image=busybox:1.36 -- nslookup web1-hello-demo.demo.svc.cluster.local
```

**Helm-specific debugging:**

```bash
# Check Helm's stored release data
kubectl get secrets -n demo -l owner=helm

# Manually inspect release secret
kubectl get secret sh.helm.release.v1.web1.v1 -n demo -o yaml

# Force delete stuck release
helm delete web1 -n demo --no-hooks
```

**Values and configuration issues:**

```bash
# Show computed values (merged from multiple sources)
helm get values web1 -n demo --all

# Test values file validity
helm template test ./hello-demo -f values-production.yaml --dry-run

# Override problematic values
helm upgrade web1 ./hello-demo -n demo --reset-values --set greeting="Fixed"
```

### Performance and Resource Monitoring

```bash
# Monitor resource usage
kubectl top pods -n demo
kubectl top nodes

# Check resource limits and requests
kubectl describe pod <pod-name> -n demo | grep -A 5 -B 5 "Limits\|Requests"

# Monitor events in real-time
kubectl get events -n demo --watch
```

---

## What You've Mastered

### Core Concepts
✅ **Chart structure** and organization  
✅ **Values.yaml** configuration management  
✅ **Template syntax** with Go templates and Sprig functions  
✅ **Helper templates** for reusability  
✅ **Conditional logic** and loops in templates  

### Advanced Features  
✅ **Chart dependencies** and subcharts  
✅ **Lifecycle hooks** for automation  
✅ **Release management** (install, upgrade, rollback)  
✅ **Chart packaging** and distribution  
✅ **Schema validation** for values  
✅ **Multi-environment** deployments  

### Production Ready Skills
✅ **Security** with RBAC and ServiceAccounts  
✅ **Testing** with helm test  
✅ **Troubleshooting** and debugging techniques  
✅ **Best practices** for maintainable charts  


