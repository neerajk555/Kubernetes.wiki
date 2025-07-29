We will:

1. Create a single NGINX Pod
2. Expose it via a LoadBalancer service
3. Access it using the external IP
4. Clean up afterward

***
_Pod YAML File — nginx-pod.yaml_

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

_LoadBalancer Service YAML — nginx-lb-service.yaml_

```
apiVersion: v1
kind: Service
metadata:
  name: nginx-lb-service
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

## Execution Steps

### Step 1: Create the NGINX Pod

`kubectl apply -f nginx-pod.yaml`

## Step 2: Expose the Pod via LoadBalancer Service

`kubectl apply -f nginx-lb-service.yaml`

### Step 3: Check if LoadBalancer got an external IP

`kubectl get svc nginx-lb-service`


### Example output (on cloud provider):

```
NAME               TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)        AGE
nginx-lb-service   LoadBalancer   10.0.220.186    35.194.81.103   80:31339/TCP   1m
```

_Wait for a minute or two if EXTERNAL-IP is <pending>_

### Step 4: Access the app
Open browser and go to:

`http://<EXTERNAL-IP>`
You should see the default NGINX welcome page.
***

## Clean-up Steps

```
kubectl delete -f nginx-lb-service.yaml
kubectl delete -f nginx-pod.yaml

```
## Minikube Note
If you're running this on Minikube or local cluster:

`minikube tunnel`

Then run:

`kubectl get svc nginx-lb-service`

Minikube will assign a reachable external IP for local testing.