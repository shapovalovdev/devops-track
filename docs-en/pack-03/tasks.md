# Tasks for 2 Weeks: 16–29 December 2026

**Pack Theme:** Go and System Design: from operating other people's code to designing your own.

---

## Why this specifically

September through December went into the foundation, Linux and networking: material we planned for weeks, you consolidated over months, and that will pay off in everything that follows. The infrastructure topics (Prometheus, Terraform, Ansible, Kubernetes) have moved to 2027, running from January 5 to June 7. And right now Pack 03 starts: it closes two gaps that operational experience cannot close, which is why the track is being extended.

The first is the language. The whole cloud-native stack you work with, Prometheus, Kubernetes, Terraform, Helm, Loki, is written in Go. Until you can read that language, you are an operator of other people's tools; with it, you are an engineer who opens an exporter's source to see which metric it really emits, and who writes utilities for your own stand instead of gluing them together from bash and curl. Go is the language of this stack for good reason: a small language, one style, one build tool. You can get through it in a couple of evenings and, within a month, reach "I write production code without googling every line."

The second is design. System Design is an interview format that assesses not what you know but how you reason out loud under pressure. Your only recorded failure in interviews is not knowledge but articulation. This pack is a direct continuation of the narration rehearsals across the whole program: now what you narrate out loud is not your own stand but the design of a system from scratch, from one server to millions of users.

---

## Tasks

### 3.1 "A Tour of Go" Interactive Tutorial · D · ~4 h · IN THE MINIMUM
- Complete the official interactive tour at https://go.dev/tour/ in full, right in the browser sandbox; nothing needs to be installed. It takes a couple of evenings.
- Sections you cannot skip: **Methods and Interfaces** and **Goroutines and Channels** (including `select`).
- Write the solutions by hand rather than copying finished ones: the tour is short, but the motor skill of syntax is built only by your fingers.
- **Done when:** every lesson of the tour is finished, and with a closed laptop you can explain how a goroutine differs from an OS thread, why `select` exists, and how to cancel an operation on timeout through `context`.

### 3.2 A First Go Tool for the Stand · C · ~5 h · IN THE MINIMUM
- Write a CLI utility that is useful for your stand. Options: `standcheck`, which polls `/healthz` on every service of the stand and prints a status table; or a mini Prometheus exporter for a metric you do not have yet (for example, the age of the latest entry in Loki).
- Cheatsheet: https://gobyexample.com/. Before each subtask, find the relevant example (strings, errors, HTTP client, goroutines, worker pools) and reproduce it by hand.
- Style: Effective Go, https://go.dev/doc/effective_go. After the first working version, reread it and apply at least three idioms (for example, error handling via `if err != nil`, `defer` for releasing resources, named results).
- Code requirements: `go mod init`, reading settings from environment variables, graceful shutdown on `SIGINT`, and `gofmt` and `go vet` with no complaints.
- A first tool in a new language is hand-earned: the agent does not write the code for you; at most it reviews and hints after your own attempt.
- **Done when:** the utility builds with `go build`, works on the stand (the metric is visible in Prometheus or the report is printed), and the code lives in a separate `go-tools` repository in your portfolio with a README that shows a usage example.

### 3.3 System Design: the "Designed to Scale" Interactive Course · A · ~4 h · IN THE MINIMUM
- Work through https://designed-to-scale.vercel.app/, an interactive course where every concept is an animated diagram you click through step by step: the path from one server to millions of users.
- Required chapters: load balancing, caching, sharding, replication and consensus, message queues.
- In parallel, keep a glossary of notes: each term in one line, covering what it is, which problem it solves, and what we pay for it (a cache: speed versus data freshness; a shard: scale versus rebalancing complexity).
- **Done when:** the notes cover every chapter you completed, and you can draw the evolution "one server → load balancer → cache → database replicas → shards" on paper in 10 minutes, explaining out loud which problem appeared at each step (recording it on your phone is the same narration rehearsal).

### 3.4 [+] Low Level Design: the InterviewReady Course and Machine Coding · C · ~5 h · STRETCH
- Work through the key modules of the free Low Level Design course, https://interviewready.io/course-page/low-level-design-course: about 100 videos on machine coding and concurrency, including locks, API design, rate limiting, queues, and back pressure.
- Complete one machine-coding assignment: design and implement a **Rate Limiter** (token bucket or leaky bucket) in Go, a double benefit: LLD patterns and language practice at once.
- **Done when:** the implementation is pushed with tests (`go test`), and the README explains the chosen algorithm and its trade-offs: memory, window accuracy, and behavior under concurrent access.

### 3.5 [+] System Design Mock Interview Out Loud · D · ~2 h · STRETCH
- Record a 45-minute design interview: design, for example, "monitoring as a SaaS", a system you know from the inside, but now from the designer's seat.
- Keep the structure from start to finish: requirements and load estimation (QPS, storage volume) → high-level diagram → bottlenecks → scaling → trade-offs.
- **Done when:** the recording and a self-assessment against the structure are attached to the report.
