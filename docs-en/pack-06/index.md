# Pack 06: Chaos Lab 1 & First Postmortems

!!! info "Status: Planned (Feb 2–15, 2027)"
    An operations sprint: the stand starts breaking on its own, you respond to incidents and extract systemic lessons through blameless postmortems.

---

## 🎯 Key Sprint Objectives

1. **Chaos Endpoints in `app-api`**
    * `/chaos/latency`, `/chaos/errors`, and `/chaos/leak` for controlled failures.

2. **Three Controlled Incidents Under Load**
    * Latency budget burn, a flood of 500 errors, and a memory leak until the OOM Killer fires.
    * Every incident is visible in monitoring and alerts reach Telegram.

3. **Blameless Postmortems**
    * Timeline, SLO impact, root cause (5 Whys), and action items for every incident.

4. **Alert Noise Reduction**
    * `group_wait`, `group_interval`, `repeat_interval`: one grouped message instead of dozens.

---

## 📚 Pack 06 Navigation

| Section | Description |
| :--- | :--- |
| 📋 **[Tasks](tasks.md)** | Sprint assignments: chaos tests and postmortems |
| ✅ **[Checklist](checklist.md)** | Verification and acceptance checklist |
| 💡 **[Fundamentals & Why](fundamentals.md)** | Philosophy behind the chosen approach |
| 📖 **[Theory](theory.md)** | Key concepts of the pack |
| 🔍 **[Self-Check Rubric](rubric.md)** | Questions to ask yourself after each task |
| 💬 **[Interview Questions](questions.md)** | Typical interview questions on the pack topic |
| 📑 **[Materials](materials.md)** | Books and documentation to study |
| 🗄️ **[Question Bank](bank.md)** | Short questions for self-drilling |
