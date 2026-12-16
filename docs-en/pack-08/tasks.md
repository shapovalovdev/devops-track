# Tasks for 2 Weeks: 2–15 March 2027

**Pack Theme:** Terraform State & CI/CD.

---

## Why this specifically

Keeping the state file locally on a developer's laptop is not acceptable: it can be deleted by accident, overwritten, or fall out of sync when more than one person works on the infrastructure. The state file also contains secrets in plain text. We need to set up a remote backend and integrate Terraform runs into a CI/CD pipeline.

---

## Tasks

### 8.1 Remote Backend (S3 & DynamoDB) · A · ~4 h · IN THE MINIMUM
- Create an S3 bucket to store the state file and enable versioning on it.
- Create a DynamoDB table for locking.
- Move the Terraform configuration to the remote `s3` backend.
- **Done when:** after `terraform init` the state file is stored in S3, and the lock is visible in DynamoDB while commands run.

### 8.2 Terraform CI Pipeline · A · ~4 h · IN THE MINIMUM
- Set up a pipeline in GitLab/GitHub Actions:
  - `validate` stage: run `terraform fmt` and `terraform validate`.
  - `plan` stage: run `terraform plan` and publish the output as a PR comment.
- Configure an OIDC integration between CI and AWS (no permanent IAM access keys in repository secrets!).
- **Done when:** opening a PR triggers the pipeline, which shows infrastructure changes in comments.

### 8.3 Automatic Apply · A · ~3 h
- Add an `apply` stage to the pipeline that runs only after a PR is merged into the `main` branch.
- **Done when:** after a PR merge, the infrastructure changes are rolled out to AWS automatically.

### 8.4 Terraform Certification Prep · C · ~2 h
- Take practice tests for HashiCorp Certified: Terraform Associate.
- **Done when:** a screenshot of a passed practice test is attached to the report.
