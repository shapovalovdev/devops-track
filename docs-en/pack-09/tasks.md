# Tasks for 2 Weeks: 16–29 March 2027

**Pack Theme:** Configuring legacy servers. Ansible.

---

## Why this specifically

Although Docker and Kubernetes dominate, a huge number of systems still run on classic virtual machines or bare-metal servers. Managing their configuration by hand over SSH is inefficient and leads to configuration drift. We will study Ansible, the de facto standard for configuration management of traditional servers.

---

## Tasks

### 9.1 Ansible Inventory & Ad-hoc Commands · A · ~3 h · IN THE MINIMUM
- Set up an inventory (`hosts.ini`) with your VM.
- Run ad-hoc commands to check connectivity (`ping`), gather facts (`setup`), and check disks.
- **Done when:** ad-hoc commands run on the host without errors using an SSH key.

### 9.2 Writing a Host Configuration Playbook · A · ~5 h · IN THE MINIMUM
- Write an Ansible playbook for baseline configuration of a fresh VM:
  - Create users and add SSH keys.
  - Install system packages (htop, fail2ban, curl, docker).
  - Configure the UFW firewall (open only 80, 443, 22).
- **Done when:** running the playbook from scratch fully configures a bare VM to a working state.

### 9.3 Idempotency and Roles · A · ~4 h · IN THE MINIMUM
- Split the playbook into reusable roles: `common`, `security`, `docker`.
- Make every task fully idempotent: a repeat run of the playbook must report `changed=0`.
- **Done when:** the playbook passes linting (`ansible-lint`) and runs again with zero changes.

### 9.4 [+] Installing Node Exporter with Ansible · A · ~2.5 h · STRETCH
- Write an Ansible role that downloads, installs, and runs `node-exporter` as a systemd service on the VM.
