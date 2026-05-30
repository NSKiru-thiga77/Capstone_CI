# application-code
# CI/CD Pipeline for Microservices with Jenkins, Docker & Argo CD on EKS 
“Designed and implemented a complete CI/CD pipeline for microservices deployment to Amazon EKS using Jenkins, Docker, and Argo CD, following a GitOps workflow with separate source and deployment repositories.”


“This repository demonstrates an end-to-end CI/CD pipeline for building and containerizing microservices using Jenkins and Docker. It uses a separate deployment repository with Argo CD to automatically deploy applications to an Amazon EKS cluster using a GitOps workflow.”

Set up a Jenkins pipeline to build Docker images on every code commit and push them to a container registry such as AWS ECR or Docker Hub.

Organize microservices and Kubernetes manifests in a GitOps-friendly structure using separate repositories.

Configure Argo CD to automatically sync manifests from Git and deploy applications to an Amazon EKS cluster. 🚀

**#Pipeline workflow**

1.Developer pushes code to the Source Repository.
2.Jenkins CI pipeline triggers, runs SonarQube code analysis, builds the Docker image, and pushes it to AWS ECR.
3.Jenkins updates the Kubernetes deployment.yaml with the new image tag and commits the change to the Deployment Repository.
4.Argo CD detects the update, syncs the manifests, and deploys the application to Amazon EKS.
5.The application becomes live on Kubernetes.

# Final Architecture

```
Developer
   ↓
GitHub (Source Repo)
   ↓
Jenkins Pipeline
   ↓
Docker Build
   ↓
AWS ECR
   ↓
Update Deployment Repo
   ↓
ArgoCD (GitOps)
   ↓
Kubernetes (EKS)
   ↓
LoadBalancer
   ↓
Browser → HTML Website
   ↓
Monitoring

```


## Jenkins Installation

Create the EC2 - t2.large .. install the java and jenkins  
```bash
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins
```

## Docker Installation

Jenkins needs Docker access to build Docker images during the CI pipeline.

### Commands:

```bash
sudo apt-get update
sudo apt install -y docker.io
sudo su - 
usermod -aG docker jenkins
usermod -aG docker ubuntu
systemctl restart jenkins
```

---

## SonarQube Installation

Run SonarQube using Docker (recommended for lab/demo environments).

### Commands:

```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:latest
```

**Note:** You must manually generate a SonarQube token after logging into the dashboard

## Sonar Scanner Installation

Sonar Scanner is required for Jenkins to run code quality analysis.

### Commands:

```bash
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-5.0.1.3006-linux.zip
sudo apt install -y unzip
unzip sonar-scanner-cli-5.0.1.3006-linux.zip
sudo mv sonar-scanner-5.0.1.3006-linux /opt/sonar-scanner

export PATH=$PATH:/opt/sonar-scanner/bin
```

---

## Trivy Installation

Trivy is used to scan Docker images for security vulnerabilities.

### **Commands:**

```bash
sudo apt-get update
sudo apt-get install -y wget gnupg lsb-release

# Create keyrings directory
sudo mkdir -p /etc/apt/keyrings

# Download and add Trivy GPG key
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | \
gpg --dearmor | sudo tee /etc/apt/keyrings/trivy.gpg > /dev/null

# Add Trivy repository
echo "deb [signed-by=/etc/apt/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | \
sudo tee /etc/apt/sources.list.d/trivy.list

# Update packages
sudo apt-get update

# Install Trivy
sudo apt-get install -y trivy
```

---
## Install AWSCLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version

#Configure AWS CLI
aws configure
```
## Install and Configure kubectl
```bash
curl -o kubectl https://s3.us-west-2.amazonaws.com/amazon-eks/1.29.0/2024-01-04/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --client
```

---

## Install eksctl EKS Cluster

```bash
curl --silent --location \
"https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
| tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version

```
##Create EKS Cluster

```bash
eksctl create cluster \
--name devops-cluster \
--region us-east-1 \
--nodegroup-name workers \
--node-type t3.medium \
--nodes 2

#Verify EKS Cluster
kubectl get nodes

```
---

## Install Helm 3

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

Ensure nodes are listed and ready.

---

## Install Argo CD in EKS

Create a namespace:

```bash
kubectl create namespace argocd
```

Use this values.yaml for exposing argocd in NodePort
```yaml
# Basic Argo CD values for NodePort exposure
server:
  service:
    type: NodePort
    nodePortHttp: 30080        # optional — choose a fixed NodePort (HTTP)
    nodePortHttps: 30443       # optional — choose a fixed NodePort (HTTPS)
    ports:
      http: 80
      https: 443
  ingress:
    enabled: false
  insecure: true                # serve UI without enforcing HTTPS (for lab use)
  extraArgs:
    - --insecure                # disable TLS redirection in ArgoCD server

configs:
  cm:
    # Disable TLS redirect so UI works over plain HTTP
    server.insecure: "true"

redis:
  enabled: true

controller:
  replicas: 1
repoServer:
  replicas: 1
applicationSet:
  replicas: 1
```

Install Argo CD using the official Helm:
```bash
# Add and update the Argo Helm repo
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

# Install using the NodePort values file
helm upgrade --install argocd argo/argo-cd \
  -n argocd \
  -f values.yaml
```

Verify installation:

```bash
kubectl get pods -n argocd
```

---

## Access the Argo CD UI

Access via browser:
Allow ==30080== port in Worker Node Security Group 
```
https://<ec2-publicip>:30080
```

Get the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o yaml
echo <base64secret> | base64 --decode
```

Login using:

```
Username: admin
Password: <decoded-password>
```
## Deploy Monitoring

Add Helm Repo

```bash
helm repo add prometheus-community \
https://prometheus-community.github.io/helm-charts

helm repo update
```
## Install kube-prometheus-stack

```bash
kubectl create namespace monitoring

helm install monitoring \
prometheus-community/kube-prometheus-stack \
-n monitoring
```
---

