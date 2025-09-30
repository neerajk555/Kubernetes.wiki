## 1. Goal of This Lab
By the end of this lab you will:
- Understand YAML syntax (indentation, lists, maps, strings, numbers)
- Know common YAML pitfalls and how to avoid them
- Read and write Kubernetes manifests confidently
- Use `kubectl` commands to validate YAML (`--dry-run`, `explain`, `apply`, `delete`)
- Create core resource types from scratch: Namespace, ConfigMap, Secret, Pod, Deployment, Service, Job, CronJob, RBAC objects
- Use advanced YAML features: multi-document files, anchors & aliases, environment variable references, labels & selectors
- Troubleshoot common YAML and manifest errors

---
## 2. Prerequisites
- A running Kubernetes cluster (minikube, kind, kubeadm, or managed cloud)
- `kubectl` installed and configured (`kubectl get nodes` should work)
- Ubuntu or similar Linux shell environment

Quick check:
```bash
kubectl version --client
kubectl cluster-info
kubectl get nodes -o wide
```
If these fail, set up minikube:
```bash
minikube start --driver=docker
```

---
## 3. YAML Fundamentals (Language Basics)

**What is YAML?**
YAML = "YAML Ain't Markup Language". Think of it as a way to write configuration files that both humans and computers can easily read. Unlike JSON (which uses lots of brackets and quotes), YAML uses indentation and simple punctuation to organize data.

**Why does Kubernetes use YAML?**
- **Human-readable**: You can understand what it does just by looking at it
- **Structured**: Organizes complex configuration in a logical way
- **Version control friendly**: Easy to track changes in Git
- **Widely supported**: Most tools and editors understand YAML

**Real-world analogy**: Think of YAML like writing an outline for a school report:
- Main topics are at the left margin
- Subtopics are indented under main topics  
- Details are further indented under subtopics
- You use consistent spacing to show relationships

### 3.1 Basic Concepts - The Building Blocks

| Concept | What It Is | Real-World Example | YAML Example |
|---------|------------|-------------------|--------------|
| **Mapping (Object/Dictionary)** | Key-value pairs | Name: John, Age: 25 | `name: nginx`<br>`port: 80` |
| **Sequence (List/Array)** | Ordered list of items | Shopping list: milk, bread, eggs | `- apple`<br>`- banana`<br>`- orange` |
| **Scalar** | Single value | A person's age, name, or phone number | `replicas: 3`<br>`enabled: true`<br>`version: "1.0"` |
| **Indentation** | Shows hierarchy/relationships | Chapter > Section > Paragraph | `spec:` then indented fields |
| **Comments** | Notes for humans | "// Remember to update this" | `# This is a comment` |

**📝 Understanding the Structure:**
```yaml
# This is like a form you're filling out
person:                    # Main section (mapping)
  name: "John Doe"        # Field in the person section (scalar)
  age: 30                 # Another field (scalar) 
  hobbies:               # A list section (sequence)
    - reading            # First item in the list
    - gaming             # Second item in the list
    - cooking            # Third item in the list
  address:               # Nested section (mapping inside mapping)
    street: "123 Main St"
    city: "Anytown"
    zipcode: "12345"
```

### 3.2 Indentation - The Most Important Rule!

**Why Indentation Matters So Much:**
In YAML, indentation isn't just for looks - it defines the structure! Think of it like organizing files in folders on your computer:
- Main folder (no indentation)
  - Subfolder (2 spaces indented)
    - File (4 spaces indented)

**Critical Rules:**
1. **Use spaces, NEVER tabs** (tabs will break everything!)
2. **Be consistent** - if you use 2 spaces for one level, use 2 everywhere
3. **Each level of nesting = 2 more spaces** (industry standard)
4. **All items at the same level must have the same indentation**

**✅ CORRECT Example:**
```yaml
metadata:              # 0 spaces (root level)
  name: demo          # 2 spaces (nested under metadata)
  labels:             # 2 spaces (same level as name)
    app: test         # 4 spaces (nested under labels)
    version: "1.0"    # 4 spaces (same level as app)
```

**❌ INCORRECT Examples and Why They Fail:**
```yaml
metadata:
 name: demo           # ❌ Only 1 space - inconsistent!
 labels:
   app: test          # ❌ 3 spaces - doesn't align with parent

metadata:
	name: demo          # ❌ Uses tab character - will cause parser error!

metadata:
  name: demo
    labels:           # ❌ Too many spaces - creates wrong hierarchy
    app: test
```

**💡 Pro Tips:**
- Set your editor to show spaces/tabs (usually called "Show whitespace")
- Configure your editor to insert 2 spaces when you press Tab
- Use a YAML-aware editor that highlights indentation errors
- When in doubt, copy the indentation from a working example

**Real-world analogy**: Think of indentation like the hierarchy in a company:
```yaml
company:                    # CEO level
  engineering:             # Department head level  
    frontend_team:         # Team lead level
      - developer1         # Individual contributor level
      - developer2
    backend_team:
      - developer3
      - developer4
  marketing:               # Another department head
    social_media:
      - manager1
```

### 3.3 Lists (Sequences) - Making Ordered Collections

**What are Lists?**
Lists in YAML are like shopping lists or to-do lists - ordered collections of items. Each item starts with a dash (`-`).

**Real-world examples:**
- Shopping list: milk, bread, eggs
- Class roster: Alice, Bob, Charlie  
- Steps in a recipe: mix ingredients, bake, cool

**📝 Basic List Syntax:**
```yaml
fruits:           # The list name
  - apple         # First item (note the dash and space)
  - banana        # Second item  
  - orange        # Third item
```

**🔧 Lists of Objects (More Complex):**
```yaml
env:                    # List name
  - name: MODE         # First object in the list
    value: prod        #   Properties of the first object
  - name: REGION       # Second object in the list  
    value: eu          #   Properties of the second object
```

**Understanding the Structure:**
- The dash (`-`) indicates "this is a list item"
- Everything indented under the dash belongs to that list item
- Each dash must align exactly under the parent key

**✅ CORRECT List Formatting:**
```yaml
containers:              # Parent key (0 spaces)
  - name: web           # First list item (2 spaces for dash)
    image: nginx        # Item properties (4 spaces)
    ports:              # Nested list within the item (4 spaces)
      - containerPort: 80    # Nested list item (6 spaces for dash)
  - name: sidecar       # Second list item (2 spaces for dash)
    image: busybox      # Item properties (4 spaces)
```

**❌ COMMON MISTAKES:**
```yaml
# Wrong dash alignment
containers:
- name: web             # ❌ Dash should be indented 2 spaces
  image: nginx

# Missing space after dash  
containers:
  -name: web            # ❌ Need space after dash: "- name"
    image: nginx

# Inconsistent indentation
containers:
  - name: web
   image: nginx         # ❌ Should be 4 spaces, not 3
```

**💡 Memory Trick:**
Think of the dash as a bullet point in a presentation:
- Main Topic
  - Sub-point 1
  - Sub-point 2
- Another Main Topic

### 3.4 Strings - Text Values in YAML

**Understanding String Types:**
Strings are text values - like names, messages, commands, or file paths. YAML gives you several ways to write strings depending on your needs.

**🔤 String Formats Explained:**

| Format | When to Use | Example | What It Does |
|--------|-------------|---------|--------------|
| **Plain** | Simple text, no special characters | `name: nginx` | Just regular text |
| **Single Quoted** | Text with colons, quotes, or special YAML chars | `message: 'Error: failed'` | Treats everything literally |
| **Double Quoted** | Need escape sequences (\n, \t) | `path: "C:\Program Files\app"` | Processes escape codes |
| **Block Literal (`\|`)** | Multiple lines, keep line breaks | Scripts, config files | Preserves exact formatting |
| **Block Folded (`>`)** | Multiple lines, join into one line | Long descriptions | Converts to single line |

**📝 Practical Examples:**

**Plain Strings (Most Common):**
```yaml
# Simple values - no quotes needed
name: my-app
version: 1.2.3
image: nginx:latest
```

**Quoted Strings (When You Need Them):**
```yaml
# Single quotes - when text contains YAML special characters
message: 'Status: OK'           # Colon would confuse YAML
error: 'Failed: connection timeout'

# Double quotes - when you need escape sequences  
windows_path: "C:\\Program Files\\MyApp"    # \\ becomes \
log_format: "Name:\t%s\nAge:\t%d"          # \t = tab, \n = newline
```

**Block Strings (Multi-line Text):**

**Block Literal (`|`) - Keeps Line Breaks:**
```yaml
startup_script: |
  echo "Starting application..."
  cd /app
  ./start.sh
  echo "Application started!"
```
Result: Each line stays separate (good for scripts, config files)

**Block Folded (`>`) - Joins Lines:**
```yaml
description: >
  This is a very long description
  that spans multiple lines but will
  be folded into a single line with
  spaces between the words.
```
Result: "This is a very long description that spans multiple lines but will be folded into a single line with spaces between the words."

**🚨 Common String Gotchas:**

**Problem 1: Unquoted strings with colons**
```yaml
# ❌ This breaks because YAML thinks "http" is a key
url: http://example.com    # Parser error!

# ✅ Fix with quotes
url: "http://example.com"   # Works!
```

**Problem 2: Boolean-looking strings**
```yaml
# ❌ YAML interprets these as boolean values, not strings
enabled: yes        # Becomes: true
disabled: no        # Becomes: false
version: 1.0        # Becomes: 1.0 (number)

# ✅ Quote them to make them strings
enabled: "yes"      # Stays as string "yes"
version: "1.0"      # Stays as string "1.0"
```

**💡 Pro Tips:**
- **When in doubt, use quotes** - they never hurt
- **Use `|` for scripts and config files** you want to keep formatted
- **Use `>` for long descriptions** you want as single lines
- **Single quotes are safer** than double quotes (no unexpected escape sequences)

### 3.5 Multi-Document YAML - Multiple Resources in One File

**What is Multi-Document YAML?**
Instead of creating separate files for each Kubernetes resource (Pod, Service, ConfigMap, etc.), you can put multiple resources in a single file. Think of it like a filing cabinet with multiple folders - all organized in one place.

**Why Use Multi-Document Files?**
- **Organization**: Keep related resources together
- **Deployment**: Apply everything at once with a single command
- **Version Control**: Track changes to related resources together
- **Simplicity**: Fewer files to manage

**📝 The Magic Separator: `---`**
Use three dashes (`---`) to separate each resource:

```yaml
# First resource - Namespace
apiVersion: v1
kind: Namespace
metadata:
  name: demo
  labels:
    purpose: testing
---
# Second resource - ConfigMap (note the --- separator above)
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: demo          # Uses the namespace created above
data:
  APP_MODE: prod
  DATABASE_URL: "localhost:5432"
---
# Third resource - Secret
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: demo
type: Opaque
data:
  password: cGFzc3dvcmQ=   # base64 encoded "password"
```

**🔄 Processing Order Matters:**
Kubernetes applies resources in the order they appear in the file:
1. **Namespace first** - creates the namespace
2. **ConfigMap second** - can reference the namespace
3. **Secret third** - can also reference the namespace

**Real-world analogy**: Like setting up a new office:
1. First, lease the building (Namespace)
2. Then, install furniture (ConfigMap) 
3. Finally, set up security systems (Secret)

**📦 Applying Multi-Document Files:**
```bash
# Apply all resources in the file at once
kubectl apply -f multi-resource.yaml

# Check what was created
kubectl get all,configmap,secret -n demo

# Delete everything at once
kubectl delete -f multi-resource.yaml
```

**✅ Best Practices:**
- **Put dependencies first**: Namespace before resources that use it
- **Group related resources**: Keep all resources for one application together
- **Use comments**: Explain what each resource section does
- **Consistent naming**: Use similar names for related resources

**❌ Common Mistakes:**
```yaml
# ❌ Wrong separator
apiVersion: v1
kind: Namespace
metadata:
  name: demo
--                        # Missing one dash!

# ❌ No space after separator
---apiVersion: v1         # Should have newline after ---

# ❌ Using wrong namespace
apiVersion: v1
kind: ConfigMap
metadata:
  name: config
  namespace: wrong-name   # This namespace doesn't exist yet!
```

**💡 Pro Tip**: Start your multi-document files with namespaces and shared resources (like ConfigMaps and Secrets), then add the resources that use them (like Deployments and Services).

### 3.6 Anchors & Aliases (Advanced but Useful)
Avoid repetition using anchors `&` and references `*`:
```yaml
defaults: &common
  imagePullPolicy: IfNotPresent
  resources:
    requests:
      cpu: "50m"
      memory: "64Mi"

containers:
  - name: app
    <<: *common   # Merge anchor contents here
    image: nginx:1.25.1
```

### 3.7 Common YAML Mistakes
| Mistake | Problem | Fix |
|---------|---------|-----|
| Tabs used | Parser error | Use spaces |
| Missing colon | Invalid map | Add `:` after key |
| Trailing spaces | Hard to diff | Trim editor settings |
| Wrong indentation | Wrong structure | Keep consistent 2 spaces |
| Wrong list indent | `found character '-' that cannot start any token` | Align `-` under parent key |

Test YAML validity locally (optional):
```bash
python3 -c 'import yaml,sys; yaml.safe_load(open("file.yaml")); print("Valid")' || echo "Invalid"
```
(Requires: `pip install pyyaml`)

---
## 4. Anatomy of a Kubernetes Manifest - The Universal Template

**What is a Kubernetes Manifest?**
A Kubernetes manifest is like a "recipe" or "blueprint" that tells Kubernetes exactly what you want to create. Just like recipes have standard sections (ingredients, instructions, cooking time), every Kubernetes manifest has standard sections too.

**🏗️ The Universal Structure:**
Every Kubernetes object follows this pattern:
```yaml
apiVersion: <group/version>    # Which "language version" to use
kind: <ResourceKind>           # What type of thing you're creating  
metadata:                      # Information ABOUT the object
  name: <object-name>          # What to call it
  labels:                      # Tags for organization
    key: value
spec:                         # What you WANT it to do/be
  # Desired state fields vary per kind
```

**🧩 Breaking Down Each Section:**

### 4.1 `apiVersion` - The "Language Version"

**What it does:** Tells Kubernetes which version of the API to use for this object type.

**Real-world analogy:** Like specifying "English (US)" vs "English (UK)" - same language, slightly different rules.

**Common examples:**
```yaml
apiVersion: v1                    # Core objects: Pod, Service, ConfigMap, Secret
apiVersion: apps/v1              # Deployments, ReplicaSets, DaemonSets  
apiVersion: batch/v1             # Jobs
apiVersion: batch/v1beta1        # CronJobs (older clusters)
apiVersion: networking.k8s.io/v1 # Network policies, Ingress
```

**How to find the right version:**
```bash
kubectl api-resources | grep -i pod
kubectl explain deployment --recursive | head -5
```

### 4.2 `kind` - What Are You Creating?

**What it does:** Specifies the type of Kubernetes object you want to create.

**Think of it like:** Ordering at a restaurant - "I want a pizza" (kind: Pizza) vs "I want a burger" (kind: Burger)

**Common kinds:**
```yaml
kind: Pod           # Single container or group of containers
kind: Deployment    # Manages multiple identical Pods  
kind: Service       # Network access to Pods
kind: ConfigMap     # Configuration data
kind: Secret        # Sensitive data
kind: Job           # Run-once tasks
kind: CronJob       # Scheduled tasks
```

### 4.3 `metadata` - Information About Your Object

**What it contains:** Information that identifies and organizes your object - like a name tag and filing labels.

```yaml
metadata:
  name: my-web-app              # Required: unique name in namespace
  namespace: production         # Optional: which namespace (defaults to "default")
  labels:                       # Optional: key-value tags for organization
    app: frontend
    version: "1.0"
    environment: production
  annotations:                  # Optional: additional metadata
    description: "Main web application"
    last-updated: "2024-01-15"
```

**Labels vs Annotations:**
- **Labels**: Used by Kubernetes for selection (finding/grouping objects)
- **Annotations**: Just for human information (notes, documentation)

### 4.4 `spec` - Your Desired State

**What it defines:** Exactly what you want this object to do or be. This section varies dramatically based on the `kind`.

**Real-world analogy:** Like the detailed specifications when ordering a custom car:
- Color: Blue
- Engine: V6  
- Features: GPS, heated seats

**Examples by kind:**
```yaml
# Pod spec - what containers to run
spec:
  containers:
    - name: web
      image: nginx:1.25.1

# Deployment spec - how many replicas, which Pods
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:    # Pod template inside Deployment

# Service spec - which Pods to expose, which ports
spec:
  selector:
    app: web
  ports:
    - port: 80
```

### 4.5 Using `kubectl explain` - Your Built-in Documentation

**What it does:** Shows you the exact fields available for any Kubernetes object, with descriptions.

```bash
# See all fields for a Pod
kubectl explain pod

# Drill down into specific sections
kubectl explain pod.spec
kubectl explain pod.spec.containers
kubectl explain deployment.spec.strategy

# See EVERYTHING (warning: very long output)
kubectl explain deployment --recursive
```

**Real-world analogy:** Like having an instruction manual for every type of IKEA furniture - tells you exactly what pieces go where.

### 4.6 Discovering Available Resources

```bash
# See all resource types your cluster supports
kubectl api-resources

# Filter to find specific ones
kubectl api-resources | grep -i network
kubectl api-resources | grep batch

# See versions available
kubectl api-versions
```

**💡 Pro Tips for Beginners:**
1. **Start with examples** - copy working manifests and modify them
2. **Use `kubectl explain`** whenever you're unsure about a field
3. **Check the docs** - kubernetes.io has examples for every object type
4. **Validate first** - use `--dry-run=client` to check syntax before applying

**🎯 Memory Trick:**
Think **A-K-M-S**: **A**piVersion, **K**ind, **M**etadata, **S**pec - the four pillars of every Kubernetes manifest!

---
## 5. Hands-On: Core YAML + Kubernetes Objects
We'll build from simplest to more complex.

### 5.1 Namespace - Your Isolated Workspace

**What is a Namespace?**
A namespace is like having separate folders on your computer - it keeps different projects organized and prevents name conflicts. You can have multiple apps with the same name as long as they're in different namespaces.

**Real-world analogy:** Think of namespaces like departments in a company:
- `engineering` namespace = Engineering Department
- `marketing` namespace = Marketing Department  
- `finance` namespace = Finance Department

Each department can have their own "John" (Pod named "john") without confusion.

**Why use Namespaces?**
- **Organization**: Group related resources together
- **Isolation**: Prevent accidental interference between projects
- **Access Control**: Different teams can have different permissions per namespace
- **Resource Quotas**: Limit how much CPU/memory each namespace can use

**📝 Creating Your First Namespace:**
```bash
cat > namespace.yaml << 'EOF'
apiVersion: v1          # Namespaces use the core v1 API
kind: Namespace         # We're creating a Namespace object
metadata:
  name: yaml-lab        # This will be our workspace name
  labels:               # Optional: tags for organization
    purpose: learning   # Helps identify what this namespace is for
    created-by: student # Who created it
    project: yaml-tutorial
EOF

# Apply the namespace
kubectl apply -f namespace.yaml

# Verify it was created
kubectl get namespaces
kubectl get ns yaml-lab -o yaml | head -20
```

**🔍 Understanding the YAML:**
- **`apiVersion: v1`**: Namespaces are part of the core Kubernetes API
- **`kind: Namespace`**: We're creating a namespace (not a Pod, Service, etc.)
- **`metadata.name`**: This becomes the namespace identifier
- **`labels`**: Optional tags that help organize and find namespaces

**📊 What You'll See:**
```bash
NAME        STATUS   AGE
yaml-lab    Active   10s
```

**💡 Namespace Best Practices:**
- Use descriptive names: `web-prod`, `api-staging`, `monitoring`
- Include environment in name: `myapp-dev`, `myapp-prod`  
- Use labels to categorize: `environment: production`, `team: backend`

**🎯 Quick Test:**
```bash
# List all namespaces
kubectl get namespaces

# See detailed info about your namespace
kubectl describe namespace yaml-lab

# Check what's inside (should be empty for now)
kubectl get all -n yaml-lab
```

### 5.2 ConfigMap - Application Configuration Storage

**What is a ConfigMap?**
A ConfigMap is like a settings file for your applications. It stores configuration data that your Pods can read - things like database URLs, feature flags, or any settings that might change between environments.

**Real-world analogy:** Think of a ConfigMap like the settings menu in your phone:
- WiFi password
- Display brightness  
- Notification preferences
Your apps can read these settings without them being hardcoded into the app itself.

**Why use ConfigMaps instead of hardcoding values?**
- **Flexibility**: Change settings without rebuilding your application
- **Environment-specific**: Different configs for dev/staging/production
- **Security**: Keep configuration separate from application code
- **Reusability**: Multiple Pods can share the same configuration

**📝 Creating Your First ConfigMap:**
```bash
cat > configmap.yaml << 'EOF'
apiVersion: v1                # ConfigMaps use the core v1 API
kind: ConfigMap              # We're creating a ConfigMap object
metadata:
  name: app-config           # Name to reference this config
  namespace: yaml-lab        # Put it in our lab namespace
  labels:                    # Optional: organization tags
    app: demo-app
    config-type: application
data:                        # The actual configuration data
  # Simple key-value pairs (like environment variables)
  APP_NAME: "YAML Demo"      # Application name
  APP_MODE: "training"       # What mode we're running in
  DEBUG_LEVEL: "info"        # Logging level
  MAX_CONNECTIONS: "100"     # Connection pool size
  
  # Multi-line configuration (like config files)
  WELCOME_MESSAGE: |         # The | preserves line breaks
    Welcome to the YAML lab!
    This text spans multiple lines
    and will be preserved exactly
    as you see it here.
    
  # Database configuration example
  database_config.properties: |
    host=localhost
    port=5432
    database=myapp
    pool_size=10
EOF

# Apply the ConfigMap
kubectl apply -f configmap.yaml

# View what was created
kubectl get configmap app-config -n yaml-lab
kubectl get configmap app-config -n yaml-lab -o yaml
```

**🔍 Understanding the ConfigMap Structure:**

**`data` section:** Contains all your configuration as key-value pairs
- **Simple values**: `APP_NAME: "YAML Demo"`
- **Multi-line values**: Use `|` for exact formatting or `>` for folded text
- **File-like data**: `config.properties: |` followed by file contents

**📊 What You'll See:**
```bash
NAME         DATA   AGE
app-config   5      30s
```

**🔍 Viewing ConfigMap Data:**
```bash
# See all keys in the ConfigMap
kubectl describe configmap app-config -n yaml-lab

# Get specific values
kubectl get configmap app-config -n yaml-lab -o jsonpath='{.data.APP_NAME}'

# See the multi-line welcome message  
kubectl get configmap app-config -n yaml-lab -o jsonpath='{.data.WELCOME_MESSAGE}'
```

**💡 ConfigMap Best Practices:**
- **Use descriptive names**: `database-config`, `app-settings`, `nginx-config`
- **Group related settings**: Keep database settings together, app settings together
- **Use labels**: Tag ConfigMaps by application, environment, or purpose
- **Document with annotations**: Explain what each ConfigMap contains

**🎯 Real-world Use Cases:**
- **Application settings**: Database URLs, API keys, feature flags
- **Configuration files**: nginx.conf, application.properties, config.json
- **Environment variables**: Different values for dev/staging/production
- **Scripts**: Shell scripts, initialization commands

**🔗 How Pods Use ConfigMaps** (we'll see this in the Pod section):
Pods can consume ConfigMap data as:
- Environment variables
- Command-line arguments  
- Files mounted as volumes

### 5.3 Secret - Storing Sensitive Information

**What is a Secret?**
A Secret is like a locked safe for sensitive information - passwords, API keys, certificates, and other data you don't want to expose in plain text. While ConfigMaps store regular configuration, Secrets store sensitive data.

**🔒 Important Security Note:**
Secrets are NOT encrypted by default - they're just base64 encoded (which is like writing in a simple code, not real encryption). Think of base64 as writing "hello" as "aGVsbG8=" - it's obscured but not secure.

**Real-world analogy:** 
- **ConfigMap** = Settings written on a whiteboard (everyone can see)
- **Secret** = Settings written in a locked filing cabinet (restricted access)

**Why use Secrets?**
- **Access Control**: Kubernetes can restrict who can read Secrets
- **Audit Trail**: Track who accessed sensitive data when
- **Separation**: Keep sensitive data separate from regular config
- **Integration**: Works with external secret management systems

**📝 Creating Your First Secret:**

**Method 1: Manual base64 encoding**
```bash
# First, let's understand base64 encoding
echo -n 'admin' | base64        # Output: YWRtaW4=
echo -n 'P@ssw0rd!' | base64    # Output: UEBzc3cwcmQh

cat > secret.yaml << 'EOF'
apiVersion: v1              # Secrets use the core v1 API
kind: Secret               # We're creating a Secret object
metadata:
  name: app-secret         # Name to reference this secret
  namespace: yaml-lab      # Put it in our lab namespace
  labels:                  # Optional: organization tags
    app: demo-app
    secret-type: database
type: Opaque              # Most common type - arbitrary data
data:                     # Base64-encoded values
  DB_USER: YWRtaW4=      # 'admin' encoded
  DB_PASS: UEBzc3cwcmQh   # 'P@ssw0rd!' encoded
  API_KEY: YWJjMTIzNDU2  # 'abc123456' encoded
EOF

kubectl apply -f secret.yaml
```

**Method 2: Using stringData (easier for humans)**
```bash
cat > secret-easy.yaml << 'EOF'
apiVersion: v1
kind: Secret
metadata:
  name: app-secret-easy
  namespace: yaml-lab
type: Opaque
stringData:               # Plain text - Kubernetes will encode it
  DB_USER: admin         # No encoding needed!
  DB_PASS: P@ssw0rd!     # Kubernetes handles the base64 
  API_KEY: abc123456
EOF

kubectl apply -f secret-easy.yaml
```

**🔍 Understanding Secret Types:**

| Type | Purpose | Example Use |
|------|---------|-------------|
| `Opaque` | Generic secret data | Passwords, API keys, tokens |
| `kubernetes.io/service-account-token` | Service account tokens | Automatic authentication |
| `kubernetes.io/dockercfg` | Docker registry credentials | Pull private images |
| `kubernetes.io/tls` | TLS certificates | HTTPS certificates |

**📊 Viewing Secrets (Carefully!):**
```bash
# List secrets (doesn't show values)
kubectl get secrets -n yaml-lab

# See secret structure (values are hidden by default)
kubectl describe secret app-secret -n yaml-lab

# View the actual YAML (shows base64 values)
kubectl get secret app-secret -n yaml-lab -o yaml
```

**🔓 Decoding Secret Values:**
```bash
# Decode a specific value
kubectl get secret app-secret -n yaml-lab -o jsonpath='{.data.DB_USER}' | base64 -d
echo  # Add newline

# Decode all values (be careful in shared environments!)
kubectl get secret app-secret -n yaml-lab -o json | jq -r '.data | to_entries[] | "\(.key): \(.value | @base64d)"'
```

**⚠️ Security Best Practices:**
1. **Never commit secrets to Git** - use `.gitignore` for secret files
2. **Limit access** - use RBAC to control who can read secrets  
3. **Rotate regularly** - change passwords and API keys periodically
4. **Use external secret managers** - HashiCorp Vault, AWS Secrets Manager
5. **Monitor access** - audit who accesses secrets and when

**🚫 Common Mistakes:**
```bash
# ❌ Wrong: Including newline in base64 encoding
echo 'password' | base64     # Includes newline character!

# ✅ Right: Use -n flag to avoid newline
echo -n 'password' | base64  # Clean encoding

# ❌ Wrong: Putting secrets in ConfigMaps
data:
  password: "secretvalue"    # Anyone can read ConfigMaps!

# ✅ Right: Use Secrets for sensitive data
data:
  password: c2VjcmV0dmFsdWU=  # Base64 encoded in Secret
```

**💡 Pro Tips:**
- **Use `stringData` for manual creation** - easier than base64 encoding
- **Use `kubectl create secret`** for command-line creation
- **Consider external secret operators** for production environments
- **Test secret access** from Pods before deploying applications

**🔗 How Pods Use Secrets** (we'll see this next):
Pods can consume Secret data as:
- Environment variables (for passwords, API keys)
- Files mounted as volumes (for certificates, config files)
- Image pull secrets (for private Docker registries)

### 5.4 Pod - Your Application Container

**What is a Pod?**
A Pod is the smallest deployable unit in Kubernetes - think of it as a "wrapper" around one or more containers that work together. It's like a shared apartment where containers live together, share the same network and storage.

**Real-world analogy:** 
- **Container** = A person
- **Pod** = An apartment where people live together
- **Deployment** = An apartment complex with many identical apartments

**Key Pod Concepts:**
- **Shared network**: All containers in a Pod share the same IP address
- **Shared storage**: Containers can share files through volumes
- **Lifecycle**: Containers in a Pod start and stop together
- **Location**: All containers in a Pod run on the same node

**📝 Creating a Pod with Configuration and Secrets:**

```bash
cat > pod.yaml << 'EOF'
apiVersion: v1              # Pods use the core v1 API
kind: Pod                  # We're creating a Pod object
metadata:
  name: demo-pod           # Unique name for this Pod
  namespace: yaml-lab      # Which namespace to create it in
  labels:                  # Tags for organization and selection
    app: demo              # Application identifier
    version: "1.0"         # Version tag
    tier: frontend         # Which tier of the application
spec:                      # What we want this Pod to do
  containers:              # List of containers to run
    - name: web            # Name of the container (must be unique in Pod)
      image: nginx:1.25.1  # Docker image to run
      ports:               # Which ports this container uses
        - containerPort: 80     # nginx listens on port 80
          protocol: TCP         # TCP protocol (default)
      
      # Environment variables from ConfigMap and Secret
      env:
        # Get APP_NAME from our ConfigMap
        - name: APP_NAME              # Environment variable name in container
          valueFrom:                  # Get value from external source
            configMapKeyRef:          # Reference to ConfigMap
              name: app-config        # ConfigMap name
              key: APP_NAME           # Key within the ConfigMap
        
        # Get DB_USER from our Secret  
        - name: DB_USER               # Environment variable name
          valueFrom:                  # Get value from external source
            secretKeyRef:             # Reference to Secret
              name: app-secret        # Secret name
              key: DB_USER            # Key within the Secret
        
        # Static environment variable (hardcoded)
        - name: ENVIRONMENT
          value: "development"        # Direct value assignment
        
        # Get Pod's own IP address (useful for debugging)
        - name: POD_IP
          valueFrom:
            fieldRef:                 # Get from Pod's own metadata
              fieldPath: status.podIP
      
      # Resource limits (important for production!)
      resources:
        requests:                     # Minimum guaranteed resources
          memory: "64Mi"              # 64 MB of RAM
          cpu: "50m"                  # 0.05 CPU cores (50 millicores)
        limits:                       # Maximum allowed resources
          memory: "128Mi"             # Never use more than 128MB RAM
          cpu: "100m"                 # Never use more than 0.1 CPU cores
      
      # Health checks
      readinessProbe:                 # Is container ready for traffic?
        httpGet:                      # Check via HTTP request
          path: /                     # Check the root path
          port: 80                    # On port 80
        initialDelaySeconds: 5        # Wait 5 seconds before first check
        periodSeconds: 10             # Check every 10 seconds
EOF

# Apply the Pod
kubectl apply -f pod.yaml

# Check if Pod is running
kubectl get pod demo-pod -n yaml-lab -o wide

# Verify environment variables were set correctly
kubectl exec -n yaml-lab demo-pod -- env | grep -E 'APP_NAME|DB_USER|ENVIRONMENT|POD_IP'
```

**🔍 Understanding the Pod Specification:**

**Container Configuration:**
- **`name`**: Unique identifier within the Pod
- **`image`**: Docker image to run (pulled from registry)
- **`ports`**: Declare which ports the container uses (documentation + networking)

**Environment Variables - Three Ways:**
1. **Static values**: `value: "development"`
2. **From ConfigMap**: `configMapKeyRef` for non-sensitive config
3. **From Secret**: `secretKeyRef` for sensitive data
4. **From Pod metadata**: `fieldRef` for Pod's own information

**Resource Management:**
- **`requests`**: "Please reserve this much for me" (scheduling hint)
- **`limits`**: "Never let me use more than this" (hard limit)

**Health Checks:**
- **`readinessProbe`**: "Am I ready to receive traffic?"
- **`livenessProbe`**: "Am I still healthy?" (restart if not)

**📊 Checking Your Pod:**
```bash
# See Pod status
kubectl get pods -n yaml-lab
kubectl describe pod demo-pod -n yaml-lab

# Check logs
kubectl logs demo-pod -n yaml-lab

# Execute commands in the Pod
kubectl exec -n yaml-lab demo-pod -- nginx -v
kubectl exec -it demo-pod -n yaml-lab -- /bin/bash
```

**🔧 Testing Configuration Integration:**
```bash
# Verify ConfigMap values are available
kubectl exec demo-pod -n yaml-lab -- printenv APP_NAME

# Verify Secret values are available (be careful!)
kubectl exec demo-pod -n yaml-lab -- printenv DB_USER

# Test the web server
kubectl port-forward pod/demo-pod -n yaml-lab 8080:80 &
curl http://localhost:8080
pkill -f "port-forward"  # Stop port forwarding
```

**💡 Pod Best Practices:**
- **One main process per container** - don't run multiple services in one container
- **Use health checks** - help Kubernetes know when your app is ready/healthy  
- **Set resource limits** - prevent one Pod from consuming all node resources
- **Use meaningful labels** - helps with organization and selection
- **Inject configuration** - use ConfigMaps and Secrets instead of hardcoding

**⚠️ Pod Limitations:**
- **Pods are ephemeral** - they can be deleted and recreated anytime
- **No built-in scaling** - you get exactly one Pod (use Deployments for scaling)
- **No rolling updates** - changing the Pod deletes and recreates it
- **Manual management** - you must manually handle failures (use Deployments!)

**🎯 When to Use Pods Directly:**
- **Learning/debugging** - understanding how containers work
- **One-time tasks** - Jobs that run once and complete
- **Development/testing** - quick testing of container images
- **Special cases** - when you need very specific Pod configuration

**For production applications, use Deployments instead of bare Pods!**

### 5.5 Deployment
```bash
cat > deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deploy
  namespace: yaml-lab
  labels:
    app: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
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
            initialDelaySeconds: 2
            periodSeconds: 5
EOF

kubectl apply -f deployment.yaml
kubectl get deployments -n yaml-lab
kubectl get rs,pods -n yaml-lab -l app=web
```

### 5.6 Service
```bash
cat > service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  namespace: yaml-lab
spec:
  selector:
    app: web
  type: ClusterIP
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
EOF

kubectl apply -f service.yaml
kubectl get svc web-svc -n yaml-lab -o wide
kubectl get endpoints web-svc -n yaml-lab
```

### 5.7 Job
Short-lived task that must complete successfully.
```bash
cat > job.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-job
  namespace: yaml-lab
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: worker
          image: busybox:1.36
          command: ["/bin/sh", "-c", "echo 'Processing task...' && sleep 3 && echo 'Done.'"]
EOF

kubectl apply -f job.yaml
kubectl get jobs -n yaml-lab
kubectl logs -n yaml-lab job/hello-job
```

### 5.8 CronJob
Run on a schedule (like crontab).
```bash
cat > cronjob.yaml << 'EOF'
apiVersion: batch/v1
kind: CronJob
metadata:
  name: echo-cron
  namespace: yaml-lab
spec:
  schedule: "*/2 * * * *"  # Every 2 minutes
  successfulJobsHistoryLimit: 2
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 0
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: echo
              image: busybox:1.36
              command: ["/bin/sh", "-c", "date; echo 'Hello from CronJob'" ]
EOF

kubectl apply -f cronjob.yaml
kubectl get cronjobs -n yaml-lab
# Wait a few minutes:
kubectl get jobs -n yaml-lab
```

### 5.9 RBAC: ServiceAccount + Role + RoleBinding
```bash
cat > rbac.yaml << 'EOF'
apiVersion: v1
kind: ServiceAccount
metadata:
  name: viewer
  namespace: yaml-lab
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: yaml-lab
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: yaml-lab
subjects:
  - kind: ServiceAccount
    name: viewer
    namespace: yaml-lab
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
EOF

kubectl apply -f rbac.yaml
kubectl describe role pod-reader -n yaml-lab
kubectl describe rolebinding read-pods -n yaml-lab
```

### 5.10 Multi-Document Apply Practice
Combine objects:
```bash
cat > bundle.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: combined-config
  namespace: yaml-lab
data:
  KEY: value
---
apiVersion: v1
kind: Secret
metadata:
  name: combined-secret
  namespace: yaml-lab
type: Opaque
data:
  TOKEN: $(echo -n 'abc123' | base64)
EOF

kubectl apply -f bundle.yaml
```

---
## 6. Validating & Dry Runs
Before applying, validate structure:
```bash
kubectl apply -f deployment.yaml --dry-run=client   # Client-side validation
kubectl apply -f deployment.yaml --dry-run=server   # Server-side validation
kubectl diff -f deployment.yaml                     # See changes
```
Explain fields:
```bash
kubectl explain deployment.spec.strategy.rollingUpdate
```

---
## 7. Labels & Selectors Deep Dive
Labels = metadata for grouping. Selectors = how you find Pods.
```bash
kubectl get pods -n yaml-lab --show-labels
kubectl get pods -n yaml-lab -l app=web
kubectl get pods -n yaml-lab -l 'app=web,tier!=db'  # (if tier label existed)
```
Add label after creation:
```bash
kubectl label pod demo-pod -n yaml-lab tier=frontend
kubectl get pod demo-pod -n yaml-lab --show-labels
```
Remove label:
```bash
kubectl label pod demo-pod -n yaml-lab tier-
```

---
## 8. Troubleshooting Common Issues - Debug Like a Pro

**🔍 The Golden Rule of Kubernetes Debugging:**
When something doesn't work, check in this order:
1. **YAML syntax** - Is the YAML valid?
2. **Events** - What did Kubernetes try to do?
3. **Logs** - What did the application say?
4. **Resources** - Does the object exist and look correct?

### 8.1 YAML Syntax Errors

**Problem**: `error converting YAML to JSON`
```bash
# ❌ Common YAML mistakes:
metadata:
 name: demo     # Wrong indentation (1 space instead of 2)
	labels:       # Tab character instead of spaces  
  app test        # Missing colon after 'app'
```

**🔧 How to Fix:**
```bash
# Validate YAML syntax before applying
kubectl apply -f myfile.yaml --dry-run=client

# Use an online YAML validator
# Copy/paste your YAML to: yamllint.com or jsonformatter.org/yaml-validator

# Check indentation in your editor
# Enable "show whitespace" to see tabs vs spaces
```

**✅ Prevention:**
- Configure your editor for YAML (2-space indentation, no tabs)
- Use syntax highlighting
- Install a YAML linter plugin

### 8.2 Label/Selector Mismatches

**Problem**: Deployment creates ReplicaSet but no Pods appear
```yaml
# ❌ This won't work - selector doesn't match template labels
spec:
  selector:
    matchLabels:
      app: web              # Looking for Pods labeled "app: web"
  template:
    metadata:
      labels:
        app: website        # But creating Pods labeled "app: website"
```

**🔧 How to Fix:**
```yaml
# ✅ Make sure selector matches template labels exactly
spec:
  selector:
    matchLabels:
      app: web              # Selector
  template:
    metadata:
      labels:
        app: web            # Must match selector!
```

**🔍 How to Debug:**
```bash
# Check if ReplicaSet was created but has no Pods
kubectl get rs -n yaml-lab

# Look for selector mismatch in ReplicaSet description
kubectl describe rs <replicaset-name> -n yaml-lab

# Check Deployment events for errors
kubectl describe deployment <deployment-name> -n yaml-lab
```

### 8.3 Secret/ConfigMap Reference Errors

**Problem**: Pod fails to start with `CreateContainerConfigError`
```yaml
# ❌ These references must match exactly
env:
  - name: DB_USER
    valueFrom:
      secretKeyRef:
        name: app-secret     # Secret must exist
        key: DB_USERNAME     # Key must exist in the Secret
```

**🔧 How to Debug:**
```bash
# Check if Secret/ConfigMap exists
kubectl get secrets -n yaml-lab
kubectl get configmaps -n yaml-lab

# Check if the key exists in the Secret/ConfigMap
kubectl describe secret app-secret -n yaml-lab
kubectl describe configmap app-config -n yaml-lab

# Look at Pod events for specific error
kubectl describe pod <pod-name> -n yaml-lab
```

**✅ Fix:**
```bash
# Verify the exact key names
kubectl get secret app-secret -n yaml-lab -o yaml
kubectl get configmap app-config -n yaml-lab -o yaml

# Update your Pod YAML to use correct names/keys
```

### 8.4 Image Pull Errors

**Problem**: Pod stuck in `ImagePullBackOff` or `ErrImagePull`

**Common Causes:**
1. **Typo in image name**: `nginx:1.25.1` vs `nginX:1.25.1`
2. **Image doesn't exist**: `nginx:999.999.999`
3. **Private registry without credentials**: trying to pull private images
4. **Network issues**: can't reach Docker Hub

**🔧 How to Debug:**
```bash
# Check Pod events for exact error message
kubectl describe pod <pod-name> -n yaml-lab

# Test image pull manually on the node (if accessible)
docker pull nginx:1.25.1

# Check if it's a private registry issue
kubectl get secrets -n yaml-lab | grep docker
```

**✅ Common Fixes:**
```bash
# Fix typos in image name
image: nginx:1.25.1  # Check spelling and version

# For private registries, create image pull secret
kubectl create secret docker-registry my-registry \
  --docker-server=myregistry.com \
  --docker-username=myuser \
  --docker-password=mypass

# Add imagePullSecrets to Pod spec
spec:
  imagePullSecrets:
    - name: my-registry
```

### 8.5 Resource Issues

**Problem**: Pods stuck in `Pending` state

**Common Causes:**
1. **Insufficient resources**: Node doesn't have enough CPU/memory
2. **Node selector issues**: No nodes match the selector  
3. **Taints and tolerations**: Nodes reject the Pod

**🔧 How to Debug:**
```bash
# Check Pod events
kubectl describe pod <pod-name> -n yaml-lab

# Check node resources
kubectl top nodes
kubectl describe nodes

# Check for resource requests vs available
kubectl get pods -o wide
kubectl describe node <node-name>
```

### 8.6 Networking/Service Issues

**Problem**: Can't reach Service, connection timeouts

**🔧 Debug Steps:**
```bash
# 1. Check if Service exists and has endpoints
kubectl get svc -n yaml-lab
kubectl get endpoints -n yaml-lab

# 2. Check if Pods are running and ready
kubectl get pods -n yaml-lab -o wide

# 3. Test connectivity from within cluster
kubectl run debug --rm -it --image=busybox -- sh
# Inside the debug Pod:
nslookup web-svc.yaml-lab
wget -qO- http://web-svc.yaml-lab/
```

### 8.7 Essential Debugging Commands

**📋 Your Debugging Toolkit:**
```bash
# Get overview of all resources
kubectl get all -n yaml-lab

# Check recent events (shows errors, warnings)
kubectl get events -n yaml-lab --sort-by=.metadata.creationTimestamp

# Describe specific resources (shows detailed status + events)
kubectl describe pod <pod-name> -n yaml-lab
kubectl describe deployment <deployment-name> -n yaml-lab

# Check application logs
kubectl logs <pod-name> -n yaml-lab
kubectl logs <pod-name> -n yaml-lab --previous  # Previous container logs

# Execute commands in running Pod
kubectl exec -it <pod-name> -n yaml-lab -- /bin/sh

# Port forward for testing
kubectl port-forward pod/<pod-name> -n yaml-lab 8080:80

# Check resource usage
kubectl top pods -n yaml-lab
kubectl top nodes
```

**🎯 Debugging Workflow:**
1. **Start broad**: `kubectl get all -n yaml-lab`
2. **Check events**: `kubectl get events -n yaml-lab`
3. **Drill down**: `kubectl describe <resource> <name> -n yaml-lab`
4. **Check logs**: `kubectl logs <pod-name> -n yaml-lab`
5. **Test connectivity**: Use debug Pods or port-forwarding

**💡 Pro Tips:**
- **Use `--watch`** to see changes in real-time: `kubectl get pods -w`
- **Save debug Pod YAML** for quick troubleshooting sessions
- **Check resource quotas** if Pods won't start: `kubectl get resourcequota`
- **Use labels for filtering**: `kubectl get pods -l app=web`

**📚 When You're Really Stuck:**
- Check Kubernetes documentation for your specific error
- Search GitHub issues for similar problems
- Use `kubectl explain` to understand field requirements
- Ask in Kubernetes Slack or Stack Overflow with specific error messages

---
## 9. Cleanup
```bash
kubectl delete namespace yaml-lab
# Or delete individual resources:
# kubectl delete -f deployment.yaml
```

---
## 10. Practice Exercises
Try these without looking at answers first:
1. Create a ConfigMap from a file instead of inline YAML
2. Add resource requests/limits to the Deployment containers
3. Change the Deployment image and perform a rolling update
4. Create a Job that fails once then succeeds
5. Add a HorizontalPodAutoscaler (HPA) for the Deployment (bonus)
6. Add annotations to a Pod and view them
7. Use an initContainer to write a file used by the main container
8. Create a Secret using `stringData` instead of `data`
9. Create a ServiceAccount and use it in a Pod spec
10. Convert a multi-file apply into one multi-document file

---
## 11. Recap
You now know how to:
- Structure YAML confidently
- Avoid common formatting errors
- Use Kubernetes object anatomy (apiVersion/kind/metadata/spec)
- Compose multiple resources with multi-document YAML
- Apply, validate, dry-run, diff and troubleshoot

Keep practicing by reading `kubectl explain` outputs and modifying manifests safely.

---
Happy YAMLing! 🚀
