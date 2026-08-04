# 🚀 Argo Events CI/CD Pipeline on Amazon EKS

A complete cloud-native CI/CD pipeline built using **Argo Workflows**, **Argo Events**, **Amazon EKS**, **Kaniko**, **Docker Hub**, and **Kubernetes**.

The pipeline automatically clones the application, installs dependencies, runs tests, builds the application, creates a Docker image using Kaniko, pushes it to Docker Hub, and deploys the latest version to an Amazon EKS cluster.

![Website](assests/website.png)

---

# 🏗️ Architecture

![Architecture](assests/main-workflow.png)

---

# ✨ Features

- Event-driven CI/CD using Argo Events
- Workflow orchestration using Argo Workflows
- Kubernetes-native execution
- Persistent workspace using Amazon EBS (PVC)
- Docker image build without Docker daemon using Kaniko
- Push images to Docker Hub
- Automatic rolling deployment to Kubernetes
- LoadBalancer service for application access
- Modular YAML manifests

---

# 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| Amazon EKS | Kubernetes Cluster |
| Argo Workflows | CI Pipeline |
| Argo Events | Event-driven Automation |
| Kaniko | Docker Image Builder |
| Docker Hub | Image Registry |
| GitHub | Source Code |
| Amazon EBS CSI | Persistent Storage |
| Kubernetes | Container Orchestration |
| React + Vite | Demo Application |

---

# ⚙️ Workflow Pipeline

The WorkflowTemplate executes the following stages:

## 1️⃣ Clone Repository

- Cleans the workspace
- Clones the GitHub repository into a Persistent Volume

---

## 2️⃣ Install Dependencies

Runs:

```bash
npm ci
```

---

## 3️⃣ Run Tests

Runs:

```bash
npm test
```

---

## 4️⃣ Build Application

Runs:

```bash
npm run build
```

---

## 5️⃣ Build Docker Image

Kaniko builds the Docker image directly inside Kubernetes.

Image:

```
zaid2044/turbine:latest
```

The image is pushed to Docker Hub.

---

## 6️⃣ Deploy Application

The deployment performs a rolling restart:

```bash
kubectl rollout restart deployment/turbine -n argo
kubectl rollout status deployment/turbine -n argo
```

The application is updated without downtime.

---

# 📦 Persistent Storage

The pipeline uses an Amazon EBS Persistent Volume.

PVC:

```
workspace-pvc
```

Storage Class:

```
gp3
```

Benefits:

- Shared workspace between workflow steps
- Faster execution
- No need to clone the repository multiple times

---

# 🚀 Deploying

Apply the manifests:

```bash
kubectl apply -f manifests/storage/
kubectl apply -f manifests/rbac/
kubectl apply -f manifests/deploy/
kubectl apply -f manifests/events/
kubectl apply -f manifests/sensors/
kubectl apply -f manifests/workflows/
```

---

# ▶️ Run the Workflow Manually

```bash
argo submit --from workflowtemplate/ci-pipeline -n argo --watch
```

---

# 🌐 Access Argo Workflows UI

```bash
kubectl port-forward -n argo svc/argo-workflows-server 2746:2746
```

Open:

```
http://localhost:2746
```

---

# 🌍 Access the Application

```bash
kubectl get svc -n argo
```

Open the LoadBalancer URL in your browser.

---

# 📸 Screenshots

![Argo-dashboard](assests/argo-workflow.png)
---

Cloud | DevOps | Kubernetes | AWS | CI/CD | Argo Workflows | Argo Events