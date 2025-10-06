**Ubuntu + Minikube** | **Time: 20 minutes** | **Level: Beginner to Intermediate**

Learn how Helm hooks work and understand the complete release lifecycle through hands-on examples.

---

## What You'll Learn

✅ **Release Lifecycle**: install → upgrade → rollback → uninstall  
✅ **Hook Types**: pre-install, post-install, pre-upgrade, post-upgrade, pre-delete, post-delete  
✅ **Hook Policies**: when hooks run and when they get deleted  
✅ **Practical Examples**: Database setup, cleanup jobs, health checks  

---

## Prerequisites

- Ubuntu with minikube running
- Helm installed (from previous tutorial)
- Basic Helm knowledge (chart creation)

```bash
# Quick setup verification
minikube status
helm version
kubectl get nodes
```

---

## Part 1: Understanding Release Lifecycle

### What is a Release Lifecycle?

A **Helm release** goes through these phases:
1. **Install** - First deployment of a chart
2. **Upgrade** - Modify existing deployment 
3. **Rollback** - Revert to previous version
4. **Uninstall** - Remove the deployment

Each phase can trigger **hooks** - special jobs that run at specific times.

### Create the Demo Chart

```bash
mkdir helm-hooks-demo && cd helm-hooks-demo
helm create lifecycle-app

# Create a namespace for our experiments
kubectl create namespace hooks-demo
```

---

## Part 2: Pre-Install and Post-Install Hooks

### Understanding Pre/Post Install Hooks

- **Pre-install**: Runs BEFORE the main resources are created
- **Post-install**: Runs AFTER the main resources are deployed

**Common use cases:**
- Pre-install: Database schema creation, secret setup
- Post-install: Data seeding, health checks, notifications

### Create a Pre-Install Hook

```bash
cat > lifecycle-app/templates/pre-install-job.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-pre-install
  labels:
    {{- include "lifecycle-app.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": pre-install
    "helm.sh/hook-weight": "1"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: pre-install-setup
        image: busybox:1.35
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "🚀 PRE-INSTALL: Starting setup tasks..."
            echo "📦 Installing dependencies..."
            sleep 2
            echo "🗄️  Setting up database schema..."
            sleep 2  
            echo "🔐 Creating secrets..."
            sleep 1
            echo "✅ Pre-install setup completed!"
            echo "📝 App {{ .Release.Name }} is ready for installation"
EOF
```

### Create a Post-Install Hook

```bash
cat > lifecycle-app/templates/post-install-job.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-post-install
  labels:
    {{- include "lifecycle-app.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": post-install
    "helm.sh/hook-weight": "2"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: post-install-setup
        image: busybox:1.35
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "🎉 POST-INSTALL: App deployment completed!"
            echo "🌱 Seeding initial data..."
            sleep 3
            echo "🔍 Running health checks..."
            sleep 2
            echo "📧 Sending deployment notification..."
            sleep 1
            echo "✅ App {{ .Release.Name }} is live and healthy!"
            echo "🌐 Ready to serve traffic"
EOF
```

### Test the Install Hooks

```bash
# Install and watch the hooks execute
helm install my-app ./lifecycle-app -n hooks-demo

# Check hook execution order
kubectl get jobs -n hooks-demo --sort-by='.metadata.creationTimestamp'

# View hook logs
kubectl logs job/my-app-lifecycle-app-pre-install -n hooks-demo
kubectl logs job/my-app-lifecycle-app-post-install -n hooks-demo

# Check main app status
helm status my-app -n hooks-demo
```

**What happened:**
1. Pre-install hook ran first (setup tasks)
2. Main app resources were created (deployment, service)
3. Post-install hook ran last (health checks, notifications)

---

## Part 3: Upgrade and Rollback Hooks

### Create Pre-Upgrade and Post-Upgrade Hooks

```bash
cat > lifecycle-app/templates/pre-upgrade-job.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-pre-upgrade-{{ .Release.Revision }}
  labels:
    {{- include "lifecycle-app.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": pre-upgrade
    "helm.sh/hook-weight": "1"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: pre-upgrade-tasks
        image: busybox:1.35
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "⬆️  PRE-UPGRADE: Preparing for upgrade to revision {{ .Release.Revision }}"
            echo "💾 Creating backup of current state..."
            sleep 3
            echo "🔒 Stopping write operations..."
            sleep 2
            echo "🧪 Running pre-upgrade tests..."
            sleep 2
            echo "✅ Ready for upgrade!"
EOF

cat > lifecycle-app/templates/post-upgrade-job.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-post-upgrade-{{ .Release.Revision }}
  labels:
    {{- include "lifecycle-app.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": post-upgrade
    "helm.sh/hook-weight": "2"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: post-upgrade-tasks
        image: busybox:1.35
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "🎯 POST-UPGRADE: Upgrade to revision {{ .Release.Revision }} completed!"
            echo "🧪 Running post-upgrade health checks..."
            sleep 3
            echo "🗃️  Migrating data if needed..."
            sleep 2
            echo "🔓 Re-enabling write operations..."
            sleep 1
            echo "✅ Upgrade successful! App is healthy."
EOF
```

### Trigger an Upgrade

```bash
# Make a change to trigger an upgrade
helm upgrade my-app ./lifecycle-app \
  --set replicaCount=2 \
  --set image.tag="1.25" \
  -n hooks-demo

# Watch the upgrade hooks
kubectl get jobs -n hooks-demo --watch

# Check logs
kubectl logs job/my-app-lifecycle-app-pre-upgrade-2 -n hooks-demo
kubectl logs job/my-app-lifecycle-app-post-upgrade-2 -n hooks-demo

# Check release history
helm history my-app -n hooks-demo
```

### Test Rollback

```bash
# Simulate a bad upgrade
helm upgrade my-app ./lifecycle-app \
  --set image.tag="nonexistent-tag" \
  -n hooks-demo

# Check the failed deployment
kubectl get pods -n hooks-demo

# Rollback to previous working version
helm rollback my-app 2 -n hooks-demo

# Verify rollback worked
helm status my-app -n hooks-demo
kubectl get pods -n hooks-demo
```

---

## Part 4: Delete Hooks and Cleanup

### Create Pre-Delete and Post-Delete Hooks

```bash
cat > lifecycle-app/templates/pre-delete-job.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-pre-delete
  labels:
    {{- include "lifecycle-app.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": pre-delete
    "helm.sh/hook-weight": "1"
    "helm.sh/hook-delete-policy": hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: pre-delete-cleanup
        image: busybox:1.35
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "🗑️  PRE-DELETE: Preparing to remove {{ .Release.Name }}"
            echo "💾 Creating final backup..."
            sleep 3
            echo "🔌 Draining active connections..."
            sleep 2
            echo "📊 Exporting metrics and logs..."
            sleep 2
            echo "✅ Ready for deletion"
EOF

cat > lifecycle-app/templates/post-delete-job.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-post-delete
  labels:
    {{- include "lifecycle-app.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": post-delete
    "helm.sh/hook-weight": "2"
    "helm.sh/hook-delete-policy": hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: post-delete-cleanup
        image: busybox:1.35
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "🧹 POST-DELETE: Cleaning up after {{ .Release.Name }}"
            echo "🗄️  Cleaning up external resources..."
            sleep 2
            echo "📧 Sending deletion notification..."
            sleep 1
            echo "🏁 Cleanup completed!"
            echo "👋 Goodbye {{ .Release.Name }}!"
EOF
```

### Test Delete Hooks

First, upgrade to include the delete hooks:

```bash
# Add the delete hooks to the deployment
helm upgrade my-app ./lifecycle-app -n hooks-demo

# Now delete the release to see delete hooks in action
helm uninstall my-app -n hooks-demo

# Watch the deletion process
kubectl get jobs -n hooks-demo --watch

# Check delete hook logs (before they're cleaned up)
kubectl logs job/my-app-lifecycle-app-pre-delete -n hooks-demo
kubectl logs job/my-app-lifecycle-app-post-delete -n hooks-demo
```

---

## Part 5: Hook Weights and Policies

### Understanding Hook Weights

**Hook weights** control execution order within the same hook phase:

```yaml
annotations:
  "helm.sh/hook": pre-install
  "helm.sh/hook-weight": "1"    # Runs first (lower number = earlier)
```

```yaml
annotations:
  "helm.sh/hook": pre-install  
  "helm.sh/hook-weight": "5"    # Runs after weight "1"
```

### Understanding Hook Delete Policies

**Delete policies** control when hook Jobs are cleaned up:

- `before-hook-creation` - Delete before new hook runs
- `hook-succeeded` - Delete after successful completion
- `hook-failed` - Delete if hook fails

```yaml
annotations:
  "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
```

### Create a Multi-Weight Example

```bash
cat > lifecycle-app/templates/multi-hook-example.yaml << 'EOF'
# First hook - Database preparation
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-db-prep
  annotations:
    "helm.sh/hook": pre-install
    "helm.sh/hook-weight": "1"
    "helm.sh/hook-delete-policy": hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: db-setup
        image: busybox:1.35
        command: ["sh", "-c", "echo '1️⃣ Database preparation (weight 1)'; sleep 2"]
---
# Second hook - Secret creation  
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-secrets
  annotations:
    "helm.sh/hook": pre-install
    "helm.sh/hook-weight": "2"
    "helm.sh/hook-delete-policy": hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: secret-setup
        image: busybox:1.35
        command: ["sh", "-c", "echo '2️⃣ Secret creation (weight 2)'; sleep 2"]
---
# Third hook - Final validation
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-validation
  annotations:
    "helm.sh/hook": pre-install
    "helm.sh/hook-weight": "3"
    "helm.sh/hook-delete-policy": hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: validation
        image: busybox:1.35
        command: ["sh", "-c", "echo '3️⃣ Final validation (weight 3)'; sleep 2"]
EOF
```

### Test Hook Ordering

```bash
# Install to see hook execution order
helm install weighted-app ./lifecycle-app -n hooks-demo

# Watch jobs execute in order
kubectl get jobs -n hooks-demo --sort-by='.metadata.creationTimestamp'

# Check logs to confirm order
kubectl logs job/weighted-app-lifecycle-app-db-prep -n hooks-demo
kubectl logs job/weighted-app-lifecycle-app-secrets -n hooks-demo  
kubectl logs job/weighted-app-lifecycle-app-validation -n hooks-demo
```

---

## Part 5.5: Test Hooks (helm test)

### Understanding Test Hooks

**Test hooks** are special hooks that run when you execute `helm test`. They validate your deployment without being part of the install/upgrade lifecycle.

### Create a Test Hook

```bash
cat > lifecycle-app/templates/tests/app-test.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-test
  labels:
    {{- include "lifecycle-app.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
    "helm.sh/hook-weight": "1"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  restartPolicy: Never
  containers:
  - name: app-test
    image: busybox:1.35
    command: ["/bin/sh", "-c"]
    args:
      - |
        echo "🧪 HELM TEST: Running application tests..."
        echo "📡 Testing service connectivity..."
        
        # Test internal service (replace with actual service name)
        SERVICE_NAME="{{ include "lifecycle-app.fullname" . }}"
        
        # Simple connectivity test
        if nslookup $SERVICE_NAME; then
          echo "✅ Service DNS resolution successful"
        else
          echo "❌ Service DNS resolution failed"
          exit 1
        fi
        
        # Test HTTP endpoint if applicable
        echo "🌐 Testing HTTP endpoint..."
        if wget --timeout=10 --tries=3 -O- $SERVICE_NAME:{{ .Values.service.port }}/ > /dev/null; then
          echo "✅ HTTP endpoint is responsive"
        else
          echo "⚠️  HTTP endpoint test skipped (service may not be HTTP)"
        fi
        
        echo "🎉 All tests passed!"
EOF
```

### Run Helm Tests

```bash
# First, install the app with test hooks
helm install test-app ./lifecycle-app -n hooks-demo

# Run the tests
helm test test-app -n hooks-demo

# Run tests with logs visible
helm test test-app -n hooks-demo --logs

# Clean up test resources
kubectl delete pod test-app-lifecycle-app-test -n hooks-demo
```

---

## Part 6: Real-World Hook Examples

### Database Migration Hook

```bash
cat > lifecycle-app/templates/db-migration-hook.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-db-migration-{{ .Release.Revision }}
  annotations:
    "helm.sh/hook": pre-upgrade
    "helm.sh/hook-weight": "1"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: migrate
        image: migrate/migrate:v4.15.2
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "🗄️  Running database migrations for revision {{ .Release.Revision }}"
            echo "📊 Current schema version: checking..."
            sleep 2
            echo "⬆️  Applying migrations..."
            # In real life: migrate -path /migrations -database $DATABASE_URL up
            sleep 3
            echo "✅ Migrations completed successfully"
EOF
```

### Health Check Hook

```bash
cat > lifecycle-app/templates/health-check-hook.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-health-check
  annotations:
    "helm.sh/hook": post-install,post-upgrade
    "helm.sh/hook-weight": "5"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: health-checker
        image: curlimages/curl:7.85.0
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "🏥 Running health checks..."
            SERVICE_URL="{{ include "lifecycle-app.fullname" . }}:{{ .Values.service.port }}"
            echo "📍 Checking service: $SERVICE_URL"
            
            # Wait for service to be ready
            for i in $(seq 1 30); do
              if wget --quiet --tries=1 --timeout=2 --spider $SERVICE_URL; then
                echo "✅ Service is healthy!"
                exit 0
              fi
              echo "⏳ Waiting for service... ($i/30)"
              sleep 2
            done
            
            echo "❌ Health check failed - service not responding"
            exit 1
EOF
```

---

## Part 6.5: Hook Failure Scenarios and Recovery

### Simulating Hook Failures

Let's create a hook that can fail to understand failure handling:

```bash
cat > lifecycle-app/templates/failing-hook.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-failing-hook
  annotations:
    "helm.sh/hook": pre-install
    "helm.sh/hook-weight": "10"
    "helm.sh/hook-delete-policy": hook-failed
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: failure-demo
        image: busybox:1.35
        env:
        - name: SHOULD_FAIL
          value: "{{ .Values.simulateFailure | default false }}"
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "🎲 Failure simulation hook..."
            if [ "$SHOULD_FAIL" = "true" ]; then
              echo "❌ Simulated failure occurred!"
              exit 1
            else
              echo "✅ Hook completed successfully"
              exit 0
            fi
EOF
```

### Test Failure Scenarios

```bash
# Test successful installation
helm install failure-test ./lifecycle-app -n hooks-demo --set simulateFailure=false

# Test failed installation (this will fail)
helm install failure-test-2 ./lifecycle-app -n hooks-demo --set simulateFailure=true

# Check failed hook
kubectl get jobs -n hooks-demo
kubectl logs job/failure-test-2-lifecycle-app-failing-hook -n hooks-demo

# Clean up failed release
helm uninstall failure-test-2 -n hooks-demo --no-hooks
```

### Hook Timeout and Resource Limits

```bash
cat > lifecycle-app/templates/resource-aware-hook.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "lifecycle-app.fullname" . }}-resource-hook
  annotations:
    "helm.sh/hook": post-install
    "helm.sh/hook-weight": "10"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  # Job-level timeout (5 minutes)
  activeDeadlineSeconds: 300
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: resource-aware
        image: busybox:1.35
        # Container resource limits
        resources:
          limits:
            cpu: 100m
            memory: 128Mi
          requests:
            cpu: 50m
            memory: 64Mi
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "⏰ Resource-aware hook with timeout..."
            echo "💾 Memory limit: 128Mi"
            echo "🖥️  CPU limit: 100m"
            
            # Simulate some work
            for i in $(seq 1 10); do
              echo "📊 Processing batch $i/10..."
              sleep 1
            done
            
            echo "✅ Completed within resource limits!"
EOF
```

---

## Part 7: Testing and Troubleshooting Hooks

### Common Hook Issues

**1. Hook fails and blocks installation:**
```bash
# Check hook status
kubectl get jobs -n hooks-demo
kubectl describe job <hook-job-name> -n hooks-demo

# View hook logs for errors
kubectl logs job/<hook-job-name> -n hooks-demo

# Delete failed hook manually if needed
kubectl delete job <hook-job-name> -n hooks-demo
```

**2. Hook takes too long:**
```bash
# Set hook timeout (default is 5 minutes)
helm install my-app ./lifecycle-app --timeout=10m -n hooks-demo
```

**3. Hook cleanup issues:**
```bash
# List remaining hook jobs
kubectl get jobs -n hooks-demo -l 'app.kubernetes.io/managed-by=Helm'

# Manual cleanup
kubectl delete jobs -n hooks-demo -l 'app.kubernetes.io/managed-by=Helm'
```

### Hook Testing Strategy

```bash
# Test hooks without full installation
helm template test ./lifecycle-app --show-only templates/pre-install-job.yaml

# Test with dry-run
helm install test-hooks ./lifecycle-app --dry-run -n hooks-demo

# Install and monitor closely
helm install test-app ./lifecycle-app -n hooks-demo --wait --timeout=300s
```

---

## Part 8: Cleanup

```bash
# Remove all releases
helm uninstall weighted-app -n hooks-demo 2>/dev/null || true

# Clean up any remaining hook jobs
kubectl delete jobs --all -n hooks-demo

# Remove namespace
kubectl delete namespace hooks-demo

# Verify cleanup
helm list -A
kubectl get namespaces | grep hooks
```

---

## Summary: What You Learned

### 🔄 **Release Lifecycle Phases**
✅ **Install** - Initial deployment with pre/post-install hooks  
✅ **Upgrade** - Updates with pre/post-upgrade hooks  
✅ **Rollback** - Automatic revert to previous revision  
✅ **Uninstall** - Cleanup with pre/post-delete hooks  

### 🪝 **Hook Types & Use Cases**
✅ **pre-install** - Database setup, secret creation  
✅ **post-install** - Health checks, data seeding  
✅ **pre-upgrade** - Backups, migration prep  
✅ **post-upgrade** - Migration execution, validation  
✅ **pre-delete** - Final backups, connection draining  
✅ **post-delete** - External resource cleanup  

### ⚙️ **Hook Configuration**
✅ **Weights** - Control execution order within hook phase  
✅ **Delete Policies** - Manage hook job cleanup  
✅ **Error Handling** - Debug and troubleshoot hook failures  

### 💡 **Best Practices**
✅ Always use appropriate hook weights for ordering  
✅ Set reasonable timeouts for long-running hooks  
✅ Use proper delete policies to avoid job accumulation  
✅ Test hooks independently before full deployment  
✅ Include error handling and retries in hook logic  

## Advanced Hook Concepts

### Multiple Hook Types in One Resource

```yaml
annotations:
  # Hook runs on both install and upgrade
  "helm.sh/hook": "post-install,post-upgrade"
  "helm.sh/hook-weight": "5"
  "helm.sh/hook-delete-policy": "before-hook-creation"
```

### Hook Resource Types

Hooks aren't limited to Jobs - you can use:
- **Jobs** - Most common, for one-time tasks
- **Pods** - Direct pod execution 
- **ConfigMaps** - Configuration setup
- **Secrets** - Credential management

### Hook Execution Flow

```
1. pre-install hooks (by weight: 1, 2, 3...)
2. Install main resources (Deployment, Service, etc.)
3. post-install hooks (by weight: 1, 2, 3...)

During upgrades:
1. pre-upgrade hooks
2. Update main resources  
3. post-upgrade hooks

During uninstall:
1. pre-delete hooks
2. Delete main resources
3. post-delete hooks
```

---

## Quick Reference

### Hook Annotation Reference

```yaml
# Hook types (can combine multiple)
"helm.sh/hook": "pre-install"
"helm.sh/hook": "post-install"  
"helm.sh/hook": "pre-upgrade"
"helm.sh/hook": "post-upgrade"
"helm.sh/hook": "pre-delete"
"helm.sh/hook": "post-delete"
"helm.sh/hook": "test"

# Multiple hooks
"helm.sh/hook": "post-install,post-upgrade"

# Execution order (lower numbers first)
"helm.sh/hook-weight": "1"

# Cleanup policies
"helm.sh/hook-delete-policy": "before-hook-creation"
"helm.sh/hook-delete-policy": "hook-succeeded"  
"helm.sh/hook-delete-policy": "hook-failed"
"helm.sh/hook-delete-policy": "before-hook-creation,hook-succeeded"
```

### Essential Commands

```bash
# Installation with hooks
helm install <name> <chart> --wait --timeout=300s

# Testing
helm test <release-name> -n <namespace>
helm test <release-name> -n <namespace> --logs

# Debugging hooks
kubectl get jobs -n <namespace> --sort-by='.metadata.creationTimestamp'
kubectl logs job/<hook-job-name> -n <namespace>
kubectl describe job/<hook-job-name> -n <namespace>

# Hook cleanup
kubectl delete jobs -l 'app.kubernetes.io/managed-by=Helm' -n <namespace>

# Release management
helm history <release-name> -n <namespace>
helm rollback <release-name> <revision> -n <namespace>
helm uninstall <release-name> -n <namespace>
```

### Troubleshooting Checklist

✅ Check hook Job status: `kubectl get jobs`  
✅ View hook logs: `kubectl logs job/<hook-name>`  
✅ Verify hook annotations syntax  
✅ Check hook weights for proper ordering  
✅ Ensure hook delete policies are appropriate  
✅ Test hooks individually with `helm template --show-only`  
✅ Use `--timeout` for long-running hooks  
✅ Monitor resource usage in hooks  

---

## What's Missing? Advanced Topics for Further Learning

### 🔮 **Not Covered (Advanced Topics)**
- **Custom Hook Resources** - Using Operators or CRDs as hooks
- **Hook Dependencies** - Complex multi-chart hook coordination  
- **Hook Secrets Management** - Secure credential handling in hooks
- **Hook Monitoring** - Prometheus metrics and alerting for hooks
- **Cross-Namespace Hooks** - Hooks that affect multiple namespaces
- **Hook Libraries** - Reusable hook templates across charts

### 📚 **Recommended Next Steps**
1. Practice with real database migration scenarios
2. Explore Helm chart libraries for reusable hook patterns  
3. Study production Helm charts (Bitnami, Prometheus, etc.) for hook examples
4. Learn about Kubernetes Jobs and CronJobs for advanced hook patterns
5. Integrate hooks with CI/CD pipelines for automated deployments

This tutorial gave you hands-on experience with the complete Helm release lifecycle and hook system! 🎉

**Ready to build production-grade Helm charts with sophisticated automation!** 🚀