## Overview
In this lab, you will learn how to create an nginx web server pod that uses Kubernetes Secrets to store sensitive information like passwords and credentials. Secrets are similar to ConfigMaps but are specifically designed for confidential data.

## Prerequisites
- Kubernetes cluster (Minikube, Kind, or any K8s cluster)
- kubectl installed and configured
- Basic understanding of YAML syntax
- Understanding of base64 encoding (we'll cover this)

## Learning Objectives
By the end of this lab, you will:
- Understand what Secrets are and how they differ from ConfigMaps
- Create a Secret using a manifest file
- Deploy an nginx pod that uses Secrets for authentication
- Access and verify secret data in pods
- Understand base64 encoding/decoding

---

## Step 1: Create Your Working Directory

First, create a directory for this lab exercise:

```bash
mkdir nginx-secrets-lab
cd nginx-secrets-lab
```

---

## Step 2: Understanding Base64 Encoding

Kubernetes Secrets store data in base64 encoding (not encryption, just encoding). Let's create our secret values:

### On Linux/Mac:
```bash
echo -n 'secure-admin' | base64
echo -n 'MySecurePass123!' | base64
```

### On Windows PowerShell:
```powershell
[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes('secure-admin'))
[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes('MySecurePass123!'))
```

**Expected output:**
- Username: `c2VjdXJlLWFkbWlu`
- Password: `TXlTZWN1cmVQYXNzMTIzIQ==`

**Important Note:** Base64 is encoding, NOT encryption. Secrets are stored as base64 but can be easily decoded. Kubernetes provides additional security through access controls and encryption at rest (cluster configuration).

---

## Step 3: Create the Secret Manifest File

Create a file named `nginx-auth-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: nginx-basic-auth-secret
  labels:
    app: secure-nginx-app
type: Opaque
data:
  username: c2VjdXJlLWFkbWlu
  password: TXlTZWN1cmVQYXNzMTIzIQ==
```

**What's happening here?**
- `kind: Secret` - Specifies this is a Secret object
- `metadata.name` - Unique name: `nginx-basic-auth-secret`
- `type: Opaque` - Default type for arbitrary user-defined data
- `data` - Contains base64-encoded key-value pairs
- Keys: `username` and `password` (we'll use these in our pod)

**Alternative - Using stringData (easier):**

You can also create secrets without manual base64 encoding:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: nginx-basic-auth-secret
  labels:
    app: secure-nginx-app
type: Opaque
stringData:
  username: secure-admin
  password: MySecurePass123!
```

Kubernetes will automatically base64 encode the values when you apply this. For this lab, use the first version to understand the encoding process.

---

## Step 4: Create the Nginx Configuration File Secret

We'll create another secret that contains nginx configuration for basic authentication.

First, let's create the htpasswd file content. Create a file named `nginx-config-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: nginx-config-secret
  labels:
    app: secure-nginx-app
type: Opaque
stringData:
  default.conf: |
    server {
        listen 80;
        server_name localhost;
        
        location / {
            root /usr/share/nginx/html;
            index index.html;
            auth_basic "Restricted Access - Lab Environment";
            auth_basic_user_file /etc/nginx/secrets/.htpasswd;
        }
        
        location /health {
            access_log off;
            return 200 "healthy\n";
            auth_basic off;
        }
    }
  .htpasswd: |
    secure-admin:$apr1$8Q7xQ8xQ$VHJKZvKvKvKvKvKvKvKvK0
```

**What's happening here?**
- This Secret stores nginx configuration files
- `default.conf` - Custom nginx server configuration with basic auth
- `.htpasswd` - File containing username and password (simplified for lab)
- `auth_basic` - Enables HTTP Basic Authentication
- `/health` endpoint - Allows health checks without authentication

**Note:** For production, you would generate proper htpasswd hashes using tools like `htpasswd` utility.

---

## Step 5: Create an HTML Content Secret

Create a file named `nginx-html-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: nginx-html-content-secret
  labels:
    app: secure-nginx-app
type: Opaque
stringData:
  index.html: |
    <!DOCTYPE html>
    <html>
    <head>
        <title>Secure Nginx - Protected Content</title>
        <style>
            body {
                font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
                background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
                color: white;
                text-align: center;
                padding: 50px;
                margin: 0;
            }
            .container {
                background-color: rgba(255, 255, 255, 0.95);
                color: #333;
                padding: 40px;
                border-radius: 15px;
                box-shadow: 0 10px 30px rgba(0,0,0,0.3);
                max-width: 700px;
                margin: 0 auto;
            }
            h1 {
                color: #667eea;
                margin-bottom: 20px;
            }
            .secret-info {
                background-color: #f8f9fa;
                padding: 20px;
                border-left: 4px solid #667eea;
                margin: 20px 0;
                text-align: left;
            }
            .badge {
                display: inline-block;
                background-color: #28a745;
                color: white;
                padding: 5px 15px;
                border-radius: 20px;
                font-size: 14px;
                margin: 5px;
            }
            .lock-icon {
                font-size: 48px;
                margin: 20px 0;
            }
        </style>
    </head>
    <body>
        <div class="container">
            <div class="lock-icon">🔐</div>
            <h1>Secure Nginx Pod - Authentication Required!</h1>
            
            <div class="secret-info">
                <h2>✅ Successfully Authenticated</h2>
                <p>You are viewing protected content stored in a Kubernetes Secret.</p>
                <p><strong>This page demonstrates:</strong></p>
                <ul>
                    <li>Kubernetes Secrets for sensitive data</li>
                    <li>Nginx basic authentication</li>
                    <li>Secure content delivery</li>
                    <li>Volume mounting from Secrets</li>
                </ul>
            </div>
            
            <div>
                <span class="badge">Pod: secure-nginx-pod-demo</span>
                <span class="badge">Secret: nginx-basic-auth-secret</span>
                <span class="badge">Protected: Yes</span>
            </div>
            
            <p style="margin-top: 30px; font-size: 14px; color: #6c757d;">
                <strong>Lab Exercise:</strong> Working with Kubernetes Secrets
            </p>
        </div>
    </body>
    </html>
```

**What's happening here?**
- HTML content stored in a Secret (sensitive content)
- Beautiful styled page indicating successful authentication
- Shows what resources are being used

---

## Step 6: Create the Nginx Pod Manifest

Create a file named `secure-nginx-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-nginx-pod-demo
  labels:
    app: secure-nginx-app
    security: enabled
spec:
  containers:
  - name: nginx-secure-container
    image: nginx:1.25-alpine
    ports:
    - containerPort: 80
      name: http
    env:
    - name: NGINX_USER
      valueFrom:
        secretKeyRef:
          name: nginx-basic-auth-secret
          key: username
    - name: NGINX_PASSWORD
      valueFrom:
        secretKeyRef:
          name: nginx-basic-auth-secret
          key: password
    volumeMounts:
    - name: html-volume
      mountPath: /usr/share/nginx/html
      readOnly: true
    - name: config-volume
      mountPath: /etc/nginx/conf.d
      readOnly: true
    - name: auth-volume
      mountPath: /etc/nginx/secrets
      readOnly: true
  volumes:
  - name: html-volume
    secret:
      secretName: nginx-html-content-secret
  - name: config-volume
    secret:
      secretName: nginx-config-secret
      items:
      - key: default.conf
        path: default.conf
  - name: auth-volume
    secret:
      secretName: nginx-config-secret
      items:
      - key: .htpasswd
        path: .htpasswd
```

**What's happening here?**
- `metadata.name: secure-nginx-pod-demo` - Unique pod name
- `env` - Environment variables sourced from Secret using `secretKeyRef`
- Multiple volume mounts from different secrets
- `html-volume` - Serves the protected HTML content
- `config-volume` - Nginx configuration with auth settings
- `auth-volume` - Authentication credentials file
- `readOnly: true` - Best practice for security

---

## Step 7: Deploy the Secrets to Kubernetes

Apply all the Secret manifests:

```bash
kubectl apply -f nginx-auth-secret.yaml
kubectl apply -f nginx-config-secret.yaml
kubectl apply -f nginx-html-secret.yaml
```

**Expected output:**
```
secret/nginx-basic-auth-secret created
secret/nginx-config-secret created
secret/nginx-html-content-secret created
```

Verify the Secrets were created:

```bash
kubectl get secrets
```

You should see your three secrets listed.

---

## Step 8: Examine the Secrets

View basic information about a secret:

```bash
kubectl describe secret nginx-basic-auth-secret
```

**Note:** The `describe` command shows the keys but NOT the values (security feature).

To see the actual encoded data:

```bash
kubectl get secret nginx-basic-auth-secret -o yaml
```

To decode a secret value:

### On Linux/Mac:
```bash
kubectl get secret nginx-basic-auth-secret -o jsonpath='{.data.username}' | base64 --decode
```

### On Windows PowerShell:
```powershell
$encoded = kubectl get secret nginx-basic-auth-secret -o jsonpath='{.data.username}'
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encoded))
```

---

## Step 9: Deploy the Nginx Pod

Apply the pod manifest:

```bash
kubectl apply -f secure-nginx-pod.yaml
```

**Expected output:**
```
pod/secure-nginx-pod-demo created
```

Check the pod status:

```bash
kubectl get pods
```

Wait for the STATUS to show "Running":

```bash
kubectl get pods -w
```

(Press Ctrl+C to stop watching)

---

## Step 10: Verify Secret Mounting

Check that secrets are properly mounted in the container:

```bash
kubectl exec secure-nginx-pod-demo -- ls -la /etc/nginx/secrets
```

View the environment variables from secrets:

```bash
kubectl exec secure-nginx-pod-demo -- printenv | grep NGINX
```

You should see:
```
NGINX_USER=secure-admin
NGINX_PASSWORD=MySecurePass123!
```

Check the nginx configuration:

```bash
kubectl exec secure-nginx-pod-demo -- cat /etc/nginx/conf.d/default.conf
```

---

## Step 11: Test the Nginx Server with Authentication

Set up port forwarding:

```bash
kubectl port-forward secure-nginx-pod-demo 8080:80
```

### Test 1: Access without credentials (should fail)

Open a new terminal and try:

```bash
curl http://localhost:8080
```

**Expected output:**
```
<html>
<head><title>401 Authorization Required</title></head>
...
```

### Test 2: Access with correct credentials (should succeed)

```bash
curl -u secure-admin:MySecurePass123! http://localhost:8080
```

You should see the HTML content!

### Test 3: Access the health endpoint (no auth required)

```bash
curl http://localhost:8080/health
```

**Expected output:**
```
healthy
```

### Test 4: Browser Access

Open your browser and navigate to:
```
http://localhost:8080
```

You'll see a login prompt. Enter:
- **Username:** `secure-admin`
- **Password:** `MySecurePass123!`

After authentication, you'll see the protected HTML page!

---

## Step 12: Verify Secret Data Inside the Pod

Let's explore how secrets appear inside the container:

```bash
kubectl exec secure-nginx-pod-demo -- ls -la /usr/share/nginx/html
```

View the HTML file that came from the secret:

```bash
kubectl exec secure-nginx-pod-demo -- cat /usr/share/nginx/html/index.html
```

Check all mounted secret files:

```bash
kubectl exec secure-nginx-pod-demo -- find /etc/nginx/secrets -type f -exec echo {} \; -exec cat {} \;
```

---

## Step 13: Understanding Secret vs ConfigMap

| Feature | ConfigMap | Secret |
|---------|-----------|--------|
| Purpose | Non-sensitive configuration | Sensitive data (passwords, tokens, keys) |
| Encoding | Plain text | Base64 encoded |
| Size Limit | 1MB | 1MB |
| Visibility | Visible in describe | Values hidden in describe |
| Use Cases | App configs, settings | Credentials, certificates, API keys |
| Security | Standard RBAC | RBAC + encryption at rest (optional) |

---

## Step 14: Update a Secret (Advanced)

Let's update the password in the secret:

First, encode the new password:

### Windows PowerShell:
```powershell
[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes('NewSecurePass456!'))
```

Edit `nginx-auth-secret.yaml` and update the password field with the new base64 value.

Apply the updated secret:

```bash
kubectl apply -f nginx-auth-secret.yaml
```

**Important:** Changes to secrets don't automatically update environment variables in running pods. You need to restart the pod:

```bash
kubectl delete pod secure-nginx-pod-demo
kubectl apply -f secure-nginx-pod.yaml
```

For mounted volumes from secrets, changes will propagate automatically (with a delay).

---

## Step 15: View Pod Logs

Check nginx access logs:

```bash
kubectl logs secure-nginx-pod-demo
```

You should see access logs including authentication attempts.

Follow logs in real-time:

```bash
kubectl logs -f secure-nginx-pod-demo
```

Try accessing the service again and watch the logs update.

---

## Step 16: Security Best Practices

### ✅ DO:
1. **Use RBAC**: Restrict who can view/modify secrets
2. **Enable encryption at rest**: Configure etcd encryption
3. **Use read-only mounts**: Mount secrets as read-only
4. **Limit secret scope**: Create separate secrets for different purposes
5. **Use namespaces**: Isolate secrets per namespace
6. **Rotate secrets regularly**: Update credentials periodically

### ❌ DON'T:
1. **Store secrets in version control**: Never commit secrets to Git
2. **Print secrets in logs**: Avoid logging secret values
3. **Use secrets for non-sensitive data**: Use ConfigMaps instead
4. **Share secrets across namespaces**: Keep them isolated
5. **Store large files**: Secrets have a 1MB limit

---

## Step 17: Alternative Ways to Create Secrets

### From literal values (command line):
```bash
kubectl create secret generic my-db-secret \
  --from-literal=username=dbadmin \
  --from-literal=password=dbpass123
```

### From files:
```bash
echo -n 'admin' > ./username.txt
echo -n 'pass123' > ./password.txt
kubectl create secret generic my-file-secret \
  --from-file=./username.txt \
  --from-file=./password.txt
```

### From environment file:
```bash
cat <<EOF > .env
DB_USER=admin
DB_PASS=secret123
EOF
kubectl create secret generic my-env-secret --from-env-file=.env
```

---

## Step 18: Inspect Secret Permissions

Check who can access secrets:

```bash
kubectl auth can-i get secrets
kubectl auth can-i create secrets
kubectl auth can-i delete secrets
```

View secret-related RBAC rules:

```bash
kubectl get rolebindings,clusterrolebindings -A | grep secret
```

---

## Step 19: Clean Up Resources

Remove all created resources:

```bash
kubectl delete pod secure-nginx-pod-demo
kubectl delete secret nginx-basic-auth-secret
kubectl delete secret nginx-config-secret
kubectl delete secret nginx-html-content-secret
```

Verify deletion:

```bash
kubectl get pods
kubectl get secrets
```

---

## Common Troubleshooting

### Issue: Pod can't find the secret
**Error:** `Secret "nginx-basic-auth-secret" not found`

**Solution:**
```bash
kubectl get secrets  # Verify secret exists
kubectl describe pod secure-nginx-pod-demo  # Check events
```

### Issue: Authentication fails even with correct credentials
**Solution:**
```bash
kubectl exec secure-nginx-pod-demo -- cat /etc/nginx/secrets/.htpasswd
kubectl logs secure-nginx-pod-demo  # Check nginx logs
```

### Issue: Secret values not updating in pod
**Solution:**
- For environment variables: Restart the pod
- For volume mounts: Wait 1-2 minutes for propagation

### Issue: Cannot decode secret
**Solution:**
```bash
# Verify secret exists and has data
kubectl get secret nginx-basic-auth-secret -o yaml
# Use correct base64 decode command for your OS
```

---

## Key Concepts Learned

✅ **Secret**: Kubernetes object for storing sensitive information  
✅ **Base64 Encoding**: Method to encode binary data as text  
✅ **secretKeyRef**: Referencing secret values in environment variables  
✅ **Secret Volume**: Mounting secret data as files in containers  
✅ **Basic Authentication**: HTTP authentication using username/password  
✅ **Security Best Practices**: Proper handling of sensitive data  

---

## Understanding the Complete Flow

```
1. Create Secrets (base64 encoded)
   ↓
2. Secrets stored in etcd (Kubernetes database)
   ↓
3. Pod references Secrets in manifest
   ↓
4. Kubelet retrieves Secrets for the pod
   ↓
5. Secrets mounted as:
   - Environment variables (decoded)
   - Files in volumes (decoded)
   ↓
6. Application uses Secret data
   ↓
7. Nginx enforces authentication
```

---

## Quick Reference Commands

```bash
# Create secrets
kubectl apply -f nginx-auth-secret.yaml
kubectl apply -f nginx-config-secret.yaml
kubectl apply -f nginx-html-secret.yaml

# Create pod
kubectl apply -f secure-nginx-pod.yaml

# View secrets
kubectl get secrets
kubectl describe secret nginx-basic-auth-secret
kubectl get secret nginx-basic-auth-secret -o yaml

# Decode secret (PowerShell)
$encoded = kubectl get secret nginx-basic-auth-secret -o jsonpath='{.data.username}'
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encoded))

# Test application
kubectl port-forward secure-nginx-pod-demo 8080:80
curl -u secure-admin:MySecurePass123! http://localhost:8080

# Debug
kubectl exec secure-nginx-pod-demo -- printenv | grep NGINX
kubectl exec secure-nginx-pod-demo -- ls -la /etc/nginx/secrets
kubectl logs secure-nginx-pod-demo

# Clean up
kubectl delete pod secure-nginx-pod-demo
kubectl delete secret nginx-basic-auth-secret nginx-config-secret nginx-html-content-secret
```

---

## Real-World Use Cases

1. **Database Credentials**: Store DB username/password
2. **API Keys**: Store third-party service API keys
3. **TLS Certificates**: Store SSL/TLS certificates for HTTPS
4. **SSH Keys**: Store private keys for secure connections
5. **OAuth Tokens**: Store authentication tokens
6. **Registry Credentials**: Store Docker registry credentials

---

## Next Steps

After completing this lab, explore:
- **TLS Secrets**: For HTTPS encryption
- **External Secrets Operator**: Sync secrets from external vaults
- **Sealed Secrets**: Encrypt secrets for Git storage
- **HashiCorp Vault**: Enterprise secret management
- **RBAC**: Role-based access control for secrets
- **Pod Security Policies**: Enforce security standards

---

## Additional Resources

- **Kubernetes Secrets Documentation**: https://kubernetes.io/docs/concepts/configuration/secret/
- **Secret Best Practices**: https://kubernetes.io/docs/concepts/security/secrets-good-practices/
- **Encrypting Secret Data at Rest**: https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/

---

## Conclusion

Congratulations! 🎉 You've successfully created a secure nginx pod using Kubernetes Secrets for:
- Authentication credentials (username/password)
- Configuration files (nginx config)
- Protected content (HTML files)

You learned how to:
- Create and encode secrets
- Mount secrets as environment variables
- Mount secrets as files
- Implement basic authentication
- Follow security best practices

Secrets are a fundamental building block for secure applications in Kubernetes. Keep practicing and always remember: **Security is not optional!** 🔐

---

## Lab Completion Checklist

- [ ] Created working directory
- [ ] Understanding base64 encoding
- [ ] Created Secret manifests
- [ ] Deployed Secrets to cluster
- [ ] Created and deployed secure nginx pod
- [ ] Verified Secret mounting
- [ ] Tested authentication (successful and failed attempts)
- [ ] Explored Secret data inside pod
- [ ] Understood Secret vs ConfigMap differences
- [ ] Reviewed security best practices
- [ ] Cleaned up all resources

**Great job completing this lab!** 🚀
