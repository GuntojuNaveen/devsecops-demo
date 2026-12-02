# DevSecOps Pipeline Implementation for Tic Tac Toe Game

![Screenshot 2025-03-04 at 7 16 48 PM](https://github.com/user-attachments/assets/7ed79f9c-9144-4870-accd-500085a15592)

![image](./image/devsec_tictac.png)

## Features

- 🎮 Fully functional Tic Tac Toe game
- 📊 Score tracking for X, O, and draws
- 📜 Game history with timestamps
- 🏆 Highlights winning combinations
- 🔄 Reset game and statistics
- 📱 Responsive design for all devices

## Technologies Used

- React 18
- TypeScript
- Tailwind CSS
- Lucide React for icons

## Project Structure

```
src/
├── components/
│   ├── Board.tsx       # Game board component
│   ├── Square.tsx      # Individual square component
│   ├── ScoreBoard.tsx  # Score tracking component
│   └── GameHistory.tsx # Game history component
├── utils/
│   └── gameLogic.ts    # Game logic utilities
├── App.tsx             # Main application component
└── main.tsx           # Entry point
```

## Game Logic

The game implements the following rules:

1. X goes first, followed by O
2. The first player to get 3 of their marks in a row (horizontally, vertically, or diagonally) wins
3. If all 9 squares are filled and no player has 3 marks in a row, the game is a draw
4. Winning combinations are highlighted
5. Game statistics are tracked and displayed

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/devsecops-demo.git
   cd devsecops-demo
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn
   ```

3. Start the development server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. Open your browser and navigate to `http://localhost:5173`

## Building for Production

To create a production build:

```bash
npm run build
# or
yarn build
```

The build artifacts will be stored in the `dist/` directory.
*********

## 1. Project objective

Build a DevSecOps pipeline for a TypeScript Tic-Tac-Toe frontend application.

The pipeline performs:

1. Developer pushes code or creates a pull request to `main`.
2. GitHub Actions runs unit tests.
3. GitHub Actions runs static code analysis (lint).
4. GitHub Actions builds the frontend and stores the `dist/` artifact.
5. Docker job downloads the artifact and builds a multi-stage Docker image.
6. Trivy scans the image for vulnerabilities.
7. The image is pushed to GitHub Container Registry (GHCR).
8. A shell command updates the image tag in `kubernetes/deployment.yaml` and commits/pushes that change.
9. Argo CD watches the Git repository and deploys the updated manifest to Kubernetes.
10. Kubernetes pulls the private image from GHCR using an image pull secret.
*****
### 1.1 Pipeline architecture

```text
Developer
   |
   | git push / Pull Request to main
   v
GitHub Repository
   |
   v
GitHub Actions Workflow
   |
   +--> Unit Testing (npm test)
   |
   +--> Static Code Analysis (npm run lint)
   |
   +--> Build (npm run build)
   |       |
   |       +--> dist/ artifact
   |
   +--> Docker Job
           |
           +--> Download dist/ artifact
           |
           +--> Build Docker image
           |
           +--> Trivy image scan
           |
           +--> Push image to GHCR
           |
           +--> Update kubernetes/deployment.yaml
                   |
                   +--> Commit and push manifest change
                           |
                           v
                    GitHub Repository
                           |
                           v
                        Argo CD
                           |
                           | detects manifest/image-tag change
                           v
                    Kubernetes (Kind)
                           |
                           +--> Pull private image from GHCR
                           |       using imagePullSecrets
                           |
                           v
                    Tic-Tac-Toe Application
```

### 1.2 What DevSecOps means

DevSecOps is DevOps with a security mindset. It is not limited to adding security checks to CI/CD pipelines.

Security should be considered in normal DevOps work as well:

- Terraform: avoid hard-coded sensitive values, integrate with a secrets system such as Vault, and protect the state file with a remote backend.
- Ansible: do not store API tokens or other secrets in playbooks; use a secrets system.
- Kubernetes: store sensitive information in Secrets, protect the API server, and encrypt etcd.
- CI/CD: check code, dependencies, container images, and secrets before deployment.

The two reasons DevSecOps is important:

- AI coding assistants may introduce hard-coded secrets, old packages, or packages with critical vulnerabilities.
- Developers may use vulnerable dependencies (Log4j as an example) or hard-code API tokens. These issues can reach production unless checks catch them.

---

## 3. Dockerize the application

Before implementing the pipeline, understand how to create and run the Docker image locally.
*****
## 4. Understand the DevSecOps pipeline stages

The workflow into these jobs/stages:

| Job | What it does |
|---|---|
| Unit testing | Runs `npm test` |
| Static code analysis | Runs `npm run lint` |
| Build | Runs `npm run build` and uploads `dist/` as an artifact |
| Docker | Downloads the artifact, builds the image, scans it with Trivy, and pushes it to GHCR |
| Update image tag | Updates the image in `kubernetes/deployment.yaml` and pushes the manifest change |
| CD | Argo CD detects the Git change and deploys the updated application to Kubernetes |

The first two jobs must succeed before the build job runs. The Docker job must wait for the build job. In GitHub Actions, `needs` expresses these job dependencies.
*****
### 4.1 GitHub Actions workflow structure

A GitHub Actions workflow generally contains:

- `name`: workflow name.
- `on`: events that trigger the workflow, such as `push` and `pull_request`.
- `jobs`: the jobs/stages.
- Each job has a runner (`runs-on`) and a list of `steps`.
- A step can use a reusable GitHub Action (`uses`) or run a shell command (`run`).

### 4.2 Avoid triggering an endless workflow loop

The pipeline itself updates `kubernetes/deployment.yaml`. If changes to that file trigger the workflow again, the workflow can repeatedly build another image and update the same file.

Therefore excludes the Kubernetes manifest path from the `push` and `pull_request` triggers. README-only changes can also be excluded if desired.

---

## 5. Configure GitHub Container Registry (GHCR)

Here we are using  GitHub Container Registry instead of Docker Hub. The image is stored in a private registry, so Kubernetes needs credentials to pull it later.

The registry host is:

```text
ghcr.io
```

The image name format is:

```text
ghcr.io/<GITHUB_USERNAME>/<REPOSITORY_NAME>:<IMAGE_TAG>
```

For this project, use your own GitHub username and repository name.

### 5.1 Create a GitHub Personal Access Token

In GitHub:

1. Open **Settings**.
2. Open **Developer settings**.
3. Open **Personal access tokens** → **Tokens (classic)**.
4. Generate a token.
5. Give it the package permissions needed by the workflow:
   - `write:packages`
   - `read:packages`
6. Generate the token and copy it immediately.

Here Only grant the package permissions needed for this task, don't grant extra permissions.

**Security:** Never paste a token into the workflow YAML, Dockerfile, source code, or README. Store it as a GitHub Actions secret. For a more secure setup, use separate credentials: a CI token with package write access and a cluster pull token with read-only package access. Delete/revoke temporary tokens when no longer needed.

### 5.2 Add the token as a repository secret

In the application repository:

1. Open **Settings**.
2. Open **Secrets and variables** → **Actions**.
3. Select **New repository secret**.
4. Name it exactly:

```text
TOKEN
```

5. Paste the token as the value.
6. Save the secret.
![image](./image/devsec_token.png)

The workflow below refers to it as `${{ secrets.TOKEN }}`.

---

## 6. Create the GitHub Actions workflow

Create the directory and file:

```bash
mkdir -p .github/workflows
```

Create:

```text
.github/workflows/cicd.yaml
```

### 6.1 Understand each job

#### Job 1: `test`

- Runs on `ubuntu-latest`.
- Checks out the repository.
- Installs Node.js.
- Caches npm dependencies through `setup-node`.
- Runs `npm ci`.
- Runs `npm test`.

#### Job 2: `lint`

- Uses its own runner.
- Checks out the source.
- Installs Node.js and dependencies.
- Runs `npm run lint`.
- This is the static code analysis stage.

#### Job 3: `build`

- Has `needs: [test, lint]`.
- It runs only after both testing and linting succeed.
- Builds the application with `npm run build`.
- Creates `dist/`.
- Uploads `dist/` to GitHub Actions artifact storage.

Storing the normal frontend build artifact is useful even when a Docker image is also created. Developers may want to download and run the built artifact without using a Docker image.

#### Job 4: `docker`

- Has `needs: build`.
- Checks out the repository.
- Downloads the `frontend-dist` artifact.
- Sets up Docker Buildx.
- Logs in to GHCR using the GitHub actor and `TOKEN` secret.
- Creates image metadata/tags.
- Builds the Docker image.
- Scans it with Trivy.
- Pushes the image to GHCR.
- Updates the image in `kubernetes/deployment.yaml`.
- Commits and pushes the manifest change.

### 6.2 About image tags

The commit SHA tag uniquely identifies the source commit that created the image. The Kubernetes manifest is updated to the SHA-tagged image so that each deployment points to a specific build.

**Workflow implementation note:** The example above uses the GitHub SHA tag and metadata output. The Trivy image reference must match a tag that was actually loaded locally. If you adjust the metadata tag format, keep the build, scan, push, and manifest image references consistent. One straightforward alternative is to use a single explicit tag `${{ github.sha }}` in all four places.

### 6.3 Important workflow checks before pushing

Confirm these items in your repository:

```bash
cat package.json
ls -la Dockerfile
ls -la kubernetes/
```

Check that:

- `npm test` exists and succeeds.
- `npm run lint` exists and succeeds.
- `npm run build` creates `dist/`.
- The Dockerfile is at the repository root.
- `kubernetes/deployment.yaml` exists.
- The deployment manifest contains an `image:` line that the update command can replace.
- The GitHub Actions workflow has permission to push the manifest commit (`contents: write`).
- The `TOKEN` repository secret exists.

> If your repository uses a different manifest filename or path, update the `sed`, `git add`, and `paths-ignore` entries to match it.

---

## 7. Kubernetes manifest

The repository contains a `kubernetes/` folder. The CI job updates the image in the Deployment manifest. The manifest also refers to an image pull secret because the image is stored in a private registry.

Create or check:

```text
kubernetes/
├── deployment.yaml
└── service.yaml
```

### 7.1 Deployment manifest

Example `kubernetes/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tictactoe
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: tictactoe
  template:
    metadata:
      labels:
        app: tictactoe
    spec:
      imagePullSecrets:
        - name: ghcr-secret
      containers:
        - name: tictactoe
          image: ghcr.io/<GITHUB_USERNAME>/<REPOSITORY_NAME>:latest
          ports:
            - containerPort: 80
```

The actual image line should point to your GHCR image. The CI pipeline replaces it with the new commit-SHA image after a successful build/scan/push.

### 7.2 Service manifest

Example `kubernetes/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: tictactoe
  namespace: default
spec:
  type: ClusterIP
  selector:
    app: tictactoe
  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```
---

## 8. Validate the CI pipeline

Push the project to GitHub and make sure the workflow file and required secrets are present.

Make a small application change to trigger the workflow. change a player name in `Scoreboard.tsx` (for example, `pushparaj` to `pushpa`) and commits the change.

Example:

```bash
git add .
git commit -m "Test DevSecOps pipeline"
git push origin main
```

Open the repository's **Actions** tab.

Verify the jobs in order:

1. Unit testing succeeds.
2. Static code analysis succeeds.
3. Build succeeds.
4. The `dist/` artifact is uploaded.
5. Docker image is built.
6. Trivy scan completes.
7. Docker image is pushed to GHCR.
8. `kubernetes/deployment.yaml` is updated with the new SHA image.
9. The workflow commits and pushes the manifest change.

Open the repository's `kubernetes/deployment.yaml` and verify that the image tag has changed to the latest commit SHA.

### 8.1 Verify the image in GHCR

Open the GitHub repository's **Packages** section and confirm that the image exists.

You can also log in from a machine with Docker:

```bash
echo "<GITHUB_TOKEN>" | docker login ghcr.io -u <GITHUB_USERNAME> --password-stdin
```
![image](./image/devsec_ghcr.png)
Run the image (replace the image reference with the exact image/tag shown in the workflow and manifest):

```bash
docker run -d --name tictactoe-check -p 1010:80 ghcr.io/<GITHUB_USERNAME>/<REPOSITORY_NAME>:<COMMIT_SHA>
```

Open:

```text
http://localhost:1010
```

Verify that the application reflects the code change. Clean up:

```bash
docker rm -f tictactoe-check
```
---

## 9. Create an Ubuntu EC2 instance for Kubernetes and Argo CD

He creates a lightweight Kind Kubernetes cluster on an Ubuntu EC2 instance.

In AWS:

1. Launch an Ubuntu EC2 instance.
2. Use a `t2.medium` instance for running the cluster.
3. Select an SSH key pair.
4. Configure the security group.
5. Connect to the instance using SSH.

Example SSH command:

```bash
ssh -i <KEY_FILE.pem> ubuntu@<EC2_PUBLIC_IP>
```

### 9.1 Security group

For the demonstration, you need SSH access and the application/Argo CD access ports you intend to use.

- Allow TCP `22` from your own IP for SSH.
- Allow TCP `9000` from your own IP if you expose Argo CD through the port-forward command below.
- Allow the application test port (for example `3700`) only from your own IP if you expose it through port forwarding.
- Do not open all traffic to the internet.

---

## 10. Install Docker on the EC2 instance

Update the package index:

```bash
sudo apt update
```

Install Docker:

```bash
sudo apt install -y docker.io
```

Add the Ubuntu user to the Docker group:

```bash
sudo usermod -aG docker ubuntu
```

Log out and reconnect so the group membership is applied:

```bash
exit
```

Reconnect using SSH:

```bash
ssh -i <KEY_FILE.pem> ubuntu@<EC2_PUBLIC_IP>
```

Verify Docker:

```bash
docker --version
docker ps
```

### 10.1 Log in to GHCR from EC2

Use a token that has permission to read the private package:

```bash
echo "<GHCR_READ_TOKEN>" | docker login ghcr.io -u <GITHUB_USERNAME> --password-stdin
```

Run the image from GHCR to validate registry access:

```bash
docker run -d --name tictactoe-registry-test -p 80:80 ghcr.io/<GITHUB_USERNAME>/<REPOSITORY_NAME>:<COMMIT_SHA>
```

Open the application using:

```text
http://<EC2_PUBLIC_IP>
```

Verify that the updated player name/application is visible.
---

## 11. Install Kind and create the Kubernetes cluster

Here we choose Kind because it is lightweight and can run Kubernetes clusters using Docker containers. create a cluster with one control-plane node and one worker node.

Install Kind using the official Kind Quick Start instructions for Linux. After installing, verify:
![image](./image/devsec_kind.png)
```bash
kind version
```

Create the cluster:

```bash
kind create cluster --name devsecops-demo-cluster
```

Kind creates the control-plane node and joins a worker node as part of the cluster setup shown in the video.

Verify the cluster:

```bash
kind get clusters
```

---

## 12. Install kubectl and verify the cluster

Install `kubectl` using the official Kubernetes Linux installation instructions. Verify:

```bash
kubectl version --client
```

Check the current context:

```bash
kubectl config current-context
```

Check the nodes:

```bash
kubectl get nodes
```

The current context should point to the Kind cluster created in the previous step, and the nodes should be ready before proceeding.

---

## 13. Install Argo CD

Install Argo CD using its official Getting Started instructions.

1. Create the `argocd` namespace.
2. Apply the Argo CD installation manifests/CRDs into that namespace.

The standard commands used by the Argo CD getting-started guide are:

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for the Argo CD components to become ready:

```bash
kubectl get pods -n argocd
```
![image](./image/devsec_argocd_pods.png)
Proceed only when the Argo CD pods are running/ready.

---

## 14. Access the Argo CD UI

Access Argo CD using `kubectl port-forward`.

Check the service:

```bash
kubectl get svc -n argocd
```

Forward a local/instance port to the Argo CD server service. use port `9000`:

```bash
kubectl port-forward svc/argocd-server 9000:80 --address 0.0.0.0 -n argocd
```

Keep this terminal running.

Because the command binds to `0.0.0.0`, restrict inbound TCP `9000` in the EC2 security group to your own IP. Do not expose the Argo CD admin UI to everyone on the internet. For a production environment, use a secure ingress/reverse proxy and TLS rather than an internet-exposed port-forward.

Open:

```text
http://<EC2_PUBLIC_IP>:9000
```

### 14.1 Get the initial admin password

The username is:

```text
admin
```

Get and decode the initial password:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 --decode
```

Log in to the Argo CD UI with:

- Username: `admin`
- Password: the decoded value from the command above

Change the initial admin password after the first login.
![image](./image/devsec_argocd_ui.png)

---

## 15. Create the Argo CD application

Create an application from the Argo CD UI.
![image](./image/devsec_argocd_ui1.png)
In Argo CD:

1. Select **New App**.
2. Application Name: `devsecops-demo`.
3. Project: `default`.
4. Sync Policy: **Automatic**.
5. Repository URL: your GitHub repository URL.
6. Revision: `HEAD` (or the branch used by your repository, normally `main`).
7. Path: `kubernetes`.
8. Cluster URL: the in-cluster default Kubernetes API server (`https://kubernetes.default.svc`).
9. Namespace: `default`.
10. Create the application.

The path must match the folder containing the Kubernetes manifests. Check spelling carefully.

Argo CD will read the manifests from Git and try to create the Kubernetes resources.

![image](./image/devsec_argocd_ui2.png)
![image](./image/devsec_argocd_ui3.png)
![image](./image/devsec_argocd_ui4.png)

---

## 16. Fix `ImagePullBackOff` for the private GHCR image

Here we intentionally stores the image in GHCR rather than a public Docker Hub repository. A private image cannot be pulled by Kubernetes without registry credentials.

The first Argo CD deployment may show:

```text
ImagePullBackOff
```

This happens because Kubernetes does not yet have credentials to pull the private GHCR image.

The solution is an image pull secret.

### 16.1 Create the GHCR image pull secret

Create a token that can read the private package (`read:packages`). On the EC2 instance, run:

```bash
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<GITHUB_USERNAME> \
  --docker-password='<GHCR_READ_TOKEN>' \
  --docker-email=<EMAIL_ADDRESS> \
  --namespace=default
```

Replace:

- `<GITHUB_USERNAME>` with your GitHub username.
- `<GHCR_READ_TOKEN>` with a token that can read the private GHCR package.
- `<EMAIL_ADDRESS>` with your email address.

The secret name must match the `imagePullSecrets` name in `kubernetes/deployment.yaml`:

```yaml
spec:
  template:
    spec:
      imagePullSecrets:
        - name: ghcr-secret
```

If you used another secret name in the manifest, use that same name in the `kubectl create secret` command.

**Do not commit this secret or token to Git.** The secret is created directly in the Kubernetes cluster.

### 16.2 Recreate the failed Pod / sync again

After creating the secret, trigger a retry. You can delete the failed Pod and let the Deployment recreate it:

```bash
kubectl get pods -n default
kubectl delete pod <FAILED_POD_NAME> -n default
```

Or use the Argo CD UI to refresh/sync the application.

Verify:

```bash
kubectl get pods -n default
kubectl describe pod <POD_NAME> -n default
```

The Pod should move to `Running` and become ready. Also verify the Service:

```bash
kubectl get svc -n default
```
---

## 17. Verify the complete CI/CD flow

Now test the full process, not just the first deployment.

### 17.1 Make another source-code change

In the source file used for the player name change the name back (for example, `pushpa` to `pushparaj`).

Commit and push to `main`:

```bash
git add .
git commit -m "Verify Argo CD continuous deployment"
git push origin main
```

### 17.2 Verify CI

In GitHub Actions, confirm:

1. Unit tests pass.
2. Lint/static code analysis passes.
3. The frontend build succeeds.
4. The `dist/` artifact is uploaded.
5. Docker image is built.
6. Trivy scans the image.
7. Image is pushed to GHCR.
8. The Kubernetes deployment manifest is updated with the new commit SHA.
9. The workflow commits and pushes the manifest update.
   
![image](./image/devsec_cicd.png)

### 17.3 Verify Argo CD detects the manifest update

Open Argo CD.

Argo CD periodically checks the Git repository. You can wait for automatic detection or use **Refresh/Sync** in the UI to initiate synchronization sooner.

When the updated manifest is detected:

- Argo CD syncs the new desired state.
- Kubernetes creates a new ReplicaSet for the updated Deployment.
- New Pods start with the new image.
- Old Pods are replaced according to the Deployment rollout.

![image](./image/devsec_argocd_ui5.png)

Check from the terminal:

```bash
kubectl get deployment -n default
kubectl get replicasets -n default
kubectl get pods -n default -o wide
```

Check the image used by the Deployment:

```bash
kubectl get deployment tictactoe -n default \
  -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

The SHA in this image should match the SHA written by the CI workflow into `kubernetes/deployment.yaml`.

### 17.4 Access the application through port forwarding

Find a Pod:

```bash
kubectl get pods -n default
```

Forward a port from a Pod to the EC2 instance. The video uses an application port such as `3700`:

```bash
kubectl port-forward pod/<POD_NAME> 3700:80 --address 0.0.0.0 -n default
```

Keep the command running and restrict inbound TCP `3700` in the EC2 security group to your own IP.

Open:

```text
http://<EC2_PUBLIC_IP>:3700
```

Verify that the player name reflects the latest source-code change. This confirms:

- GitHub Actions ran the checks.
- The frontend was built.
- The Docker image was created.
- Trivy scanned the image.
- The image was pushed to GHCR.
- The Deployment manifest was updated.
- Argo CD detected the Git change.
- Kubernetes deployed the new image.
- The running application reflects the new code.

![image](./image/devsec_tictac.png)

---
## 19. Final project checklist

- [ ] Read the application README and understand its structure.
- [ ] Installed Node.js and npm.
- [ ] Cloned the repository.
- [ ] Installed dependencies.
- [ ] Ran unit tests and lint locally.
- [ ] Built the frontend and verified `dist/`.
- [ ] Ran the app with Vite locally.
- [ ] Created the multi-stage Dockerfile.
- [ ] Built and ran the Docker image locally.
- [ ] Created the GitHub Actions workflow.
- [ ] Added the `TOKEN` repository secret.
- [ ] Verified unit testing and lint jobs.
- [ ] Verified build and artifact upload.
- [ ] Verified Docker build and Trivy scan.
- [ ] Verified image push to GHCR.
- [ ] Verified Kubernetes manifest image-tag update.
- [ ] Created the Ubuntu EC2 instance.
- [ ] Installed Docker, Kind, and kubectl.
- [ ] Created the Kind cluster.
- [ ] Installed Argo CD and accessed its UI.
- [ ] Created the Argo CD application pointing to `kubernetes/`.
- [ ] Created the GHCR image pull secret in the target namespace.
- [ ] Verified Pods become Running/Ready.
- [ ] Made a second source-code change.
- [ ] Verified Argo CD deployed the new SHA-tagged image.
- [ ] Verified the updated application in the browser.

---

## 20. End-to-end flow to explain in an interview

“When a developer pushes a commit or creates a pull request to the main branch, GitHub Actions triggers the workflow. First, it runs unit testing and static code analysis. If both jobs succeed, the build job builds the TypeScript frontend and uploads the `dist` folder as an artifact. The Docker job downloads that artifact, builds a multi-stage Docker image, scans the image using Trivy, and pushes the image to GitHub Container Registry. After pushing the image, the workflow updates the image tag in the Kubernetes Deployment manifest and commits that change to GitHub. Argo CD continuously monitors the Git repository. When it detects the updated manifest, it synchronizes the change to the Kubernetes cluster and deploys the new image. Because the GHCR image is private, Kubernetes uses an image pull secret containing registry credentials to pull the image.”

---

## 21. Important points for this project

- Understand the application before writing CI/CD.
- Learn how to build and run the application locally first.
- Understand Docker and build the image locally before automating it.
- Use a multi-stage Dockerfile to keep the final image small.
- Copy dependency files first to benefit from Docker layer caching.
- Keep the normal frontend build artifact as well as building a Docker image.
- Use separate GitHub Actions jobs for tests, lint, build, and Docker.
- Use `needs` so later jobs run only after required earlier jobs succeed.
- Do not hard-code registry credentials; use GitHub repository secrets.
- Use GHCR for the private container image.
- Scan the built image with Trivy before pushing it.
- Use a commit SHA tag so the image maps to the source commit.
- Update the Kubernetes manifest from the CI workflow.
- Ignore the manifest path in workflow triggers to avoid a self-triggering loop.
- Argo CD handles continuous delivery by watching the Git repository.
- A private image requires an `imagePullSecret` in the Pod's namespace.
