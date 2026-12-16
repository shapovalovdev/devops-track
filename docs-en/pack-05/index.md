# Pack 05: Telegram Alerts, First SLO & Traffic Generator

!!! info "Status: Planned (Jan 19 – Feb 1, 2027)"
    An on-call sprint: Alertmanager pushes notifications on its own, the first SLO separates meaningful failures from noise, and k6 produces constant background traffic.

---

## 🎯 Key Sprint Objectives

1. **Alertmanager & Telegram Notifications**
    * Connecting Alertmanager to Prometheus, a Telegram bot, and the on-call channel.
    * Rules for "disk almost full", "service down", and "high error rate"; recovery (Resolve) notifications.

2. **First SLO & Error Budget**
    * Availability SLO of 99.5% and a Latency SLO (95% of requests under 300 ms) for `app-api`.
    * A Grafana dashboard of error budget consumption over 7/30 days.

3. **k6 Traffic Generator**
    * A script with a realistic load profile and a constant stream of background requests.

4. **Mock Interview #1**
    * Verbal review of previous packs and a 3-minute architecture video in English.

---

## 📚 Pack 05 Navigation

| Section | Description |
| :--- | :--- |
| 📋 **[Tasks](tasks.md)** | Sprint assignments: alerting, SLO and load |
| ✅ **[Checklist](checklist.md)** | Verification and acceptance checklist |
| 💡 **[Fundamentals & Why](fundamentals.md)** | Philosophy behind the chosen approach |
| 📖 **[Theory](theory.md)** | Key concepts of the pack |
| 🔍 **[Self-Check Rubric](rubric.md)** | Questions to ask yourself after each task |
| 💬 **[Interview Questions](questions.md)** | Typical interview questions on the pack topic |
| 📑 **[Materials](materials.md)** | Books and documentation to study |
| 🗄️ **[Question Bank](bank.md)** | Short questions for self-drilling |
