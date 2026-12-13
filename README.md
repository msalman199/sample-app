# 🚀 Kubernetes CI/CD Automation with Drone CI | kind

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-Container_Orchestration-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/Drone_CI-CI%2FCD_Automation-blue?style=for-the-badge&logo=drone" />
  <img src="https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/kind-Local_Kubernetes-326CE5?style=for-the-badge" />
  <img src="https://img.shields.io/badge/GitOps-Deployment-orange?style=for-the-badge&logo=git" />
</p>

## 📌 Project Overview

This hands-on lab focuses on implementing an automated Kubernetes Continuous Integration and Continuous Deployment (CI/CD) environment using **Drone CI, Kubernetes, kind, and Docker**.

The project demonstrates how to establish a local Kubernetes cluster, configure Drone CI server and runner components, implement Kubernetes Service Accounts and Role-Based Access Control (RBAC), and automate application deployments through version-controlled pipeline configurations.

It also covers secure credential management, container health checks, resource management, automated rollout verification, and deployment validation.

## 🎯 Lab Objectives

- 🚀 Set up a local Kubernetes cluster using kind.
- ⚙️ Install and configure Drone CI server and runner.
- 🔐 Configure Kubernetes Service Accounts and RBAC permissions.
- 📦 Develop a containerized sample application.
- 🧪 Implement automated application testing.
- 🔨 Build container images through CI/CD pipelines.
- ☸️ Automate Kubernetes application deployments.
- ❤️ Configure application health checks and resource limits.
- 🔑 Implement secure secrets management.
- 📊 Verify deployment rollouts and application availability.
- 🛡️ Apply Kubernetes security best practices.

## 🧰 Technologies & Tools

| Technology | Purpose |
|---|---|
| Kubernetes | Container orchestration |
| kind | Local Kubernetes cluster |
| Drone CI | CI/CD pipeline automation |
| Docker | Containerization |
| Docker Runner | Pipeline execution |
| kubectl | Kubernetes cluster management |
| YAML | Kubernetes and pipeline configuration |
| RBAC | Access control and authorization |
| Git | Version control |
| Bash | Automation and administration |

## 🏗️ Project Architecture

```text
                 Developer
                     |
                     |
                 Git Push
                     |
                     ▼
              +--------------+
              | Git Repository|
              +--------------+
                     |
                     ▼
              +--------------+
              |  Drone CI    |
              |   Server     |
              +--------------+
                     |
                     ▼
              +--------------+
              | Drone Runner |
              +--------------+
                     |
              CI/CD Pipeline
                     |
          +----------+----------+
          |          |          |
          ▼          ▼          ▼
        Test       Build     Security
          |          |          |
          +----------+----------+
                     |
                     ▼
              Container Image
                     |
                     ▼
              Kubernetes API
                     |
                     ▼
              +--------------+
              | kind Cluster |
              +--------------+
                     |
                     ▼
              Kubernetes
               Deployment
                     |
                     ▼
                Application
                     |
              Health Checks
                     |
                     ▼
              Rollout Verification
```

## 📚 Lab Implementation

### 🔹 Task 1: Kubernetes Environment Setup Using kind

Established a local Kubernetes environment using kind to provide a development and testing platform.

**Key Activities:**

- Installed and configured kind.
- Created a local Kubernetes cluster.
- Verified cluster connectivity.
- Configured kubectl for cluster management.
- Inspected Kubernetes nodes and namespaces.
- Prepared the cluster for CI/CD integration.

**Verification Commands:**

```bash
kind create cluster --name drone-cluster

kubectl cluster-info

kubectl get nodes

kubectl get namespaces

kubectl get pods -A
```

### 🔹 Task 2: Drone CI Server and Runner Configuration

Installed and configured Drone CI components to automate application build and deployment workflows.

**Key Activities:**

- Deployed Drone CI server.
- Configured Drone runner.
- Established server-runner communication.
- Configured CI/CD environment variables.
- Connected the Git repository.
- Prepared pipeline execution infrastructure.

**Important Components:**

- Drone CI Server
- Drone Runner
- Git Repository Integration
- Pipeline Configuration
- Environment Variables

### 🔹 Task 3: Kubernetes Service Accounts and RBAC

Implemented Kubernetes authentication and authorization using Service Accounts and Role-Based Access Control.

**Key Activities:**

- Created a dedicated Kubernetes Service Account for Drone CI.
- Configured Roles and RoleBindings.
- Assigned minimum required permissions.
- Enabled secure Kubernetes API access.
- Verified service account authorization.
- Applied the principle of least privilege.

**Example Service Account:**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: drone-deployer
  namespace: default
```

**Example RBAC Role:**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployment-manager
  namespace: default

rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch

  - apiGroups: [""]
    resources: ["services"]
    verbs:
      - get
      - list
      - create
      - update
      - patch
```

**Verification Commands:**

```bash
kubectl get serviceaccounts

kubectl get roles

kubectl get rolebindings

kubectl auth can-i create deployments \
  --as=system:serviceaccount:default:drone-deployer
```

### 🔹 Task 4: Containerized Application Development

Developed a sample application and prepared it for automated container-based deployment.

**Key Activities:**

- Created the application source code.
- Developed a Dockerfile.
- Configured application health checks.
- Implemented container resource management.
- Prepared the application image for CI/CD integration.

**Example Dockerfile:**

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY . .

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 5000

HEALTHCHECK --interval=30s \
  --timeout=5s \
  --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')"

CMD ["python", "app.py"]
```

### 🔹 Task 5: Drone CI/CD Pipeline Development

Created a comprehensive `.drone.yml` pipeline to automate application testing, image building, and Kubernetes deployment.

**Pipeline Stages:**

| Stage | Description |
|---|---|
| Testing | Validate application functionality |
| Build | Build the Docker container image |
| Deployment | Deploy application to Kubernetes |
| Verification | Verify deployment rollout |
| Health Checking | Validate application health |

**Pipeline Responsibilities:**

- Automated source code validation.
- Application testing.
- Docker image building.
- Secure credential handling.
- Kubernetes deployment automation.
- Deployment rollout verification.

**Example Pipeline Structure:**

```yaml
kind: pipeline
type: docker
name: kubernetes-cicd

steps:

  - name: test
    image: python:3.11
    commands:
      - pip install -r requirements.txt
      - python -m pytest

  - name: build
    image: plugins/docker
    settings:
      repo: example/sample-app
      tags:
        - latest

  - name: deploy
    image: bitnami/kubectl
    commands:
      - kubectl apply -f kubernetes/
      - kubectl rollout status deployment/sample-app
```

**Note:** This is an illustrative pipeline structure. Actual image registry credentials, Kubernetes authentication, runner permissions, and deployment configuration must be supplied according to the environment.

### 🔹 Task 6: Automated Kubernetes Deployment

Implemented automated deployment workflows to release the containerized application into the Kubernetes cluster.

**Key Activities:**

- Created Kubernetes deployment manifests.
- Configured application replicas.
- Defined container images.
- Applied resource requests and limits.
- Configured health probes.
- Automated deployment using Drone CI.
- Verified Kubernetes rollout status.
- Checked application pod health.

**Example Deployment Manifest:**

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: sample-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: sample-app

  template:
    metadata:
      labels:
        app: sample-app

    spec:
      containers:
        - name: sample-app

          image: example/sample-app:latest

          ports:
            - containerPort: 5000

          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"

            limits:
              memory: "256Mi"
              cpu: "500m"

          readinessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 5
            periodSeconds: 10

          livenessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 15
            periodSeconds: 20
```

**Deployment Verification:**

```bash
kubectl apply -f kubernetes/

kubectl get deployments

kubectl get pods

kubectl rollout status deployment/sample-app

kubectl describe deployment sample-app

kubectl get services
```

### 🔹 Task 7: Secrets Management and Security

Implemented secure credential handling to protect sensitive information throughout the CI/CD process.

**Security Activities:**

- Configured CI/CD secrets.
- Protected registry credentials.
- Managed Kubernetes authentication securely.
- Applied least-privilege RBAC permissions.
- Avoided hardcoding sensitive credentials.
- Restricted service account permissions.
- Improved deployment security.

**Important Security Practices:**

- 🔐 Never commit passwords, tokens, or private keys to Git.
- 🛡️ Use dedicated service accounts.
- 🔑 Grant only necessary Kubernetes permissions.
- 📦 Store registry credentials securely.
- 🔍 Regularly review RBAC permissions.
- ⚙️ Separate development and production credentials.

## 🔍 Important Kubernetes Commands

**Cluster Management:**

```bash
kind get clusters

kubectl cluster-info

kubectl get nodes

kubectl get namespaces
```

**Application Management:**

```bash
kubectl get deployments

kubectl get pods -o wide

kubectl get services

kubectl describe pods

kubectl logs deployment/sample-app
```

**Deployment Management:**

```bash
kubectl apply -f kubernetes/

kubectl rollout status deployment/sample-app

kubectl rollout history deployment/sample-app

kubectl rollout undo deployment/sample-app
```

**RBAC Verification:**

```bash
kubectl get serviceaccounts

kubectl get roles

kubectl get rolebindings

kubectl auth can-i get pods
```

## 🛡️ Security Best Practices

| Security Area | Implementation |
|---|---|
| Authentication | Kubernetes Service Accounts |
| Authorization | RBAC |
| Permissions | Least Privilege |
| Credentials | Secure CI/CD Secrets |
| Container Security | Resource Management |
| Application Health | Readiness and Liveness Probes |
| Deployment Security | Controlled Kubernetes Access |
| Configuration | Version-Controlled YAML |

## 🎓 Skills Gained

Through this hands-on lab, I strengthened my practical knowledge of:

- ☸️ Kubernetes cluster administration.
- 🚀 kind cluster deployment and management.
- ⚙️ Drone CI server and runner configuration.
- 🔄 Continuous Integration and Continuous Deployment.
- 🐳 Docker containerization.
- 🔐 Kubernetes Service Accounts and RBAC.
- 📦 Automated container image building.
- 🧪 Automated application testing.
- 🚀 Kubernetes deployment automation.
- ❤️ Application health checks and rollout verification.
- 🔑 CI/CD secrets management.
- 🛡️ DevSecOps and Kubernetes security practices.
- 📜 Infrastructure as Code.
- 🔧 GitOps-based deployment workflows.

## 🏆 Conclusion

Successfully completed this comprehensive Kubernetes CI/CD automation lab using kind, Drone CI, Docker, and Kubernetes.

Established a complete local Kubernetes environment, configured Drone CI server and runner components, and implemented secure Kubernetes Service Accounts and RBAC permissions.

Developed a sample containerized application with health checks and resource management, then created comprehensive CI/CD pipelines using `.drone.yml` to automate application testing, container image building, and Kubernetes deployments.

Additionally, implemented automated rollout verification, application health checking, and secure secrets management while following Kubernetes security best practices.

This lab demonstrated the practical application of **Infrastructure as Code (IaC)** and **GitOps principles**, where deployment configurations and automation workflows are maintained through version-controlled files.

The experience strengthened my understanding of modern DevOps engineering, cloud-native application deployment, CI/CD automation, Kubernetes security, and reliable software delivery.

---

<p align="center">
  <b>🚀 Automate Everything | ☸️ Kubernetes | 🔄 CI/CD | 🛡️ DevSecOps</b>
  <br><br>
  <i>Learn • Build • Automate • Deploy • Secure</i>
</p>
