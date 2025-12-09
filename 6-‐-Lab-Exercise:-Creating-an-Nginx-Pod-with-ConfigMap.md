## Overview
In this lab, you will learn how to create a basic nginx web server pod that uses a ConfigMap to store configuration data. This is a fundamental Kubernetes pattern for separating configuration from application code.

## Prerequisites
- Kubernetes cluster (Minikube, Kind, or any K8s cluster)
- kubectl installed and configured
- Basic understanding of YAML syntax

## Learning Objectives
By the end of this lab, you will:
- Understand what ConfigMaps are and why they're useful
- Create a ConfigMap using a manifest file
- Deploy an nginx pod that uses the ConfigMap
- Verify the configuration is correctly applied

---

## Step 1: Create Your Working Directory

First, create a directory for this lab exercise:

```bash
mkdir nginx-configmap-lab
cd nginx-configmap-lab
```

---

## Step 2: Create the ConfigMap Manifest File

A ConfigMap stores configuration data as key-value pairs. We'll create a ConfigMap that contains a custom HTML page for our nginx server.

Create a file named `my-nginx-configmap.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-nginx-content-cm
  labels:
    app: my-nginx-app
data:
  index.html: |
    <!DOCTYPE html>
    <html>
    <head>
        <title>Welcome to My Nginx Pod</title>
        <style>
            body {
                font-family: Arial, sans-serif;
                background-color: #f0f8ff;
                text-align: center;
                padding: 50px;
            }
            h1 {
                color: #2c3e50;
            }
            .info {
                background-color: #fff;
                padding: 20px;
                border-radius: 10px;
                box-shadow: 0 2px 5px rgba(0,0,0,0.1);
                max-width: 600px;
                margin: 20px auto;
            }
        </style>
    </head>
    <body>
        <h1>🚀 Welcome to My Nginx Pod!</h1>
        <div class="info">
            <h2>ConfigMap Lab Exercise</h2>
            <p>This page is served from an nginx pod running in Kubernetes.</p>
            <p>The HTML content is stored in a ConfigMap and mounted into the pod.</p>
            <p><strong>Pod Name:</strong> my-nginx-pod-demo</p>
            <p><strong>ConfigMap:</strong> my-nginx-content-cm</p>
        </div>
    </body>
    </html>
```

**What's happening here?**
- `apiVersion: v1` - ConfigMap is a core Kubernetes resource
- `kind: ConfigMap` - Specifies this is a ConfigMap object
- `metadata.name` - Unique name for this ConfigMap: `my-nginx-content-cm`
- `data` - Contains the actual configuration data (our HTML file)
- The `|` symbol allows us to write multi-line strings in YAML

---

## Step 3: Create the Pod Manifest File

Now, create a file named `my-nginx-pod.yaml` that will use the ConfigMap:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx-pod-demo
  labels:
    app: my-nginx-app
    environment: lab
spec:
  containers:
  - name: nginx-container
    image: nginx:1.25-alpine
    ports:
    - containerPort: 80
      name: http
    volumeMounts:
    - name: nginx-html-volume
      mountPath: /usr/share/nginx/html
      readOnly: true
  volumes:
  - name: nginx-html-volume
    configMap:
      name: my-nginx-content-cm
```

**What's happening here?**
- `metadata.name: my-nginx-pod-demo` - Unique name for our pod
- `spec.containers.image` - Uses nginx Alpine image (lightweight)
- `containerPort: 80` - Nginx serves HTTP on port 80
- `volumeMounts` - Tells Kubernetes where to mount the ConfigMap data inside the container
- `mountPath: /usr/share/nginx/html` - Default nginx directory for serving web content
- `volumes` - Defines a volume sourced from our ConfigMap `my-nginx-content-cm`

---

## Step 4: Deploy the ConfigMap to Kubernetes

Apply the ConfigMap manifest to your cluster:

```bash
kubectl apply -f my-nginx-configmap.yaml
```

**Expected output:**
```
configmap/my-nginx-content-cm created
```

Verify the ConfigMap was created:

```bash
kubectl get configmap my-nginx-content-cm
```

To see the actual data stored in the ConfigMap:

```bash
kubectl describe configmap my-nginx-content-cm
```

---

## Step 5: Deploy the Nginx Pod

Apply the pod manifest:

```bash
kubectl apply -f my-nginx-pod.yaml
```

**Expected output:**
```
pod/my-nginx-pod-demo created
```

---

## Step 6: Verify the Pod is Running

Check the pod status:

```bash
kubectl get pods
```

Wait until the STATUS shows "Running". You can watch the status with:

```bash
kubectl get pods -w
```

(Press Ctrl+C to stop watching)

Get detailed information about the pod:

```bash
kubectl describe pod my-nginx-pod-demo
```

---

## Step 7: Test the Nginx Server

There are several ways to test the nginx server. Let's use port-forwarding:

### Method 1: Port Forwarding

```bash
kubectl port-forward my-nginx-pod-demo 8080:80
```

Now open your web browser and navigate to:
```
http://localhost:8080
```

You should see the custom HTML page from your ConfigMap!

**To stop port-forwarding:** Press Ctrl+C in the terminal

### Method 2: Using kubectl exec

You can also test from inside the pod:

```bash
kubectl exec my-nginx-pod-demo -- curl localhost:80
```

This will display the HTML content in your terminal.

---

## Step 8: Explore the ConfigMap Mount

Let's verify that the ConfigMap is properly mounted inside the container:

```bash
kubectl exec my-nginx-pod-demo -- ls -la /usr/share/nginx/html
```

You should see the `index.html` file listed.

View the content of the file:

```bash
kubectl exec my-nginx-pod-demo -- cat /usr/share/nginx/html/index.html
```

---

## Step 9: Understanding the Configuration Flow

Here's what happens when you deploy these resources:

1. **ConfigMap Creation**: The ConfigMap stores your HTML content in the Kubernetes cluster
2. **Pod Deployment**: The pod specification references the ConfigMap
3. **Volume Mount**: Kubernetes creates a volume from the ConfigMap data
4. **File System**: The volume is mounted at `/usr/share/nginx/html` inside the container
5. **Nginx Serving**: Nginx reads the `index.html` file and serves it on port 80

---

## Step 10: Experiment - Update the ConfigMap

Let's see what happens when we update the ConfigMap content.

Edit `my-nginx-configmap.yaml` and change the heading text:

```yaml
<h1>🎉 Updated Content - ConfigMap Modified!</h1>
```

Apply the updated ConfigMap:

```bash
kubectl apply -f my-nginx-configmap.yaml
```

**Important Note:** ConfigMap updates may take time to propagate to pods (up to 1 minute). For immediate updates, you would need to restart the pod.

Restart the pod:

```bash
kubectl delete pod my-nginx-pod-demo
kubectl apply -f my-nginx-pod.yaml
```

Test again with port-forwarding to see the updated content.

---

## Step 11: View Logs

Check the nginx access logs:

```bash
kubectl logs my-nginx-pod-demo
```

Follow the logs in real-time:

```bash
kubectl logs -f my-nginx-pod-demo
```

---

## Step 12: Clean Up Resources

When you're done with the lab, clean up the resources:

```bash
kubectl delete pod my-nginx-pod-demo
kubectl delete configmap my-nginx-content-cm
```

Verify deletion:

```bash
kubectl get pods
kubectl get configmaps
```

---

## Common Troubleshooting

### Pod is not starting
```bash
kubectl describe pod my-nginx-pod-demo
kubectl logs my-nginx-pod-demo
```

### ConfigMap not found error
Ensure the ConfigMap name in the pod manifest matches the ConfigMap name exactly:
- ConfigMap name: `my-nginx-content-cm`
- Referenced in pod: `my-nginx-content-cm`

### Cannot access the webpage
- Check if the pod is running: `kubectl get pods`
- Verify port-forward is active: Look for "Forwarding from" message
- Check firewall settings on your local machine

---

## Key Concepts Learned

✅ **ConfigMap**: A Kubernetes object used to store non-confidential configuration data  
✅ **Volume**: An abstraction that allows containers to access storage  
✅ **Volume Mount**: Attaching a volume to a specific path inside a container  
✅ **Pod**: The smallest deployable unit in Kubernetes  
✅ **Manifest File**: A YAML file describing Kubernetes resources  

---

## Best Practices

1. **Naming Convention**: Use descriptive, unique names (e.g., `my-nginx-content-cm`)
2. **Labels**: Always add labels to organize and select resources
3. **Separation of Concerns**: Keep configuration separate from application code
4. **Version Control**: Store your manifest files in Git
5. **Documentation**: Add comments to complex YAML files

---

## Next Steps

After completing this lab, you can:
- Create ConfigMaps with multiple files
- Use environment variables from ConfigMaps
- Explore Secrets for sensitive data
- Deploy a Service to expose your pod
- Create a Deployment for better pod management

---

## Quick Reference Commands

```bash
# Apply manifests
kubectl apply -f my-nginx-configmap.yaml
kubectl apply -f my-nginx-pod.yaml

# View resources
kubectl get configmaps
kubectl get pods
kubectl describe configmap my-nginx-content-cm
kubectl describe pod my-nginx-pod-demo

# Test the application
kubectl port-forward my-nginx-pod-demo 8080:80
kubectl exec my-nginx-pod-demo -- curl localhost:80

# View logs
kubectl logs my-nginx-pod-demo
kubectl logs -f my-nginx-pod-demo

# Clean up
kubectl delete pod my-nginx-pod-demo
kubectl delete configmap my-nginx-content-cm
```

---

## Conclusion

Congratulations! 🎉 You've successfully created an nginx pod that uses a ConfigMap to serve custom content. This pattern is widely used in production Kubernetes environments to separate configuration from application code, making applications more portable and easier to manage.

Keep practicing and exploring more Kubernetes features!
