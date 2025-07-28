Creating a Pod in Kubernetes is one of the foundational tasks when working with Kubernetes. A Pod is the smallest and simplest unit in the Kubernetes object model. It represents a single running process in your cluster and can contain one or more containers (usually one).

***
What is a Pod?
A Pod:

Encapsulates one or more containers (e.g., Docker containers).

Shares network and storage resources among containers.

Is ephemeral — once it dies, it is not restarted automatically unless managed by a higher-level controller like a Deployment.

***
**Step-by-Step: Creating a Pod**
We'll create a pod that runs an nginx container using a YAML manifest.

`# nginx-pod.yaml`
`apiVersion: v1               # Kubernetes API version`
`kind: Pod                    # We're creating a Pod`
`metadata:`
  `name: nginx-pod            # Name of the Pod`
`spec:`
  `containers:                # List of containers inside this Pod`
    `- name: nginx-container  # Name of the container`
      `image: nginx           # Docker image to use`
      `ports:`
        `- containerPort: 80  # Port that this container exposes`

***
<html>
<body>
<!--StartFragment--><html><head></head><body>
Field | Description
-- | --
apiVersion | Specifies the API version (v1 for core resources).
kind | The type of Kubernetes object to create — here, it's Pod.
metadata.name | The name of the Pod.
spec.containers | A list of containers (you can have multiple).
image | The Docker image to run in the container (nginx here).
containerPort | The port the container exposes (e.g., port 80 for web servers).

</body></html><!--EndFragment-->
</body>
</html>


