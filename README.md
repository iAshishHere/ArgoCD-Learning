# Learn Argo CD with kind

Build a static page, load its image into a local Kubernetes cluster, and use Argo CD to deploy it from a Git repository. Then change the page and watch a Git commit become a Kubernetes rollout. This is a local learning environment, not a production configuration.

## How it fits together

An Argo CD **Application** is a Kubernetes object that tells Argo CD what to deploy, where to find it in Git, and which cluster and namespace to deploy it to. It is not necessarily the website itself. After Argo CD is installed, Kubernetes understands this additional type of object.

This project uses three Argo CD Applications: one parent and two children.

- **`root` is the parent.** Its definition is in `argocd/bootstrap/root.yaml`. It points to the `argocd/applications/` directory in Git, which contains definitions of other Argo CD Applications.
- **`hello-argocd` is the first child.** Its definition is in `argocd/applications/hello-argocd.yaml`. It points to the website's Helm chart at `applications/hello-argocd/chart/` in Git and deploys to the `hello-argocd` namespace.
- **`hello-argocd-second` is the second child.** Its definition is in `argocd/applications/hello-argocd-second.yaml`. It points to its own chart at `applications/hello-argocd-second/chart/` and deploys to the `hello-argocd-second` namespace.

We call them parent and children because syncing `root` creates or updates both child Application objects. Syncing each child then creates or updates its own website resources. This arrangement is called **app-of-apps**: one Application manages other Applications. It gives you a consistent place to add future apps and add-ons, although a website could also be deployed with just one Application.

```text
You apply root.yaml to Kubernetes once (bootstrap)
  -> Argo CD sees the root Application
  -> Argo CD automatically syncs root
    -> Argo CD reads argocd/applications/ from Git
    -> Argo CD creates two child Applications
      -> Argo CD automatically syncs hello-argocd        -> first website
      -> Argo CD automatically syncs hello-argocd-second -> second website
```

**Sync** means Argo CD applies the desired configuration from Git to the cluster. **Refresh** checks Git and the cluster for changes; it does not itself deploy them. All three Applications use **automatic sync** (`syncPolicy.automated: {}`): Argo CD periodically checks for differences and syncs new Git changes without a click. A manual Refresh can prompt an earlier check; automatic sync still performs the deployment. You may briefly see OutOfSync while this happens.

Automatic pruning is not enabled, so removing a resource from Git does not automatically delete it from the cluster. Self-healing is enabled only for `hello-argocd`: Argo CD will automatically resync its managed resources if someone changes them directly in the cluster and they differ from Git. The root and `hello-argocd-second` do not have self-healing enabled. Auto-sync does not build or load container images. Argo CD normally attempts an automatic sync once per unique commit and parameters, with self-healing allowing another sync for live drift; after a failed sync, investigate the error rather than assuming it will retry indefinitely.

The initial cluster, Argo CD installation, image load, and root Application are set up manually. This starting process is called **bootstrap**: Argo CD cannot manage anything until it is installed and told what to watch. Afterward, the root manages both child Application definitions, and each child manages its own website Deployment and Service. The root does **not** manage itself, kind, the Argo CD installation, or its Helm values. Changes to the Argo CD installation require another manual Helm upgrade.

Helm is a command-line tool, not a service you install in Kubernetes. You use the Helm CLI on your Mac to install Argo CD; Argo CD's repo-server has its own Helm executable and uses it to render the website chart before applying the resulting Kubernetes resources. No CI/CD pipeline, image registry, Argo CD CLI, or Helm installation inside kind is needed.

## Project tree

```text
.
├── .github/
│   └── copilot-instructions.md
├── README.md
├── cluster/
│   └── kind.yaml
├── kubernetes-addons/
│   └── argocd/
│       └── values.yaml
├── argocd/
│   ├── bootstrap/
│   │   └── root.yaml
│   └── applications/
│       ├── hello-argocd.yaml
│       └── hello-argocd-second.yaml
└── applications/
  ├── hello-argocd/
  │   ├── Dockerfile
  │   ├── index.html
  │   └── chart/
  │       ├── Chart.yaml
  │       ├── values.yaml
  │       └── templates/
  │           ├── deployment.yaml
  │           └── service.yaml
  └── hello-argocd-second/
    ├── Dockerfile
    ├── index.html
    └── chart/
      ├── Chart.yaml
      ├── values.yaml
      └── templates/
        ├── deployment.yaml
        └── service.yaml
```

`cluster/` defines the single-node cluster. `kubernetes-addons/` holds Argo CD's bootstrap Helm values and is where future add-on configuration can live. `applications/` holds application source and charts; give each future application its own directory. `argocd/bootstrap/` contains the manually applied root. Put future child Application manifests for either apps or add-ons under `argocd/applications/`; the root recursively discovers and automatically syncs them. An add-on needs its own Application manifest and source chart or manifests; simply placing files under `kubernetes-addons/` does not deploy them.

## 1. Prerequisites on macOS

- Install and start [Docker Desktop](https://www.docker.com/products/docker-desktop/). Give it at least 4 GB of memory and sufficient free disk space. Wait for Docker Desktop to finish starting.
- Install [Homebrew](https://brew.sh/) if needed, then install the command-line tools:

  ```sh
  brew install kind kubectl helm@3 git
  export PATH="$(brew --prefix helm@3)/bin:$PATH"
  ```

  Add the `export PATH=...` line to `~/.zshrc` if you want Helm 3 available in new terminal windows. Apple's Git is also fine. This guide expects Helm 3, kind 0.27 or newer, and kubectl within one minor version of Kubernetes 1.31 (1.30 to 1.32). Use a compatible kubectl version if yours is outside that range. Internet access is needed for container images, the Argo Helm chart, and Git.

- Verify the tools and Docker daemon:

  ```sh
  docker --version
  docker info
  kind version
  kubectl version --client
  helm version --short
  git --version
  ```

The chart pins Argo CD chart **7.8.23**, which installs Argo CD **v2.14.9**; kind uses Kubernetes **v1.31.6** and the site uses **nginx:1.27.4-alpine**. These versions are fixed for the tutorial, not recommendations for production security or ongoing support. Both Apple Silicon and Intel Macs can use the multi-platform images. Run all remaining commands from this project's root directory. `pbcopy`, `base64`, and `open` below are provided by macOS.

## 2. Create and push a Git repository

Run the Git commands from the **project root**, the local folder containing this README, `cluster/`, `argocd/`, and `applications/`. For example, if you placed this project at `~/Desktop/pe`, run:

```sh
cd ~/Desktop/pe
pwd
ls
```

Use the actual project location if yours is different. You should see `README.md` and the folders above in the `ls` output. This local folder is the repository you will initialize; the empty GitHub repository below is its remote destination.

Create an **empty public** GitHub repository in the browser, without initializing it with a README, license, or `.gitignore`. Another Git host works too, provided kind can reach its HTTPS Git URL. GitHub authentication for **pushing** must already be configured on your Mac; a public repository does not need credentials for Argo CD to **read** it.

1. In all three Application manifests (`argocd/bootstrap/root.yaml`, `argocd/applications/hello-argocd.yaml`, and `argocd/applications/hello-argocd-second.yaml`), set `repoURL` to your own public repository's HTTPS clone URL. Do not include credentials in the URL.
2. All three `targetRevision` values are `main`. If you want another branch, change all three values to that branch and push to it instead; it must exist on the remote. The remaining commands assume `main`.
3. Check `git rev-parse --show-toplevel`. If it prints a path, you are already inside a Git repository (possibly a parent repository); check that path and use the existing repository only if that is what you intend. Do not initialize a nested repository accidentally. If it reports `not a git repository`, initialize the project root:

   ```sh
   git init
   git branch -M main
   git add .
   git commit -m "Add Argo CD learning project"
   ```

   If you already have a repository, check `git status` and your current branch first; commit the project files on your chosen branch without overwriting existing history. Set its remote only if necessary.
4. Set the remote URL to the same URL used in all three Application manifests, then push:

   ```sh
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   git push -u origin main
   ```

   If `origin` already exists, inspect `git remote -v` and use the appropriate existing remote instead of blindly replacing it. The Application URL must point to the repository receiving your commits. Confirm the branch is visible without credentials, for example in a private browser window. Argo CD reads the **pushed** commit, not uncommitted local files.

## 3. Create the cluster and load the site images

Check for an existing cluster with this name first; do not delete someone else's cluster:

```sh
kind get clusters
kind create cluster --name argocd-lab --config cluster/kind.yaml --wait 5m
kubectl --context kind-argocd-lab get nodes
kubectl --context kind-argocd-lab wait --for=condition=Ready nodes --all --timeout=180s
```

The node should be `Ready`. All commands below specify `kind-argocd-lab` explicitly so they do not depend on your current kubectl context. Creating kind may still change your current context; inspect it with `kubectl config current-context`.

Build both images on your Mac and load them into the kind node:

```sh
docker build -t hello-argocd:v1 applications/hello-argocd
kind load docker-image hello-argocd:v1 --name argocd-lab
docker build -t hello-argocd-second:v1 applications/hello-argocd-second
kind load docker-image hello-argocd-second:v1 --name argocd-lab
```

Docker Desktop and kind have separate image stores. Each Application has its own source folder, chart, and image: `hello-argocd:v1` or `hello-argocd-second:v1`. Each chart uses `imagePullPolicy: Never`, so Kubernetes uses the image loaded into the node and never attempts to download it. Kind loads each image into every node of this named cluster. The base nginx image and Argo CD images still require network access. Tags are local conveniences, not immutable digests: never reuse a tag for different content. This lab's images are not published and cannot be reproduced by another machine from Git alone without building and loading them.

## 4. Bootstrap Argo CD

Install the pinned chart and its CRDs into the new cluster. The values file disables optional components not needed for this exercise. Helm waits for resources and its initialization jobs:

```sh
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm upgrade --install argocd argo/argo-cd \
  --version 7.8.23 \
  --namespace argocd --create-namespace \
  --kube-context kind-argocd-lab \
  --values kubernetes-addons/argocd/values.yaml \
  --wait --wait-for-jobs --timeout 10m
kubectl --context kind-argocd-lab -n argocd get pods
kubectl --context kind-argocd-lab -n argocd rollout status deployment/argocd-server --timeout=5m
kubectl --context kind-argocd-lab -n argocd rollout status deployment/argocd-repo-server --timeout=5m
kubectl --context kind-argocd-lab -n argocd rollout status statefulset/argocd-application-controller --timeout=5m
```

In a terminal that you leave running, forward the UI to localhost:

```sh
kubectl --context kind-argocd-lab -n argocd port-forward svc/argocd-server 8080:443
```

Open https://localhost:8080 and accept the self-signed certificate warning **only for this local lab**. In another terminal, copy the initial password directly to your clipboard without displaying it or saving it to a file:

```sh
kubectl --context kind-argocd-lab -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -D | pbcopy
```

Log in with username `admin` and paste the password. Clear the clipboard with `printf '' | pbcopy` afterwards. Keep this terminal output private and never commit credentials. This local lab uses the default admin account and self-signed TLS; do not expose it publicly. For a persistent installation, change the admin password through the UI and delete the initial admin secret after verifying the new login.

## 5. Bootstrap and sync the Applications

First confirm that the URLs and branches in all three manifests match the **pushed** repository and branch from step 2. A public HTTPS repository needs no separate registration. For a private repository, use Argo CD UI **Settings > Repositories > Connect Repo** with appropriate read-only credentials before applying the root; do not put credentials in Git, and note that private repository authentication is outside this basic walkthrough.

If you already completed the manual-sync version of this lab, first build and load both `v1` images as shown in step 3. Commit and push the two child manifests, both application folders, and the updated root manifest. Then run the `kubectl apply` command below once to update the existing root Application: the root does not manage its own configuration. Afterward, root automatically applies the child definitions from Git, and each child automatically deploys its own chart. If you previously deployed the shared-chart version of the second child, its updated definition points to the new independent chart and image. No cluster recreation is required.

### Create the parent Application

```sh
kubectl --context kind-argocd-lab apply -f argocd/bootstrap/root.yaml
kubectl --context kind-argocd-lab -n argocd get applications
```

The first command reads the **local** `root.yaml` file and sends its contents to Kubernetes. `--context kind-argocd-lab` selects the local cluster; `apply -f` creates the object or updates it if it already exists. The file's `kind: Application`, `metadata.name: root`, and `metadata.namespace: argocd` create an Argo CD Application named `root` in the `argocd` namespace. The second command lists Applications in that namespace; at this point, expect to see `root`.

We run this command manually to give the already-installed Argo CD its first Application. It does **not** directly create a website, and it does not upload the file to Git. The root's `source` fields tell Argo CD which `repoURL` and `targetRevision` branch to read and that `path: argocd/applications` is a path **inside that remote repository**, relative to its root. `directory.recurse: true` also includes manifests in subdirectories. Its `destination` is the local Kubernetes API and the `argocd` namespace, where the child Application objects will be created.

### Watch automatic synchronization

1. In the UI, open **Applications > root**. Once Argo CD reads Git, it automatically syncs the child Application definitions. It may briefly show **OutOfSync** before it does so. If there is a repository error instead, check the URL, branch, access, and troubleshooting section.
2. Argo CD reads both child YAML files from the pushed Git commit and creates or updates the `hello-argocd` and `hello-argocd-second` Application objects in the `argocd` namespace. The root manages those objects, not the websites directly.
3. Return to the Applications list. Both children automatically sync independently, without clicking Sync. Open each one to inspect its status and resources.
4. For each child, Argo CD renders that child's own chart, creates its target namespace because the child specifies `CreateNamespace=true`, and applies a Deployment and Service. The first Deployment runs `hello-argocd:v1`; the second runs `hello-argocd-second:v1`. Both images were built and loaded separately in step 3.

Both child Application objects live in the `argocd` namespace (`metadata.namespace`). Their website resources live in their respective `destination.namespace` values. Even though both Deployments and Services are named `hello-argocd`, separate namespaces keep them distinct; the Applications do not compete over the same resources.

Wait for **both children** to show **Synced** and **Healthy**. Synced means the live resources match Git; Healthy means Argo CD considers the workload ready. They are separate conditions. The root's health is not a reliable summary of child health in the default app-of-apps configuration; check each child itself. If an Application is still loading, click **Refresh** and see the troubleshooting section.

Inspect the resources:

```sh
kubectl --context kind-argocd-lab -n hello-argocd get deployment,replicaset,pods,service
kubectl --context kind-argocd-lab -n hello-argocd rollout status deployment/hello-argocd --timeout=3m
kubectl --context kind-argocd-lab -n hello-argocd-second get deployment,replicaset,pods,service
kubectl --context kind-argocd-lab -n hello-argocd-second rollout status deployment/hello-argocd --timeout=3m
kubectl --context kind-argocd-lab -n hello-argocd get deployment hello-argocd -o jsonpath='{.spec.template.spec.containers[0].image}'
printf '\n'
```

In two separate terminals, leave these forwards running:

```sh
kubectl --context kind-argocd-lab -n hello-argocd port-forward svc/hello-argocd 8081:80
```

```sh
kubectl --context kind-argocd-lab -n hello-argocd-second port-forward svc/hello-argocd 8082:80
```

Open http://localhost:8081 and http://localhost:8082. Both show **Hello, Argo CD!** and **Version 1**; the second page also identifies itself as the second application. They reach separate Pods built from separate source folders. Both Services use port 80 inside the cluster; `8081` and `8082` are different **local** ports on your Mac, not changes to the Kubernetes Services.

## 6. Exercise: change Git and deploy version 2

1. Edit `applications/hello-argocd/index.html`: change `Version 1` to `Version 2` and change any other text you like.
2. Build a **new tag** and load it **before** pushing the chart change, so the node already has the image when Argo CD automatically syncs:

   ```sh
   docker build -t hello-argocd:v2 applications/hello-argocd
   kind load docker-image hello-argocd:v2 --name argocd-lab
   ```

3. Change `image.tag` from `v1` to `v2` in `applications/hello-argocd/chart/values.yaml`, then commit and push both files:

   ```sh
   git add applications/hello-argocd/index.html applications/hello-argocd/chart/values.yaml
   git commit -m "Deploy version 2 of the static site"
   git push origin main
   ```

4. Open **hello-argocd** in the UI. Argo CD polls Git periodically; click **Refresh** to check sooner. It may briefly show **OutOfSync**, then automatically sync the new image tag. Wait for **Synced** and **Healthy**, and reload http://localhost:8081; restart its port-forward if the old pod was replaced and the connection closed. Refresh **hello-argocd-second** too: its separate chart has not changed, so it should remain **Synced** and its page at http://localhost:8082 remains on version 1.

   ```sh
   kubectl --context kind-argocd-lab -n hello-argocd rollout status deployment/hello-argocd --timeout=3m
   ```

The new tag changes the first Deployment's pod template when its child automatically syncs, triggering a Kubernetes rollout. A source-only Git change is not enough: Argo CD does not build images, and the chart must reference the new image tag. The root does not need to change for this update because neither child Application manifest changed; each child independently tracks its own chart path. To update the second app, repeat the exercise using `applications/hello-argocd-second/`, its image name `hello-argocd-second` with a new tag, and the **hello-argocd-second** Application. For a new or edited child Application manifest, root automatically applies the pushed change before the child handles its own chart.

## Troubleshooting

- **Repository error / comparison error:** Check all three URLs, `main`, public visibility, the pushed commit, and paths. Try `git ls-remote origin main` on your Mac; success there alone does not prove that the repo-server pod has network access or credentials. Inspect the error in the UI and run `kubectl --context kind-argocd-lab -n argocd logs deployment/argocd-repo-server --tail=100`. For private repos, configure read-only credentials in the UI. Fix TLS trust or network access rather than disabling certificate validation.
- **`ErrImageNeverPull` / `ImagePullBackOff`:** Check `kubectl --context kind-argocd-lab -n hello-argocd describe pods` and compare the requested tag with the image built and loaded using `kind load docker-image ... --name argocd-lab`. Rebuild and load the exact tag if needed. Argo CD's own image pulls also require access to their public registries. If a node was recreated, load the site image again.
- **OutOfSync or Missing:** Automatic sync may take a little time after a push. Confirm your commit was pushed to the tracked branch and the root's live Application has automatic sync enabled. Check sync errors in the affected Application. A successful root sync creates or updates the child Application; the child then independently syncs its own chart. Failed syncs may require fixing the cause and retrying, for example with a manual Sync or a new commit. Deleted Git resources are not automatically pruned in this lab.
- **Degraded / Progressing:** Inspect `kubectl --context kind-argocd-lab -n hello-argocd get pods` and `kubectl --context kind-argocd-lab -n hello-argocd describe pods`, then `kubectl --context kind-argocd-lab -n hello-argocd logs deployment/hello-argocd`. Check events, readiness probes, image availability, and Docker Desktop resources. For bootstrap problems inspect `kubectl --context kind-argocd-lab -n argocd get pods` and describe the failing pod.
- **Port forward fails / page does not load:** Keep the corresponding terminal open and check that the Service and a ready Pod exist in the relevant namespace. Stop the forward with Ctrl-C and restart it after a rollout. If a local port is taken, choose an unused port, for example `8090:443` for Argo CD or `8091:80` for a site, then open the corresponding localhost port.
- **Helm install fails:** Check Docker memory, network access, image pull errors, and `kubectl --context kind-argocd-lab -n argocd get pods,jobs`. If your network uses a TLS-inspecting proxy, configure trusted CA certificates for your tools and cluster rather than bypassing TLS verification.

## Cleanup

Stop all three port-forwards with Ctrl-C in their terminals. The following deletes the named cluster and **all** resources in it, including Argo CD, its credentials, and the loaded copies of the site images:

```sh
kind delete cluster --name argocd-lab
```

Optionally remove only the local Docker image tags you built, and the Helm repository entry added for this exercise (skip either command if you use it elsewhere):

```sh
docker image rm hello-argocd:v1 hello-argocd:v2 hello-argocd-second:v1
helm repo remove argo
```

If you never built `v2`, Docker may report that tag was not found. The remote Git repository, local Git checkout, Docker's cached base image/build cache, and installed tools are not deleted; remove them separately only if you no longer need them. Restore your previous kubectl context with `kubectl config use-context CONTEXT_NAME` if necessary.