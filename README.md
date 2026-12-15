# ⚡ k3s-flux

<h3 align="center">A GitOps-managed Kubernetes homelab</h3>

<p align="center">
  Infrastructure as Code · Continuous Reconciliation · Self-hosted Applications
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-k3s-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/GitOps-Flux-5468FF?style=for-the-badge&logo=flux&logoColor=white" />
  <img src="https://img.shields.io/badge/Automation-Renovate-1A1F6C?style=for-the-badge&logo=renovate&logoColor=white" />
  <img src="https://img.shields.io/badge/Secrets-SOPS-FF9900?style=for-the-badge&logo=mozilla&logoColor=white" />
</p>

---

## Overview

This repository contains the infrastructure configuration for my personal **Kubernetes homelab**, powered by [k3s](https://k3s.io/) and managed through [Flux CD](https://fluxcd.io/).

The primary goal is to build a reproducible, declarative infrastructure where Git is the source of truth.

Rather than manually managing applications and Kubernetes resources, I use GitOps principles to continuously reconcile the cluster with the configuration stored in this repository.

This is also my playground for exploring Kubernetes, cloud-native technologies, infrastructure automation and DevOps practices.

## Architecture

The repository follows a modular structure, separating cluster configuration, applications, infrastructure controllers, databases, monitoring and CI/CD runners.

```mermaid
flowchart TD
    A["GitHub Repository"] --> B["Flux CD"]
    B --> C["Cluster Configuration"]

    C --> D["Infrastructure Controllers"]
    C --> E["Applications"]
    C --> F["Monitoring"]
    C --> G["Databases"]
    C --> H["GitHub Actions Runners"]

    D --> I["Cluster Services"]
    E --> J["Self-hosted Applications"]
    F --> K["Prometheus / Grafana"]
    G --> L["Persistent Data"]
    H --> M["CI/CD Workloads"]
```

## Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Kubernetes | k3s | Lightweight Kubernetes distribution |
| GitOps | Flux CD | Continuous reconciliation |
| TLS | cert-manager | Certificate lifecycle management |
| Secrets | SOPS + age | Encrypted Kubernetes manifests |
| Monitoring | Prometheus + Grafana | Metrics and observability |
| Automation | Renovate | Automated pull requests for infrastructure updates |
| CI/CD | GitHub Actions | Workflow automation |
| Runners | Actions Runner Controller | Kubernetes-hosted GitHub Actions runners |
| Database | CloudNativePG | PostgreSQL cluster management |

## Repository Structure

```text
.
├── apps/
│   └── staging/                 # Application configurations
│
├── clusters/
│   └── staging/                 # Flux CD cluster configuration
│
├── databases/                   # Database resources and configuration
│
├── infrastructure/
│   └── controllers/             # Infrastructure controllers
│
├── monitoring/                  # Monitoring and observability
│
├── runners/
│   └── staging/
│       └── scale-set-blog/      # GitHub Actions runner scale set
│
├── renovate.json                # Automated pull requests for infrastructure updates
└── README.md
```

## Applications

The cluster hosts a collection of self-hosted services and custom applications.

| Application | Description |
|---|---|
| [Garage](https://garagehq.deuxfleurs.fr/) | Self-hosted S3-compatible object storage |
| [CalendarIT](https://github.com/Richy1989/calendarIT) | Self-hosted calendar |
| [Personal Blog](https://github.com/xFilipWozniakx/blog-php-code) | Custom PHP blog application |
| [Homarr](https://homarr.dev/) | Personal dashboard |
| [Linkding](https://github.com/sissbruecker/linkding) | Bookmark manager |
| [Audiobookshelf](https://www.audiobookshelf.org/) | Audiobook and podcast server |
| [ntfy](https://ntfy.sh/) | Push notification service |
| Cloudflared | Cloudflare Tunnel connectivity |
| [LibreTranslate](https://libretranslate.com/) | Self-hosted translation API |
| Bitcoin Dashboard | Custom Dashboard for Homarr |
| Photo Sync Server | Python-based photo synchronization tool |
| Prometheus | Metrics collection and monitoring |
| Grafana | Metrics visualization and dashboards |

## Infrastructure

The cluster infrastructure is managed through Flux CD and includes:

- **cert-manager** — TLS certificate management.
- **CloudNativePG** — PostgreSQL cluster management.
- **Traefik** — Kubernetes ingress controller.
- **CoreDNS** — Cluster DNS.
- **Metrics Server** — Kubernetes resource metrics.
- **Local Path Provisioner** — Persistent volume provisioning.
- **Actions Runner Controller** — GitHub Actions runners on Kubernetes.

## Monitoring

Monitoring is provided by the kube-prometheus-stack, including:

- **Prometheus Operator** — Prometheus resource management.
- **Grafana** — Monitoring dashboards.
- **kube-state-metrics** — Kubernetes resource state metrics.

## GitOps Workflow

All cluster configuration is maintained in Git.

The deployment process follows a declarative workflow:

1. Modify Kubernetes manifests in the repository.
2. Commit and push changes to GitHub.
3. Flux detects repository changes.
4. Flux reconciles the desired state with the cluster.
5. Kubernetes controllers maintain the declared configuration.

```mermaid
flowchart LR
    A["Developer"] --> B["Git Commit"]
    B --> C["GitHub"]
    C --> D["Flux Reconciliation"]
    D --> E["Kubernetes Cluster"]
    E --> F["Desired State"]
    F -.-> D
```

## Security & Automation

Security and automation are important parts of this project.

- **SOPS + age** — sensitive configuration is encrypted before being stored in Git.
- **Declarative configuration** — infrastructure is managed through version-controlled manifests.
- **Renovate** — detects dependency updates and creates pull requests for infrastructure changes.
- **Kubernetes RBAC** — access to cluster resources is managed through service accounts and permissions.
- **Container hardening** — security restrictions are applied to workloads where practical.
- **GitHub Actions** — automates selected infrastructure workflows.

## Related Projects

### [blog-php-code](https://github.com/xFilipWozniakx/blog-php-code)

Source code of my personal PHP blog application, deployed as part of this Kubernetes homelab.

The repositories have separate responsibilities:

- **blog-php-code** — application source code and development.
- **k3s-flux** — Kubernetes infrastructure and deployment configuration.

This separation allows application development and infrastructure management to evolve independently.

## Project Goals

This homelab is continuously evolving. My main objectives are:

- Improve Kubernetes and GitOps architecture.
- Follow cloud-native best practices.
- Automate application deployment and maintenance.
- Improve secrets management and access control.
- Build reliable database and persistent storage infrastructure.
- Implement backup and recovery procedures.
- Experiment with self-hosted CI/CD infrastructure.

---

<p align="center">
  <i>Built, maintained and continuously improved as a personal infrastructure project.</i>
</p>
