# Why Things Are Built This Way — Foundations for Pack 08

Collaborating on infrastructure requires a Single Source of Truth, and that is the remote state file. State locking prevents collisions and corruption of that file. Using OIDC removes the need to generate long-lived secrets, reducing the risk of credential leakage if the repository is compromised.
