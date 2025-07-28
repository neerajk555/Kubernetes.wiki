🔹 Step 1: Introduction to Pods
A Pod is the smallest deployable unit in Kubernetes. It can hold one or more containers.

A Multi-Container Pod contains multiple containers that share the same network and storage.

🔹 Step 2: Working with Pods
✅ Check Kubernetes Node Status
Before deploying anything, make sure your Kubernetes worker nodes are ready.

bash
Copy
Edit
# Check node status
kubectl get nodes

# Get detailed node info
kubectl get nodes -o wide
🚀 Create a Pod
Use kubectl run to create a pod using an image from Docker Hub.

bash
Copy
Edit
# Create a pod using the amdtraining image
kubectl run my-first-pod --image=amdtraining/kubenginx:1.0.0
Note: In older versions (before v1.18), you had to add --generator=run-pod/v1.

📃 View Running Pods
bash
Copy
Edit
kubectl get pods        # List all pods
kubectl get po          # "po" is a shortcut for pods
kubectl get pods -o wide  # Show more details
🔍 What Happens When You Create a Pod?
Kubernetes creates the pod.

It pulls the Docker image (amdtraining/kubenginx:1.0.0) from Docker Hub.

It creates a container inside the pod.

It starts the container.

🛠️ Describe a Pod
Get more details about a specific pod—helpful for troubleshooting.

bash
Copy
Edit
kubectl describe pod my-first-pod
🔹 Step 3: Exposing a Pod to the Outside World (Using Services)
Pods are not accessible from outside by default. To access them, you need to expose them using a NodePort Service.

⚙️ Create a NodePort Service
bash
Copy
Edit
# Create the pod again (if not already running)
kubectl run my-first-pod --image=amdtraining/kubenginx:1.0.0

# Expose it with a NodePort service on port 80
kubectl expose pod my-first-pod --type=NodePort --port=80 --name=my-first-service
🌐 Access the App from Outside
Get the public IP of your worker node:

bash
Copy
Edit
kubectl get nodes -o wide
Get the NodePort assigned by Kubernetes:

bash
Copy
Edit
kubectl get svc
Open in browser:
http://<worker-node-public-ip>:<node-port>

⚠️ Port Mismatch Warning
If you expose a pod on a different port than the container's internal port, you must set the --target-port.

bash
Copy
Edit
# This will not work correctly:
kubectl expose pod my-first-pod --type=NodePort --port=81 --name=my-first-service2

# Correct version with target-port
kubectl expose pod my-first-pod --type=NodePort --port=81 --target-port=80 --name=my-first-service3
🔹 Step 4: Logs and Troubleshooting
📄 View Logs of a Pod
bash
Copy
Edit
# Show logs
kubectl logs my-first-pod

# Stream logs live
kubectl logs -f my-first-pod
🧠 Learn more about logging options:
https://kubernetes.io/docs/reference/kubectl/cheatsheet/

🖥️ Connect to a Running Container
bash
Copy
Edit
# Start interactive shell in the container
kubectl exec -it my-first-pod -- /bin/bash

# Inside the container, try:
ls
cd /usr/share/nginx/html
cat index.html
exit
⚡ Run Single Commands in the Pod
bash
Copy
Edit
kubectl exec -it my-first-pod env
kubectl exec -it my-first-pod ls
kubectl exec -it my-first-pod cat /usr/share/nginx/html/index.html
🔹 Step 5: Get YAML Configuration
You can output the full configuration of your resources in YAML format.

bash
Copy
Edit
# Pod YAML
kubectl get pod my-first-pod -o yaml

# Service YAML
kubectl get service my-first-service -o yaml
🔹 Step 6: Clean Up Resources
After testing, delete all the resources you created.

bash
Copy
Edit
# List everything in the default namespace
kubectl get all

# Delete services
kubectl delete svc my-first-service
kubectl delete svc my-first-service2
kubectl delete svc my-first-service3

# Delete the pod
kubectl delete pod my-first-pod

# Confirm cleanup
kubectl get all