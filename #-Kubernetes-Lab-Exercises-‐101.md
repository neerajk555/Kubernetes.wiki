
Welcome to the Kubernetes hands-on lab exercises! These 10 exercises will help you build practical skills with Kubernetes fundamentals.

**Prerequisites:**
- Access to a Kubernetes cluster (minikube, kind, or cloud-based)
- kubectl CLI installed and configured
- Basic understanding of containers and YAML

---

## Exercise 1: Create and Manage a Simple Pod

**Objective:** Learn to create and interact with a basic Pod.

**Tasks:**
1. Create a Pod named `webapp` using the `httpd:2.4` image
2. Verify the Pod is running
3. Get detailed information about the Pod
4. Access the Pod's logs
5. Delete the Pod

**Success Criteria:**
- Pod runs successfully
- You can view Pod details and logs
- Pod is cleanly deleted

---

## Exercise 2: Working with Multi-Container Pods

**Objective:** Understand how multiple containers work together in a single Pod.

**Tasks:**
1. Create a Pod named `multi-app` with two containers:
   - Container 1: `redis:7-alpine` named `cache`
   - Container 2: `busybox:1.36` named `logger` that runs the command: `sh -c "while true; do echo 'Logging...'; sleep 10; done"`
2. Verify both containers are running
3. Check logs from the `logger` container specifically
4. Execute a command inside the `cache` container to test redis-cli

**Success Criteria:**
- Both containers run in the same Pod
- You can access logs from individual containers
- You can exec into specific containers

---

## Exercise 3: Creating a Deployment with Replicas

**Objective:** Learn to create and scale Deployments.

**Tasks:**
1. Create a Deployment named `todo-app` with:
   - Image: `node:18-alpine`
   - Command: `sh -c "while true; do echo 'Todo app running'; sleep 30; done"`
   - 3 replicas
2. Verify all 3 Pods are running
3. Scale the Deployment to 5 replicas
4. Scale it back down to 2 replicas
5. Check the Deployment rollout status

**Success Criteria:**
- Deployment manages multiple Pod replicas
- Scaling works in both directions
- All Pods are properly labeled and managed

---

## Exercise 4: Exposing Applications with ClusterIP Service

**Objective:** Create internal Services for Pod communication.

**Tasks:**
1. Create a Deployment named `backend` with:
   - Image: `mongo:6`
   - 2 replicas
   - Port: 27017
2. Create a ClusterIP Service named `backend-service` to expose the Deployment
3. Create a test Pod using `mongo:6` image
4. From the test Pod, verify you can connect to `backend-service`

**Success Criteria:**
- Service is created with type ClusterIP
- Service endpoints point to backend Pods
- Connectivity works from another Pod

---

## Exercise 5: Exposing Applications with NodePort Service

**Objective:** Make applications accessible from outside the cluster.

**Tasks:**
1. Create a Deployment named `web-server` with:
   - Image: `tomcat:9-jdk11`
   - 2 replicas
   - Container port: 8080
2. Create a NodePort Service named `web-service` to expose the Deployment
3. Find the NodePort assigned
4. Access the application using `<NodeIP>:<NodePort>`

**Success Criteria:**
- NodePort Service is created successfully
- You can access the application from your browser or curl
- Multiple replicas are load-balanced

---

## Exercise 6: Using ConfigMaps for Configuration

**Objective:** Manage application configuration externally.

**Tasks:**
1. Create a ConfigMap named `app-config` with the following data:
   - `APP_NAME`: "MyKubernetesApp"
   - `APP_ENV`: "development"
   - `LOG_LEVEL`: "debug"
2. Create a Pod named `config-reader` using `alpine:3.18` image that:
   - Runs command: `sh -c "env | grep APP; sleep 3600"`
   - Loads all ConfigMap data as environment variables
3. Verify the environment variables are set correctly in the Pod

**Success Criteria:**
- ConfigMap is created with correct data
- Pod successfully loads ConfigMap values
- Environment variables are visible in the Pod

---

## Exercise 7: Using Secrets for Sensitive Data

**Objective:** Securely manage sensitive information.

**Tasks:**
1. Create a Secret named `db-credentials` with:
   - `username`: admin (base64 encoded)
   - `password`: SecurePass123 (base64 encoded)
2. Create a Pod named `app-with-secrets` using `postgres:15-alpine` image that:
   - Uses the Secret to set environment variables `POSTGRES_USER` and `POSTGRES_PASSWORD`
3. Verify the Pod starts successfully
4. Exec into the Pod and verify environment variables are set

**Success Criteria:**
- Secret is created (data is base64 encoded)
- Pod uses Secret values as environment variables
- Application uses the credentials successfully

---

## Exercise 8: Implementing Resource Limits

**Objective:** Learn to set resource requests and limits.

**Tasks:**
1. Create a Pod named `resource-constrained` with:
   - Image: `python:3.11-slim`
   - Command: `python -c "import time; time.sleep(3600)"`
   - Resource requests: 100m CPU, 128Mi memory
   - Resource limits: 200m CPU, 256Mi memory
2. Verify the Pod is running
3. Check the resource allocation using `kubectl describe`
4. Try to create a Pod with extremely high resource requests and observe what happens

**Success Criteria:**
- Pod runs with specified resource constraints
- You understand requests vs limits
- You can see resource allocation in Pod details

---

## Exercise 9: Rolling Updates and Rollbacks

**Objective:** Perform zero-downtime deployments and rollbacks.

**Tasks:**
1. Create a Deployment named `versioned-app` with:
   - Image: `httpd:2.4.57`
   - 3 replicas
   - Label: `version: v1`
2. Record the deployment creation
3. Update the Deployment to use image `httpd:2.4.58` (record the change)
4. Watch the rolling update in progress
5. Check the rollout history
6. Rollback to the previous version
7. Verify the rollback was successful

**Success Criteria:**
- Rolling update completes without downtime
- Rollout history is maintained
- Rollback restores previous version

---

## Exercise 10: Troubleshooting Pods and Debugging

**Objective:** Practice common debugging techniques.

**Tasks:**
1. Create a Pod named `broken-app` with:
   - Image: `mysql:8`
   - Without any required environment variables (intentionally misconfigured)
2. Observe that the Pod fails to start
3. Use `kubectl describe` to identify the problem
4. Check the Pod logs to understand the error
5. Fix the Pod by adding required environment variable `MYSQL_ROOT_PASSWORD`
6. Create another Pod that references a non-existent image and practice debugging it
7. Create a Pod with incorrect port configuration and troubleshoot

**Success Criteria:**
- You can identify why Pods fail using describe and logs
- You understand common error states (CrashLoopBackOff, ImagePullBackOff, etc.)
- You can fix configuration issues

---

## Tips for Success

- Always use `kubectl explain <resource>` to learn about resource specifications
- Use `kubectl get events` to see cluster-level events
- Practice using `-o yaml` and `-o json` flags to see full resource definitions
- Keep your YAML manifests organized and version-controlled
- Don't hesitate to delete and recreate resources while learning

## Useful Commands Reference

```bash
# Get resources
kubectl get pods
kubectl get deployments
kubectl get services

# Describe resources
kubectl describe pod <pod-name>
kubectl describe deployment <deployment-name>

# Logs
kubectl logs <pod-name>
kubectl logs <pod-name> -c <container-name>

# Execute commands
kubectl exec -it <pod-name> -- /bin/sh

# Scale
kubectl scale deployment <name> --replicas=<count>

# Delete
kubectl delete pod <pod-name>
kubectl delete deployment <deployment-name>
```

Good luck with your exercises!
