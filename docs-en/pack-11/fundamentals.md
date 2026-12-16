# Why Things Are Built This Way — Foundations for Pack 11

Kubernetes runs under shared-resource conditions. Without requests and limits, the scheduler cannot place pods on nodes efficiently, which overloads individual servers. Health probes are critical for uninterrupted application updates (Rolling Update): the readinessProbe guarantees that a new version receives no traffic until it has initialized, preventing a "cold start" for users.
