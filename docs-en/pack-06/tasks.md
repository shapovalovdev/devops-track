# Tasks for 2 Weeks: 2–15 February 2027

**Pack Theme:** The stand starts breaking by itself. The first two postmortems.

---

## Why this specifically

Here you stop building the system and start operating it. These are different professions, and employers hire for the second. We need to practice responding to incidents under pressure and learn to extract systemic conclusions from failures by writing blameless postmortems.

---

## Tasks

### 6.1 Preparing Chaos Endpoints · A · ~3 h · IN THE MINIMUM
- Add hidden endpoints to `app-api`: `/chaos/latency` (adds delay), `/chaos/errors` (returns random 500 errors), and `/chaos/leak` (memory leak).
- **Done when:** sending POST requests to these endpoints visibly breaks the application's behavior.

### 6.2 Running 3 Controlled Incidents · A · ~4 h · IN THE MINIMUM
- Start the background k6 load.
- Trigger the failures one by one through the chaos endpoints:
  1. Cause a sharp latency error budget burn.
  2. Provoke an avalanche of 500 errors.
  3. Start the memory leak until the Linux OOM Killer fires.
- **Done when:** all three incidents are captured by monitoring and the alerts reached the on-call Telegram channel.

### 6.3 Blameless Postmortems · C · ~4 h · IN THE MINIMUM
- Write a detailed report for each of the 3 incidents in the `runbooks/postmortems/` directory.
- Structure: timeline (minute by minute), user impact (SLO), root cause (via 5 Whys), and prevention measures (action items).
- **Done when:** three `.md` files are in the repository and contain thorough engineering analysis.

### 6.4 Alert Noise Reduction · A · ~3 h
- Configure Alertmanager grouping rules (`group_wait`, `group_interval`, `repeat_interval`) to avoid an avalanche of duplicate notifications during an incident.
- **Done when:** repeating the failure test delivers one grouped message instead of dozens of separate ones.
