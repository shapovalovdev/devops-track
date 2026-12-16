# Pack 13: Chaos 3, Disaster Drills & Error Budgets

!!! info "Status: Planned (May 11–24, 2027)"
    A resilience sprint: automated chaos in the cluster, burn-rate alerts, and a Postgres recovery drill that measures RTO and RPO.

---

## 🎯 Key Sprint Objectives

1. **Automated Chaos (Chaos Mesh)**
    * Scheduled, periodic network latency and packet loss between pods.
    * The anomaly is visible on the Grafana latency graphs.

2. **Burn Rate Alerts**
    * A critical Telegram alert when 2% of the budget burns in an hour, linking to the runbook.

3. **Backups & Recovery Drill**
    * A Postgres backup script, deleting the database and restoring it.
    * Measuring RTO and RPO; a `runbook-disaster-recovery.md` with the results.

---

## 📚 Pack 13 Navigation

| Section | Description |
| :--- | :--- |
| 📋 **[Tasks](tasks.md)** | Sprint assignments: chaos, backups, RTO/RPO |
| ✅ **[Checklist](checklist.md)** | Verification and acceptance checklist |
| 💡 **[Fundamentals & Why](fundamentals.md)** | Philosophy behind the chosen approach |
| 📖 **[Theory](theory.md)** | Key concepts of the pack |
| 🔍 **[Self-Check Rubric](rubric.md)** | Questions to ask yourself after each task |
| 💬 **[Interview Questions](questions.md)** | Typical interview questions on the pack topic |
| 📑 **[Materials](materials.md)** | Books and documentation to study |
| 🗄️ **[Question Bank](bank.md)** | Short questions for self-drilling |
