# Tasks for 2 Weeks: 13–26 April 2027

**Pack Theme:** Manifest templating. Helm. Traffic from outside.

---

## Why this specifically

Copying manifests by hand for different environments (dev, staging, prod) is a sure way to end up with version mismatches. We need a manifest templating tool, and that is Helm. We will also learn how to accept external traffic into the cluster properly with Ingress and how to automate SSL certificate issuance.

---

## Tasks

### 11.1 Creating a Helm Chart · A · ~4 h · IN THE MINIMUM
- Template the `app-api` manifests into a Helm chart.
- Parameterize: the number of replicas, the image version, resources (requests/limits), and environment variables.
- Prepare a `values.yaml` file for the local environment.
- **Done when:** `helm install` successfully deploys the application stack from the chart.

### 11.2 Routing External Traffic (Ingress) · A · ~4 h · IN THE MINIMUM
- Install the Ingress Nginx Controller in the cluster.
- Describe an `Ingress` object that routes external requests to your `app-api`.
- **Done when:** the application is reachable by a domain name (configured in `/etc/hosts`) without manual port forwarding.

### 11.3 Health Probes · A · ~3 h · IN THE MINIMUM
- Configure these probes in the Deployment:
  - `startupProbe` — for slow application startup.
  - `readinessProbe` — to determine readiness to accept traffic.
  - `livenessProbe` — to restart a hung application.
- **Done when:** when the application crashes or hangs, Kubernetes correctly removes the pod from load balancing or restarts it.

### 11.4 [+] SSL Certificates (cert-manager) · A · ~3 h · STRETCH
- Install `cert-manager` in the cluster.
- Configure automatic issuance of SSL certificates from Let's Encrypt for Ingress.
