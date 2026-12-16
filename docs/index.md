# Портал трека DevOps / SRE

Добро пожаловать на персональный инженерный портал практической подготовки по направлению **DevOps / SRE**. Здесь собраны все спринты, практические задания, чеклисты, архитектурные разборы и траектория развития до июня 2027.

---

## 🚀 Текущий спринт: Пак 03 — Go и System Design (16–29 декабря 2026)

!!! warning "Активный спринт: Пак 03 — Go и System Design"
    **Пере-базлайн:** фундамент (Linux, сети) закреплён за сентябрь–декабрь; Пак 03 стартует сейчас, а инфраструктурные паки 04–14 идут с 5 января по 7 июня 2027.

    **Фокус спринта:** язык Go (A Tour of Go, Go by Example, Effective Go) и System Design: HLD и LLD, проектирование вслух. Середина пака — около 22 декабря, отчёт — 29 декабря.

<div class="grid cards" markdown>

- :material-clipboard-text-outline: **[Задачи спринта 03](pack-03/tasks.md)**

    Практические задания: Go, HLD и LLD

- :material-checkbox-marked-circle-outline: **[Чеклист готовности](pack-03/checklist.md)**

    Рабочий чеклист критериев приёмки Пака 03

- :material-lightbulb-on-outline: **[Почему всё устроено так](pack-03/fundamentals.md)**

    Зачем Go и System Design после операционного опыта

- :material-folder-eye-outline: **[Обзор пака 03](pack-03/index.md)**

    Теория, вопросы с интервью, материалы и рубрика самопроверки

</div>

---

## 🗂️ Все паки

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
<p class="pack-top"><span class="pack-num">Пак 01</span><span class="pack-chip">Выполнен</span></p>
<p class="pack-dates">4–17 авг 2026</p>
<p class="pack-theme" markdown>Восстановление ext4, GitLab VM, Runner dind, SSH ключи, Linux сокеты</p>
<p class="pack-links" markdown>[Обзор](pack-01/index.md) · [Задачи](pack-01/tasks.md) · [Чеклист](pack-01/checklist.md)</p>
</div>

<div class="pack-card pack-done" data-pack="02" markdown>
<p class="pack-top"><span class="pack-num">Пак 02</span><span class="pack-chip">Выполнен</span></p>
<p class="pack-dates">18–31 авг 2026</p>
<p class="pack-theme" markdown>Multi-stage Dockerfile, SSH деплой по SHA, Rollback runbook, Nginx</p>
<p class="pack-links" markdown>[Обзор](pack-02/index.md) · [Задачи](pack-02/tasks.md) · [Чеклист](pack-02/checklist.md)</p>
</div>

<div class="pack-card pack-current" data-pack="03" markdown>
<p class="pack-top"><span class="pack-num">Пак 03</span><span class="pack-chip">Текущий</span></p>
<p class="pack-dates">16–29 дек 2026</p>
<p class="pack-theme" markdown>Язык Go, System Design (HLD/LLD), проектирование вслух</p>
<p class="pack-links" markdown>[Обзор](pack-03/index.md) · [Задачи](pack-03/tasks.md) · [Чеклист](pack-03/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="04" markdown>
<p class="pack-top"><span class="pack-num">Пак 04</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">5–18 янв 2027</p>
<p class="pack-theme" markdown>Prometheus с нуля на 3 VM, Excalidraw топология, `node_exporter`, `cAdvisor`, PromQL</p>
<p class="pack-links" markdown>[Обзор](pack-04/index.md) · [Задачи](pack-04/tasks.md) · [Чеклист](pack-04/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="05" markdown>
<p class="pack-top"><span class="pack-num">Пак 05</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">19 янв – 1 фев 2027</p>
<p class="pack-theme" markdown>Alertmanager, Telegram, первый SLO, k6</p>
<p class="pack-links" markdown>[Обзор](pack-05/index.md) · [Задачи](pack-05/tasks.md) · [Чеклист](pack-05/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="06" markdown>
<p class="pack-top"><span class="pack-num">Пак 06</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">2–15 фев 2027</p>
<p class="pack-theme" markdown>Chaos Lab 1, постмортемы</p>
<p class="pack-links" markdown>[Обзор](pack-06/index.md) · [Задачи](pack-06/tasks.md) · [Чеклист](pack-06/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="07" markdown>
<p class="pack-top"><span class="pack-num">Пак 07</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">16 фев – 1 мар 2027</p>
<p class="pack-theme" markdown>Terraform: старт, первый модуль</p>
<p class="pack-links" markdown>[Обзор](pack-07/index.md) · [Задачи](pack-07/tasks.md) · [Чеклист](pack-07/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="08" markdown>
<p class="pack-top"><span class="pack-num">Пак 08</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">2–15 мар 2027</p>
<p class="pack-theme" markdown>Terraform: remote state, CI</p>
<p class="pack-links" markdown>[Обзор](pack-08/index.md) · [Задачи](pack-08/tasks.md) · [Чеклист](pack-08/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="09" markdown>
<p class="pack-top"><span class="pack-num">Пак 09</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">16–29 мар 2027</p>
<p class="pack-theme" markdown>Унаследованная инфраструктура, Ansible</p>
<p class="pack-links" markdown>[Обзор](pack-09/index.md) · [Задачи](pack-09/tasks.md) · [Чеклист](pack-09/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="10" markdown>
<p class="pack-top"><span class="pack-num">Пак 10</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">30 мар – 12 апр 2027</p>
<p class="pack-theme" markdown>Kubernetes core (kind/k3s)</p>
<p class="pack-links" markdown>[Обзор](pack-10/index.md) · [Задачи](pack-10/tasks.md) · [Чеклист](pack-10/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="11" markdown>
<p class="pack-top"><span class="pack-num">Пак 11</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">13–26 апр 2027</p>
<p class="pack-theme" markdown>Helm, Ingress, probes</p>
<p class="pack-links" markdown>[Обзор](pack-11/index.md) · [Задачи](pack-11/tasks.md) · [Чеклист](pack-11/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="12" markdown>
<p class="pack-top"><span class="pack-num">Пак 12</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">27 апр – 10 мая 2027</p>
<p class="pack-theme" markdown>Консолидация портфолио</p>
<p class="pack-links" markdown>[Обзор](pack-12/index.md) · [Задачи](pack-12/tasks.md) · [Чеклист](pack-12/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="13" markdown>
<p class="pack-top"><span class="pack-num">Пак 13</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">11–24 мая 2027</p>
<p class="pack-theme" markdown>Chaos Lab 3, error budgets</p>
<p class="pack-links" markdown>[Обзор](pack-13/index.md) · [Задачи](pack-13/tasks.md) · [Чеклист](pack-13/checklist.md)</p>
</div>

<div class="pack-card pack-planned" data-pack="14" markdown>
<p class="pack-top"><span class="pack-num">Пак 14</span><span class="pack-chip">План 2027</span></p>
<p class="pack-dates">25 мая – 7 июн 2027</p>
<p class="pack-theme" markdown>Golden Path, финал, мок-интервью</p>
<p class="pack-links" markdown>[Обзор](pack-14/index.md) · [Задачи](pack-14/tasks.md) · [Чеклист](pack-14/checklist.md)</p>
</div>

</div>

---

## 📊 Матрица паков и прогресс программы

```mermaid
graph TD
    P1["🟢 Пак 01: Сеть, Linux, ext4, GitLab VM (Выполнен)"] --> P2["🟢 Пак 02: Multi-stage Docker, CI/CD SSH, Runbook (Выполнен)"]
    P2 --> P3["🔴 Пак 03: Go и System Design (Текущий, 16–29 дек 2026)"]
    P3 --> P4["⚪ Пак 04: Prometheus, 3 VM, PromQL (5 янв 2027)"]
    P4 --> P5["⚪ Пак 05: Alertmanager, SLO"]
    P5 --> P6["⚪ Пак 06: Chaos Lab 1"]
    P6 --> P7["⚪ Пак 07: Terraform"]
    P7 --> P8["⚪ Пак 08: Terraform state, CI"]
    P8 --> P9["⚪ Пак 09: Ansible"]
    P9 --> P10["⚪ Пак 10: Kubernetes core"]
    P10 --> P11["⚪ Пак 11: Helm, Ingress"]
    P11 --> P12["⚪ Пак 12: Портфолио"]
    P12 --> P13["⚪ Пак 13: Chaos 3, error budgets"]
    P13 --> P14["⚪ Пак 14: Golden Path, финал"]

    click P1 "pack-01/" "Перейти к Паку 01"
    click P2 "pack-02/" "Перейти к Паку 02"
    click P3 "pack-03/" "Перейти к Паку 03"
    click P4 "pack-04/" "Перейти к Паку 04"
    click P5 "pack-05/" "Перейти к Паку 05"
    click P6 "pack-06/" "Перейти к Паку 06"
    click P7 "pack-07/" "Перейти к Паку 07"
    click P8 "pack-08/" "Перейти к Паку 08"
    click P9 "pack-09/" "Перейти к Паку 09"
    click P10 "pack-10/" "Перейти к Паку 10"
    click P11 "pack-11/" "Перейти к Паку 11"
    click P12 "pack-12/" "Перейти к Паку 12"
    click P13 "pack-13/" "Перейти к Паку 13"
    click P14 "pack-14/" "Перейти к Паку 14"
```

| Пак | Даты | Статус | Основные темы | Материалы |
| :--- | :---: | :---: | :--- | :---: |
| **Пак 01** | 4–17 авг 2026 | :material-check-decagram:{ .green } **Выполнен** | Восстановление ext4, GitLab VM, Runner dind, SSH ключи, Linux сокеты | [Обзор](pack-01/index.md) · [Задачи](pack-01/tasks.md) · [Чеклист](pack-01/checklist.md) |
| **Пак 02** | 18–31 авг 2026 | :material-check-decagram:{ .green } **Выполнен** | Multi-stage Dockerfile, SSH деплой по SHA, Rollback runbook, Nginx | [Обзор](pack-02/index.md) · [Задачи](pack-02/tasks.md) · [Чеклист](pack-02/checklist.md) |
| **Пак 03** | 16–29 дек 2026 | :material-progress-clock:{ .red } **Текущий** | Язык Go, System Design (HLD/LLD), проектирование вслух | [Обзор](pack-03/index.md) · [Задачи](pack-03/tasks.md) · [Чеклист](pack-03/checklist.md) |
| **Пак 04** | 5–18 янв 2027 | :material-calendar-clock:{ .blue } **Запланирован** | Prometheus с нуля на 3 VM, Excalidraw топология, `node_exporter`, `cAdvisor`, PromQL | [Обзор](pack-04/index.md) · [Задачи](pack-04/tasks.md) · [Чеклист](pack-04/checklist.md) |
| **Пак 05** | 19 янв – 1 фев 2027 | :material-calendar-clock:{ .blue } **План 2027** | Alertmanager, Telegram, первый SLO, k6 | [Обзор](pack-05/index.md) · [Задачи](pack-05/tasks.md) · [Чеклист](pack-05/checklist.md) |
| **Пак 06** | 2–15 фев 2027 | :material-calendar-clock:{ .blue } **План 2027** | Chaos Lab 1, постмортемы | [Обзор](pack-06/index.md) · [Задачи](pack-06/tasks.md) · [Чеклист](pack-06/checklist.md) |
| **Пак 07** | 16 фев – 1 мар 2027 | :material-calendar-clock:{ .blue } **План 2027** | Terraform: старт, первый модуль | [Обзор](pack-07/index.md) · [Задачи](pack-07/tasks.md) · [Чеклист](pack-07/checklist.md) |
| **Пак 08** | 2–15 мар 2027 | :material-calendar-clock:{ .blue } **План 2027** | Terraform: remote state, CI | [Обзор](pack-08/index.md) · [Задачи](pack-08/tasks.md) · [Чеклист](pack-08/checklist.md) |
| **Пак 09** | 16–29 мар 2027 | :material-calendar-clock:{ .blue } **План 2027** | Унаследованная инфраструктура, Ansible | [Обзор](pack-09/index.md) · [Задачи](pack-09/tasks.md) · [Чеклист](pack-09/checklist.md) |
| **Пак 10** | 30 мар – 12 апр 2027 | :material-calendar-clock:{ .blue } **План 2027** | Kubernetes core (kind/k3s) | [Обзор](pack-10/index.md) · [Задачи](pack-10/tasks.md) · [Чеклист](pack-10/checklist.md) |
| **Пак 11** | 13–26 апр 2027 | :material-calendar-clock:{ .blue } **План 2027** | Helm, Ingress, probes | [Обзор](pack-11/index.md) · [Задачи](pack-11/tasks.md) · [Чеклист](pack-11/checklist.md) |
| **Пак 12** | 27 апр – 10 мая 2027 | :material-calendar-clock:{ .blue } **План 2027** | Консолидация портфолио | [Обзор](pack-12/index.md) · [Задачи](pack-12/tasks.md) · [Чеклист](pack-12/checklist.md) |
| **Пак 13** | 11–24 мая 2027 | :material-calendar-clock:{ .blue } **План 2027** | Chaos Lab 3, error budgets | [Обзор](pack-13/index.md) · [Задачи](pack-13/tasks.md) · [Чеклист](pack-13/checklist.md) |
| **Пак 14** | 25 мая – 7 июн 2027 | :material-calendar-clock:{ .blue } **План 2027** | Golden Path, финал, мок-интервью | [Обзор](pack-14/index.md) · [Задачи](pack-14/tasks.md) · [Чеклист](pack-14/checklist.md) |

---

## ⏱️ График и модель слотов (Capacity Model)

Спринты сбалансированы под 8-дневный сменный график:

| Слот | Тип дня | Время | Рекомендуемая нагрузка |
| :--- | :--- | :---: | :--- |
| **Слот A** | Выходной после дневных | 4–5 ч | Фокусная работа: Multi-stage сборки, написание пайплайнов, регламенты |
| **Слот B** | Отсыпной после ночных | **0 ч** | **Строго отдых и сон.** Никаких задач и чувства вины |
| **Слот C** | Выходной после отсыпного | 2–4 ч | Практика на стенде: настройка Nginx, ревью PR, дебаг сокетов |
| **Слот D** | Свободное время / дежурство | 1–2 ч | Чтение RFC, документации, конспекты, подготовка к интервью |

---

## 🧭 Навигация по разделам портала

<div class="grid cards" markdown>

- :material-map-legend: **[Полная программа (Curriculum)](curriculum.md)**

    Подробное описание всех 14 паков, инженерной конституции и контрольных точек

- :material-map-search: **[Интерактивная карта (Roadmap)](roadmap.html)**

    Интерактивная визуализация траектории до июня 2027 и взаимосвязи технологий

- :material-archive-outline: **[База знаний: Пак 01](pack-01/index.md)**

    Архив материалов, задач, теории и чеклистов первого спринта

- :material-chart-line: **[План на январь: Пак 04](pack-04/index.md)**

    План развёртывания инфраструктуры мониторинга и телеметрии

</div>

---

!!! quote "Главный инженерный принцип"
    Лучше три задачи сделанных и глубоко понятых на практике, чем восемь выполненных механическим копированием.
