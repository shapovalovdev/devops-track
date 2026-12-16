# Pack 10: Kubernetes: Core Objects Locally

!!! info "Status: Planned (Mar 30 – Apr 12, 2027)"
    A sprint on Kubernetes fundamentals: a local cluster, Pod and Service, a self-healing Deployment, ConfigMap and Secret.

---

## 🎯 Key Sprint Objectives

1. **A Local Cluster**
    * `kind` or `k3s`, a configured `kubectl`, and every node in `Ready` status.

2. **Basic Manifests**
    * A `Pod` and a `Service` (ClusterIP) for `app-api`, verified with `kubectl port-forward`.

3. **Declarative Deployment**
    * A 2-replica `Deployment`, self-healing when a pod is deleted, ConfigMap and Secret.

4. **[+] NetworkPolicy**
    * Database pod access allowed only from `app-api` pods.

---

## 📚 Pack 10 Navigation

| Section | Description |
| :--- | :--- |
| 📋 **[Tasks](tasks.md)** | Sprint assignments: Kubernetes and manifests |
| ✅ **[Checklist](checklist.md)** | Verification and acceptance checklist |
| 💡 **[Fundamentals & Why](fundamentals.md)** | Philosophy behind the chosen approach |
| 📖 **[Theory](theory.md)** | Key concepts of the pack |
| 🔍 **[Self-Check Rubric](rubric.md)** | Questions to ask yourself after each task |
| 💬 **[Interview Questions](questions.md)** | Typical interview questions on the pack topic |
| 📑 **[Materials](materials.md)** | Books and documentation to study |
| 🗄️ **[Question Bank](bank.md)** | Short questions for self-drilling |
