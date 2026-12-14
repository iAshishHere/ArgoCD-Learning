# Learn Argo CD with kind

Build a static page, load its image into a local Kubernetes cluster, and use Argo CD to deploy it from a Git repository. Then change the page and watch a Git commit become a Kubernetes rollout. This is a local learning environment, not a production configuration.

## How it fits together

```text
Git repository                          Local kind cluster
  argocd/applications/  -- root sync --> Argo CD Application: hello-argocd
  applications/.../chart -- app sync ---> Deployment + Service
  applications/.../index.html -- build + kind load --> local image
```

The **root** Application is an app-of-apps: it reads a directory of Argo CD Application manifests and creates them in the cluster. Each child then reads its own source and manages its own resources. Here the root and child both use **manual sync**, so you can see each step. Argo CD discovers changes automatically, but does not deploy them until you click Sync. Automatic sync is an optional policy that performs that step for you.

The first cluster, Argo CD installation, image load, and root Application are bootstrapped manually. The root manages child Application definitions; the child manages the website Deployment and Service. The root does **not** manage itself, kind, the Argo CD installation, or its Helm values. Changes to the Argo CD installation require another manual Helm upgrade.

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
│       └── hello-argocd.yaml
└── applications/
    └── hello-argocd/
        ├── Dockerfile
        ├── index.html
        └── chart/
            ├── Chart.yaml
            ├── values.yaml
            └── templates/
                ├── deployment.yaml
                └── service.yaml
```

`cluster/` defines the single-node cluster. `kubernetes-addons/` holds Argo CD's bootstrap Helm values and is where future add-on configuration can live. `applications/` holds application source and charts; give each future application its own directory. `argocd/bootstrap/` contains the manually applied root. Put future child Application manifests for either apps or add-ons under `argocd/applications/`; the root recursively discovers them after a root sync. An add-on needs its own Application manifest and source chart or manifests; simply placing files under `kubernetes-addons/` does not deploy them.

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

1. In both `argocd/bootstrap/root.yaml` and `argocd/applications/hello-argocd.yaml`, replace `https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git` with your own public repository's HTTPS clone URL. Do not include credentials in the URL.
2. Both `targetRevision` values are `main`. If you want another branch, change both values to that branch and push to it instead; it must exist on the remote. The remaining commands assume `main`.
3. Check `git rev-parse --show-toplevel`. If it prints a path, you are already inside a Git repository (possibly a parent repository); check that path and use the existing repository only if that is what you intend. Do not initialize a nested repository accidentally. If it reports `not a git repository`, initialize the project root:

   ```sh
   git init
   git branch -M main
   git add .
   git commit -m "Add Argo CD learning project"
   ```

   If you already have a repository, check `git status` and your current branch first; commit the project files on your chosen branch without overwriting existing history. Set its remote only if necessary.
4. Set the remote URL to the same URL used in both Application manifests, then push:

   ```sh
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
   git push -u origin main
   ```

   If `origin` already exists, inspect `git remote -v` and use the appropriate existing remote instead of blindly replacing it. The Application URL must point to the repository receiving your commits. Confirm the branch is visible without credentials, for example in a private browser window. Argo CD reads the **pushed** commit, not uncommitted local files.

## 3. Create the cluster and load the site image

Check for an existing cluster with this name first; do not delete someone else's cluster:

```sh
kind get clusters
kind create cluster --name argocd-lab --config cluster/kind.yaml --wait 5m
kubectl --context kind-argocd-lab get nodes
kubectl --context kind-argocd-lab wait --for=condition=Ready nodes --all --timeout=180s
```

The node should be `Ready`. All commands below specify `kind-argocd-lab` explicitly so they do not depend on your current kubectl context. Creating kind may still change your current context; inspect it with `kubectl config current-context`.

Build the image on your Mac and load it into the kind node:

```sh
docker build -t hello-argocd:v1 applications/hello-argocd
kind load docker-image hello-argocd:v1 --name argocd-lab
```

Docker Desktop and kind have separate image stores. The chart requests `hello-argocd:v1` with `imagePullPolicy: Never`, so Kubernetes uses the image loaded into the node and never attempts to download this image. Kind loads it into every node of this named cluster. The base nginx image and Argo CD images still require network access. The tag is a local convenience, not an immutable digest: never reuse it for different content. This lab's images are not published and cannot be reproduced by another machine from Git alone without building and loading them.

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

First confirm that the URLs and branches in both manifests match the **pushed** repository and branch from step 2. A public HTTPS repository needs no separate registration. For a private repository, use Argo CD UI **Settings > Repositories > Connect Repo** with appropriate read-only credentials before applying the root; do not put credentials in Git, and note that private repository authentication is outside this basic walkthrough.

```sh
kubectl --context kind-argocd-lab apply -f argocd/bootstrap/root.yaml
kubectl --context kind-argocd-lab -n argocd get applications
```

In the UI, open **Applications > root**. Once it has read Git, it should show **OutOfSync**. Click **Sync**, then **Synchronize** to create the `hello-argocd` Application. Return to the Applications list, open **hello-argocd**, and likewise click **Sync > Synchronize**. Argo CD creates the `hello-argocd` namespace, renders the chart, and applies the Deployment and Service.

Wait for **hello-argocd** to show both **Synced** and **Healthy**. Synced means the live resources match Git; Healthy means Argo CD considers the workload ready. They are separate conditions. The root's health is not a reliable summary of child health in the default app-of-apps configuration; check the child itself. If an Application is still loading, click **Refresh** and see the troubleshooting section.

Inspect the resources:

```sh
kubectl --context kind-argocd-lab -n hello-argocd get deployment,replicaset,pods,service
kubectl --context kind-argocd-lab -n hello-argocd rollout status deployment/hello-argocd --timeout=3m
kubectl --context kind-argocd-lab -n hello-argocd get deployment hello-argocd -o jsonpath='{.spec.template.spec.containers[0].image}'
printf '\n'
```

In another terminal, leave this forward running:

```sh
kubectl --context kind-argocd-lab -n hello-argocd port-forward svc/hello-argocd 8081:80
```

Open http://localhost:8081. You should see **Hello, Argo CD!** and **Version 1**.

## 6. Exercise: change Git and deploy version 2

1. Edit `applications/hello-argocd/index.html`: change `Version 1` to `Version 2` and change any other text you like.
2. Build a **new tag** and load it **before** pushing the chart change, so the node already has the image when you sync:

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

4. Open **hello-argocd** in the UI. Argo CD polls Git periodically; click **Refresh** to check sooner. It should show **OutOfSync** and the diff should include the new image tag. Click **Sync > Synchronize** and wait for **Synced** and **Healthy**. Reload http://localhost:8081; restart its port-forward if the old pod was replaced and the connection closed.

   ```sh
   kubectl --context kind-argocd-lab -n hello-argocd rollout status deployment/hello-argocd --timeout=3m
   ```

The new tag changes the Deployment's pod template, triggering a Kubernetes rollout. A source-only Git change is not enough: Argo CD does not build images, and the chart must reference the new image tag. The root does not need syncing for this change because its child Application manifest did not change; the child independently tracks the chart path. For a new or edited child Application manifest, refresh and sync **root** first. Auto-sync could deploy detected changes without a click, but still would not build or load the image; this example deliberately uses manual sync for both Applications.

## Troubleshooting

- **Repository error / comparison error:** Check both URLs, `main`, public visibility, the pushed commit, and paths. Try `git ls-remote origin main` on your Mac; success there alone does not prove that the repo-server pod has network access or credentials. Inspect the error in the UI and run `kubectl --context kind-argocd-lab -n argocd logs deployment/argocd-repo-server --tail=100`. For private repos, configure read-only credentials in the UI. Fix TLS trust or network access rather than disabling certificate validation.
- **`ErrImageNeverPull` / `ImagePullBackOff`:** Check `kubectl --context kind-argocd-lab -n hello-argocd describe pods` and compare the requested tag with the image built and loaded using `kind load docker-image ... --name argocd-lab`. Rebuild and load the exact tag if needed. Argo CD's own image pulls also require access to their public registries. If a node was recreated, load the site image again.
- **OutOfSync or Missing:** Root and child use manual sync. Sync the root for changes to Application definitions, then sync the child for changes to its chart. Confirm your commit was pushed to the tracked branch. A successful root sync does not automatically sync the child.
- **Degraded / Progressing:** Inspect `kubectl --context kind-argocd-lab -n hello-argocd get pods` and `kubectl --context kind-argocd-lab -n hello-argocd describe pods`, then `kubectl --context kind-argocd-lab -n hello-argocd logs deployment/hello-argocd`. Check events, readiness probes, image availability, and Docker Desktop resources. For bootstrap problems inspect `kubectl --context kind-argocd-lab -n argocd get pods` and describe the failing pod.
- **Port forward fails / page does not load:** Keep the corresponding terminal open and check that the Service and a ready Pod exist. Stop the forward with Ctrl-C and restart it after a rollout. If the local port is taken, use `8082:443` for Argo CD or `8083:80` for the site, then open the corresponding localhost port.
- **Helm install fails:** Check Docker memory, network access, image pull errors, and `kubectl --context kind-argocd-lab -n argocd get pods,jobs`. If your network uses a TLS-inspecting proxy, configure trusted CA certificates for your tools and cluster rather than bypassing TLS verification.

## Cleanup

Stop both port-forwards with Ctrl-C in their terminals. The following deletes the named cluster and **all** resources in it, including Argo CD, its credentials, and the loaded copies of the site images:

```sh
kind delete cluster --name argocd-lab
```

Optionally remove only the local Docker image tags you built, and the Helm repository entry added for this exercise (skip either command if you use it elsewhere):

```sh
docker image rm hello-argocd:v1 hello-argocd:v2
helm repo remove argo
```

If you never built `v2`, Docker may report that tag was not found. The remote Git repository, local Git checkout, Docker's cached base image/build cache, and installed tools are not deleted; remove them separately only if you no longer need them. Restore your previous kubectl context with `kubectl config use-context CONTEXT_NAME` if necessary.