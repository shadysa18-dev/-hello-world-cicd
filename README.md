# Hello World CI/CD – DevOps Project

## 1. Project Overview

This project demonstrates an end-to-end CI/CD and GitOps workflow for a Python Flask Hello World application.

The project uses Jenkins to automate application builds, Docker to package the application, Trivy to scan container images for vulnerabilities, Docker Hub to store images, Kubernetes (k3s) to run the application, Helm to manage deployments, and Argo CD to synchronize Kubernetes manifests from GitHub.

### Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins CI/CD Pipeline
    |
    +----> Docker Build
    |
    +----> Trivy Security Scan
    |
    +----> Push Image to Docker Hub
                    |
                    v
              Docker Hub
                    |
                    v
              Kubernetes
                    |
          +---------+---------+
          |         |         |
         Dev      Stage      Prod
          1          2         3
        replicas  replicas  replicas
```

### Technologies Used

- Python 3.12
- Flask 3.1.2
- Git and GitHub
- Docker
- Jenkins
- Trivy
- Docker Hub
- Kubernetes (k3s)
- Helm
- Argo CD
- Ubuntu Linux

### Repository

GitHub: https://github.com/shadysa18-dev/-hello-world-cicd

## 2. Prerequisites and Installation

The following tools are required to build and deploy this project.

| Tool | Purpose |
|---|---|
| Git | Source code management |
| Docker Engine | Build and run container images |
| Jenkins | CI/CD automation |
| Trivy | Container vulnerability scanning |
| k3s | Lightweight Kubernetes cluster |
| kubectl | Kubernetes management |
| Helm | Kubernetes package management |
| Docker Hub account | Container image registry |

### Installation

The project was developed using Ubuntu Linux virtual machines.

Install Git:

```bash
sudo apt update
sudo apt install -y git
```

Install Docker Engine:

Follow the official instructions:
https://docs.docker.com/engine/install/ubuntu/

Install Jenkins:

Follow the official instructions:
https://www.jenkins.io/doc/book/installing/linux/

Jenkins can be installed directly on a VM or run in a container. For this project, Jenkins runs on an Ubuntu VM.

Install Trivy:

Follow the official instructions:
https://trivy.dev/latest/getting-started/installation/

Install k3s:

```bash
curl -sfL https://get.k3s.io | sh -
```

Configure kubectl access according to the k3s documentation:
https://docs.k3s.io/cluster-access

Install Helm:

Follow the official instructions:
https://helm.sh/docs/intro/install/

Verify installations:

```bash
git --version
docker --version
java --version
trivy --version
kubectl version --client
helm version
```

Jenkins must also be running and accessible.

## 3. Jenkins CI/CD Pipeline

The Jenkins pipeline is defined in the root `Jenkinsfile`.

### Pipeline stages

1. Clone Repository – retrieves the source code from GitHub.
2. Docker Build – builds the Flask application image.
3. Tag Image – tags the image with the Jenkins build number and `latest`.
4. Trivy Scan – scans the image for CRITICAL vulnerabilities.
5. Push to Docker Hub – publishes the versioned image and `latest` tag.

The pipeline uses a Jenkins credential with ID `dockerhub-creds` to authenticate with Docker Hub. Credentials are stored in Jenkins and are not committed to GitHub.

### Jenkins Configuration

- Job name: `hello-world-cicd`
- Pipeline type: Pipeline script from SCM
- SCM: Git
- Repository: `https://github.com/shadysa18-dev/-hello-world-cicd.git`
- Branch: `*/main`
- Script path: `Jenkinsfile`

### Successful Jenkins Pipeline Screenshot

Add a screenshot showing the successful Jenkins pipeline execution.

Save the screenshot in:

`docs/screenshots/jenkins-success.png`

Then include it here:

![Successful Jenkins CI/CD Pipeline](docs/screenshots/jenkins-success.png)

The screenshot should show the successful build and its completed stages.

## 4. Deployment Instructions

### Clone the repository

```bash
git clone https://github.com/shadysa18-dev/-hello-world-cicd.git
cd -hello-world-cicd
```

### Build the Docker image manually

```bash
docker build -t shadykala/hello-world-app:manual .
```

### Run the application locally

```bash
docker run -d -p 5000:5000 \
  --name hello-world \
  shadykala/hello-world-app:manual
```

Test the application:

```bash
curl http://localhost:5000/
curl http://localhost:5000/health
```

Expected responses:

```text
Hello World
```

```json
{"status":"healthy"}
```

### Kubernetes deployment using manifests

```bash
kubectl apply -f k8s/
```

Check deployment and service:

```bash
kubectl get deployments -n hello-world
kubectl get pods -n hello-world
kubectl get svc -n hello-world
```

Find the NodePort:

```bash
kubectl get svc hello-world-service -n hello-world
```

Access the application using:

`http://<KUBERNETES_NODE_IP>:<NODE_PORT>`

### Helm deployment

Install the Helm chart:

```bash
helm install hello-world ./helm/hello-world \
  --namespace hello-world-helm \
  --create-namespace
```

Verify:

```bash
helm list -n hello-world-helm
kubectl get pods -n hello-world-helm
kubectl get svc -n hello-world-helm
```

### Multi-environment deployment

The project contains separate Helm values files for Dev, Stage, and Prod.

| Environment | Replicas | Image tag | Values file |
|---|---:|---:|---|
| Dev | 1 | 7 | `environments/dev/values.yaml` |
| Stage | 2 | 8 | `environments/stage/values.yaml` |
| Prod | 3 | 9 | `environments/prod/values.yaml` |

Deploy Dev:

```bash
helm install hello-world-dev ./helm/hello-world \
  -f environments/dev/values.yaml \
  --namespace hello-world-dev \
  --create-namespace
```

Deploy Stage:

```bash
helm install hello-world-stage ./helm/hello-world \
  -f environments/stage/values.yaml \
  --namespace hello-world-stage \
  --create-namespace
```

Deploy Prod:

```bash
helm install hello-world-prod ./helm/hello-world \
  -f environments/prod/values.yaml \
  --namespace hello-world-prod \
  --create-namespace
```

To upgrade an existing environment after changing its values:

```bash
helm upgrade hello-world-dev ./helm/hello-world \
  -f environments/dev/values.yaml \
  --namespace hello-world-dev
```

Use the corresponding release name and values file for Stage and Prod.

### Argo CD GitOps deployment

The Argo CD Application tracks the GitHub repository:

- Repository: `https://github.com/shadysa18-dev/-hello-world-cicd.git`
- Branch: `main`
- Manifest path: `k8s/`
- Destination namespace: `hello-world`
- Automated synchronization: enabled
- Pruning: enabled
- Self-healing: enabled

Argo CD synchronizes changes committed to the tracked GitHub path.

Check the application:

```bash
kubectl get applications -n argocd
```

Check its status:

```bash
kubectl get application hello-world-cicd -n argocd
```

## 5. Troubleshooting

### Jenkins cannot access Docker

Add the Jenkins user to the Docker group:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Verify:

```bash
sudo -u jenkins docker info
```

### Docker Hub authentication fails

Check that the Jenkins credential `dockerhub-creds` exists and contains a valid Docker Hub access token.

Do not store passwords or access tokens in the Jenkinsfile or Git repository.

### Trivy scan fails

Run a manual scan:

```bash
trivy image shadykala/hello-world-app:latest
```

Review the reported vulnerabilities and update the base image or affected dependencies where necessary.

The current Jenkins pipeline blocks CRITICAL findings.

### Kubernetes pods are not starting

