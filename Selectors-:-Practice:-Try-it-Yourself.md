
1. Create two pods with different labels
2. Create a service using a label selector
3. Use kubectl get endpoints to verify which pods the service sees `kubectl get endpoints backend-service`

***
Here is a full example of Kubernetes Selectors in a .yaml file format, including:

* Two Pods (pod-a, pod-b) with different labels

* A Service (backend-service) that uses a selector to target only pod-a

***

### selector-example.yaml

```
# pod-a with tier=backend
apiVersion: v1
kind: Pod
metadata:
  name: pod-a
  labels:
    app: my-app
    tier: backend
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80

---
# pod-b with tier=frontend
apiVersion: v1
kind: Pod
metadata:
  name: pod-b
  labels:
    app: my-app
    tier: frontend
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80

---
# Service selecting only tier=backend pods
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: my-app
    tier: backend
  ports:
  - port: 80
    targetPort: 80
```

***
###  Execution Steps:

1. Apply the YAML : `kubectl apply -f selector-example.yaml`
2. Check Pods : `kubectl get pods -l app=my-app`
3. Verify Service Endpoint : `kubectl get endpoints backend-service` _Output should only show pod-a's IP._
4. Port Forward (Optional Test) : `kubectl port-forward svc/backend-service 8080:80` 
5. Then open browser at: http://localhost:8080/

***
### Clean-Up Step (Delete Everything Created)

To remove the pods and service created by the example:

Option 1: Delete using the same YAML file 

`kubectl delete -f selector-example.yaml` 

Option 2: Delete manually by resource name : 

```
kubectl delete pod pod-a
kubectl delete pod pod-b
kubectl delete service backend-service
```

Option 3: Delete all at once by label (if you used unique labels)

```
kubectl delete pods -l app=my-app
kubectl delete service backend-service

```