# Helm Lab for Beginners: Build Your First Chart in VS Code
 
**Time needed:** about 45 minutes
**What you'll do:** write a small Helm chart by hand, install it, change it, break it on purpose, and fix it with one command.
 
> **Why write it by hand?** Running `helm create` gives you a dozen files full of advanced syntax. That is confusing on day one. In this lab you write only 4 small files, and you'll understand every line.
 
---
 
## 1. The Big Idea (2-minute read)
 
Kubernetes apps are described in YAML files. A normal app needs several of them, and every change means editing several files.
 
**Helm is a package manager for Kubernetes**, like `npm` for Node or the App Store for your phone. It lets you:
 
- install a whole app with **one command**
- change settings in **one file**
- **undo** a bad change with one command
You only need to know 4 words:
 
| Word | What it means | Everyday comparison |
|---|---|---|
| **Chart** | A folder of files that describes an app | A recipe |
| **Values** | The settings you can change (`values.yaml`) | The ingredient amounts: "2 eggs" → "3 eggs" |
| **Template** | A Kubernetes YAML file with blanks like `{{ .Values.replicaCount }}` | A form letter with blanks for the name |
| **Release** | One installed copy of a chart running in your cluster | A cake you actually baked from the recipe |
 
Here is how they fit together:
 
```
 values.yaml           templates/            Kubernetes
 (your settings)   +   (YAML with blanks) =  gets the finished YAML
 replicaCount: 2       replicas: {{ ... }}   replicas: 2
```
 
---
 
## 2. Before You Start
 
You need three tools. Check each one in the VS Code terminal.
 
### 2.1 Open VS Code and its terminal
 
1. Open VS Code.
2. Open the terminal with **Ctrl + `** (the backtick key, above Tab). On Mac use **Cmd + `**. You can also use the menu **Terminal → New Terminal**.
You will type all commands into this terminal panel at the bottom of VS Code.
 
### 2.2 Check Kubernetes is running
 
```bash
kubectl get nodes
```
 
✅ **Good:** you see a node with status `Ready`.
 
❌ **Error or "connection refused":** start your cluster first.
 
- Minikube: `minikube start`
- Docker Desktop: Settings → Kubernetes → Enable Kubernetes
### 2.3 Install Helm (skip if you already have it)
 
| Your computer | Command |
|---|---|
| Windows | `winget install Helm.Helm` (or `choco install kubernetes-helm`) |
| Mac | `brew install helm` |
| Linux | `curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 \| bash` |
 
> **Windows/Mac tip:** after installing, **close and reopen VS Code** so the terminal can find the new `helm` command.
 
Check it worked:
 
```bash
helm version --short
```
 
✅ You should see something like `v3.x.x+g...`. Any 3.x version is fine.
 
### 2.4 Optional VS Code helpers
 
- **Red squiggly lines under `{{ }}` in template files are normal.** VS Code thinks the file is plain YAML and doesn't know Helm syntax. Ignore them. `helm lint` (Part 5) is the real checker.
- Optional: install the **Kubernetes** extension (Microsoft) and **Helm Intellisense** from the Extensions panel (Ctrl+Shift+X) for nicer highlighting.
> ⚠️ **YAML golden rules**
> 1. Use **spaces, never tabs**. VS Code uses spaces by default. Look at the bottom-right bar: it should say `Spaces: 2`.
> 2. **Indentation is the structure.** One extra space can break a file. Copy the examples exactly.
 
---
 
## 3. Set Up Your Project Folder
 
### 3.1 Create the folder
 
In the terminal:
 
```bash
mkdir helm-lab
cd helm-lab
code .
```
 
`code .` reopens VS Code inside this folder. (If `code` isn't recognised, use **File → Open Folder…** and choose `helm-lab`.)
 
> If VS Code asks "Do you trust the authors?", click **Yes**.
 
Open a new terminal again (Ctrl + `). It should now be inside `helm-lab`.
 
### 3.2 Create the empty chart files
 
In the VS Code **Explorer** panel (left side, Ctrl+Shift+E), use the **New Folder** and **New File** icons to create this structure:
 
```
helm-lab/
└── hello-web/              ← New Folder (this is your chart)
    ├── Chart.yaml          ← New File
    ├── values.yaml         ← New File
    └── templates/          ← New Folder
        ├── deployment.yaml ← New File (inside templates)
        └── service.yaml    ← New File (inside templates)
```
 
**Careful with spelling:**
 
- `Chart.yaml` starts with a **capital C**.
- The folder must be called `templates` (plural, lowercase).
✅ **Checkpoint:** your Explorer panel matches the tree above. The files are still empty. That's fine.
 
---
 
## 4. Write the Chart Files
 
You'll fill the four files one at a time. For each one: **click the file, paste the code, save with Ctrl+S.**
 
### 4.1 `hello-web/Chart.yaml`: the name tag
 
```yaml
apiVersion: v2
name: hello-web
description: My first Helm chart, a simple nginx website
type: application
version: 0.1.0
appVersion: "1.25"
```
 
What each line means:
 
| Line | Meaning |
|---|---|
| `apiVersion: v2` | Always `v2` for Helm 3. Don't change it. |
| `name` | The chart's name. Must match the folder name. |
| `version` | The version of *your chart*. Bump it when you change the chart. |
| `appVersion` | The version of the *app inside* (nginx 1.25). Only informational. |
 
### 4.2 `hello-web/values.yaml`: the settings menu
 
```yaml
# How many copies (pods) of the app to run
replicaCount: 2
 
# Which container image to run
image:
  repository: nginx
  tag: "1.25"
 
# How the app is exposed inside the cluster
service:
  port: 80
```
 
This is the **only file you'll edit day to day**. Think of it as the settings menu of a video game.
 
Notice the nesting: `tag` is inside `image`, and `image` is a top-level key. You'll refer to it later as `.Values.image.tag`. Each level is separated by a dot.
 
### 4.3 `hello-web/templates/deployment.yaml`: runs your app
 
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-web
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-web
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-web
    spec:
      containers:
        - name: nginx
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80
```
 
This is a normal Kubernetes Deployment, except for **three kinds of blanks**:
 
| Blank | Where Helm gets it | Example result |
|---|---|---|
| `{{ .Values.replicaCount }}` | `replicaCount` in **values.yaml** | `2` |
| `{{ .Values.image.repository }}:{{ .Values.image.tag }}` | `image.repository` and `image.tag` in **values.yaml** | `nginx:1.25` |
| `{{ .Release.Name }}` | the **name you choose at install time** | `my-site` |
 
Reading `.Values.replicaCount`: `.Values` means "look in values.yaml" and `.replicaCount` means "take the setting with this name".
 
**Why use `.Release.Name` in the app name?** It means you can install this same chart twice with different release names, and the two copies won't clash. You'll try that in the challenges.
 
### 4.4 `hello-web/templates/service.yaml`: gives your app a stable address
 
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-web
spec:
  type: ClusterIP
  selector:
    app: {{ .Release.Name }}-web
  ports:
    - port: {{ .Values.service.port }}
      targetPort: 80
```
 
A **Service** is like a phone number for your pods. Pods come and go, but the Service's address stays the same. The `selector` line tells the Service which pods to send traffic to. It must match the `app:` label in the Deployment. That is why both use `{{ .Release.Name }}-web`.
 
✅ **Checkpoint:** all four files are saved. (Unsaved files show a white dot on the tab. Press Ctrl+S.)
 
---
 
## 5. Check Your Work Before Installing
 
Make sure your terminal is in the `helm-lab` folder, the **parent** of `hello-web`:
 
```bash
pwd          # Mac/Linux, should end with /helm-lab
cd           # Windows, prints the current folder
```
 
### 5.1 Lint: "did I make a typo?"
 
```bash
helm lint ./hello-web
```
 
✅ **Good:**
 
```
==> Linting ./hello-web
[INFO] Chart.yaml: icon is recommended
 
1 chart(s) linted, 0 chart(s) failed
```
 
The `icon is recommended` message is harmless. What matters is **0 chart(s) failed**.
 
### 5.2 Template: "show me the finished YAML"
 
This is the best learning command in Helm. It fills in all the blanks and prints the result **without touching Kubernetes**:
 
```bash
helm template my-site ./hello-web
```
 
Look at the output. You'll see your `{{ }}` blanks replaced:
 
```yaml
kind: Deployment
metadata:
  name: my-site-web          # ← from {{ .Release.Name }}
spec:
  replicas: 2                # ← from values.yaml
  ...
        image: "nginx:1.25"  # ← from values.yaml
```
 
**Try this:** run it again with an override and watch the output change:
 
```bash
helm template my-site ./hello-web --set replicaCount=5
```
 
`replicas:` is now `5`. Nothing was installed. It is just a preview.
 
✅ **Checkpoint:** lint passes and you can see your values inside the rendered YAML.
 
---
 
## 6. Install Your Chart
 
```bash
helm install my-site ./hello-web
```
 
Breaking down the command:
 
```
helm install   my-site        ./hello-web
     │            │                │
   action    release name      chart folder
             (you choose it)
```
 
✅ **You should see:**
 
```
NAME: my-site
LAST DEPLOYED: ...
NAMESPACE: default
STATUS: deployed
REVISION: 1
```
 
`REVISION: 1` means this is the first version of this release. Helm counts every change.
 
### 6.1 See what Helm created
 
```bash
helm list
```
 
```
NAME     NAMESPACE  REVISION  STATUS    CHART            APP VERSION
my-site  default    1         deployed  hello-web-0.1.0  1.25
```
 
```bash
kubectl get pods
```
 
```
NAME                          READY   STATUS    RESTARTS   AGE
my-site-web-6d8f9c7b5-abcde   1/1     Running   0          20s
my-site-web-6d8f9c7b5-fghij   1/1     Running   0          20s
```
 
Two pods, because `replicaCount: 2`. (It may take 10-30 seconds for `STATUS` to become `Running` while nginx downloads.)
 
```bash
kubectl get deployment,service
```
 
You'll see `my-site-web` for both. Those names came from `{{ .Release.Name }}-web`.
 
### 6.2 Open the website
 
Pods live inside the cluster, so we create a temporary tunnel from your computer:
 
```bash
kubectl port-forward service/my-site-web 8080:80
```
 
Now open **http://localhost:8080** in your browser.
 
🎉 **You should see "Welcome to nginx!"**, served by a chart you wrote yourself.
 
The terminal is now busy holding the tunnel open. When you want to stop it, press **Ctrl + C**. Do that now so you can type more commands.
 
> **Port already in use?** Use a different first number, e.g. `8081:80`, then open `http://localhost:8081`.
 
✅ **Checkpoint:** you saw the nginx welcome page.
 
---
 
## 7. Change Something: `helm upgrade`
 
Your site is popular! Let's run 4 copies instead of 2.
 
1. Open `hello-web/values.yaml`.
2. Change `replicaCount: 2` to `replicaCount: 4`.
3. Save (Ctrl+S).
4. Run:
```bash
helm upgrade my-site ./hello-web
```
 
You'll see `REVISION: 2`.
 
```bash
kubectl get pods
```
 
You now have **4 pods**. You edited **one number in one file**, and Helm did the rest.
 
```bash
helm history my-site
```
 
```
REVISION  STATUS      CHART            DESCRIPTION
1         superseded  hello-web-0.1.0  Install complete
2         deployed    hello-web-0.1.0  Upgrade complete
```
 
Helm keeps a diary of every change. That diary is what makes the next part possible.
 
---
 
## 8. Break It on Purpose, Then Undo It (Rollback)
 
Everyone ships a bad change eventually. Let's see how Helm rescues you.
 
### 8.1 Make a "mistake"
 
In `values.yaml`, change the image tag to a version that doesn't exist:
 
```yaml
image:
  repository: nginx
  tag: "does-not-exist"
```
 
Save, then upgrade:
 
```bash
helm upgrade my-site ./hello-web
```
 
Helm says the upgrade worked (it only sent the YAML to Kubernetes). But look at the pods:
 
```bash
kubectl get pods
```
 
```
NAME                          READY   STATUS             RESTARTS   AGE
my-site-web-6d8f9c7b5-aaaaa   1/1     Running            0          5m
my-site-web-6d8f9c7b5-bbbbb   1/1     Running            0          5m
my-site-web-7b9c4d6f8-zzzzz   0/1     ImagePullBackOff   0          30s
```
 
The exact list will differ. What matters is that **some new pods are stuck in `ErrImagePull` or `ImagePullBackOff`** (Kubernetes can't find that image). The good news is that Kubernetes keeps some **old pods running**, so your site isn't fully down.
 
To see the reason:
 
```bash
kubectl describe pod <name-of-a-broken-pod>
```
 
Scroll to **Events** at the bottom. You'll see `Failed to pull image "nginx:does-not-exist"`.
 
### 8.2 Roll back
 
Check the diary:
 
```bash
helm history my-site
```
 
```
REVISION  STATUS      DESCRIPTION
1         superseded  Install complete
2         superseded  Upgrade complete      ← last good version (4 replicas, nginx:1.25)
3         deployed    Upgrade complete      ← the broken one
```
 
Go back to revision 2:
 
```bash
helm rollback my-site 2
```
 
```
Rollback was a success! Happy Helming!
```
 
Check again:
 
```bash
kubectl get pods
helm history my-site
```
 
Within a few seconds all pods are `Running`. The history now has a **revision 4** with the description `Rollback to 2`. Helm never erases history; it adds a new entry.
 
### 8.3 ⚠️ Important: rollback does NOT edit your file
 
`helm rollback` fixed the **cluster**, but your `values.yaml` in VS Code **still says `does-not-exist`**. If you run `helm upgrade` again without fixing it, you'll re-break your app.
 
**Fix the file now:** change the tag back to `"1.25"` and save.
 
✅ **Checkpoint:** all pods are `Running`, and `values.yaml` has `tag: "1.25"` again.
 
---
 
## 9. Bonus: Change Settings Without Editing a File (`--set`)
 
For quick tests you can override a value right on the command line:
 
```bash
helm upgrade my-site ./hello-web --set replicaCount=1
kubectl get pods
```
 
You'll see just 1 pod.
 
> **`--set` is temporary.** It isn't saved in `values.yaml`. If you later run a plain `helm upgrade my-site ./hello-web`, the value goes back to whatever the file says. For anything you want to keep, edit `values.yaml`.
 
---
 
## 10. Clean Up
 
```bash
helm uninstall my-site
kubectl get all
```
 
✅ Helm removes everything it created (pods, deployment, service). You should see only the default `service/kubernetes` left.
 
---
 
## 11. Challenges (Practice on Your Own)
 
Try each one before opening the answer. Use `helm template` to check your work before installing.
 
### Challenge 1: Two websites from one chart
 
Install the chart **twice** with different release names, so that both run at the same time.
 
<details>
<summary>Show answer</summary>
```bash
helm install site-a ./hello-web
helm install site-b ./hello-web --set replicaCount=1
helm list
kubectl get pods
```
 
Both work because every name includes `{{ .Release.Name }}`. Clean up with `helm uninstall site-a` and `helm uninstall site-b`.
 
</details>
### Challenge 2: Make the container port a setting
 
Right now `80` is typed directly into both templates. Move it into `values.yaml` so it's defined in one place.
 
<details>
<summary>Show answer</summary>
`values.yaml`: add
 
```yaml
containerPort: 80
```
 
`templates/deployment.yaml`: change the port line to
 
```yaml
            - containerPort: {{ .Values.containerPort }}
```
 
`templates/service.yaml`: change `targetPort` to
 
```yaml
      targetPort: {{ .Values.containerPort }}
```
 
Check with `helm template my-site ./hello-web`, then `helm install`.
 
</details>
### Challenge 3: Add an environment label
 
Add a value `environment: dev` and show it as a label on the Deployment (`environment: "dev"`). Hint: put `labels:` under the Deployment's `metadata:`.
 
<details>
<summary>Show answer</summary>
`values.yaml`:
 
```yaml
environment: dev
```
 
`templates/deployment.yaml`: the top of the file becomes
 
```yaml
metadata:
  name: {{ .Release.Name }}-web
  labels:
    environment: {{ .Values.environment | quote }}
```
 
`| quote` wraps the value in quotes. Labels must be text, so it's a good habit. Verify with `helm template my-site ./hello-web | grep environment`.
 
</details>
### Challenge 4: Add resource limits
 
Add CPU and memory limits to the container, controlled from `values.yaml`.
 
<details>
<summary>Show answer</summary>
`values.yaml`:
 
```yaml
resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 100m
    memory: 128Mi
```
 
`templates/deployment.yaml`: add under the container (same indentation as `image:`):
 
```yaml
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```
 
`toYaml` turns the whole `resources` block from values.yaml into YAML text, and `nindent 12` puts it on a new line with 12 spaces of indentation. Run `helm template` and check that the indentation looks right.
 
</details>
---
 
## 12. Troubleshooting
 
| What you see | Likely cause | Fix |
|---|---|---|
| `helm: command not found` | Terminal doesn't know about Helm yet | Close and reopen VS Code |
| `Kubernetes cluster unreachable` | Cluster isn't running | `minikube start` or enable Kubernetes in Docker Desktop |
| `path "./hello-web" not found` or `Chart.yaml file is missing` | You're in the wrong folder, or a filename is misspelled | Run `cd` to the `helm-lab` folder (the parent of `hello-web`). Check `Chart.yaml` has a capital C |
| `error converting YAML to JSON` or `did not find expected key` | Bad indentation or a tab character | Use 2 spaces, no tabs. Compare with the lab code |
| `nil pointer evaluating interface {}.something` | A `.Values.` name in a template doesn't exist in `values.yaml` (usually a typo) | Make the names match exactly, including capital letters |
| `cannot re-use a name that is still in use` | A release with that name already exists | Use `helm upgrade`, or `helm uninstall <name>` first |
| Pod stuck in `ImagePullBackOff` | The image name or tag is wrong | Check `image.repository` and `image.tag` in `values.yaml`, then `helm upgrade` |
| `unable to listen on port 8080: address already in use` | Something else is using the port | Use another one: `kubectl port-forward service/my-site-web 8081:80` |
| My change isn't showing up | You saved the file but didn't run `helm upgrade` | Run `helm upgrade my-site ./hello-web` (and check the file is saved) |
 
**Three commands that solve most problems:**
 
```bash
helm template my-site ./hello-web     # what YAML is Helm producing?
kubectl get pods                       # are the pods healthy?
kubectl describe pod <pod-name>        # why not? (read the Events at the bottom)
```
 
---
 
## 13. Cheat Sheet
 
| I want to… | Command |
|---|---|
| Check my chart for mistakes | `helm lint ./hello-web` |
| Preview the final YAML (no install) | `helm template my-site ./hello-web` |
| Install | `helm install my-site ./hello-web` |
| List installed releases | `helm list` |
| Apply my `values.yaml` changes | `helm upgrade my-site ./hello-web` |
| Override one value temporarily | `helm upgrade my-site ./hello-web --set replicaCount=3` |
| See the change history | `helm history my-site` |
| Undo (go back to revision 2) | `helm rollback my-site 2` |
| See the values a release is using | `helm get values my-site --all` |
| Remove everything | `helm uninstall my-site` |
 
---
 
## 14. Optional: Peek at Public Charts
 
You don't always have to write charts. Thousands are shared online. This part only **looks** at them and installs nothing.
 
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx
helm show values bitnami/nginx | head -50
```
 
- `repo add` is like adding an app store.
- `search repo` is like searching the store.
- `show values` shows the settings menu of that chart. It's a long file, but it's the same idea as your small `values.yaml`.
You can also browse **https://artifacthub.io** in your web browser.
 
---
 
## 15. What You Learned
 
- ✅ Helm is a package manager for Kubernetes.
- ✅ A **chart** = `Chart.yaml` + `values.yaml` + `templates/`.
- ✅ Templates have blanks (`{{ .Values.x }}`, `{{ .Release.Name }}`) that Helm fills in.
- ✅ `helm lint` and `helm template` let you check your work safely before installing.
- ✅ `helm install` / `upgrade` / `rollback` / `uninstall` manage the life of a **release**.
- ✅ Rollback fixes the cluster, not your files.
### Where to go next
 
1. Add a **ConfigMap** template and mount it into the pod.
2. Add an **Ingress** template that only appears when `ingress.enabled: true` (learn `{{ if }}`).
3. Make separate values files per environment: `helm install my-site ./hello-web -f values-prod.yaml`.
4. Now try `helm create my-app` and read the files it generates. They'll make much more sense!
5. Official docs: https://helm.sh/docs/