# DevOps / SRE Track Portal

Welcome to the personalized engineering portal for the **DevOps / SRE** track. This hub provides direct access to all sprints, hands-on tasks, checklists, architectural breakdowns, and the development roadmap through June 2027.

---

## 🚀 Active Sprint: Pack 03 — Go and System Design (December 16–29, 2026)

!!! warning "Active Sprint: Pack 03 — Go and System Design"
    **Re-baseline:** the fundamentals (Linux, networking) were consolidated over September–December; Pack 03 starts now, and the infrastructure packs 04–14 run from January 5 to June 7, 2027. Pack 03 materials are in the cards below.

    **Sprint Focus:** the Go language (A Tour of Go, Go by Example, Effective Go) and System Design: HLD and LLD, designing out loud. Mid-pack beat around December 22, report on December 29.

<div class="grid cards" markdown>

- :material-clipboard-text-outline: **[Sprint 03 Tasks](pack-03/tasks.md)**

    Hands-on assignments: Go, HLD and LLD

- :material-checkbox-marked-circle-outline: **[Acceptance Checklist](pack-03/checklist.md)**

    Verification checklist for Pack 03 deliverables

- :material-lightbulb-on-outline: **[Fundamentals & Why](pack-03/fundamentals.md)**

    Why Go and System Design after operational experience

- :material-folder-eye-outline: **[Pack 03 Hub](pack-03/index.md)**

    Theory, interview questions, materials and self-check rubric

</div>

---

## 🗂️ All packs

<style>
.pack-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,11rem),1fr));gap:.7rem;margin:1rem 0}
.pack-card{border:.05rem solid var(--md-default-fg-color--lightest);border-radius:.3rem;padding:.6rem .8rem;background:var(--md-default-bg-color);min-width:0;overflow-wrap:anywhere}
.pack-card p{margin:.25rem 0}
.pack-top{display:flex;justify-content:space-between;align-items:center;gap:.5rem}
.pack-num{font-weight:700;font-size:1rem}
.pack-chip{font-size:.62rem;font-weight:700;padding:.1rem .5rem;border-radius:1rem;border:.05rem solid currentColor;white-space:nowrap}
.pack-dates{font-size:.7rem;color:var(--md-default-fg-color--light)}
.pack-theme{font-size:.72rem}
.pack-links{font-size:.7rem}
.pack-done{border-color:#2e7d32;background:rgba(46,125,50,.08)}
.pack-done .pack-chip,.pack-done .pack-num{color:#2e7d32}
.pack-current{border:.12rem solid var(--md-accent-fg-color);background:rgba(0,150,136,.12);box-shadow:0 0 0 .1rem rgba(0,150,136,.25)}
.pack-current .pack-chip{background:#00695c;color:#fff;border-color:#00695c}
.pack-planned .pack-chip{color:var(--md-default-fg-color--light)}
[data-md-color-scheme="slate"] .pack-done,[data-md-color-scheme="slate"] .pack-done .pack-chip,[data-md-color-scheme="slate"] .pack-done .pack-num{color:#81c784}
[data-md-color-scheme="slate"] .pack-done{border-color:#81c784;background:rgba(129,199,132,.1)}
</style>

<div class="pack-grid" markdown>

<div class="pack-card pack-done" data-pack="01" markdown>
<p class="pack-top"><span class="pack-num">Pack 01</span><span class="pack-chip">Completed</span></p>
<p class="pack-dates">Aug 4–17, 2026</p>
<p class="pack-theme" markdown>ext4 recovery, GitLab VM, Runner dind, SSH key security, Linux sockets</p>
<p class="pack-links" markdown>[Hub](pack-01/index.md) · [Tasks](pack-01/tasks.md) · [Checklist](pack-01/checklist.md)</p>
</div>

<div class="pack-card pack-done" data-pack="02" markdown>
<p class="pack-top"><span class="pack-num">Pack 02</span><span class="pack-chip">Completed</span></p>
<p class="pack-dates">Aug 18–31, 2026</p>
<p class="pack-theme" markdown>Multi-stage Dockerfile, SSH deploy via SHA, Rollback runbook, Nginx</p>
<p class="pack-links" markdown>[Hub](pack-02/index.md) · [Tasks](pack-02/tasks.md) · [Checklist](pack-02/checklist.md)</p>
</div>

<div class="pack-card pack-current" data-pack="03" markdown>
<p class="pack-top"><span class="pack-num">Pack 03</span><span class="pack-chip">Current</span></p>
<p class="pack-dates">Dec 16–29, 2026</p>
<p class="pack-theme" markdown>Go language, System Design (HLD/LLD), designing out loud</p>
<p class="pack-links" markdown>[Hub](pack-03/index.md) · [Tasks](pack-03/tasks.md) · [Checklist](pack-03/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="04" markdown>
<p class="pack-top"><span class="pack-num">Pack 04</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">Jan 5–18, 2027</p>
<p class="pack-theme" markdown>Prometheus from scratch across 3 VMs, Excalidraw topology, `node_exporter`, `cAdvisor`, PromQL</p>
<p class="pack-links" markdown>[Hub](pack-04/index.md) · [Tasks](pack-04/tasks.md) · [Checklist](pack-04/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="05" markdown>
<p class="pack-top"><span class="pack-num">Pack 05</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">Jan 19 – Feb 1, 2027</p>
<p class="pack-theme" markdown>Alertmanager, Telegram, first SLO, k6</p>
<p class="pack-links" markdown>[Hub](pack-05/index.md) · [Tasks](pack-05/tasks.md) · [Checklist](pack-05/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="06" markdown>
<p class="pack-top"><span class="pack-num">Pack 06</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">Feb 2–15, 2027</p>
<p class="pack-theme" markdown>Chaos Lab 1, postmortems</p>
<p class="pack-links" markdown>[Hub](pack-06/index.md) · [Tasks](pack-06/tasks.md) · [Checklist](pack-06/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="07" markdown>
<p class="pack-top"><span class="pack-num">Pack 07</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">Feb 16 – Mar 1, 2027</p>
<p class="pack-theme" markdown>Terraform start, first module</p>
<p class="pack-links" markdown>[Hub](pack-07/index.md) · [Tasks](pack-07/tasks.md) · [Checklist](pack-07/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="08" markdown>
<p class="pack-top"><span class="pack-num">Pack 08</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">Mar 2–15, 2027</p>
<p class="pack-theme" markdown>Terraform remote state, CI</p>
<p class="pack-links" markdown>[Hub](pack-08/index.md) · [Tasks](pack-08/tasks.md) · [Checklist](pack-08/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="09" markdown>
<p class="pack-top"><span class="pack-num">Pack 09</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">Mar 16–29, 2027</p>
<p class="pack-theme" markdown>Inherited infrastructure, Ansible</p>
<p class="pack-links" markdown>[Hub](pack-09/index.md) · [Tasks](pack-09/tasks.md) · [Checklist](pack-09/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="10" markdown>
<p class="pack-top"><span class="pack-num">Pack 10</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">Mar 30 – Apr 12, 2027</p>
<p class="pack-theme" markdown>Kubernetes core (kind/k3s)</p>
<p class="pack-links" markdown>[Hub](pack-10/index.md) · [Tasks](pack-10/tasks.md) · [Checklist](pack-10/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="11" markdown>
<p class="pack-top"><span class="pack-num">Pack 11</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">Apr 13–26, 2027</p>
<p class="pack-theme" markdown>Helm, Ingress, probes</p>
<p class="pack-links" markdown>[Hub](pack-11/index.md) · [Tasks](pack-11/tasks.md) · [Checklist](pack-11/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="12" markdown>
<p class="pack-top"><span class="pack-num">Pack 12</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">Apr 27 – May 10, 2027</p>
<p class="pack-theme" markdown>Portfolio consolidation</p>
<p class="pack-links" markdown>[Hub](pack-12/index.md) · [Tasks](pack-12/tasks.md) · [Checklist](pack-12/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="13" markdown>
<p class="pack-top"><span class="pack-num">Pack 13</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">May 11–24, 2027</p>
<p class="pack-theme" markdown>Chaos Lab 3, error budgets</p>
<p class="pack-links" markdown>[Hub](pack-13/index.md) · [Tasks](pack-13/tasks.md) · [Checklist](pack-13/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="14" markdown>
<p class="pack-top"><span class="pack-num">Pack 14</span><span class="pack-chip">Plan 2027</span></p>
<p class="pack-dates">May 25 – Jun 7, 2027</p>
<p class="pack-theme" markdown>Golden Path, final, mock interviews</p>
<p class="pack-links" markdown>[Hub](pack-14/index.md) · [Tasks](pack-14/tasks.md) · [Checklist](pack-14/checklist.md)</p>
</div>

</div>

---

## 📊 Sprint Matrix & 6-Month Track Progress

```mermaid
graph TD
    P1["🟢 Pack 01: Network, Linux, ext4, GitLab VM (Done)"] --> P2["🟢 Pack 02: Multi-stage Docker, CI/CD SSH, Runbook (Done)"]
    P2 --> P3["🔴 Pack 03: Go and System Design (Current, Dec 16–29 2026)"]
    P3 --> P4["⚪ Pack 04: Prometheus, 3 VMs, PromQL (Jan 5 2027)"]
    P4 --> P5["⚪ Pack 05: Alertmanager, SLO"]
    P5 --> P6["⚪ Pack 06: Chaos Lab 1"]
    P6 --> P7["⚪ Pack 07: Terraform"]
    P7 --> P8["⚪ Pack 08: Terraform state, CI"]
    P8 --> P9["⚪ Pack 09: Ansible"]
    P9 --> P10["⚪ Pack 10: Kubernetes core"]
    P10 --> P11["⚪ Pack 11: Helm, Ingress"]
    P11 --> P12["⚪ Pack 12: Portfolio"]
    P12 --> P13["⚪ Pack 13: Chaos 3, error budgets"]
    P13 --> P14["⚪ Pack 14: Golden Path, final"]

    click P1 "pack-01/" "Go to Pack 01"
    click P2 "pack-02/" "Go to Pack 02"
    click P3 "pack-03/" "Go to Pack 03"
    click P4 "pack-04/" "Go to Pack 04"
    click P5 "pack-05/" "Go to Pack 05"
    click P6 "pack-06/" "Go to Pack 06"
    click P7 "pack-07/" "Go to Pack 07"
    click P8 "pack-08/" "Go to Pack 08"
    click P9 "pack-09/" "Go to Pack 09"
    click P10 "pack-10/" "Go to Pack 10"
    click P11 "pack-11/" "Go to Pack 11"
    click P12 "pack-12/" "Go to Pack 12"
    click P13 "pack-13/" "Go to Pack 13"
    click P14 "pack-14/" "Go to Pack 14"
```

| Pack | Dates | Status | Core Topics | Resources |
| :--- | :---: | :---: | :--- | :---: |
| **Pack 01** | Aug 4–17, 2026 | :material-check-decagram:{ .green } **Completed** | ext4 recovery, GitLab VM, Runner dind, SSH key security, Linux sockets | [Hub](pack-01/index.md) · [Tasks](pack-01/tasks.md) · [Checklist](pack-01/checklist.md) |
| **Pack 02** | Aug 18–31, 2026 | :material-check-decagram:{ .green } **Completed** | Multi-stage Dockerfile, SSH deploy via SHA, Rollback runbook, Nginx | [Hub](pack-02/index.md) · [Tasks](pack-02/tasks.md) · [Checklist](pack-02/checklist.md) |
| **Pack 03** | Dec 16–29, 2026 | :material-progress-clock:{ .red } **Current** | Go language, System Design (HLD/LLD), designing out loud | [Hub](pack-03/index.md) · [Tasks](pack-03/tasks.md) · [Checklist](pack-03/checklist.md) |
| **Pack 04** | Jan 5–18, 2027 | :material-calendar-clock:{ .blue } **Planned** | Prometheus from scratch across 3 VMs, Excalidraw topology, `node_exporter`, `cAdvisor`, PromQL | [Hub](pack-04/index.md) · [Tasks](pack-04/tasks.md) · [Checklist](pack-04/checklist.md) |
| **Pack 05** | Jan 19 – Feb 1, 2027 | :material-calendar-clock:{ .blue } **2027 plan** | Alertmanager, Telegram, first SLO, k6 | [Hub](pack-05/index.md) · [Tasks](pack-05/tasks.md) · [Checklist](pack-05/checklist.md) |
| **Pack 06** | Feb 2–15, 2027 | :material-calendar-clock:{ .blue } **2027 plan** | Chaos Lab 1, postmortems | [Hub](pack-06/index.md) · [Tasks](pack-06/tasks.md) · [Checklist](pack-06/checklist.md) |
| **Pack 07** | Feb 16 – Mar 1, 2027 | :material-calendar-clock:{ .blue } **2027 plan** | Terraform start, first module | [Hub](pack-07/index.md) · [Tasks](pack-07/tasks.md) · [Checklist](pack-07/checklist.md) |
| **Pack 08** | Mar 2–15, 2027 | :material-calendar-clock:{ .blue } **2027 plan** | Terraform remote state, CI | [Hub](pack-08/index.md) · [Tasks](pack-08/tasks.md) · [Checklist](pack-08/checklist.md) |
| **Pack 09** | Mar 16–29, 2027 | :material-calendar-clock:{ .blue } **2027 plan** | Inherited infrastructure, Ansible | [Hub](pack-09/index.md) · [Tasks](pack-09/tasks.md) · [Checklist](pack-09/checklist.md) |
| **Pack 10** | Mar 30 – Apr 12, 2027 | :material-calendar-clock:{ .blue } **2027 plan** | Kubernetes core (kind/k3s) | [Hub](pack-10/index.md) · [Tasks](pack-10/tasks.md) · [Checklist](pack-10/checklist.md) |
| **Pack 11** | Apr 13–26, 2027 | :material-calendar-clock:{ .blue } **2027 plan** | Helm, Ingress, probes | [Hub](pack-11/index.md) · [Tasks](pack-11/tasks.md) · [Checklist](pack-11/checklist.md) |
| **Pack 12** | Apr 27 – May 10, 2027 | :material-calendar-clock:{ .blue } **2027 plan** | Portfolio consolidation | [Hub](pack-12/index.md) · [Tasks](pack-12/tasks.md) · [Checklist](pack-12/checklist.md) |
| **Pack 13** | May 11–24, 2027 | :material-calendar-clock:{ .blue } **2027 plan** | Chaos Lab 3, error budgets | [Hub](pack-13/index.md) · [Tasks](pack-13/tasks.md) · [Checklist](pack-13/checklist.md) |
| **Pack 14** | May 25 – Jun 7, 2027 | :material-calendar-clock:{ .blue } **2027 plan** | Golden Path, final, mock interviews | [Hub](pack-14/index.md) · [Tasks](pack-14/tasks.md) · [Checklist](pack-14/checklist.md) |

---

## ⏱️ Shift Schedule & Capacity Model

Sprints are calibrated around an 8-day operational shift cycle:

| Slot | Day Type | Hours | Recommended Workload |
| :--- | :--- | :---: | :--- |
| **Slot A** | Day Off after Day Shifts | 4–5 h | Deep focus: Multi-stage Dockerfiles, CI/CD pipeline authoring, runbooks |
| **Slot B** | Recovery Day after Night Shifts | **0 h** | **Strictly rest and uninterrupted sleep.** Zero guilt, zero tasks |
| **Slot C** | Day Off after Recovery | 2–4 h | Lab stand practice: Nginx configuration, PR reviews, socket debugging |
| **Slot D** | Quiet Window / On-Call | 1–2 h | Documentation reading, RFC exploration, technical interview prep |

---

## 🧭 Portal Navigation Hub

<div class="grid cards" markdown>

- :material-map-legend: **[Full Curriculum Track](curriculum.md)**

    Comprehensive description of all 14 packs, engineering constitution rules, and gates

- :material-map-search: **[Visual 6-Month Roadmap](roadmap.html)**

    Interactive visual representation of technology milestones and project timelines

- :material-archive-outline: **[Knowledge Archive: Pack 01](pack-01/index.md)**

    Complete archive of tasks, theory, checklists, and guides from sprint 01

- :material-chart-line: **[September Plan: Pack 04](pack-04/index.md)**

    Production monitoring architecture, Prometheus deployment, and PromQL guides

</div>

---

!!! quote "Core Engineering Principle"
    Three tasks thoroughly implemented and deeply understood out-value eight tasks completed via superficial copying.
