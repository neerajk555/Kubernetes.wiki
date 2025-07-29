We will:

1. Create a simple Nginx Pod.
2. Expose it using a NodePort service.
3. Access it from outside the cluster using NodeIP:NodePort.
4. Clean up after.

***
## Step-by-Step Execution

### Step 1: Create an Nginx Pod

_Create a file named nginx-pod.yaml:_

```
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80

```

Apply it: `kubectl apply -f nginx-pod.yaml` 
Verify the pod is running: `kubectl get pods`

You should see: 

```
NAME         READY   STATUS    RESTARTS   AGE
nginx-pod    1/1     Running   0          10s
```

### Step 2: Expose the Pod Using NodePort

_Create a file named nginx-nodeport-service.yaml:_

```
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80         # Service port inside cluster
      targetPort: 80   # Container port on Pod
      nodePort: 30036  # Exposed port on Node (must be 30000-32767)

```
Apply it: `kubectl apply -f nginx-nodeport-service.yaml` 
Check service status: `kubectl get svc nginx-nodeport-service`

You’ll see something like: 

```
NAME                    TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
nginx-nodeport-service NodePort   10.96.123.45   <none>        80:30036/TCP   10s

```

### Step 3: Access the Service

Get your Node IP. If you're using:

Minikube: `minikube ip`
kind: You need to use port-forwarding or install an Ingress.
Bare-metal or cloud: Use any of the node’s public or private IPs.

Assume Node IP is 192.168.99.100. 

Now access: `curl http://192.168.99.100:30036`

Or open in browser: `http://192.168.99.100:30036`

You should see the Nginx Welcome Page.

###  Step 4: Clean-Up

```
kubectl delete svc nginx-nodeport-service
kubectl delete pod nginx-pod

```