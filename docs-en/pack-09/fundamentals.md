# Why Things Are Built This Way — Foundations for Pack 09

Ansible uses an agentless architecture and works over the standard SSH protocol. This makes it possible to automate server configuration without installing management software on them first. The principle of idempotency guarantees that the system arrives at exactly the specified state regardless of its initial state, preventing accidental failures on repeated runs.
