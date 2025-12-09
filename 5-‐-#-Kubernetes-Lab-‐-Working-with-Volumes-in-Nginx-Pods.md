## Overview
In this lab, you'll learn how to create a basic nginx Pod with persistent storage using Kubernetes Volumes. This is essential for applications that need to store data that persists beyond the container's lifecycle.

## What are Kubernetes Volumes?
**Volumes** are directories accessible to containers in a Pod. Unlike container filesystems which are ephemeral (lost when container restarts), volumes persist data.

### Why Use Volumes?
- ✅ **Data persistence** - Survives container restarts
- ✅ **Share data** - Multiple containers in a Pod can share data
- ✅ **External storage** - Use cloud storage, NFS, local disks
- ✅ **Configuration** - Mount config files into containers
- 🎯 **Essential** - For databases, logs, and stateful applications

## Volume Types We'll Cover
1. **emptyDir** - Temporary storage, deleted when Pod is removed
2. **hostPath** - Mounts a directory from the node's filesystem
3. **PersistentVolume (PV) & PersistentVolumeClaim (PVC)** - Production-ready persistent storage

## Prerequisites
- Kubernetes cluster (minikube, kind, or any K8s cluster)
- kubectl CLI installed and configured
- Basic understanding of Pods and YAML syntax

---

## Lab Architecture

```
┌─────────────────────────────────────────────────────┐
│              Kubernetes Node                         │
│                                                      │
│  ┌────────────────────────────────────────────────┐ │
│  │           nginx-storage-pod                    │ │
│  │                                                │ │
│  │  ┌──────────────────────────────────────────┐ │ │
│  │  │   nginx-storage-container                │ │ │
│  │  │                                          │ │ │
│  │  │   /usr/share/nginx/html ← Volume Mount  │ │ │
│  │  └──────────────────┬───────────────────────┘ │ │
│  │                     │                          │ │
│  │                     ▼                          │ │
│  │         ┌─────────────────────┐                │ │
│  │         │   Volume (emptyDir) │                │ │
│  │         │   html-volume       │                │ │
│  │         └─────────────────────┘                │ │
│  └────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

---

## Part 1: Using emptyDir Volume

### What is emptyDir?
- Created when Pod is assigned to a node
- Initially empty (hence the name)
- Deleted when Pod is removed from node
- **Use case:** Temporary files, cache, sharing data between containers

---

### Step 1: Verify Your Kubernetes Cluster

```bash
kubectl cluster-info
kubectl get nodes
```

---

### Step 2: Create nginx Pod with emptyDir Volume

Create a file named `nginx-emptydir-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-storage-pod
  labels:
    app: nginx-storage
    type: volume-demo
spec:
  containers:
  - name: nginx-storage-container
    image: nginx:1.25.3
    ports:
    - containerPort: 80
      name: http
    volumeMounts:
    - name: html-volume
      mountPath: /usr/share/nginx/html
  volumes:
  - name: html-volume
    emptyDir: {}
```

**Understanding the Manifest:**

#### Container Section with Volume Mount
```yaml
volumeMounts:
- name: html-volume            # References volume name below
  mountPath: /usr/share/nginx/html  # Where to mount in container
```

#### Volumes Section
```yaml
volumes:
- name: html-volume   # Volume name
  emptyDir: {}        # Volume type (initially empty directory)
```

**💡 Key Concept:** `volumeMounts` in container spec connects to `volumes` in Pod spec by name!

**The Flow:**
1. Kubernetes creates an empty directory (`html-volume`)
2. Mounts it to `/usr/share/nginx/html` in the container
3. This is where nginx serves files from!

---

### Step 3: Deploy the Pod

```bash
kubectl apply -f nginx-emptydir-pod.yaml
```

**Expected Output:**
```
pod/nginx-storage-pod created
```

**Verify:**
```bash
kubectl get pods
```

**Expected Output:**
```
NAME                READY   STATUS    RESTARTS   AGE
nginx-storage-pod   1/1     Running   0          10s
```

---

### Step 4: Inspect the Volume Mount

Check the volume is mounted:

```bash
kubectl describe pod nginx-storage-pod
```

**Look for:**
```
Containers:
  nginx-storage-container:
    ...
    Mounts:
      /usr/share/nginx/html from html-volume (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-xxxxx (ro)
Volumes:
  html-volume:
    Type:       EmptyDir (a temporary directory that shares a pod's lifetime)
    Medium:
    SizeLimit:  <unset>
```

---

### Step 5: Access the Pod (Currently Empty)

Create a test service to access nginx:

```bash
kubectl port-forward pod/nginx-storage-pod 8080:80
```

Open browser: `http://localhost:8080`

**You'll see:** `403 Forbidden` 

**Why?** Because `/usr/share/nginx/html` is empty! There's no `index.html` file.

**Press Ctrl+C to stop port-forward.**

---

### Step 6: Add Content to the Volume

Execute a shell in the Pod:

```bash
kubectl exec -it nginx-storage-pod -- /bin/bash
```

**Inside the container, run:**

```bash
# Navigate to the nginx html directory
cd /usr/share/nginx/html

# Check it's empty
ls -la

# Create a custom HTML file
echo "<h1>Hello from Kubernetes Volume!</h1>" > index.html
echo "<p>This data is stored in an emptyDir volume.</p>" >> index.html

# Verify the file
cat index.html

# Exit the container
exit
```

---

### Step 7: Access the Custom Page

Port-forward again:

```bash
kubectl port-forward pod/nginx-storage-pod 8080:80
```

Open browser: `http://localhost:8080`

**You should see:** 
```
Hello from Kubernetes Volume!
This data is stored in an emptyDir volume.
```

🎉 Success! The volume is working!

**Press Ctrl+C to stop.**

---

### Step 8: Test Volume Persistence (Container Restart)

Let's restart the container and see if data persists:

**Kill the nginx process:**
```bash
kubectl exec nginx-storage-pod -- nginx -s stop
```

**Check Pod status:**
```bash
kubectl get pods
```

**Expected Output:**
```
NAME                READY   STATUS    RESTARTS   AGE
nginx-storage-pod   1/1     Running   1          5m
```

Notice `RESTARTS: 1` - the container restarted!

**Test the page again:**
```bash
kubectl port-forward pod/nginx-storage-pod 8080:80
```

Open browser: `http://localhost:8080`

**The custom page is still there!** ✅

The emptyDir volume survived the container restart because it's at the Pod level, not container level.

---

### Step 9: Test Volume Deletion (Pod Deletion)

**Delete the Pod:**
```bash
kubectl delete pod nginx-storage-pod
```

**Recreate the Pod:**
```bash
kubectl apply -f nginx-emptydir-pod.yaml
```

**Check the page:**
```bash
kubectl port-forward pod/nginx-storage-pod 8080:80
```

Open browser: `http://localhost:8080`

**You'll see:** `403 Forbidden` again!

**Why?** Because emptyDir is deleted when the Pod is deleted. The data is **NOT persistent** across Pod deletions.

---

## Part 2: Using hostPath Volume

### What is hostPath?
- Mounts a file or directory from the **node's filesystem**
- Data persists even when Pod is deleted
- **Warning:** Only works if Pod recreated on same node
- **Use case:** Access node logs, Docker socket, development/testing

---

### Step 10: Create nginx Pod with hostPath Volume

Create a file named `nginx-hostpath-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-hostpath-pod
  labels:
    app: nginx-hostpath
    type: volume-demo
spec:
  containers:
  - name: nginx-hostpath-container
    image: nginx:1.25.3
    ports:
    - containerPort: 80
      name: http
    volumeMounts:
    - name: hostpath-volume
      mountPath: /usr/share/nginx/html
  volumes:
  - name: hostpath-volume
    hostPath:
      path: /tmp/nginx-data
      type: DirectoryOrCreate
```

**Understanding hostPath:**

```yaml
volumes:
- name: hostpath-volume
  hostPath:
    path: /tmp/nginx-data      # Directory on the node
    type: DirectoryOrCreate    # Create if doesn't exist
```

**hostPath types:**
- `DirectoryOrCreate` - Creates directory if it doesn't exist
- `Directory` - Must already exist
- `FileOrCreate` - Creates file if doesn't exist
- `File` - Must already exist

---

### Step 11: Deploy the hostPath Pod

**First, clean up previous Pod:**
```bash
kubectl delete pod nginx-storage-pod
```

**Deploy the new Pod:**
```bash
kubectl apply -f nginx-hostpath-pod.yaml
```

**Expected Output:**
```
pod/nginx-hostpath-pod created
```

**Verify:**
```bash
kubectl get pods
```

---

### Step 12: Add Data to hostPath Volume

**Access the Pod:**
```bash
kubectl exec -it nginx-hostpath-pod -- /bin/bash
```

**Inside the container:**
```bash
cd /usr/share/nginx/html

echo "<h1>Hello from hostPath Volume!</h1>" > index.html
echo "<p>This data is stored on the node's filesystem at /tmp/nginx-data</p>" >> index.html
echo "<p>It persists even when the Pod is deleted!</p>" >> index.html

cat index.html

exit
```

---

### Step 13: Test hostPath Persistence

**Access the page:**
```bash
kubectl port-forward pod/nginx-hostpath-pod 8080:80
```

Open browser: `http://localhost:8080`

**You should see the custom page!**

**Stop port-forward with Ctrl+C.**

**Now delete the Pod:**
```bash
kubectl delete pod nginx-hostpath-pod
```

**Recreate the Pod:**
```bash
kubectl apply -f nginx-hostpath-pod.yaml
```

**Wait for Pod to be ready:**
```bash
kubectl get pods --watch
```

Press Ctrl+C when Running.

**Access the page again:**
```bash
kubectl port-forward pod/nginx-hostpath-pod 8080:80
```

Open browser: `http://localhost:8080`

**The data is still there!** 🎉

The hostPath volume persisted because the data is stored on the node's filesystem at `/tmp/nginx-data`.

---

### Step 14: Verify Data on the Node (For Minikube/Kind)

**For Minikube:**
```bash
minikube ssh
cat /tmp/nginx-data/index.html
exit
```

**For Kind:**
```bash
docker exec -it kind-control-plane cat /tmp/nginx-data/index.html
```

**You can see the actual file on the node!**

---

## Part 3: Using PersistentVolume and PersistentVolumeClaim

### What are PV and PVC?

**PersistentVolume (PV):**
- Cluster resource (like a node)
- Provisioned by admin or dynamically
- Storage abstraction

**PersistentVolumeClaim (PVC):**
- Request for storage by user
- Like a Pod requesting node resources
- Binds to an available PV

**Why use PV/PVC?**
- ✅ **Production-ready** - Proper storage management
- ✅ **Portable** - Works across different storage backends
- ✅ **Decoupled** - Separates storage provisioning from consumption
- ✅ **Cloud-ready** - Integrates with AWS EBS, GCP PD, Azure Disk

---

### Step 15: Create a PersistentVolume

Create a file named `nginx-persistent-volume.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nginx-pv-storage
  labels:
    type: local
    app: nginx-pv
spec:
  storageClassName: manual
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/nginx-pv-data"
    type: DirectoryOrCreate
```

**Understanding PersistentVolume:**

```yaml
spec:
  storageClassName: manual     # Storage class name
  capacity:
    storage: 1Gi              # Size of the volume
  accessModes:
    - ReadWriteOnce           # Access mode
  hostPath:
    path: "/mnt/nginx-pv-data"  # Actual storage location
```

**Access Modes:**
- `ReadWriteOnce (RWO)` - Mounted read-write by single node
- `ReadOnlyMany (ROX)` - Mounted read-only by many nodes
- `ReadWriteMany (RWX)` - Mounted read-write by many nodes

**💡 Note:** We're using hostPath for simplicity. In production, use cloud storage (AWS EBS, GCP PD, etc.)

---

### Step 16: Create a PersistentVolumeClaim

Create a file named `nginx-pv-claim.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nginx-pvc-storage
  labels:
    app: nginx-pvc
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
```

**Understanding PersistentVolumeClaim:**

```yaml
spec:
  storageClassName: manual    # Must match PV's storageClassName
  accessModes:
    - ReadWriteOnce          # Must be compatible with PV
  resources:
    requests:
      storage: 500Mi         # Requesting 500Mi (PV has 1Gi available)
```

**💡 Key:** PVC requests storage, PV provides it. They bind based on matching criteria!

---

### Step 17: Create nginx Pod with PVC

Create a file named `nginx-pvc-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pvc-pod
  labels:
    app: nginx-pvc
    type: persistent-demo
spec:
  containers:
  - name: nginx-pvc-container
    image: nginx:1.25.3
    ports:
    - containerPort: 80
      name: http
    volumeMounts:
    - name: pvc-storage-volume
      mountPath: /usr/share/nginx/html
  volumes:
  - name: pvc-storage-volume
    persistentVolumeClaim:
      claimName: nginx-pvc-storage
```

**Understanding the Pod with PVC:**

```yaml
volumes:
- name: pvc-storage-volume
  persistentVolumeClaim:
    claimName: nginx-pvc-storage  # References the PVC
```

**The Chain:**
```
Pod → PVC (nginx-pvc-storage) → PV (nginx-pv-storage) → Actual Storage
```

---

### Step 18: Deploy PV, PVC, and Pod

**Clean up previous resources:**
```bash
kubectl delete pod nginx-hostpath-pod
```

**Create the PersistentVolume:**
```bash
kubectl apply -f nginx-persistent-volume.yaml
```

**Expected Output:**
```
persistentvolume/nginx-pv-storage created
```

**Verify PV:**
```bash
kubectl get pv
```

**Expected Output:**
```
NAME               CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   AGE
nginx-pv-storage   1Gi        RWO            Retain           Available           manual         5s
```

**Status: Available** means it's ready to be claimed!

**Create the PersistentVolumeClaim:**
```bash
kubectl apply -f nginx-pv-claim.yaml
```

**Expected Output:**
```
persistentvolumeclaim/nginx-pvc-storage created
```

**Verify PVC:**
```bash
kubectl get pvc
```

**Expected Output:**
```
NAME                STATUS   VOLUME             CAPACITY   ACCESS MODES   STORAGECLASS   AGE
nginx-pvc-storage   Bound    nginx-pv-storage   1Gi        RWO            manual         5s
```

**Status: Bound** means PVC successfully bound to PV!

**Check PV again:**
```bash
kubectl get pv
```

**Expected Output:**
```
NAME               CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                       STORAGECLASS   AGE
nginx-pv-storage   1Gi        RWO            Retain           Bound    default/nginx-pvc-storage   manual         1m
```

**Status changed to Bound** and shows which PVC claimed it!

**Create the Pod:**
```bash
kubectl apply -f nginx-pvc-pod.yaml
```

**Expected Output:**
```
pod/nginx-pvc-pod created
```

**Verify:**
```bash
kubectl get pods
```

---

### Step 19: Add Data to PersistentVolume

**Access the Pod:**
```bash
kubectl exec -it nginx-pvc-pod -- /bin/bash
```

**Inside the container:**
```bash
cd /usr/share/nginx/html

echo "<h1>Hello from PersistentVolume!</h1>" > index.html
echo "<p>This data is stored in a PersistentVolume (PV)</p>" >> index.html
echo "<p>Accessed through a PersistentVolumeClaim (PVC)</p>" >> index.html
echo "<p>This is production-ready persistent storage!</p>" >> index.html

cat index.html

exit
```

---

### Step 20: Test PVC Persistence

**Access the page:**
```bash
kubectl port-forward pod/nginx-pvc-pod 8080:80
```

Open browser: `http://localhost:8080`

**You should see the custom page!**

**Press Ctrl+C to stop.**

**Delete the Pod (but NOT the PVC):**
```bash
kubectl delete pod nginx-pvc-pod
```

**Recreate the Pod:**
```bash
kubectl apply -f nginx-pvc-pod.yaml
```

**Wait for Pod:**
```bash
kubectl get pods --watch
```

Press Ctrl+C when Running.

**Access the page:**
```bash
kubectl port-forward pod/nginx-pvc-pod 8080:80
```

Open browser: `http://localhost:8080`

**The data is still there!** 🎉

**Why?** The PVC is still bound to the PV, which contains your data!

---

### Step 21: Inspect PV and PVC Relationship

**Describe the PVC:**
```bash
kubectl describe pvc nginx-pvc-storage
```

**Look for:**
```
Name:          nginx-pvc-storage
Namespace:     default
StorageClass:  manual
Status:        Bound
Volume:        nginx-pv-storage
Capacity:      1Gi
Access Modes:  RWO
VolumeMode:    Filesystem
Used By:       nginx-pvc-pod
```

**Describe the PV:**
```bash
kubectl describe pv nginx-pv-storage
```

**Look for:**
```
Name:            nginx-pv-storage
Capacity:        1Gi
Access Modes:    RWO
Reclaim Policy:  Retain
Status:          Bound
Claim:           default/nginx-pvc-storage
StorageClass:    manual
```

**Show the relationship:**
```bash
kubectl get pv,pvc
```

---

### Step 22: View Volume in Different Formats

**PV in YAML:**
```bash
kubectl get pv nginx-pv-storage -o yaml
```

**PVC in YAML:**
```bash
kubectl get pvc nginx-pvc-storage -o yaml
```

**Get PV capacity:**
```bash
kubectl get pv nginx-pv-storage -o jsonpath='{.spec.capacity.storage}'
```

**Get PVC status:**
```bash
kubectl get pvc nginx-pvc-storage -o jsonpath='{.status.phase}'
```

---

### Step 23: Multi-Container Pod Sharing Volume

Let's create a Pod with two containers sharing the same volume!

Create `nginx-multi-container-volume.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-shared-volume-pod
  labels:
    app: nginx-shared
    type: multi-container
spec:
  containers:
  - name: nginx-web-container
    image: nginx:1.25.3
    ports:
    - containerPort: 80
    volumeMounts:
    - name: shared-data-volume
      mountPath: /usr/share/nginx/html
  
  - name: content-writer-container
    image: busybox:latest
    command: ["/bin/sh"]
    args: ["-c", "while true; do echo '<h1>Updated at: '$(date)'</h1>' > /html/index.html; sleep 10; done"]
    volumeMounts:
    - name: shared-data-volume
      mountPath: /html
  
  volumes:
  - name: shared-data-volume
    emptyDir: {}
```

**Understanding Multi-Container Volume Sharing:**

Both containers mount the same volume:
- `nginx-web-container` mounts at `/usr/share/nginx/html`
- `content-writer-container` mounts at `/html`
- Both point to the same `shared-data-volume`!

**What happens:**
1. Writer container updates `index.html` every 10 seconds
2. Nginx serves the constantly updating file
3. They share data through the volume!

**Deploy it:**
```bash
kubectl apply -f nginx-multi-container-volume.yaml
```

**Check both containers are running:**
```bash
kubectl get pod nginx-shared-volume-pod
```

**Expected Output:**
```
NAME                     READY   STATUS    RESTARTS   AGE
nginx-shared-volume-pod  2/2     Running   0          20s
```

**Notice: 2/2** - both containers running!

**Access the page:**
```bash
kubectl port-forward pod/nginx-shared-volume-pod 8080:80
```

Open browser: `http://localhost:8080`

**Refresh the page** - the timestamp updates every 10 seconds! 🎉

**View logs from writer container:**
```bash
kubectl logs nginx-shared-volume-pod -c content-writer-container
```

---

### Step 24: Volume Size Limits with emptyDir

You can limit emptyDir size:

```yaml
volumes:
- name: cache-volume
  emptyDir:
    sizeLimit: 100Mi
```

Create `nginx-limited-volume.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-limited-volume-pod
  labels:
    app: nginx-limited
spec:
  containers:
  - name: nginx-limited-container
    image: nginx:1.25.3
    volumeMounts:
    - name: cache-volume
      mountPath: /cache
  volumes:
  - name: cache-volume
    emptyDir:
      sizeLimit: 100Mi
```

**Deploy:**
```bash
kubectl apply -f nginx-limited-volume.yaml
```

**Verify the size limit:**
```bash
kubectl describe pod nginx-limited-volume-pod | grep -A 3 "Volumes:"
```

---

### Step 25: Clean Up All Resources

**Delete Pods:**
```bash
kubectl delete pod nginx-pvc-pod
kubectl delete pod nginx-shared-volume-pod
kubectl delete pod nginx-limited-volume-pod
```

**Delete PVC:**
```bash
kubectl delete pvc nginx-pvc-storage
```

**Check PV status:**
```bash
kubectl get pv
```

**Expected Output:**
```
NAME               CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS     CLAIM                       STORAGECLASS   AGE
nginx-pv-storage   1Gi        RWO            Retain           Released   default/nginx-pvc-storage   manual         15m
```

**Status: Released** - PVC deleted but PV still exists (Reclaim Policy: Retain)

**Delete PV:**
```bash
kubectl delete pv nginx-pv-storage
```

**Verify all cleaned:**
```bash
kubectl get pods
kubectl get pvc
kubectl get pv
```

---

## Volume Types Comparison

| Volume Type | Persistence | Scope | Use Case |
|-------------|-------------|-------|----------|
| **emptyDir** | ❌ Pod lifetime only | Single Pod | Temporary cache, scratch space |
| **hostPath** | ✅ Node lifetime | Single Node | Node logs, testing, dev |
| **PV/PVC** | ✅ Cluster lifetime | Cluster-wide | Production databases, files |
| **configMap** | N/A | Cluster-wide | Configuration files |
| **secret** | N/A | Cluster-wide | Sensitive data (passwords, keys) |
| **nfs** | ✅ External | Multi-node | Shared storage |
| **awsEBS/gcePD** | ✅ Cloud | Cloud region | Production cloud storage |

---

## Common Issues and Troubleshooting

### Issue 1: PVC Stuck in Pending

**Symptom:**
```bash
kubectl get pvc
NAME                STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   AGE
nginx-pvc-storage   Pending                                      manual         2m
```

**Causes:**
1. No matching PV available
2. StorageClass mismatch
3. Access mode incompatible
4. Insufficient capacity

**Solution:**
```bash
# Check PVC details
kubectl describe pvc nginx-pvc-storage

# Check available PVs
kubectl get pv

# Look at events
kubectl get events --sort-by='.lastTimestamp'
```

### Issue 2: Pod Can't Mount Volume

**Symptom:**
Pod stuck in `ContainerCreating` or `Pending`.

**Check:**
```bash
kubectl describe pod <pod-name>
```

**Look for events like:**
```
Warning  FailedMount  Unable to attach or mount volumes
```

**Common causes:**
- PVC not bound
- Volume already mounted (RWO on different node)
- Insufficient permissions
- hostPath directory doesn't exist (when type is `Directory`)

### Issue 3: Data Not Persisting

**Check:**
1. Volume type - emptyDir doesn't persist across Pod deletion
2. Pod recreated on different node (hostPath issue)
3. PVC deleted accidentally
4. Reclaim policy set to Delete

**Verify:**
```bash
kubectl get pv -o custom-columns=NAME:.metadata.name,RECLAIM:.spec.persistentVolumeReclaimPolicy
```

### Issue 4: Permission Denied in Container

**Symptom:**
Can't write to mounted volume.

**Solution:**
Add securityContext to Pod:
```yaml
spec:
  securityContext:
    fsGroup: 2000
  containers:
  - name: nginx
    securityContext:
      runAsUser: 1000
```

---

## Best Practices

### 1. Use PV/PVC for Production
❌ **Avoid in production:**
```yaml
volumes:
- name: data
  hostPath:
    path: /data
```

✅ **Use in production:**
```yaml
volumes:
- name: data
  persistentVolumeClaim:
    claimName: my-pvc
```

### 2. Specify Storage Classes
```yaml
spec:
  storageClassName: fast-ssd  # or gp2, standard, etc.
```

### 3. Set Resource Requests
```yaml
resources:
  requests:
    storage: 10Gi
  limits:
    storage: 20Gi  # Some storage classes support limits
```

### 4. Use Access Modes Correctly
```yaml
accessModes:
- ReadWriteOnce  # For single-node apps (databases)
- ReadOnlyMany   # For config files read by many pods
- ReadWriteMany  # For shared storage (NFS, cloud filesystems)
```

### 5. Set Reclaim Policy Appropriately
```yaml
persistentVolumeReclaimPolicy: Retain  # Keep data after PVC deletion
# or
persistentVolumeReclaimPolicy: Delete  # Auto-delete (cloud volumes)
```

### 6. Add Volume Size Limits
```yaml
emptyDir:
  sizeLimit: 1Gi  # Prevent runaway disk usage
```

---

## Quick Reference Commands

| Command | Description |
|---------|-------------|
| `kubectl get pv` | List PersistentVolumes |
| `kubectl get pvc` | List PersistentVolumeClaims |
| `kubectl describe pv <name>` | PV details |
| `kubectl describe pvc <name>` | PVC details |
| `kubectl get pv,pvc` | List both PVs and PVCs |
| `kubectl delete pvc <name>` | Delete PVC |
| `kubectl delete pv <name>` | Delete PV |
| `kubectl exec -it <pod> -- ls <path>` | List volume contents |
| `kubectl exec -it <pod> -- df -h` | Check disk usage |

---

## Practice Exercises

### Exercise 1: emptyDir with Size Limit
Create a Pod with an emptyDir volume limited to 500Mi.

### Exercise 2: Read-Only Volume
Mount a volume as read-only in the container.

**Hint:**
```yaml
volumeMounts:
- name: my-volume
  mountPath: /data
  readOnly: true
```

### Exercise 3: Multiple Volumes in One Pod
Create a Pod with both emptyDir and hostPath volumes.

### Exercise 4: ConfigMap as Volume
Create a ConfigMap and mount it as a volume.

**Hint:**
```yaml
volumes:
- name: config-volume
  configMap:
    name: my-config
```

### Exercise 5: Dynamic Provisioning
Research and implement StorageClass for dynamic PV provisioning.

---

## Real-World Scenarios

### Scenario 1: Database Storage
Use PV/PVC with Retain policy for databases like MySQL, PostgreSQL.

### Scenario 2: Log Aggregation
Use emptyDir to share logs between app container and logging sidecar.

### Scenario 3: Config Files
Use ConfigMap volumes to inject configuration without rebuilding images.

### Scenario 4: Shared Storage
Use NFS or cloud storage with ReadWriteMany for shared file access.

### Scenario 5: Cache Layer
Use emptyDir with size limits for application caching.

---

## What's Next?

After mastering Volumes, explore:

1. **StorageClasses** - Dynamic volume provisioning
2. **StatefulSets** - Stateful applications with persistent storage
3. **ConfigMaps** - Configuration management
4. **Secrets** - Sensitive data management
5. **Volume Snapshots** - Backup and restore
6. **CSI Drivers** - Container Storage Interface
7. **NFS and Cloud Storage** - Advanced storage backends

---

## Additional Resources

- [Kubernetes Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Volume Snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/)

---

## Summary

Congratulations! 🎉 You've successfully:

- ✅ Created nginx Pods with emptyDir volumes
- ✅ Used hostPath volumes for node-level persistence
- ✅ Implemented PersistentVolumes and PersistentVolumeClaims
- ✅ Shared volumes between multiple containers
- ✅ Understood volume lifecycle and persistence
- ✅ Learned volume types and their use cases
- ✅ Implemented best practices for production storage

**Key Takeaways:**
- **emptyDir** - Temporary, deleted with Pod
- **hostPath** - Node-specific, not portable
- **PV/PVC** - Production-ready, portable, recommended
- **Volume mounting** - Connects storage to container filesystem
- **Access modes** - Control how volumes are shared

You now understand how to manage persistent storage in Kubernetes! 🚀
