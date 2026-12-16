# Pack 07: Infrastructure as Code: Terraform from Scratch

!!! info "Status: Planned (Feb 16 – Mar 1, 2027)"
    A sprint on moving to IaC: an AWS account with hard budget limits, plus networking and EC2 in Terraform instead of console clicks.

---

## 🎯 Key Sprint Objectives

1. **A Safe AWS Account**
    * MFA for root, an IAM admin user, a local AWS CLI.
    * Hard budget limits and a $10 Billing Alarm.

2. **Networking in Terraform**
    * A VPC, two public subnets, an Internet Gateway, and route tables.

3. **The Application on EC2**
    * A Security Group (ports 80/443 only), an Ubuntu instance, Docker, and the `app-api` container via `user_data`.

4. **Clean Teardown**
    * `terraform destroy` with no forgotten resources and no surprise bills.

---

## 📚 Pack 07 Navigation

| Section | Description |
| :--- | :--- |
| 📋 **[Tasks](tasks.md)** | Sprint assignments: Terraform, AWS, and VPC |
| ✅ **[Checklist](checklist.md)** | Verification and acceptance checklist |
| 💡 **[Fundamentals & Why](fundamentals.md)** | Philosophy behind the chosen approach |
| 📖 **[Theory](theory.md)** | Key concepts of the pack |
| 🔍 **[Self-Check Rubric](rubric.md)** | Questions to ask yourself after each task |
| 💬 **[Interview Questions](questions.md)** | Typical interview questions on the pack topic |
| 📑 **[Materials](materials.md)** | Books and documentation to study |
| 🗄️ **[Question Bank](bank.md)** | Short questions for self-drilling |
