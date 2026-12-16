# Tasks for 2 Weeks: 16 February – 1 March 2027

**Pack Theme:** Infrastructure as Code (IaC). Terraform Core.

---

## Why this specifically

Creating cloud resources by clicking in a console leads to disaster: it cannot be repeated, its change history cannot be traced, and it is easy to forget to delete resources and receive a huge bill. We are moving to the Infrastructure as Code (IaC) paradigm using Terraform.

---

## Tasks

### 7.1 AWS Account & Setup · A · ~3 h · IN THE MINIMUM
- Set up an AWS account and enable MFA for the root user.
- Create an IAM Admin user and configure the AWS CLI locally.
- **Set hard budget limits and a Billing Alarm at $10.**
- **Done when:** the AWS CLI answers requests locally as the Admin user and a budget alert is configured.

### 7.2 Base Terraform Stack (VPC) · A · ~4 h · IN THE MINIMUM
- Write a Terraform configuration that creates the base network (VPC):
  - 2 public subnets.
  - An Internet Gateway and route tables.
- **Done when:** `terraform apply` creates an isolated network in AWS without errors.

### 7.3 Deploying the Application to EC2 with Terraform · A · ~5 h · IN THE MINIMUM
- Extend the Terraform configuration with:
  - A Security Group (allow only ports 80/443 from outside).
  - An Ubuntu EC2 instance.
  - Docker installation and launching the `app-api` container via `user_data`.
- **Done when:** after `terraform apply` finishes, you can reach the API at the instance's public IP.
