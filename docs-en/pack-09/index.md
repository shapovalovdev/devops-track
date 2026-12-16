# Pack 09: Ansible & Configuring Legacy Servers

!!! info "Status: Planned (Mar 16–29, 2027)"
    A sprint on configuring traditional servers: inventory, a playbook that sets up a VM from scratch, roles, and idempotency.

---

## 🎯 Key Sprint Objectives

1. **Inventory & Ad-hoc Commands**
    * A `hosts.ini` with your VM, connectivity checks, fact gathering, and disk checks.

2. **Host Baseline Playbook**
    * Users and SSH keys, packages (htop, fail2ban, curl, docker), UFW allowing only 22/80/443.

3. **Roles & Idempotency**
    * Roles `common`, `security`, and `docker`; a repeat run yields `changed=0`; clean `ansible-lint`.

4. **[+] Node Exporter via Ansible**
    * A role that downloads, installs, and runs `node-exporter` as a systemd service.

---

## 📚 Pack 09 Navigation

| Section | Description |
| :--- | :--- |
| 📋 **[Tasks](tasks.md)** | Sprint assignments: Ansible and idempotency |
| ✅ **[Checklist](checklist.md)** | Verification and acceptance checklist |
| 💡 **[Fundamentals & Why](fundamentals.md)** | Philosophy behind the chosen approach |
| 📖 **[Theory](theory.md)** | Key concepts of the pack |
| 🔍 **[Self-Check Rubric](rubric.md)** | Questions to ask yourself after each task |
| 💬 **[Interview Questions](questions.md)** | Typical interview questions on the pack topic |
| 📑 **[Materials](materials.md)** | Books and documentation to study |
| 🗄️ **[Question Bank](bank.md)** | Short questions for self-drilling |
