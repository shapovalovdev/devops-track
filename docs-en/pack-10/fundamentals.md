# Why Things Are Built This Way — Foundations for Pack 10

Kubernetes is built around the Reconciliation Loop pattern. We do not give orders ("run a container"); we describe the desired state ("I want 3 replicas of this image"). Kubernetes controllers constantly compare the cluster's current state with the desired state and take actions themselves to remove any difference. This makes the system resilient to hardware failures.
