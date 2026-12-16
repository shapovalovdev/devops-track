# Why Things Are Built This Way — Foundations for Pack 07

IaC lets us apply the same practices to infrastructure that we apply to software: versioning (git), code review, and automated testing. We use Terraform because it keeps a dependency graph of resources and can create independent components in parallel, and because it knows which resources must be recreated and which can be updated in place.
