# Pack 11: Helm, Ingress & Health Probes

!!! info "Status: Planned (Apr 13–26, 2027)"
    A sprint on manifest templating and external traffic: a Helm chart, Ingress, health probes, and automatic SSL certificates.

---

## 🎯 Key Sprint Objectives

1. **Helm Chart for `app-api`**
    * Parameters: replicas, image version, requests/limits, and environment variables; a `values.yaml` for the local environment.

2. **External Traffic via Ingress**
    * The Ingress Nginx Controller and an `Ingress` object; access by domain name from `/etc/hosts`.

3. **Health Probes**
    * `startupProbe`, `readinessProbe`, `livenessProbe`, and Kubernetes reacting correctly to failure.

4. **[+] SSL with cert-manager**
    * Automatic issuance of Let's Encrypt certificates for Ingress.

---

## 📚 Pack 11 Navigation

| Section | Description |
| :--- | :--- |
| 📋 **[Tasks](tasks.md)** | Sprint assignments: Helm, Ingress, and probes |
| ✅ **[Checklist](checklist.md)** | Verification and acceptance checklist |
| 💡 **[Fundamentals & Why](fundamentals.md)** | Philosophy behind the chosen approach |
| 📖 **[Theory](theory.md)** | Key concepts of the pack |
| 🔍 **[Self-Check Rubric](rubric.md)** | Questions to ask yourself after each task |
| 💬 **[Interview Questions](questions.md)** | Typical interview questions on the pack topic |
| 📑 **[Materials](materials.md)** | Books and documentation to study |
| 🗄️ **[Question Bank](bank.md)** | Short questions for self-drilling |
