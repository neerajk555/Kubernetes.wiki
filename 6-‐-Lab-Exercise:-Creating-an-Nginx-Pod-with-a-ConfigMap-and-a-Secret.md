## Overview
 
In this lab, you will build a simple nginx web server pod that displays a personalized "Hello" page. The page's greeting text comes from a **ConfigMap**, and a "secret access code" the pod can read comes from a **Secret**. This is an easier, friendlier version of a common Kubernetes pattern: keeping configuration and sensitive data *out* of your application code and container image.
 
You will use **VS Code** to create all files, so you get comfortable writing and organizing Kubernetes YAML in a real code editor.
 
This lab walks through everything using **two separate files** — one for the ConfigMap, one for the Secret. That's the clearest way to learn what each resource looks like on its own. At the very end, there's an optional bonus section showing how you *could* combine them into a single file, once you're comfortable with the basics.
 
---
 
## Prerequisites
 
- A Kubernetes cluster (Minikube, Kind, or any cluster you can run `kubectl` against)
- `kubectl` installed and configured to talk to your cluster
- [VS Code](https://code.visualstudio.com/) installed
- (Optional but helpful) The **YAML** extension for VS Code (by Red Hat) — it gives you autocomplete and error-checking for Kubernetes manifests
- Basic comfort with a terminal
---
 
## Learning Objectives
 
By completing this lab, you will:
 
- Understand what a ConfigMap is, what a Secret is, and how they differ
- Create Kubernetes manifests using VS Code
- Mount both a ConfigMap and a Secret into the same pod, at different paths
- Verify everything is working by viewing the page in a browser
- (Bonus) See how multiple resources can live in a single YAML file
---
 
## The Example We're Building
 
A tiny nginx pod serves one HTML page. That page shows a greeting message. Separately, the pod also has access to a fake "access code" file — this represents sensitive data:
 
| Resource | Holds | Type |
|---|---|---|
| ConfigMap | The HTML greeting page | Not sensitive |
| Secret | A fake access code | Sensitive |
 
This mirrors real-world usage: ConfigMaps for plain settings, Secrets for things like API keys, passwords, or tokens.
 
---
 
## Step 1: Open VS Code and Create Your Project Folder
 
1. Open **VS Code**.
2. Go to **File → Open Folder**, and create/select a new empty folder called `nginx-hello-lab`.
3. Open the built-in terminal in VS Code: **Terminal → New Terminal**. You'll use this for `kubectl` commands throughout the lab.
Your folder is currently empty — you'll fill it in over the next few steps, one file at a time.
 
---
 
## Step 2: Create the ConfigMap File
 
1. In VS Code's file explorer (left sidebar), click the **New File** icon.
2. Name the file `hello-configmap.yaml`.
3. Paste in the following content:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: hello-page-config
  labels:
    app: hello-nginx
data:
  index.html: |
    <!DOCTYPE html>
    <html>
    <head>
        <title>Hello from Kubernetes</title>
        <style>
            body {
                font-family: Arial, sans-serif;
                background-color: #eef7ff;
                text-align: center;
                padding: 60px;
            }
            h1 { color: #1a5276; }
            .card {
                background: #fff;
                padding: 25px;
                border-radius: 12px;
                box-shadow: 0 2px 6px rgba(0,0,0,0.15);
                max-width: 500px;
                margin: 20px auto;
            }
        </style>
    </head>
    <body>
        <h1>👋 Hello, Kubernetes World!</h1>
        <div class="card">
            <p>This greeting comes from a <strong>ConfigMap</strong>.</p>
            <p>A secret access code is also stored in this pod — check the container filesystem to find it!</p>
        </div>
    </body>
    </html>
```
 
**What's happening here?**
 
- `kind: ConfigMap` tells Kubernetes this object stores configuration data.
- `metadata.name: hello-page-config` is how other resources (like our pod, later) will refer to this ConfigMap.
- `data` holds the actual content — here, one key called `index.html`, whose value is an entire HTML page.
- The `|` symbol lets us write a multi-line block of text in YAML.
4. Save the file (`Ctrl+S` / `Cmd+S`).
---
 
## Step 3: Create the Secret File
 
1. Create a **new file** (separate from the ConfigMap) named `hello-secret.yaml`.
2. Paste in the following content:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: hello-page-secret
  labels:
    app: hello-nginx
type: Opaque
stringData:
  access-code.txt: "SECRET-CODE-4242"
```
 
**What's happening here?**
 
- `kind: Secret` tells Kubernetes this object stores sensitive data.
- `metadata.name: hello-page-secret` — the name our pod will reference.
- `type: Opaque` means "generic secret, no special built-in format." It's the most common Secret type.
- `stringData` lets you write the secret value as plain, readable text. Kubernetes automatically base64-encodes it for storage — you don't have to encode it yourself. (There's also a `data:` field where you'd have to base64-encode the value manually; `stringData` is the easier option for humans.)
3. Save the file.
At this point your folder should contain exactly two files:
- `hello-configmap.yaml`
- `hello-secret.yaml`
---
 
## Step 4: Create the Pod Manifest
 
1. Create a new file named `hello-pod.yaml`.
2. Paste in the following content:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello-nginx-pod
  labels:
    app: hello-nginx
    environment: lab
spec:
  containers:
  - name: nginx-container
    image: nginx:1.25-alpine
    ports:
    - containerPort: 80
      name: http
    volumeMounts:
    - name: html-volume
      mountPath: /usr/share/nginx/html
      readOnly: true
    - name: secret-volume
      mountPath: /etc/secret-data
      readOnly: true
  volumes:
  - name: html-volume
    configMap:
      name: hello-page-config
  - name: secret-volume
    secret:
      secretName: hello-page-secret
```
 
**What's happening here?**
 
- The pod has **two volumes**: one built from the ConfigMap (`html-volume`), one built from the Secret (`secret-volume`).
- `html-volume` is mounted at `/usr/share/nginx/html` — the default folder nginx serves web pages from.
- `secret-volume` is mounted at `/etc/secret-data` — a completely separate folder that nginx never serves to visitors.
- Both mounts are `readOnly: true`, since the pod only needs to read this data, not change it.
3. Save the file.
Your folder now contains three files: `hello-configmap.yaml`, `hello-secret.yaml`, and `hello-pod.yaml`.
 
---
 
## Step 5: Deploy the ConfigMap and Secret
 
In the VS Code terminal, run:
 
```bash
kubectl apply -f hello-configmap.yaml
kubectl apply -f hello-secret.yaml
```
 
Expected output:
 
```
configmap/hello-page-config created
secret/hello-page-secret created
```
 
Verify they exist:
 
```bash
kubectl get configmap hello-page-config
kubectl get secret hello-page-secret
```
 
To inspect their contents:
 
```bash
kubectl describe configmap hello-page-config
kubectl describe secret hello-page-secret
```
 
> Notice that `kubectl describe secret` shows the **size** of the secret value but not the actual text — Kubernetes hides Secret contents by default in `describe` output. That's one reason Secrets are safer for sensitive data than ConfigMaps.
 
---
 
## Step 6: Deploy the Pod
 
```bash
kubectl apply -f hello-pod.yaml
```
 
Expected output:
 
```
pod/hello-nginx-pod created
```
 
Check that it's running:
 
```bash
kubectl get pods
```
 
Wait until `STATUS` shows `Running`. You can watch it live with:
 
```bash
kubectl get pods -w
```
 
(Press `Ctrl+C` to stop watching.)
 
For more detail:
 
```bash
kubectl describe pod hello-nginx-pod
```
 
---
 
## Step 7: View the Web Page
 
Use port-forwarding to access the pod from your machine:
 
```bash
kubectl port-forward hello-nginx-pod 8080:80
```
 
Now open a browser and go to:
 
```
http://localhost:8080
```
 
You should see your "Hello, Kubernetes World!" page, styled and served entirely from the ConfigMap.
 
To stop port-forwarding, press `Ctrl+C` in the terminal.
 
---
 
## Step 8: Check the Secret Inside the Pod
 
Since we mounted the Secret to `/etc/secret-data`, let's confirm it's there and readable from inside the container (but not served on the website):
 
```bash
kubectl exec hello-nginx-pod -- ls -la /etc/secret-data
kubectl exec hello-nginx-pod -- cat /etc/secret-data/access-code.txt
```
 
You should see the file `access-code.txt` and its content: `SECRET-CODE-4242`.
 
Now confirm the secret is **not** visible on the actual website by checking what nginx is serving:
 
```bash
kubectl exec hello-nginx-pod -- ls -la /usr/share/nginx/html
```
 
You'll see only `index.html` here — the secret lives in a completely separate mount path that the web server never touches.
 
---
 
## Step 9: Understanding the Configuration Flow
 
1. **ConfigMap creation** — the plain-text greeting is stored in the cluster.
2. **Secret creation** — the access code is stored in the cluster, base64-encoded at rest.
3. **Pod deployment** — the pod references both by name.
4. **Volume mounts** — Kubernetes creates two separate volumes and mounts them at two separate paths.
5. **Nginx serving** — nginx only reads from `/usr/share/nginx/html`, so only the ConfigMap content ever reaches a browser.
This separation — public config in one place, sensitive data in another, both outside the container image — is exactly why ConfigMaps and Secrets exist as distinct objects.
 
---
 
## Step 10: Experiment — Update the ConfigMap
 
1. In VS Code, open `hello-configmap.yaml`.
2. Change the heading:
```html
<h1>🎉 Updated Greeting!</h1>
```
 
3. Save the file, then reapply it:
```bash
kubectl apply -f hello-configmap.yaml
```
 
> **Note:** ConfigMap changes can take up to a minute to show up inside a running pod. For an instant refresh, restart the pod:
 
```bash
kubectl delete pod hello-nginx-pod
kubectl apply -f hello-pod.yaml
```
 
4. Port-forward again and refresh your browser to see the update.
---
 
## Step 11: View Logs
 
```bash
kubectl logs hello-nginx-pod
```
 
Follow logs live:
 
```bash
kubectl logs -f hello-nginx-pod
```
 
---
 
## Step 12: Clean Up
 
When you're finished, remove everything you created:
 
```bash
kubectl delete pod hello-nginx-pod
kubectl delete configmap hello-page-config
kubectl delete secret hello-page-secret
```
 
Verify it's all gone:
 
```bash
kubectl get pods
kubectl get configmaps
kubectl get secrets
```
 
---
 
## Common Troubleshooting
 
**Pod won't start**
```bash
kubectl describe pod hello-nginx-pod
kubectl logs hello-nginx-pod
```
 
**"ConfigMap not found" or "Secret not found" error**
 
Double-check the names match *exactly* between the pod manifest and the resource manifests:
- ConfigMap: `hello-page-config`
- Secret: `hello-page-secret`
**Page won't load in the browser**
- Confirm the pod is `Running`: `kubectl get pods`
- Confirm port-forwarding is active — look for a "Forwarding from" message in the terminal
- Check that nothing else is using port 8080 on your machine
**Secret value looks garbled when viewed with `kubectl get secret -o yaml`**
 
That's expected — Secrets are stored base64-encoded. Decode it yourself with:
```bash
kubectl get secret hello-page-secret -o jsonpath="{.data['access-code\.txt']}" | base64 --decode
```
 
---
 
## Key Concepts Learned
 
- ✅ **ConfigMap** — stores non-sensitive configuration data as key-value pairs
- ✅ **Secret** — stores sensitive data, base64-encoded at rest and hidden from casual inspection
- ✅ **Volume** — an abstraction letting containers access external data
- ✅ **Volume Mount** — attaching a volume to a specific path inside a container
- ✅ **Pod** — the smallest deployable unit in Kubernetes
---
 
## Best Practices
 
- **Naming:** Use clear, descriptive names (`hello-page-config`, `hello-page-secret`)
- **Labels:** Add labels consistently so resources are easy to select and organize
- **Separation of concerns:** Keep sensitive data in Secrets, everything else in ConfigMaps
- **Never commit real secrets to Git:** In this lab we used a fake code — in real projects, use a secrets manager or sealed secrets instead of plain YAML in version control
- **Read-only mounts:** Mount ConfigMaps and Secrets as read-only unless the app needs to write to them
---
 
## Next Steps
 
After this lab, you can explore:
 
- Using ConfigMap/Secret values as **environment variables** instead of mounted files
- Creating ConfigMaps/Secrets directly from files with `kubectl create configmap ... --from-file=`
- Exploring **Sealed Secrets** or **external secrets operators** for production-grade secret management
- Wrapping this Pod in a **Deployment** for self-healing and scaling
- Exposing the pod with a **Service**
---
 
## Quick Reference Commands
 
```bash
# Apply manifests
kubectl apply -f hello-configmap.yaml
kubectl apply -f hello-secret.yaml
kubectl apply -f hello-pod.yaml
 
# View resources
kubectl get configmaps
kubectl get secrets
kubectl get pods
kubectl describe configmap hello-page-config
kubectl describe secret hello-page-secret
kubectl describe pod hello-nginx-pod
 
# Test the application
kubectl port-forward hello-nginx-pod 8080:80
kubectl exec hello-nginx-pod -- cat /etc/secret-data/access-code.txt
 
# View logs
kubectl logs hello-nginx-pod
kubectl logs -f hello-nginx-pod
 
# Clean up
kubectl delete pod hello-nginx-pod
kubectl delete configmap hello-page-config
kubectl delete secret hello-page-secret
```
 
---
 
## Conclusion
 
🎉 Congratulations! You've built an nginx pod that pulls its content from a ConfigMap and its (fake) sensitive data from a Secret — each created as its own file in VS Code, then both mounted into one pod. This pattern of separating public config from sensitive data, and keeping both outside your application image, is one of the most widely used practices in production Kubernetes.
 
---
 
## Bonus (Optional): Combining a ConfigMap and Secret Into One File
 
You don't need to do this for the lab above — it's just here so you know it's possible. Multiple Kubernetes resources can live in a single YAML file, separated by a line with three dashes (`---`). For example, `hello-configmap.yaml` and `hello-secret.yaml` from this lab could instead be written as one file, say `combined.yaml`:
 
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: hello-page-config
  labels:
    app: hello-nginx
data:
  index.html: |
    <!DOCTYPE html>
    <html>
    <body>
        <h1>👋 Hello, Kubernetes World!</h1>
    </body>
    </html>
---
apiVersion: v1
kind: Secret
metadata:
  name: hello-page-secret
  labels:
    app: hello-nginx
type: Opaque
stringData:
  access-code.txt: "SECRET-CODE-4242"
```
 
Running `kubectl apply -f combined.yaml` would create **both** resources at once, with the exact same names and effect as the two separate files.
 
**When would you actually do this?** Mainly for small, tightly-coupled resources you always deploy together (quick demos, small internal tools). For anything bigger — or in a real team — separate files are usually easier to read, review in Git, and update independently (for example, a security team might own the Secret while developers own the ConfigMap).
 
> ⚠️ If you want to try this combined file yourself, first clean up the separate-file resources (Step 12 above) so you don't get a naming conflict, since this bonus example reuses the same resource names.