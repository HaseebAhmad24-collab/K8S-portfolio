# K8S-portfolio

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/jenkins-%23D24939.svg?style=for-the-badge&logo=jenkins&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)

A high-availability, cloud-native portfolio website engineered for the modern web. This project demonstrates a production-grade deployment workflow utilizing Docker containerization, Jenkins CI/CD automation, and Kubernetes orchestration with dynamic scaling.

## 🚀 Features

-   **Cloud-Native Architecture:** Containerized using lightweight Alpine-based Nginx images.
-   **Automated CI/CD:** Integrated `Jenkinsfile` for streamlined building, testing, and deployment.
-   **Kubernetes Orchestration:** Declarative deployment and service management using `deployment.yaml`.
-   **Auto-Scaling:** Optimized for performance with a Horizontal Pod Autoscaler (`hpa.yaml`) that adjusts resources based on CPU utilization.
-   **High Availability:** Load-balanced traffic distribution to ensure zero downtime.

## 🛠️ Tech Stack

-   **Frontend:** HTML5
-   **Web Server:** Nginx (Alpine)
-   **Containerization:** Docker
-   **Orchestration:** Kubernetes (K8s)
-   **CI/CD Pipeline:** Jenkins
-   **Scaling:** K8s Horizontal Pod Autoscaler (HPA)

## 📦 Installation & Setup

### Prerequisites

-   [Docker](https://www.docker.com/) installed locally.
-   [Kubectl](https://kubernetes.io/docs/tasks/tools/) configured to a running cluster (Minikube, EKS, GKE, etc.).
-   [Jenkins](https://www.jenkins.io/) (Optional, for CI/CD automation).

### Local Development (Docker)

To run the portfolio locally using Docker:

1.  **Build the image:**
    ```bash
    docker build -t k8s-portfolio:latest .
    ```

2.  **Run the container:**
    ```bash
    docker run -d -p 8080:80 k8s-portfolio:latest
    ```
    Access the site at `http://localhost:8080`.

### Kubernetes Deployment

To deploy the application to your Kubernetes cluster:

1.  **Apply the Deployment and Service:**
    ```bash
    kubectl apply -f deployment.yaml
    ```

2.  **Enable Autoscaling:**
    ```bash
    kubectl apply -f hpa.yaml
    ```

3.  **Verify the pods:**
    ```bash
    kubectl get pods
    ```

## 🏗️ CI/CD Pipeline

The included `Jenkinsfile` automates the delivery process. The pipeline is designed to:
1.  **Checkout:** Pull the latest code from the repository.
2.  **Build:** Generate a new Docker image from the `Dockerfile`.
3.  **Deploy:** Update the Kubernetes cluster with the latest image version.

## 📈 Scalability

This project includes a Horizontal Pod Autoscaler configuration. The HPA monitors the resource consumption of the pods and automatically scales the number of replicas up or down based on defined CPU thresholds, ensuring the portfolio remains responsive under heavy traffic.

## 🤝 Contributing

Contributions are welcome! Please follow these steps:
1. Fork the project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.