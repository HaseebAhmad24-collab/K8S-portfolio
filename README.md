# KubePortfolio

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/jenkins-%23D24939.svg?style=for-the-badge&logo=jenkins&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)

**KubePortfolio** is a production-grade, cloud-native portfolio website designed to showcase modern DevOps practices. This repository demonstrates a complete GitOps lifecycle—from containerization and continuous integration to automated deployment and dynamic scaling within a Kubernetes cluster.

---

## 🚀 Features

-   **Cloud-Native Delivery:** Containerized using lightweight **Nginx Alpine** images for minimal footprint and maximum security.
-   **Automated CI/CD:** A fully defined `Jenkinsfile` that automates the build-test-deploy lifecycle.
-   **Kubernetes Orchestration:** Declarative infrastructure management via `deployment.yaml` and `Service` configurations.
-   **Dynamic Auto-Scaling:** Integrated **Horizontal Pod Autoscaler (HPA)** that monitors CPU utilization and scales replicas automatically to handle traffic spikes.
-   **High Availability:** Engineered for zero-downtime deployments and load-balanced traffic distribution.

---

## 🛠️ Tech Stack

| Category | Technology |
| :--- | :--- |
| **Frontend** | HTML5 |
| **Web Server** | Nginx (Alpine Linux) |
| **Containerization** | Docker |
| **Orchestration** | Kubernetes (K8s) |
| **CI/CD** | Jenkins |
| **Scaling** | Kubernetes HPA |

---

## 📦 Project Structure

```bash
├── Dockerfile          # Multi-stage build for Nginx
├── Jenkinsfile         # CI/CD pipeline definition
├── deployment.yaml     # K8s Deployment & Service manifests
├── hpa.yaml            # Horizontal Pod Autoscaler configuration
├── index.html          # Portfolio source content
└── README.md           # Documentation
```

---

## 🔧 Installation & Setup

### Prerequisites

-   [Docker](https://www.docker.com/)
-   [Kubectl](https://kubernetes.io/docs/tasks/tools/)
-   A running Kubernetes cluster (Minikube, Kind, EKS, or GKE)
-   Jenkins (optional, for automation)

### 1. Local Development (Docker)

To test the container locally before deploying to the cluster:

```bash
# Build the image
docker build -t kube-portfolio:latest .

# Run the container
docker run -d -p 8080:80 kube-portfolio:latest
```
Visit `http://localhost:8080` to view the site.

### 2. Kubernetes Deployment

Apply the manifests to your cluster in the following order:

```bash
# Deploy the application and service
kubectl apply -f deployment.yaml

# Enable the Horizontal Pod Autoscaler
kubectl apply -f hpa.yaml
```

### 3. Verify Deployment

```bash
# Check Pod status
kubectl get pods

# Check HPA status
kubectl get hpa

# Get Service URL (for Minikube)
minikube service kube-portfolio-service --url
```

---

## 🏗️ CI/CD Pipeline

The included `Jenkinsfile` streamlines the deployment process. The pipeline executes the following stages:

1.  **Code Checkout:** Pulls the latest source code from the repository.
2.  **Docker Build:** Builds a new image tagged with the build number.
3.  **Security Scan:** (Optional) Scans the image for vulnerabilities.
4.  **Deployment:** Updates the Kubernetes manifest and triggers a rolling update on the cluster.

---

## 📈 Scalability & Performance

The project utilizes a `HorizontalPodAutoscaler` defined in `hpa.yaml`. 

-   **Target Metric:** 50% Average CPU Utilization.
-   **Min Replicas:** 2 (Ensures high availability).
-   **Max Replicas:** 10 (Handles high traffic loads).

This configuration ensures that the application remains responsive and cost-efficient by only consuming resources when necessary.

---

## 🤝 Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create. 

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.