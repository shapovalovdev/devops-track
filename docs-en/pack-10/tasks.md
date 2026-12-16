# Tasks for 2 Weeks: 30 March – 12 April 2027

**Pack Theme:** Kubernetes. Core objects locally.

---

## Why this specifically

Running containers with docker-compose is fine for development but unsuitable for production: there is no self-healing when nodes fail, no smart load distribution, and it is hard to update services without downtime. We begin studying Kubernetes, the standard for container management at scale.

---

## Tasks

### 10.1 Local Cluster Setup · A · ~3 h · IN THE MINIMUM
- Install `kind` (Kubernetes in Docker) or `k3s` on your local machine.
- Configure `kubectl` to work with the created cluster.
- **Done when:** `kubectl get nodes` returns `Ready` status for every node in the cluster.

### 10.2 Writing Basic Manifests · A · ~4 h · IN THE MINIMUM
- Write manifests to run your `app-api` by hand:
  - `Pod` — to run the container.
  - `Service` (type ClusterIP) — for internal connectivity.
- **Done when:** the pod is running, and you can forward a port (`kubectl port-forward`) and get a response from the API.

### 10.3 Declarative Deployment (Deployment & ReplicaSet) · A · ~5 h · IN THE MINIMUM
- Write a `Deployment` manifest for `app-api` with 2 replicas.
- Verify the self-healing mechanism: delete one pod by hand and confirm that Kubernetes starts a new one automatically.
- Use a ConfigMap and a Secret to pass settings and secrets into the pod.
- **Done when:** all manifests (`deployment.yaml`, `service.yaml`, `configmap.yaml`, `secret.yaml`) apply without errors and the replicas are running.

### 10.4 [+] Network Restrictions (NetworkPolicy) · A · ~3 h · STRETCH
- Write a `NetworkPolicy` that allows incoming traffic to the database pod only from `app-api` pods.
