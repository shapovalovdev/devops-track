# Tasks for 2 Weeks: 19 January – 1 February 2027

**Pack Theme:** Telegram alerts. First SLO. Traffic generator.

---

## Why this specifically

On-call has to be felt. A dashboard you must remember to open is not on-call. You need active notifications that arrive on their own when users are hurting. We also need to learn to separate important failures from minor noise using SLOs (Service Level Objectives).

---

## Tasks

### 5.1 Alertmanager and Alert Setup · A · ~4 h · IN THE MINIMUM
- Configure Alertmanager and connect it to Prometheus.
- Create a Telegram bot and set up alert delivery to the on-call channel.
- Write alerting rules: "disk almost full", "service down", "high error rate".
- **Done when:** stopping a service produces a clean Telegram notification, and starting it again produces a recovery (Resolve) notification.

### 5.2 Defining and Calculating SLOs · A · ~3 h · IN THE MINIMUM
- Formulate two SLOs for your `app-api`:
  1. Availability SLO: 99.5% of requests must finish with a status code below 500.
  2. Latency SLO: 95% of requests must be served in under 300 ms.
- Build Grafana charts showing error budget consumption.
- **Done when:** the dashboard shows SLI/SLO metrics and the percentage of remaining error budget over 7 and 30 days.

### 5.3 Traffic Generator (k6) · A · ~3 h
- Write a simple `k6` script that simulates a realistic load profile for the API.
- Set up a permanent background request generator against the stand.
- **Done when:** the generator produces steady traffic that builds the baseline dashboard graphs.

### 5.4 Mock Interview #1 · C · ~2 h
- Run a verbal review session covering topics from previous packs.
- Record a video (3 minutes) describing your architecture in English.
- **Done when:** the recording is uploaded to the report materials.
