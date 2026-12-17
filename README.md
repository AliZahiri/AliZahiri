# S.Ali Zahiri

<p align="center">
  <img src="assets/devops-platform-architect.png" alt="DevOps & Platform Architect - designing reliable platforms, backend systems, and production infrastructure" />
</p>

<p align="center">
  <strong>DevOps & Platform Architect</strong><br />
  Designing scalable and reliable cloud and on-prem platforms.
</p>

I work at the intersection of platform engineering, backend development, automation, and production operations. My focus is on turning fragile delivery and infrastructure workflows into systems that are repeatable, observable, maintainable, and ready for real-world production use.

Alongside DevOps and platform work, I also build Python-based backend services, APIs, automation tools, and AI-assisted application workflows with attention to deployment, monitoring, reliability, and operational simplicity.

I am also expanding my open-source engineering work into Kubernetes internals and Go, with a focus on Cluster Autoscaler, cloud-provider contracts, scaling behavior, and infrastructure reliability.

## GitHub Activity

<p align="center">
  <img width="48%" src="assets/github-activity-focus.svg" alt="Ali Zahiri GitHub activity focus chart" />
  <img width="48%" src="assets/github-activity-counts.svg" alt="Ali Zahiri GitHub activity counts chart" />
</p>
<p align="center">
  <img width="48%" src="assets/github-top-languages.svg" alt="Ali Zahiri GitHub top languages chart" />
</p>

All three activity charts are refreshed every six hours from GitHub data by this
repository's scheduled workflow, so the profile does not depend on a third-party
card service.

## What I Work On

* Platform foundations for backend, frontend, AI, and infrastructure teams
* Python backend services, APIs, automation tools, and workflow integrations
* AI, LLM, and RAG platform infrastructure with routing, storage, inference, and monitoring concerns
* Kubernetes-ready architecture and scalable service design
* Kubernetes internals, worker-node autoscaling, and cloud-provider integration
* Go-based infrastructure engineering and reliability-focused testing
* External gRPC provider contracts and autoscaling failure behavior
* Docker and Docker Compose deployment patterns for production-like environments
* API gateway and reverse proxy layers with Kong, decK, Nginx, Traefik, and APISIX
* GitLab CI templates for build, test, deploy, rollback, and repeatable delivery
* Observability stacks with Prometheus, Grafana, Alertmanager, Loki, exporters, and blackbox checks
* Linux automation, hardening, backup, replication, and operational tooling with Ansible, Python, and Bash

## Focus Areas

| Area                 | Practical Focus                                                             |
| -------------------- | --------------------------------------------------------------------------- |
| Platform Engineering | Production infrastructure, delivery workflows, operational standards        |
| Backend Engineering  | Python services, APIs, automation backends, async/background workflows      |
| CI/CD                | GitLab CI, reusable pipeline templates, Docker image build and deploy       |
| Containers           | Docker, Docker Compose, Kubernetes-ready service design                     |
| Deployment Strategy  | Blue/green patterns, health checks, rollback flows, reverse proxy switching |
| Observability        | Prometheus, Grafana, Alertmanager, Loki, exporters, dashboards              |
| API Gateway          | Kong, decK, Nginx, Traefik, APISIX, routing, access logs, rate limits       |
| AI/LLM Platforms     | RAG, LLM routing, vector databases, GPU inference planning, monitoring      |
| Kubernetes Engineering | Cluster Autoscaler, scheduling behavior, NodeGroup lifecycle, cloud-provider abstractions |
| Go & Open Source Engineering | Source-level investigation, regression testing, and upstream-compatible infrastructure development |
| Automation           | Ansible, Python, Bash, Terraform, operational scripts                       |
| Systems              | Linux, Ubuntu, systemd, networking, firewalling, backup and replication     |

## Project Map

### Featured Portfolio Systems

| Project | What it demonstrates | Operational controls |
| --- | --- | --- |
| [ai-rag-platform-blueprint](https://github.com/AliZahiri/ai-rag-platform-blueprint) | AI/RAG platform architecture, LLM routing, privacy, source freshness | Deletion propagation, citation traceability, and evaluation drift gates |
| [gitlab-ci-compose-zero-downtime](https://github.com/AliZahiri/gitlab-ci-compose-zero-downtime) | GitLab CI and Docker Compose blue/green deployment | Writable-volume isolation, cancellation recovery, and health-gated promotion |
| [kong-deck-compose-gateway](https://github.com/AliZahiri/kong-deck-compose-gateway) | Kong Gateway and decK gateway-as-code | Data-plane digest convergence, decK diff safety, and break-glass controls |
| [ansible-linux-ops-bootstrap](https://github.com/AliZahiri/ansible-linux-ops-bootstrap) | Linux bootstrap and operational hardening with Ansible | Live firewall drift, scoped sudo grants, and backup recovery evidence |

The portfolio combines executable policy checks, tests, deployment examples, and
runbooks. Most evidence gates run offline against supplied metadata; a passing
gate does not prove that a live platform is healthy. Compose traffic promotion
also depends on runtime health checks, proxy switching, rollback readiness, and
the deployment assumptions documented in its guide.

## Open Source Engineering

### Kubernetes Cluster Autoscaler

I maintain a personal fork of Kubernetes Cluster Autoscaler as an independent open-source engineering workstream, focused on understanding and improving autoscaling behavior, cloud-provider abstractions, and infrastructure reliability.

Current technical focus:

* Go-based autoscaler internals
* Scale-up and scale-down behavior
* CloudProvider and NodeGroup contracts
* External gRPC provider architecture
* Reliability and failure-mode regression testing

Personal development fork:
https://github.com/AliZahiri/cluster-autoscaler

Official core upstream:
https://github.com/kubernetes-sigs/cluster-autoscaler

The repository is a personal fork; upstream Kubernetes source and implementation remain owned and maintained by the Kubernetes project.

### Review a Concrete Engineering Control

For a quick technical review, these entry points show the assumptions, safety
contracts, and validation approach behind each featured system:

| Engineering question | Start here |
| --- | --- |
| How is an AI/RAG request routed and observed? | [RAG platform architecture](https://github.com/AliZahiri/ai-rag-platform-blueprint/blob/main/docs/architecture.md) |
| How are host metrics and application logs collected? | [Observability stack README](https://github.com/AliZahiri/elk-prom-stack/blob/main/README.md) |
| What makes a Compose blue/green promotion safe to attempt? | [Compose deployment guide](https://github.com/AliZahiri/gitlab-ci-compose-zero-downtime/blob/main/docs/zero-downtime-compose.md) |
| How are Kong and decK changes promoted and rolled back? | [Gateway change runbook](https://github.com/AliZahiri/kong-deck-compose-gateway/blob/main/docs/zero-downtime-kong-deck.md) |
| Which Linux hardening and recovery concerns are covered? | [Linux hardening checklist](https://github.com/AliZahiri/ansible-linux-ops-bootstrap/blob/main/docs/hardening-checklist.md) |

### Supporting Projects

| Project | Practical focus |
| --- | --- |
| [apisix-bootstrap-kit](https://github.com/AliZahiri/apisix-bootstrap-kit) | APISIX, etcd, sample routes, and a Docker Compose gateway lab |
| [FigmaBackup](https://github.com/AliZahiri/FigmaBackup) | Python automation for incremental project backups and retention |
| [elk-prom-stack](https://github.com/AliZahiri/elk-prom-stack) | Elasticsearch, Kibana, Prometheus, Grafana, and exporter examples |

## Current Direction

I am organizing my public work around practical production engineering:

* Python backend services and automation tools
* AI/LLM and RAG infrastructure blueprints
* Docker Compose production deployment patterns
* CI/CD templates for repeatable delivery
* Gateway-as-code with Kong, decK, APISIX, and Nginx
* Linux automation and operational baselines
* Monitoring, backup, replication, and reliability-focused runbooks
* Kubernetes internals and autoscaling reliability
* Go-based infrastructure engineering and genuine upstream open-source contributions

## Collaboration

I am available for focused freelance work around platform architecture, CI/CD modernization, Docker and Kubernetes-ready delivery, API gateways, observability, Python automation, and production hardening.

Connect on [LinkedIn](https://www.linkedin.com/in/zahiri/) to discuss a platform, deployment, or reliability challenge.
