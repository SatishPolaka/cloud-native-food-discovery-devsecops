# Cloud-Native Food Discovery Platform | End-to-End DevSecOps

## Project Overview

This project demonstrates an end-to-end DevSecOps implementation for a React-based food discovery application, integrating CI/CD automation, code quality analysis, security scanning, containerisation, Kubernetes orchestration and infrastructure monitoring.

The implementation uses Jenkins to automate the CI/CD pipeline, SonarQube for static code analysis, OWASP Dependency-Check and Trivy for security scanning, and Docker for application containerisation.

The application is deployed using Docker and Kubernetes, with Amazon EKS used for managed Kubernetes deployment. Argo CD is incorporated for GitOps-based deployment, while Prometheus and Grafana provide infrastructure and CI/CD monitoring.

The primary focus of this project is implementing DevOps and DevSecOps practices across the application delivery lifecycle.

## Architecture

```text
                 Developer
                     |
                     v
                   GitHub
                     |
                     v
                  Jenkins
                     |
          +----------+----------+
          |          |          |
          v          v          v
       SonarQube   OWASP      Trivy
       Analysis   Scanner    FS Scan
          |          |          |
          +----------+----------+
                     |
                     v
               Docker Build
                     |
                     v
               Docker Image
                     |
                     v
               Docker Hub
                     |
                     v
              Docker Scout
                     |
                     v
              Docker Deployment
                     |
                     v
                Application


              Kubernetes / EKS
                     |
                     v
                Deployment
                     |
                     v
                Application
                     |
                     v
                 Argo CD


              Monitoring Stack
                     |
              +------+------+
              |             |
              v             v
           Prometheus     Grafana
              |
         Node Exporter
              |
         Jenkins Metrics
```

## Technology Stack

| Category | Technologies |
|---|---|
| Application | React.js |
| Cloud Platform | AWS |
| Version Control | Git, GitHub |
| CI/CD | Jenkins |
| Code Quality | SonarQube |
| Dependency Scanning | OWASP Dependency-Check |
| Security Scanning | Trivy |
| Image Analysis | Docker Scout |
| Containerisation | Docker |
| Container Registry | Docker Hub |
| Container Orchestration | Kubernetes |
| Managed Kubernetes | Amazon EKS |
| GitOps | Argo CD |
| Monitoring | Prometheus |
| Visualisation | Grafana |
| Infrastructure Metrics | Node Exporter |
| Operating System | Ubuntu Linux |

## Implementation Stages

### Stage 1: Application Containerisation and CI/CD

The first stage focuses on automating the application build, security analysis and Docker deployment using Jenkins.

**Implemented pipeline stages:**

1. Clean Jenkins workspace.
2. Checkout application source code from GitHub.
3. Perform static code analysis using SonarQube.
4. Evaluate code quality using SonarQube Quality Gate.
5. Install NPM dependencies.
6. Perform dependency vulnerability scanning using OWASP Dependency-Check.
7. Perform filesystem security scanning using Trivy.
8. Build the Docker image.
9. Tag and push the Docker image to Docker Hub.
10. Analyse the Docker image using Docker Scout.
11. Deploy the application inside a Docker container.
12. Send pipeline execution notifications through email.

### Stage 2: Kubernetes Deployment

The second stage focuses on deploying the containerised application to a Kubernetes cluster.

**Components:**

- Kubernetes Deployment.
- Multiple application replicas.
- Kubernetes NodePort Service.
- Amazon EKS cluster.

### Stage 3: Monitoring and Observability

Prometheus and Grafana are integrated to monitor infrastructure and CI/CD components.

**Monitoring components:**

- Prometheus – Metrics collection and monitoring.
- Node Exporter – Linux infrastructure metrics.
- Jenkins Prometheus integration – CI/CD pipeline metrics.
- Grafana – Monitoring dashboards and visualisation.

### Stage 4: GitOps Deployment

Argo CD is included to implement GitOps-based application deployment on Kubernetes.

The objective is to manage Kubernetes application deployments through Git-based configuration and synchronisation.

## Project Structure

```text
cloud-native-food-discovery-devsecops/
│
├── Dockerfile
├── jenkinsfile
├── package.json
├── package-lock.json
│
├── Kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── node-service.yaml
│
├── public/
├── src/
│
├── .gitignore
└── README.md
```

## Key DevOps Objectives

- Automate application delivery using Jenkins CI/CD.
- Integrate SonarQube for static code analysis.
- Identify vulnerable dependencies using OWASP Dependency-Check.
- Perform filesystem and container image security scanning using Trivy.
- Analyse Docker images using Docker Scout.
- Build and publish Docker images to Docker Hub.
- Deploy containerised applications using Kubernetes.
- Explore managed Kubernetes deployment using Amazon EKS.
- Implement GitOps deployment using Argo CD.
- Monitor infrastructure and Jenkins metrics using Prometheus and Grafana.

## Planned Production Enhancements

The following improvements are planned as part of the ongoing development:

- Multi-stage Docker builds.
- Nginx-based production application serving.
- Immutable Docker image tagging.
- Automated application testing.
- Enforced SonarQube quality gates.
- Kubernetes readiness and liveness probes.
- CPU and memory resource requests and limits.
- AWS Application Load Balancer Ingress.
- Horizontal Pod Autoscaling.
- Kubernetes security hardening.
- Automated deployment rollback.
- Enhanced Prometheus alerting.
- Grafana monitoring dashboards.
- Complete Jenkins and Argo CD GitOps integration.

## Conclusion

This project demonstrates the integration of CI/CD automation, DevSecOps security practices, Docker containerisation, Kubernetes orchestration, GitOps and infrastructure monitoring.

The objective is to build a reliable and maintainable application delivery workflow using industry-relevant DevOps tools and AWS cloud infrastructure.