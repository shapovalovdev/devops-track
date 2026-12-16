# Track Curriculum: DevOps / SRE Engineering Journey

An intensive hands-on engineering program: **14 two-week packs** (from August 4, 2026 to June 7, 2027); **Pack 03** (December 16–29, 2026, starting now) is the track extension: the Go language and System Design.

**Re-baseline (December 2026).** September–December went into Linux and networking — the fundamentals were consolidated over months instead of weeks, and the topic calendar for packs 04–14 moved to 2027. Pack numbers follow the calendar: Pack 03 (Go and System Design) runs now, then packs 04–14 from January 5 to June 7, 2027. (Go and System Design used to be called Pack 14, and packs 04–14 were 03–13; content and dates are unchanged.)

The goal is building authentic SRE engineering mindset backed by verifiable code artifacts, operational testing stands, automated pipelines, and real incident resolution experience.

---

## 🗺️ Program Structure & Timeline

```mermaid
timeline
    title DevOps/SRE Track Timeline (re-baselined, December 2026)
    August 2026 : Pack 01 - Network, Linux, ext4, GitLab VM
                : Pack 02 - Multi-stage Docker, CI/CD SSH, Runbook
    December 2026 : Pack 03 - Go and System Design (now)
    January 2027 : Pack 04 - Prometheus from Scratch, 3 VMs, PromQL
                 : Pack 05 - Alertmanager, Telegram, SLO/SLI
    February 2027 : Pack 06 - Chaos Lab Phase 1, Postmortems
                  : Pack 07 - Terraform IaC Start
    March 2027 : Pack 08 - Terraform Remote State, CI/CD IaC
               : Pack 09 - Legacy Stand, Ansible Automation
               : Pack 10 - Kubernetes Core (kind/k3s)
    April 2027 : Pack 11 - Helm, Ingress, K8s Probes
               : Pack 12 - Portfolio Consolidation
    May – June 2027 : Pack 13 - Chaos Lab Phase 3, Error Budgets
                    : Pack 14 - Final SRE Portfolio & Mock
```

---

## 📋 Detailed Pack Breakdown (01–14)

### Phase 1: Linux Foundations, Containers & CI/CD (August 2026)

* **🟢 [Pack 01 · Aug 4–17](pack-01/index.md) — Linux Network Stack & Stand Recovery (Completed)**
    * Disaster recovery of `ext4` filesystem (`fsck`, superblocks, `/etc/fstab`).
    * GitLab VM setup and GitLab Runner registration with `dind` executor.
    * Linux networking stack: TCP handshakes, socket inspection (`ss`, `tcpdump`), SSH key management.
    * First declarative `.gitlab-ci.yml`.

* **🟢 [Pack 02 · Aug 18–31](pack-02/index.md) — Multi-stage Docker, CI/CD SSH Deploy & Rollback Runbook (Completed)**
    * Multi-stage Dockerfile: layer optimization, non-root `appuser`, build security.
    * Automated deployment via SSH pegged to `$CI_COMMIT_SHORT_SHA` (ban on `latest` tag).
    * Formalized Rollback Runbook for emergency recovery ($\le 60$ sec).
    * Nginx reverse proxy configuration and `X-Forwarded-*` header forwarding.

---

### Phase 2: Observability, Metrics & Alerting (January 2027)

* **⚪ [Pack 04 · Jan 5–18](pack-04/index.md) — Prometheus from Scratch, 3-VM Monitoring & PromQL (Planned)**
    * Deploying Prometheus from bare binaries across 3 VMs (no pre-packaged charts).
    * Observability data flow and topology diagram (Excalidraw).
    * OS and container exporters: `node_exporter` and `cAdvisor`.
    * Deep PromQL querying: instant vs range vectors, rate/irate, CPU/memory saturation calculations.

* **⚪ [Pack 05 · Jan 19–Feb 1 — Alertmanager, Telegram Alerts & First SLO](pack-05/index.md)**
    * Alertmanager configuration, routing, and alert grouping.
    * Telegram bot notification integration.
    * Defining initial Service Level Indicators (SLI) and Service Level Objectives (SLO).
    * Running synthetic traffic generators to trigger and validate alerting.

---

### Phase 3: Engineering Chaos & Infrastructure as Code (February – March 2027)

* **⚪ [Pack 06 · Feb 2–15 — Chaos Lab: Phase 1 & Postmortem Culture](pack-06/index.md)**
    * Controlled infrastructure faults: network jitter, disk corruption, OOM-killer.
    * Authoring the first two formal Incident Postmortems.
    * Establishing blameless culture and Root Cause Analysis (RCA) methodology.

* **⚪ [Pack 07 · Feb 16–Mar 1 — Terraform Start: Cloud Infrastructure Management](pack-07/index.md)**
    * Declarative infrastructure as code using HCL.
    * Building the first reusable Terraform module.
    * Managing cloud resources (Compute, VPC, Security Groups).

* **⚪ [Pack 08 · Mar 2–15 — Terraform Remote State & CI/CD Automation](pack-08/index.md)**
    * Remote state storage in S3 backend with distributed state locking.
    * Automating `terraform plan` and `terraform apply` within CI/CD pipelines.
    * Environment variable management and sensitive secret handling.

* **⚪ [Pack 09 · Mar 16–29 — Inherited Legacy & Ansible Automation](pack-09/index.md)**
    * Auditing and adopting undocumented legacy infrastructure.
    * Writing Ansible playbooks to enforce desired state idempotently.
    * Roles, variables, Jinja2 templates, and dynamic inventory management.

---

### Phase 4: Container Orchestration with Kubernetes (March – April 2027)

* **⚪ [Pack 10 · Mar 30–Apr 12 — Kubernetes Fundamentals (kind / k3s)](pack-10/index.md)**
    * Control plane (API server, etcd, scheduler, controller-manager) and worker nodes (kubelet, kube-proxy).
    * Authoring core manifests from scratch: Pod, ReplicaSet, Deployment, Service (ClusterIP/NodePort).
    * Container configuration with ConfigMap and Secrets.

* **⚪ [Pack 11 · Apr 13–26 — Advanced Kubernetes: Helm, Ingress & Health Probes](pack-11/index.md)**
    * Packaging applications into Helm charts (templates, values.yaml, subcharts).
    * Setting up Nginx Ingress Controller and traffic routing.
    * Configuring `livenessProbe`, `readinessProbe`, and `startupProbe` for zero-downtime rolling updates.
    * Chaos Lab Phase 2: Node drain/failure scenarios.

---

### Phase 5: Consolidation, Uncontrolled Chaos & SRE Capstone (April – June 2027)

* **⚪ [Pack 12 · Apr 27–May 10 — De-load Sprint & Portfolio Consolidation](pack-12/index.md)**
    * Codebase consolidation across all project repositories.
    * Writing clean technical English documentation and READMEs.
    * Security auditing and preparations for the final phase.

* **⚪ [Pack 13 · May 11–24 — Chaos Lab: Phase 3 & Error Budgets](pack-13/index.md)**
    * Unscheduled random failure simulations.
    * Calculating and monitoring Error Budgets.
    * Comprehensive postmortem series with actionable architectural fixes.

* **⚪ [Pack 14 · May 25–Jun 7 — SRE Portfolio Finalization & Mock Interviews](pack-14/index.md)**
    * Assembling the cohesive engineering portfolio: architecture diagrams, code, postmortems.
    * Recording walkthrough videos of deployment and rollback procedures.
    * Mock interview sessions with laptop closed.


### Phase 6 (Track Extension): Go and System Design (December 16–29, 2026 — now, between Pack 02 and Pack 04)

* **🟡 [Pack 03 · Dec 16–29 — The Go Language and System Design: Designing Out Loud](pack-03/index.md)**
    * Interactive tutorial [A Tour of Go](https://go.dev/tour/) — the official sandbox, a couple of evenings; [Go by Example](https://gobyexample.com/) — a code cheatsheet covering everything from strings to goroutines.
    * [Effective Go](https://go.dev/doc/effective_go) — the canonical idioms from the language authors; a first Go tool for your own stand.
    * System Design (HLD): the interactive [Designed to Scale](https://designed-to-scale.vercel.app/) course — load balancing, caching, sharding, consensus, queues.
    * Low Level Design (LLD): the free [InterviewReady](https://interviewready.io/course-page/low-level-design-course) course — machine coding and concurrency; a system design mock interview, out loud.

---

## ⚖️ Engineering Constitution & Practice Principles

Strict production engineering rules apply across all packs:

1. **R1: Zero Manual Mutation.** Never mutate production servers manually. Every configuration change must flow through Git and automated pipelines.
2. **R2: Blast Radius & PR.** Every modification requires a Pull Request explicitly describing the blast radius and rollback plan.
3. **R3: 48-Hour Postmortem.** Incident postmortems with complete timelines and preventative measures must be published within 48 hours of an outage.
4. **R4: Zero Alert Noise.** Alerts must only trigger for actionable symptoms requiring immediate human intervention.
5. **R5: Tested Runbooks.** All disaster recovery runbooks must be tested literally and verified in practice.

---

## ⏱️ Shift Cycle Capacity Matrix

The sprints are engineered around an 8-day operational shift schedule:

| Slot | Description | Time | Purpose |
| :--- | :--- | :---: | :--- |
| **Slot A** | Weekday Evening | 2 h | Theory reading, code writing, PR creation |
| **Slot B** | Recovery Day | **0 h** | **Strictly rest and uninterrupted sleep** |
| **Slot C** | Day Off | 4 h | Deep hands-on lab work, debugging |
| **Slot D** | Day Off Evening | 2 h | Verification, sprint reporting, reflection |
