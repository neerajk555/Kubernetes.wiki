## 1. Goal of This Lab

By the end of this lab, you will:
- Understand what Minikube is and why it's useful for learning Kubernetes
- Install and configure Minikube on Ubuntu (including all dependencies)
- Start, stop, and manage a local Kubernetes cluster
- Deploy your first applications to Minikube
- Use essential `kubectl` commands for cluster management
- Understand Minikube-specific features (addons, dashboard, port-forwarding)
- Troubleshoot common Minikube issues on Ubuntu
- Know best practices for development workflows with Minikube

---

## 2. What is Minikube?

**Minikube Explained:**
Minikube is like having a "mini Kubernetes cluster" running on your laptop. Instead of needing multiple servers (like in production), Minikube creates a single-node Kubernetes cluster that runs inside a virtual machine or container on your local machine.

**Real-world analogy:**
- **Production Kubernetes** = Large office building with multiple floors, departments, security, IT infrastructure
- **Minikube** = Small home office that has all the same functionality but scaled down for one person

**Why use Minikube?**
- **Learning**: Practice Kubernetes without expensive cloud costs
- **Development**: Test your applications locally before deploying to production
- **Experimentation**: Try new Kubernetes features safely
- **Offline work**: No internet required once installed
- **Fast iteration**: Quick setup/teardown for testing

**Minikube vs Other Options:**
| Tool | Best For | Pros | Cons |
|------|----------|------|------|
| **Minikube** | Learning, local development | Easy setup, full K8s features, good docs | Single node only |
| **Kind** | CI/CD, testing | Lightweight, multi-node support | More complex setup |
| **k3s** | Edge computing, production | Very lightweight, production-ready | Different from standard K8s |
| **Docker Desktop** | Mac/Windows users | Integrated with Docker | Limited to Docker ecosystem |

---

## 3. Prerequisites & System Requirements

### 3.1 Ubuntu System Requirements

**Minimum Requirements:**
- Ubuntu 18.04+ (20.04 LTS or 22.04 LTS recommended)
- 2 CPUs (4 recommended)
- 4GB RAM (8GB recommended)
- 20GB free disk space
- Internet connection for initial setup

**Check your system:**
```bash
# Check Ubuntu version
lsb_release -a

# Check CPU cores
nproc

# Check available RAM (should show at least 4GB)
free -h

# Check disk space (need at least 20GB free)
df -h /

# Check if virtualization is enabled (should show flags)
grep -E 'vmx|svm' /proc/cpuinfo
```

### 3.2 Required Knowledge

**What you should know:**
- Basic Linux command line (cd, ls, sudo, apt)
- What containers and Docker are (conceptually)
- Basic understanding of what Kubernetes does

**What you'll learn in this lab:**
- How to install and configure Minikube
- Kubernetes basics through hands-on practice
- Essential kubectl commands
- How to deploy applications

---

## 4. Installation Process (Step-by-Step)

### 4.1 Update Ubuntu System

**Why this matters:** Ensure you have the latest security patches and package information.

```bash
# Update package information
sudo apt update

# Upgrade existing packages (optional but recommended)
sudo apt upgrade -y

# Install essential tools we'll need
sudo apt install -y curl wget apt-transport-https ca-certificates gnupg lsb-release
```

### 4.2 Install Docker (Container Runtime)

**What is Docker's role?**
Minikube needs a "container runtime" to run containers inside the Kubernetes cluster. Think of Docker as the engine that actually runs your application containers.

**Option 1: Install Docker CE (Recommended)**
```bash
# Remove any old Docker versions
sudo apt remove docker docker-engine docker.io containerd runc 2>/dev/null || true

# Add Docker's official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Add Docker repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package index
sudo apt update

# Install Docker
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Add your user to docker group (avoid using sudo with docker commands)
sudo usermod -aG docker $USER

# Apply group membership (or logout/login)
newgrp docker

# Test Docker installation
docker --version
docker run hello-world
```

**⚠️ Important:** If `docker run hello-world` fails with permission errors, you may need to logout and login again for group membership to take effect.

### 4.3 Install kubectl (Kubernetes CLI)

**What is kubectl?**
kubectl is your command-line tool for talking to Kubernetes clusters. It's like a remote control for Kubernetes - you use it to deploy apps, check status, debug issues, etc.

```bash
# Download kubectl binary
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Make it executable
chmod +x kubectl

# Move to PATH location
sudo mv kubectl /usr/local/bin/

# Verify installation
kubectl version --client

# Enable kubectl autocompletion (makes commands easier)
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -o default -F __start_kubectl k' >> ~/.bashrc
source ~/.bashrc
```

### 4.4 Install Minikube

**Step-by-step Minikube installation:**
```bash
# Download latest Minikube binary
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

# Make it executable
chmod +x minikube

# Move to PATH location
sudo mv minikube /usr/local/bin/

# Verify installation
minikube version

# Enable Minikube autocompletion
echo 'source <(minikube completion bash)' >> ~/.bashrc
source ~/.bashrc
```

### 4.5 Verify Complete Installation

**Test all components:**
```bash
# Check Docker
echo "=== Docker Version ==="
docker --version
docker info | grep "Server Version"

# Check kubectl
echo "=== kubectl Version ==="
kubectl version --client

# Check Minikube
echo "=== Minikube Version ==="
minikube version

# Check system resources
echo "=== System Resources ==="
echo "CPUs: $(nproc)"
echo "RAM: $(free -h | grep '^Mem:' | awk '{print $2}')"
echo "Disk: $(df -h / | awk 'NR==2{print $4}' | sed 's/G/ GB/')"
```

---

## 5. Starting Your First Minikube Cluster

### 5.1 Basic Cluster Startup

**Understanding the startup process:**
When you start Minikube, it:
1. Downloads a Kubernetes VM image (first time only)
2. Creates a virtual machine with Kubernetes installed
3. Configures kubectl to connect to this cluster
4. Starts all Kubernetes components

```bash
# Start Minikube with default settings
minikube start

# What you'll see:
# 😄  minikube v1.32.0 on Ubuntu 22.04
# ✨  Automatically selected the docker driver
# 📌  Using Docker driver with root privileges
# 👍  Starting control plane node minikube in cluster minikube
# 🚜  Pulling base image ...
# 💾  Downloading Kubernetes v1.28.3 preload ...
# 🔥  Creating docker container (CPUs=2, Memory=4000MB) ...
# 🐳  Preparing Kubernetes v1.28.3 on Docker 24.0.6 ...
#     ▪ Generating certificates and keys ...
#     ▪ Booting up control plane ...
#     ▪ Configuring RBAC rules ...
# 🔗  Configuring bridge CNI (Container Networking Interface) ...
# 🔎  Verifying Kubernetes components...
# 🌟  Enabled addons: storage-provisioner, default-storageclass
# 🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
```

### 5.2 Advanced Startup Options

**Customize your cluster:**
```bash
# Stop current cluster if running
minikube stop

# Start with custom resources (recommended for development)
minikube start --cpus=4 --memory=6144 --disk-size=50g --driver=docker

# Start with specific Kubernetes version
minikube start --kubernetes-version=v1.28.3

# Start with specific container runtime
minikube start --container-runtime=containerd
```

**Startup Options Explained:**
- `--cpus`: Number of CPU cores (default: 2)
- `--memory`: RAM in MB (default: 4000MB = 4GB)
- `--disk-size`: Virtual disk size (default: 20GB)
- `--driver`: Virtualization driver (docker, virtualbox, kvm2, etc.)
- `--kubernetes-version`: Specific K8s version to install

### 5.3 Verify Cluster is Working

**Essential verification steps:**
```bash
# Check Minikube status
minikube status

# Check cluster info
kubectl cluster-info

# List all nodes (should show one node named "minikube")
kubectl get nodes -o wide

# Check system pods (Kubernetes core components)
kubectl get pods -n kube-system

# Check if kubectl is configured correctly
kubectl config current-context
```

**What healthy output looks like:**
```bash
# minikube status should show:
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured

# kubectl get nodes should show:
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   1m    v1.28.3
```

---

## 6. Basic Minikube Operations

### 6.1 Cluster Lifecycle Management

**Start, stop, and manage your cluster:**
```bash
# Check current status
minikube status

# Start the cluster (if stopped)
minikube start

# Stop the cluster (preserves data)
minikube stop

# Pause the cluster (faster than stop/start)
minikube pause
minikube unpause

# Delete the cluster completely (removes all data)
minikube delete

# Get cluster information
minikube profile list
```

### 6.2 Resource Monitoring

**Check what's happening in your cluster:**
```bash
# Check Minikube resource usage
minikube ssh -- top
minikube ssh -- df -h

# Monitor cluster resources
kubectl top nodes
kubectl top pods --all-namespaces

# Check cluster events
kubectl get events --all-namespaces --sort-by='.lastTimestamp'
```

### 6.3 Accessing the Cluster

**Different ways to interact with your cluster:**
```bash
# SSH into the Minikube VM
minikube ssh

# Inside the VM, you can:
# - Check Docker containers: docker ps
# - Check system logs: sudo journalctl -u kubelet
# - Check file system: ls /var/lib/kubelet/

# Exit SSH session
exit

# Get Minikube VM IP address
minikube ip

# Access Docker daemon inside Minikube (advanced)
eval $(minikube docker-env)
docker ps  # Shows containers inside Minikube
```

---

## 7. Your First Application Deployment

### 7.1 Deploy a Simple Web Application

**Let's deploy nginx web server:**
```bash
# Create a deployment
kubectl create deployment hello-nginx --image=nginx:1.25.1

# Check if deployment was created
kubectl get deployments

# Check if pods are running
kubectl get pods

# Get more details about the deployment
kubectl describe deployment hello-nginx
```

**What just happened?**
1. Kubernetes pulled the nginx:1.25.1 Docker image
2. Created a Deployment object that manages nginx pods
3. Created a ReplicaSet that ensures 1 nginx pod is always running
4. Started a Pod running the nginx container

### 7.2 Expose the Application

**Make your app accessible:**
```bash
# Expose the deployment as a service
kubectl expose deployment hello-nginx --type=NodePort --port=80

# Check the service
kubectl get services

# Get the service URL (Minikube-specific command)
minikube service hello-nginx --url

# Open in browser (if you have a GUI)
minikube service hello-nginx
```

**Understanding Service Types:**
- **ClusterIP**: Only accessible from inside cluster (default)
- **NodePort**: Accessible from outside cluster via node IP:port
- **LoadBalancer**: Uses external load balancer (needs cloud provider)
- **ExternalName**: Maps to external DNS name

### 7.3 Scale Your Application

**Add more replicas:**
```bash
# Scale to 3 replicas
kubectl scale deployment hello-nginx --replicas=3

# Watch pods being created
kubectl get pods -w

# Press Ctrl+C to stop watching

# Check final state
kubectl get pods -o wide
kubectl get deployment hello-nginx
```

### 7.4 Update Your Application

**Rolling update example:**
```bash
# Update to newer nginx version
kubectl set image deployment/hello-nginx nginx=nginx:1.25.2

# Watch the update process
kubectl rollout status deployment/hello-nginx

# Check rollout history
kubectl rollout history deployment/hello-nginx

# Rollback if needed
kubectl rollout undo deployment/hello-nginx
```

---

## 8. Essential Minikube Features

### 8.1 Kubernetes Dashboard

**Web-based cluster management UI:**
```bash
# Enable dashboard addon
minikube addons enable dashboard

# Start dashboard (opens in browser)
minikube dashboard

# Get dashboard URL without opening browser
minikube dashboard --url
```

**What you can do in the dashboard:**
- View all cluster resources visually
- Deploy applications using forms
- Check pod logs and resource usage
- Monitor cluster health
- Debug issues with point-and-click interface

### 8.2 Useful Addons

**Enable additional Minikube features:**
```bash
# List available addons
minikube addons list

# Enable commonly useful addons
minikube addons enable ingress          # For HTTP routing
minikube addons enable metrics-server   # For resource monitoring
minikube addons enable registry         # Local Docker registry
minikube addons enable storage-provisioner  # For persistent volumes

# Check addon status
minikube addons list | grep enabled
```

**Popular Addons Explained:**
- **dashboard**: Web UI for cluster management
- **ingress**: HTTP/HTTPS routing to services
- **metrics-server**: Enables `kubectl top` commands
- **registry**: Local Docker registry for custom images
- **storage-provisioner**: Dynamic storage allocation

### 8.3 Port Forwarding

**Access applications without services:**
```bash
# Forward local port to pod
kubectl port-forward pod/<pod-name> 8080:80

# Forward local port to service
kubectl port-forward service/hello-nginx 8080:80

# Test in another terminal
curl http://localhost:8080

# Stop port forwarding with Ctrl+C
```

### 8.4 Working with Docker Images

**Use Minikube's Docker daemon:**
```bash
# Configure shell to use Minikube's Docker
eval $(minikube docker-env)

# Build images inside Minikube (they'll be available to Kubernetes)
docker build -t my-app:v1 .

# List images available to Minikube
docker images

# Reset to host Docker daemon
eval $(minikube docker-env -u)
```

---

## 9. Troubleshooting Common Issues

### 9.1 Startup Problems

**Minikube won't start:**
```bash
# Check system resources
free -h
df -h

# Check Docker is running
sudo systemctl status docker

# Start Docker if stopped
sudo systemctl start docker

# Delete and recreate cluster
minikube delete
minikube start

# Check Minikube logs
minikube logs
```

### 9.2 Network Issues

**Can't access services:**
```bash
# Check if service exists
kubectl get services

# Check service endpoints
kubectl get endpoints

# Check if pods are running
kubectl get pods

# Get service URL
minikube service <service-name> --url

# Check Minikube IP
minikube ip
```

### 9.3 Resource Issues

**Performance problems:**
```bash
# Check resource usage
kubectl top nodes
kubectl top pods --all-namespaces

# Increase Minikube resources
minikube stop
minikube delete
minikube start --cpus=4 --memory=8192

# Clean up unused resources
kubectl delete deployment <unused-deployments>
docker system prune
```

### 9.4 Docker Issues

**Docker-related problems:**
```bash
# Check if user is in docker group
groups $USER

# Add user to docker group if missing
sudo usermod -aG docker $USER
newgrp docker

# Restart Docker service
sudo systemctl restart docker

# Check Docker logs
sudo journalctl -u docker.service
```

---

## 10. Development Workflow Best Practices

### 10.1 Efficient Development Cycle

**Recommended workflow:**
```bash
# 1. Start Minikube with adequate resources
minikube start --cpus=4 --memory=6144

# 2. Enable useful addons
minikube addons enable dashboard
minikube addons enable ingress
minikube addons enable metrics-server

# 3. Use kubectl efficiently
alias k=kubectl
export do="--dry-run=client -o yaml"  # For generating YAML

# 4. Use namespace for isolation
kubectl create namespace dev
kubectl config set-context --current --namespace=dev
```

### 10.2 Performance Tips

**Make Minikube faster:**
```bash
# Use pause instead of stop for quick breaks
minikube pause    # When taking a break
minikube unpause  # When resuming work

# Allocate more resources for better performance
minikube start --cpus=4 --memory=8192 --disk-size=50g

# Use SSD storage if available
minikube start --disk-size=50g

# Enable Kubernetes feature gates for testing
minikube start --feature-gates="SomeFeature=true"
```

### 10.3 Cleanup and Maintenance

**Keep your environment clean:**
```bash
# Regular cleanup
docker system prune -f
minikube ssh -- docker system prune -f

# Remove unused deployments
kubectl delete deployment <unused-deployment>

# Clean up completed pods
kubectl delete pods --field-selector=status.phase=Succeeded

# Reset cluster when needed
minikube delete
minikube start
```

---

## 11. Learning Exercises

### 11.1 Basic Exercises

Try these to practice:

**Exercise 1: Deploy multiple applications**
```bash
# Deploy different applications
kubectl create deployment web1 --image=nginx:1.25.1
kubectl create deployment web2 --image=httpd:2.4
kubectl create deployment api --image=node:18-alpine

# Expose them with different service types
kubectl expose deployment web1 --port=80 --type=NodePort
kubectl expose deployment web2 --port=80 --type=ClusterIP
```

**Exercise 2: Practice scaling and updates**
```bash
# Scale applications
kubectl scale deployment web1 --replicas=3

# Update application image
kubectl set image deployment/web1 nginx=nginx:1.25.2

# Monitor the update
kubectl rollout status deployment/web1
```

**Exercise 3: Explore the cluster**
```bash
# List all resources
kubectl get all --all-namespaces

# Check resource usage
kubectl top nodes
kubectl top pods --all-namespaces

# Access logs
kubectl logs deployment/web1
```

### 11.2 Intermediate Challenges

**Challenge 1: Create a complete application stack**
- Deploy a database (MySQL or PostgreSQL)
- Deploy a web application that connects to the database
- Create services to connect them
- Use ConfigMaps for database configuration

**Challenge 2: Practice troubleshooting**
- Deliberately break something (wrong image name, missing service)
- Use kubectl commands to diagnose and fix the issue

**Challenge 3: Explore addons**
- Enable the ingress addon
- Create an Ingress resource to route traffic
- Set up monitoring with metrics-server

---

## 12. Cleanup and Next Steps

### 12.1 Clean Shutdown

**When you're done with the lab:**
```bash
# Delete all deployments and services you created
kubectl delete deployment hello-nginx web1 web2 api
kubectl delete service hello-nginx web1

# Or delete everything in a namespace
kubectl delete all --all -n dev

# Stop Minikube (preserves cluster for later)
minikube stop

# Or delete completely (removes everything)
minikube delete
```

### 12.2 What You've Learned

**Congratulations! You now know how to:**
- ✅ Install and configure Minikube on Ubuntu
- ✅ Start and manage a local Kubernetes cluster
- ✅ Deploy applications using kubectl
- ✅ Scale and update applications
- ✅ Use Minikube-specific features (dashboard, addons, port-forwarding)
- ✅ Troubleshoot common issues
- ✅ Follow development best practices

### 12.3 Next Steps

**Continue your Kubernetes journey:**

1. **Learn more kubectl commands**: Try the Kubernetes YAML lab
2. **Explore Kubernetes concepts**: Study Pods, Services, Deployments in detail
3. **Practice with real applications**: Deploy multi-tier applications
4. **Learn about persistent storage**: Use volumes and persistent volume claims
5. **Study networking**: Understand how Services and Ingress work
6. **Try production tools**: Eventually move to managed Kubernetes (EKS, GKE, AKS)

### 12.4 Useful Resources

**Documentation and Learning:**
- [Official Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [Kubernetes Official Tutorials](https://kubernetes.io/docs/tutorials/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

**Practice Platforms:**
- [Katacoda Kubernetes Scenarios](https://www.katacoda.com/courses/kubernetes)
- [Play with Kubernetes](https://labs.play-with-k8s.com/)

---

**🎉 Happy Kubernetes Learning!** 

You now have a fully functional local Kubernetes environment for learning and development. Remember: the best way to learn Kubernetes is by doing - so keep experimenting, breaking things, and fixing them. That's how you become proficient!

**💡 Pro Tip**: Keep this lab handy as a reference. Every Kubernetes expert started exactly where you are now - with a local cluster and curiosity to learn more.