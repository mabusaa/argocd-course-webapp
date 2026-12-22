# ArgoCD Course - Web Application

[🇬🇧 English](README.md) | [🇪🇸 Español](README.es.md)

Example of a simple web application designed to demonstrate application delivery using Kubernetes and GitOps principles.

## Project Structure

```text
.
├── .github/
│   └── workflows/       # GitHub Actions workflows
├── WebApplication1/     # Web application source code
├── helm/
│   └── webapp/          # Helm chart
└── .gitignore
```

## Technologies

- **GitHub Actions** – CI pipeline automation.
- **Kubernetes** – Container orchestration.
- **Helm** – Kubernetes application packaging.
- **Argo CD** – GitOps continuous delivery.

## Overview

The project provides a sample web application and the resources required to integrate it into an automated deployment workflow.

The main objectives are:

- Automate the application CI pipeline.
- Package the application for Kubernetes using Helm.
- Manage application deployment through Argo CD.
- Demonstrate GitOps-based deployment practices.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/zabapuen/argocd-course-webapp.git
cd argocd-course-webapp
```

Explore the application source code, GitHub Actions workflows and Helm chart to understand the CI/CD workflow.

## License

This project is intended for educational and demonstration purposes.
