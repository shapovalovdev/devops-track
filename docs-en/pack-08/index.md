# Pack 08: Terraform: Remote State & CI/CD

!!! info "Status: Planned (Mar 2–15, 2027)"
    A sprint on team-based infrastructure work: a remote backend with locking, a plan/apply pipeline, and OIDC with no long-lived keys.

---

## 🎯 Key Sprint Objectives

1. **Remote Backend: S3 & DynamoDB**
    * A versioned bucket for state and a lock table.
    * Moving the configuration to the `s3` backend.

2. **Terraform CI Pipeline**
    * `validate` and `plan` stages with the output posted as a PR comment.
    * OIDC integration between CI and AWS with no permanent access keys.

3. **Automatic Apply**
    * An `apply` stage that runs only after a merge into `main`.

4. **Certification Prep**
    * Practice tests for HashiCorp Certified: Terraform Associate.

---

## 📚 Pack 08 Navigation

| Section | Description |
| :--- | :--- |
| 📋 **[Tasks](tasks.md)** | Sprint assignments: remote state and pipelines |
| ✅ **[Checklist](checklist.md)** | Verification and acceptance checklist |
| 💡 **[Fundamentals & Why](fundamentals.md)** | Philosophy behind the chosen approach |
| 📖 **[Theory](theory.md)** | Key concepts of the pack |
| 🔍 **[Self-Check Rubric](rubric.md)** | Questions to ask yourself after each task |
| 💬 **[Interview Questions](questions.md)** | Typical interview questions on the pack topic |
| 📑 **[Materials](materials.md)** | Books and documentation to study |
| 🗄️ **[Question Bank](bank.md)** | Short questions for self-drilling |
