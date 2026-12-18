# Automated CI/CD Pipeline Using Jenkins, Docker and Kubernetes (Kind)

## 1. Project Overview

This project demonstrates an automated CI/CD pipeline using AWS EC2, Jenkins, Docker, Docker Hub, Kubernetes (Kind), and Nginx.

The main objective is to automate the process of building, publishing, and deploying a web application whenever a developer makes changes to the source code in GitHub.

Instead of manually building and deploying the application, Jenkins performs the entire process automatically using a GitHub Webhook.

## 2. Project Architecture

The entire CI/CD environment is hosted on a single AWS EC2 instance.

The EC2 instance runs:
- Jenkins for CI/CD automation.
- Docker for building and managing container images.
- Kind for running a local Kubernetes cluster.
- kubectl for managing Kubernetes resources.

Docker Hub is used as the container image registry, and GitHub stores the application source code and pipeline configuration.

## 3. CI/CD Workflow

```text
              Developer
                  |
                  |
             Push Code
                  |
                  v
           GitHub Repository
                  |
                  |
            GitHub Webhook
                  |
                  v
            Jenkins Server
                  |
                  v
          Checkout Source Code
                  |
                  v
          Build Docker Image
                  |
                  v
          Login to Docker Hub
                  |
                  v
          Push Docker Image
                  |
                  v
          Deploy to Kubernetes
                  |
                  v
             Kind Cluster
                  |
             -------------
             |           |
             v           v
          Nginx Pod 1  Nginx Pod 2
             |           |
             -------------
                  |
                  v
          Kubernetes Service
                  |
                  v
             NodePort 30080
                  |
                  v
           Updated Web Application
```

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts the CI/CD environment |
| Amazon Linux 2023 | Server operating system |
| Git | Version control |
| GitHub | Stores application code |
| GitHub Webhook | Automatically triggers Jenkins |
| Jenkins | Automates the CI/CD pipeline |
| Docker | Builds application container images |
| Docker Hub | Stores Docker images |
| Kubernetes (Kind) | Manages application containers |
| kubectl | Communicates with Kubernetes |
| Nginx | Serves the web application |
| HTML and CSS | Creates the frontend webpage |

## 5. Project Repository Structure

```text
jenkins-kind-cicd/
│
├── Dockerfile
│
├── Jenkinsfile
│
├── deployment.yaml
│
├── service.yaml
│
├── index.html
│
└── README.md
```

### File Description

**Dockerfile**
- Uses the official Nginx image.
- Copies the HTML application into the Nginx web directory.
- Exposes port 80.

**Jenkinsfile**
- Defines the automated CI/CD pipeline.
- Downloads source code from GitHub.
- Builds the Docker image.
- Pushes the image to Docker Hub.
- Deploys the updated image to Kubernetes.

**deployment.yaml**
- Defines the Kubernetes Deployment.
- Creates two application replicas.
- Runs the Nginx container.

**service.yaml**
- Creates a Kubernetes NodePort Service.
- Exposes the application through port 30080.

**index.html**
- Contains the frontend application.
- Uses HTML and CSS to display the web dashboard.

## 6. How the CI/CD Pipeline Works

### Step 1: Developer Pushes Code to GitHub

The developer makes changes to the application, such as updating the HTML webpage.

The changes are committed and pushed to the GitHub repository.

### Step 2: GitHub Webhook

GitHub sends a notification to Jenkins whenever new code is pushed.

The webhook automatically triggers the Jenkins pipeline.

There is no need to click Build Now manually.

### Step 3: Jenkins Checkout

Jenkins connects to the GitHub repository and downloads the latest source code.

### Step 4: Docker Image Build

Jenkins executes the Docker build command using the Dockerfile.

The Docker image contains:
- Nginx web server.
- Updated HTML application.

### Step 5: Push Image to Docker Hub

Jenkins authenticates with Docker Hub using stored Jenkins credentials.

The newly created Docker image is pushed to Docker Hub using a unique build number as its tag.

Example:

```text
dockerhub-username/kind-app:5
```

### Step 6: Kubernetes Deployment

Jenkins communicates with the Kind Kubernetes cluster using kubectl.

It applies the Kubernetes Deployment and Service YAML files and updates the Deployment with the newly built Docker image.

Kubernetes performs a rolling update to replace the old application pods with new ones.

### Step 7: Application Access

The Kubernetes NodePort Service exposes the application on port 30080.

Users can access the application using:

```text
http://EC2-PUBLIC-IP:30080
```

## 7. Kubernetes Configuration

| Configuration | Value |
|---|---|
| Cluster | Kind |
| Deployment | kind-app |
| Replicas | 2 |
| Container | Nginx |
| Container Port | 80 |
| Service | kind-app-service |
| Service Type | NodePort |
| NodePort | 30080 |

## 8. How Automatic Updates Work

For example, suppose the developer changes the website heading from:

```html
<h2>Welcome to My DevOps Project!</h2>
```

To:

```html
<h2>Welcome to My Automated CI/CD Project!</h2>
```

After committing and pushing the change:

1. GitHub sends a webhook notification.
2. Jenkins automatically starts a new build.
3. Jenkins downloads the updated code.
4. Docker builds a new image.
5. Jenkins pushes the image to Docker Hub.
6. Kubernetes updates the application pods.
7. The new webpage becomes available.

The developer does not need to manually build the Docker image or deploy the application.

## 9. Project Outcome

Successfully implemented an automated CI/CD pipeline using Jenkins, Docker, Docker Hub, and Kubernetes (Kind).

The project demonstrates:
- Automated builds using Jenkins.
- GitHub Webhook integration.
- Docker image creation and publishing.
- Kubernetes application deployment.
- Application updates through automated CI/CD.
- Running multiple application replicas.

## 10. Conclusion

This project demonstrates how DevOps tools can work together to automate application delivery.

By integrating GitHub, Jenkins, Docker, and Kubernetes, application changes can be built, published, and deployed automatically.

The complete CI/CD environment runs on a single AWS EC2 instance, making this a practical hands-on DevOps learning project.
