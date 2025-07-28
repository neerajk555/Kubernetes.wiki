# • Kubernetes Namespaces

## ◦ What are Namespaces?

Namespaces in Kubernetes are a way to divide cluster resources between multiple users or teams. They provide a mechanism for isolating groups of resources within the same cluster.

Namespaces are useful in environments with many users spread across multiple teams or projects. They help to:
- Avoid name collisions
- Apply access control (RBAC)
- Set resource limits per namespace
- Simplify resource organization

By default, Kubernetes includes the following namespaces:
- `default` — the default namespace for objects without a specified namespace
- `kube-system` — for Kubernetes system components
- `kube-public` — readable by all users (mostly for cluster info)
- `kube-node-lease` — for node heartbeats

---

## ◦ Namespace Example

You can create a namespace using a YAML file:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev-team
```
Apply it with: `kubectl apply -f namespace.yaml` 

Or create it directly via command: `kubectl create namespace dev-team`


***

## Pod Example with Namespace

Here is an example of a Pod definition that uses the dev-team namespace:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: dev-team
spec:
  containers:
  - name: nginx
    image: nginx
```

Apply it using:`kubectl apply -f nginx-pod.yaml`

To check Pods in a specific namespace: `kubectl get pods -n dev-team`

To switch the default namespace for your kubectl context: `kubectl config set-context --current --namespace=dev-team`

