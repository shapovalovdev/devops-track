# Tasks for 2 Weeks: 11–24 May 2027

**Pack Theme:** Chaos engineering. Disaster drills. Backups.

---

## Why this specifically

A real incident happens at the worst possible moment: at night, on a weekend, when one disk is already failing. Your stand must be ready to withstand infrastructure failures, and you must be able to restore a backup quickly and measure the key disaster recovery metrics, RTO and RPO.

---

## Tasks

### 13.1 Introducing Automated Chaos (Chaos Mesh) · A · ~4 h · IN THE MINIMUM
- Install `Chaos Mesh` or a similar tool in the local cluster.
- Configure periodic simulation of network latency and packet loss between pods.
- **Done when:** the chaos test runs on a schedule, and the Grafana latency graphs clearly capture the anomaly.

### 13.2 Automatic Response to SLO Breach · A · ~4 h · IN THE MINIMUM
- Configure automatic Telegram notification on error budget burn rate.
- **Done when:** when the threshold of 2% burned within an hour is exceeded, the on-call engineer receives a critical alert with a link to the relevant runbook.

### 13.3 Backups and Recovery Drill · A · ~4 h · IN THE MINIMUM
- Write a backup script for the Postgres database.
- Run a data recovery drill:
  - Generate load and data.
  - Delete the database.
  - Restore the database from the backup.
  - Measure the Recovery Time Objective (RTO) and Recovery Point Objective (RPO).
- **Done when:** the repository contains a `runbook-disaster-recovery.md` with exact steps and the drill results.
