# Tasks for 2 Weeks: 25 May – 7 June 2027

!!! warning "Followed a Pack 14 link from an earlier message?"
    The "Go and System Design" pack (December 16–29, 2026) is now **Pack 03**. Same tasks, same materials, same dates; only the number changed: [open this page in Pack 03](../pack-03/tasks.md). This is Pack 14 (Golden Path and finale, May 25 – June 7, 2027).

**Pack Theme:** The Golden Path. Portfolio finalization.

---

## Why this specifically

Internal developer platforms (IDPs) exist to cut the time to ship a new service (Time to Market) and to relieve developers of routine infrastructure work. We implement our own Golden Path: a CLI tool that creates a ready-to-develop stack with a single command. This will be the crowning piece of your portfolio.

---

## Tasks

### 14.1 Creating a Service Template (Cookiecutter/Copier) · A · ~4 h · IN THE MINIMUM
- Create a microservice template that includes:
  - The code of a minimal Python API with `/healthz` and `/metrics` endpoints.
  - A Dockerfile and a configured CI/CD pipeline.
  - A Helm chart for deployment to Kubernetes.
- **Done when:** generating from the template produces a project that is fully ready to run and deploy.

### 14.2 Golden Path CLI Script · A · ~5 h · IN THE MINIMUM
- Write a Python/Bash script (for example, `newsvc.sh`) that:
  - Asks for the new service name.
  - Generates the project from the template.
  - Creates a GitHub repository through the API (`gh repo create`).
  - Registers the service in ArgoCD (or adds its manifests to the GitOps repository).
- **Done when:** a single command creates the repository, starts CI/CD, and deploys the new service to the cluster with a basic dashboard configured for it.

### 14.3 Final Recorded System Demo · C · ~4 h · IN THE MINIMUM
- Record a high-quality screencast (5 minutes) in English:
  - Show the overall architecture diagram.
  - Demonstrate the `newsvc.sh` script at work.
  - Show how the generated service automatically appears in Grafana and Kubernetes.
  - Show a canary deploy with automatic rollback when errors are injected.
- **Done when:** the video is recorded, uploaded to YouTube/Loom, and the link is added to your GitHub profile README.

### 14.4 Final Mock Interview #2 · C · ~3 h
- Pass a final check of theory and practice across all 6 months with a closed laptop.
- **Done when:** all debts are closed and the final assessment is passed.
