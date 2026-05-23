# AWS Control Tower Landing Zone — Complete Setup Guide
### Terraform Edition · Step-by-Step · Architecture Included

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Prerequisites](#2-prerequisites)
3. [Phase 1 — Enable Control Tower via Console](#3-phase-1--enable-control-tower-via-console)
4. [Phase 2 — Terraform Codebase Structure](#4-phase-2--terraform-codebase-structure)
5. [Phase 3 — Terraform Code Reference](#5-phase-3--terraform-code-reference)
6. [Phase 4 — Deployment Order](#6-phase-4--deployment-order)
7. [Service Control Policies (SCPs)](#7-service-control-policies-scps)
8. [IAM Identity Center (SSO)](#8-iam-identity-center-sso)
9. [Security Baseline](#9-security-baseline)
10. [Key Gotchas & Best Practices](#10-key-gotchas--best-practices)
11. [Quick-Reference Checklist](#11-quick-reference-checklist)

---

## 1. Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AWS ORGANIZATIONS (ROOT)                             │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                    MANAGEMENT ACCOUNT (existing)                     │   │
│  │                                                                      │   │
│  │   ┌──────────────────┐   ┌──────────────┐   ┌────────────────────┐  │   │
│  │   │  Control Tower   │   │ IAM Identity │   │  Terraform State   │  │   │
│  │   │  (Landing Zone)  │   │ Center (SSO) │   │  S3 + DynamoDB     │  │   │
│  │   └──────────────────┘   └──────────────┘   └────────────────────┘  │   │
│  │                                                                      │   │
│  │   ┌──────────────────┐   ┌──────────────┐   ┌────────────────────┐  │   │
│  │   │   CloudTrail     │   │  AWS Config  │   │   Service Catalog  │  │   │
│  │   │ (Org-wide Trail) │   │  (Org-wide)  │   │  (Account Factory) │  │   │
│  │   └──────────────────┘   └──────────────┘   └────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                    SECURITY OU  (Control Tower managed)              │   │
│  │                                                                      │   │
│  │   ┌──────────────────────────┐   ┌───────────────────────────────┐  │   │
│  │   │   LOG ARCHIVE ACCOUNT    │   │       AUDIT ACCOUNT           │  │   │
│  │   │                          │   │                               │  │   │
│  │   │  • CloudTrail logs (all) │   │  • Security Hub (aggregator)  │  │   │
│  │   │  • Config snapshots      │   │  • GuardDuty findings         │  │   │
│  │   │  • S3 (immutable)        │   │  • Read-only cross-account    │  │   │
│  │   │  • Deletion denied (SCP) │   │  • Compliance access          │  │   │
│  │   └──────────────────────────┘   └───────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────┐   ┌───────────────────────────────────────┐   │
│  │       SANDBOX OU        │   │            WORKLOADS OU               │   │
│  │                         │   │                                       │   │
│  │  ┌───────────────────┐  │   │  ┌──────────┐ ┌────────┐ ┌────────┐  │   │
│  │  │  Sandbox Account  │  │   │  │ Prod OU  │ │Staging │ │Dev OU  │  │   │
│  │  │  (light guardrails│  │   │  │          │ │  OU    │ │        │  │   │
│  │  │   for experiments)│  │   │  │ ┌──────┐ │ │┌──────┐│ │┌──────┐│  │   │
│  │  └───────────────────┘  │   │  │ │ Prod │ │ ││Stg   ││ ││ Dev  ││  │   │
│  └─────────────────────────┘   │  │ │ Acct │ │ ││Acct  ││ ││ Acct ││  │   │
│                                │  │ └──────┘ │ │└──────┘│ │└──────┘│  │   │
│  ┌─────────────────────────┐   │  └──────────┘ └────────┘ └────────┘  │   │
│  │      SUSPENDED OU       │   └───────────────────────────────────────┘   │
│  │  (decommissioned accts) │                                               │
│  └─────────────────────────┘                                               │
│                                                                             │
│  ═══════════════════  GOVERNANCE LAYER  ═══════════════════                │
│  SCPs · Guardrails · GuardDuty · Security Hub · Config Rules · CIS         │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### Account & OU Hierarchy

```
AWS Organizations (Root)
└── Management Account                   ← Your existing account
    │
    ├── Security OU                       ← Control Tower managed, never modify
    │   ├── Log Archive Account           ← Immutable logs destination
    │   └── Audit Account                 ← Security tooling & compliance
    │
    ├── Sandbox OU                        ← Developer experimentation
    │   └── Sandbox Account(s)
    │
    ├── Workloads OU                      ← All production workloads
    │   ├── Prod OU
    │   │   └── Production Account
    │   ├── Staging OU
    │   │   └── Staging Account
    │   └── Dev OU
    │       └── Dev Account
    │
    └── Suspended OU                      ← Quarantine for closed accounts
```

---

### Data Flow Architecture

```
  ALL ACCOUNTS                SECURITY OU               MANAGEMENT ACCOUNT
 ┌────────────┐              ┌─────────────┐            ┌──────────────────┐
 │ CloudTrail │─────logs────▶│ Log Archive │            │   Control Tower  │
 │ AWS Config │─────snaps───▶│   Account   │            │   Dashboard      │
 │ GuardDuty  │──────────────┤             │            │                  │
 └────────────┘              └─────────────┘            │  IAM Identity    │
                                                        │  Center (SSO)    │
 ┌────────────┐              ┌─────────────┐            │                  │
 │ Security   │──findings───▶│   Audit     │◀──────────▶│  Service Catalog │
 │ Hub data   │              │   Account   │            │  (Acct Factory)  │
 └────────────┘              └─────────────┘            └──────────────────┘
```

---

### Guardrail & SCP Layers

```
                    ┌─────────────────────────────────┐
                    │         ROOT (Organization)      │
                    │  SCP: DenyDeleteSecurityLogs     │
                    │  SCP: RequireMFA                 │
                    └──────────────┬──────────────────┘
                                   │
              ┌────────────────────┼───────────────────┐
              │                    │                   │
   ┌──────────▼──────────┐  ┌──────▼──────┐  ┌────────▼────────┐
   │     Security OU      │  │  Sandbox OU │  │  Workloads OU   │
   │  CT Mandatory        │  │  Fewer SCPs │  │  SCP: DenyRoot  │
   │  Guardrails only     │  └─────────────┘  │  SCP: DenyRegion│
   └─────────────────────┘                   └─────────────────┘
              │
   ┌──────────▼───────────────┐
   │  Per-account baseline:   │
   │  • GuardDuty enabled     │
   │  • Security Hub enrolled │
   │  • Config recorder on    │
   │  • CloudTrail active     │
   └──────────────────────────┘
```

---

## 2. Prerequisites

| # | Requirement | Detail |
|---|-------------|--------|
| 1 | **IAM Permissions** | `AdministratorAccess` on Management Account, or `organizations:*`, `controltower:*`, `sso:*`, `cloudtrail:*`, `config:*`, `servicecatalog:*` |
| 2 | **AWS Organizations** | Already created ✅ — ensure no SCPs block Control Tower service calls |
| 3 | **No org-level CloudTrail** | Control Tower creates its own; existing account-level trails are fine |
| 4 | **No existing Config recorder** | Disable in Management Account if present before enabling Control Tower |
| 5 | **2+ unique email addresses** | For Log Archive & Audit accounts — these cannot be reused globally |
| 6 | **Home Region chosen** | Cannot be changed post-setup (e.g., `us-east-1`) |
| 7 | **Service Quotas** | Ability to create 3–5+ additional AWS accounts in your org |
| 8 | **Terraform >= 1.6** | AWS provider `~> 5.0` required |

> **⚠️ Important:** Control Tower's initial landing zone setup must be done manually via the AWS Console. Terraform manages everything **after** this bootstrap.

---

## 3. Phase 1 — Enable Control Tower via Console

> One-time manual setup. Takes **30–60 minutes**.

### Step 1.1 — Open Control Tower
Log in as an IAM administrator → search **"Control Tower"** → click **Set up landing zone**.

### Step 1.2 — Configure Home Region
Select your primary region (e.g., `us-east-1`). Optionally add additional governed regions (`us-west-2`, `ap-south-1`, etc.). Guardrails and Config rules apply to all governed regions.

### Step 1.3 — Configure Organizational Units
Control Tower suggests two default OUs:
- **Security** — keep this name
- **Sandbox** — keep or rename

Additional OUs (Workloads, Suspended, etc.) are created via Terraform post-setup.

### Step 1.4 — Configure Core Accounts
Provide **unique** email addresses (cannot be reused for any AWS account globally):

```
Log Archive email:  log-archive@yourcompany.com
Audit email:        audit@yourcompany.com
```

> **Tip:** Use email aliases like `aws+log@yourcompany.com` so they all arrive in one inbox.

### Step 1.5 — IAM Identity Center (SSO)
Control Tower automatically enables IAM Identity Center. Leave defaults — permission sets and group assignments are configured via Terraform.

### Step 1.6 — CloudTrail & AWS Config
Keep both **enabled** (default). Control Tower creates:
- An organisation-wide CloudTrail → logs ship to Log Archive account
- AWS Config recorders in all governed regions

### Step 1.7 — Review and Enable
Review all settings → click **Set up landing zone**. Do not close the browser. Wait for the green success banner (30–60 min).

---

## 4. Phase 2 — Terraform Codebase Structure

```
aws-landing-zone/
├── README.md
├── .gitignore
├── terraform.tfvars.example
│
├── bootstrap/                          # Run ONCE — creates Terraform state backend
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
├── modules/
│   ├── account-factory/                # Vend accounts via Control Tower Service Catalog
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── organizational-units/           # Create & manage OUs
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── service-control-policies/       # SCPs attached to OUs
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── policies/
│   │       ├── deny-root-user.json
│   │       ├── deny-region-outside-approved.json
│   │       ├── deny-delete-logs.json
│   │       └── require-mfa.json
│   │
│   ├── iam-identity-center/            # SSO permission sets & account assignments
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── security-baseline/              # GuardDuty, Security Hub, Config rules
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── networking/                     # VPC baseline, Transit Gateway (optional)
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── environments/
│   ├── management/                     # Management account root module
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── backend.tf
│   │   └── terraform.tfvars
│   │
│   ├── security/                       # Log Archive + Audit baseline
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── backend.tf
│   │   └── terraform.tfvars
│   │
│   └── workloads/
│       ├── dev/
│       │   ├── main.tf
│       │   ├── backend.tf
│       │   └── terraform.tfvars
│       └── prod/
│           ├── main.tf
│           ├── backend.tf
│           └── terraform.tfvars
│
└── pipelines/
    ├── buildspec-plan.yml              # CodeBuild plan stage
    └── buildspec-apply.yml            # CodeBuild apply stage
```

---

## 5. Phase 3 — Terraform Code Reference

### 5.1 `bootstrap/main.tf` — Remote State Backend

```hcl
provider "aws" {
  region = var.home_region
}

resource "aws_s3_bucket" "terraform_state" {
  bucket = "${var.org_name}-terraform-state-${var.management_account_id}"
  lifecycle { prevent_destroy = true }
  tags = { Name = "Terraform State", ManagedBy = "terraform" }
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "state" {
  bucket = aws_s3_bucket.terraform_state.id
  rule {
    apply_server_side_encryption_by_default { sse_algorithm = "AES256" }
  }
}

resource "aws_s3_bucket_public_access_block" "state" {
  bucket                  = aws_s3_bucket.terraform_state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_dynamodb_table" "terraform_locks" {
  name         = "${var.org_name}-terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
  attribute { name = "LockID"  type = "S" }
  tags = { Name = "Terraform State Lock", ManagedBy = "terraform" }
}
```

---

### 5.2 `modules/organizational-units/main.tf`

```hcl
data "aws_organizations_organization" "org" {}

resource "aws_organizations_organizational_unit" "workloads" {
  name      = "Workloads"
  parent_id = data.aws_organizations_organization.org.roots[0].id
}

resource "aws_organizations_organizational_unit" "workloads_prod" {
  name      = "Prod"
  parent_id = aws_organizations_organizational_unit.workloads.id
}

resource "aws_organizations_organizational_unit" "workloads_staging" {
  name      = "Staging"
  parent_id = aws_organizations_organizational_unit.workloads.id
}

resource "aws_organizations_organizational_unit" "workloads_dev" {
  name      = "Dev"
  parent_id = aws_organizations_organizational_unit.workloads.id
}

resource "aws_organizations_organizational_unit" "suspended" {
  name      = "Suspended"
  parent_id = data.aws_organizations_organization.org.roots[0].id
}
```

#### `modules/organizational-units/outputs.tf`

```hcl
output "workloads_ou_id" {
  value = aws_organizations_organizational_unit.workloads.id
}
output "workloads_prod_ou_id" {
  value = aws_organizations_organizational_unit.workloads_prod.id
}
output "workloads_dev_ou_id" {
  value = aws_organizations_organizational_unit.workloads_dev.id
}
output "suspended_ou_id" {
  value = aws_organizations_organizational_unit.suspended.id
}
```

---

### 5.3 `modules/account-factory/main.tf` — Account Vending

```hcl
# Uses Control Tower's Service Catalog product to vend new AWS accounts
resource "aws_servicecatalog_provisioned_product" "account" {
  for_each = var.accounts

  name                       = each.value.account_name
  product_name               = "AWS Control Tower Account Factory"
  provisioning_artifact_name = "AWS Control Tower Account Factory"

  provisioning_parameters {
    key   = "AccountName"
    value = each.value.account_name
  }
  provisioning_parameters {
    key   = "AccountEmail"
    value = each.value.account_email
  }
  provisioning_parameters {
    key   = "SSOUserFirstName"
    value = each.value.sso_first_name
  }
  provisioning_parameters {
    key   = "SSOUserLastName"
    value = each.value.sso_last_name
  }
  provisioning_parameters {
    key   = "SSOUserEmail"
    value = each.value.sso_email
  }
  provisioning_parameters {
    key   = "ManagedOrganizationalUnit"
    value = each.value.ou_name   # e.g. "Workloads/Dev"
  }

  tags = {
    ManagedBy   = "terraform"
    Environment = each.value.environment
  }

  timeouts {
    create = "60m"
    update = "60m"
    delete = "60m"
  }
}
```

#### `modules/account-factory/variables.tf`

```hcl
variable "accounts" {
  description = "Map of accounts to vend via Control Tower Account Factory"
  type = map(object({
    account_name   = string
    account_email  = string
    sso_first_name = string
    sso_last_name  = string
    sso_email      = string
    ou_name        = string   # Format: "ParentOU/ChildOU"
    environment    = string
  }))
}
```

---

### 5.4 `modules/service-control-policies/main.tf`

```hcl
data "aws_organizations_organization" "org" {}

resource "aws_organizations_policy" "deny_root_user" {
  name    = "DenyRootUserActions"
  type    = "SERVICE_CONTROL_POLICY"
  content = file("${path.module}/policies/deny-root-user.json")
}
resource "aws_organizations_policy_attachment" "deny_root_workloads" {
  policy_id = aws_organizations_policy.deny_root_user.id
  target_id = var.workloads_ou_id
}

resource "aws_organizations_policy" "deny_non_approved_regions" {
  name    = "DenyNonApprovedRegions"
  type    = "SERVICE_CONTROL_POLICY"
  content = file("${path.module}/policies/deny-region-outside-approved.json")
}
resource "aws_organizations_policy_attachment" "deny_regions_workloads" {
  policy_id = aws_organizations_policy.deny_non_approved_regions.id
  target_id = var.workloads_ou_id
}

resource "aws_organizations_policy" "deny_delete_logs" {
  name    = "DenyDeleteSecurityLogs"
  type    = "SERVICE_CONTROL_POLICY"
  content = file("${path.module}/policies/deny-delete-logs.json")
}
resource "aws_organizations_policy_attachment" "deny_delete_logs_root" {
  policy_id = aws_organizations_policy.deny_delete_logs.id
  target_id = data.aws_organizations_organization.org.roots[0].id
}
```

---

## 7. Service Control Policies (SCPs)

### `policies/deny-root-user.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyRootUser",
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": {
      "StringLike": {
        "aws:PrincipalArn": "arn:aws:iam::*:root"
      }
    }
  }]
}
```

### `policies/deny-region-outside-approved.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyNonApprovedRegions",
    "Effect": "Deny",
    "NotAction": [
      "iam:*", "sts:*", "organizations:*", "route53:*",
      "cloudfront:*", "globalaccelerator:*", "support:*",
      "trustedadvisor:*", "budgets:*", "health:*",
      "kms:*", "s3:GetAccountPublic*", "s3:PutAccountPublic*"
    ],
    "Resource": "*",
    "Condition": {
      "StringNotEquals": {
        "aws:RequestedRegion": ["us-east-1", "us-west-2"]
      }
    }
  }]
}
```

### `policies/deny-delete-logs.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyDeleteCloudTrail",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:DeleteTrail",
        "cloudtrail:StopLogging",
        "cloudtrail:UpdateTrail"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyDeleteConfig",
      "Effect": "Deny",
      "Action": [
        "config:DeleteConfigRule",
        "config:DeleteConfigurationRecorder",
        "config:DeleteDeliveryChannel",
        "config:StopConfigurationRecorder"
      ],
      "Resource": "*"
    }
  ]
}
```

### `policies/require-mfa.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyWithoutMFA",
    "Effect": "Deny",
    "NotAction": [
      "iam:CreateVirtualMFADevice",
      "iam:EnableMFADevice",
      "iam:GetUser",
      "iam:ListMFADevices",
      "iam:ListVirtualMFADevices",
      "iam:ResyncMFADevice",
      "sts:GetSessionToken"
    ],
    "Resource": "*",
    "Condition": {
      "BoolIfExists": {
        "aws:MultiFactorAuthPresent": "false"
      }
    }
  }]
}
```

---

## 8. IAM Identity Center (SSO)

### `modules/iam-identity-center/main.tf`

```hcl
data "aws_ssoadmin_instances" "this" {}

locals {
  sso_instance_arn  = tolist(data.aws_ssoadmin_instances.this.arns)[0]
  identity_store_id = tolist(data.aws_ssoadmin_instances.this.identity_store_ids)[0]
}

# ── Permission Sets ────────────────────────────────────────────────────────────

resource "aws_ssoadmin_permission_set" "admin" {
  name             = "AdministratorAccess"
  description      = "Full administrator access"
  instance_arn     = local.sso_instance_arn
  session_duration = "PT8H"
}
resource "aws_ssoadmin_managed_policy_attachment" "admin" {
  instance_arn       = local.sso_instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.admin.arn
  managed_policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess"
}

resource "aws_ssoadmin_permission_set" "developer" {
  name             = "DeveloperAccess"
  description      = "Developer access — no IAM admin"
  instance_arn     = local.sso_instance_arn
  session_duration = "PT8H"
}
resource "aws_ssoadmin_managed_policy_attachment" "developer" {
  instance_arn       = local.sso_instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.developer.arn
  managed_policy_arn = "arn:aws:iam::aws:policy/PowerUserAccess"
}

resource "aws_ssoadmin_permission_set" "readonly" {
  name             = "ReadOnlyAccess"
  description      = "Read-only for auditors"
  instance_arn     = local.sso_instance_arn
  session_duration = "PT4H"
}
resource "aws_ssoadmin_managed_policy_attachment" "readonly" {
  instance_arn       = local.sso_instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.readonly.arn
  managed_policy_arn = "arn:aws:iam::aws:policy/ReadOnlyAccess"
}

# ── SSO Groups ─────────────────────────────────────────────────────────────────

resource "aws_identitystore_group" "platform_admins" {
  identity_store_id = local.identity_store_id
  display_name      = "PlatformAdmins"
  description       = "Platform administrators"
}

resource "aws_identitystore_group" "developers" {
  identity_store_id = local.identity_store_id
  display_name      = "Developers"
  description       = "Application developers"
}

# ── Account Assignments ────────────────────────────────────────────────────────

resource "aws_ssoadmin_account_assignment" "admin_mgmt" {
  instance_arn       = local.sso_instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.admin.arn
  principal_id       = aws_identitystore_group.platform_admins.group_id
  principal_type     = "GROUP"
  target_id          = var.management_account_id
  target_type        = "AWS_ACCOUNT"
}

resource "aws_ssoadmin_account_assignment" "dev_workloads" {
  instance_arn       = local.sso_instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.developer.arn
  principal_id       = aws_identitystore_group.developers.group_id
  principal_type     = "GROUP"
  target_id          = var.dev_account_id
  target_type        = "AWS_ACCOUNT"
}
```

---

## 9. Security Baseline

### `modules/security-baseline/main.tf`

```hcl
# ── GuardDuty ─────────────────────────────────────────────────────────────────

resource "aws_guardduty_detector" "management" {
  enable = true
  datasources {
    s3_logs { enable = true }
    kubernetes { audit_logs { enable = true } }
    malware_protection {
      scan_ec2_instance_with_findings {
        ebs_volumes { enable = true }
      }
    }
  }
}

resource "aws_guardduty_organization_configuration" "this" {
  auto_enable_organization_members = "ALL"
  detector_id                      = aws_guardduty_detector.management.id
  datasources {
    s3_logs { auto_enable = true }
    kubernetes { audit_logs { enable = true } }
    malware_protection {
      scan_ec2_instance_with_findings {
        ebs_volumes { auto_enable = true }
      }
    }
  }
}

# ── Security Hub ───────────────────────────────────────────────────────────────

resource "aws_securityhub_account" "this" {}

resource "aws_securityhub_organization_configuration" "this" {
  auto_enable           = true
  auto_enable_standards = "NONE"
  depends_on            = [aws_securityhub_account.this]
}

# CIS AWS Foundations Benchmark v1.2
resource "aws_securityhub_standards_subscription" "cis" {
  standards_arn = "arn:aws:securityhub:::ruleset/cis-aws-foundations-benchmark/v/1.2.0"
  depends_on    = [aws_securityhub_account.this]
}

# AWS Foundational Security Best Practices
resource "aws_securityhub_standards_subscription" "fsbp" {
  standards_arn = "arn:aws:securityhub:${var.region}::standards/aws-foundational-security-best-practices/v/1.0.0"
  depends_on    = [aws_securityhub_account.this]
}
```

---

### `environments/management/main.tf` — Root Entry Point

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
  backend "s3" {
    bucket         = "myorg-terraform-state-123456789012"
    key            = "management/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "myorg-terraform-locks"
    encrypt        = true
  }
}

provider "aws" { region = var.home_region }

module "organizational_units" {
  source = "../../modules/organizational-units"
}

module "scps" {
  source          = "../../modules/service-control-policies"
  workloads_ou_id = module.organizational_units.workloads_ou_id
  sandbox_ou_id   = module.organizational_units.sandbox_ou_id
}

module "iam_identity_center" {
  source                = "../../modules/iam-identity-center"
  management_account_id = var.management_account_id
}

module "security_baseline" {
  source = "../../modules/security-baseline"
  region = var.home_region
}

module "account_factory" {
  source   = "../../modules/account-factory"
  accounts = var.accounts_to_vend
}
```

### `environments/management/terraform.tfvars`

```hcl
home_region           = "us-east-1"
management_account_id = "123456789012"
org_name              = "myorg"

accounts_to_vend = {
  dev = {
    account_name   = "myorg-dev"
    account_email  = "aws+dev@mycompany.com"
    sso_first_name = "Dev"
    sso_last_name  = "Admin"
    sso_email      = "dev-admin@mycompany.com"
    ou_name        = "Workloads/Dev"
    environment    = "dev"
  }
  staging = {
    account_name   = "myorg-staging"
    account_email  = "aws+staging@mycompany.com"
    sso_first_name = "Staging"
    sso_last_name  = "Admin"
    sso_email      = "staging-admin@mycompany.com"
    ou_name        = "Workloads/Staging"
    environment    = "staging"
  }
  prod = {
    account_name   = "myorg-prod"
    account_email  = "aws+prod@mycompany.com"
    sso_first_name = "Prod"
    sso_last_name  = "Admin"
    sso_email      = "prod-admin@mycompany.com"
    ou_name        = "Workloads/Prod"
    environment    = "prod"
  }
}
```

---

## 6. Phase 4 — Deployment Order

Run these commands in order after the console bootstrap is complete:

```bash
# ── Step 1: Create Terraform state backend (run once) ─────────────────────────
cd bootstrap/
terraform init
terraform apply
# → Creates S3 bucket + DynamoDB lock table

# ── Step 2: Initialise management environment ─────────────────────────────────
cd ../environments/management/
terraform init

# ── Step 3: Create Organizational Units ───────────────────────────────────────
terraform apply -target=module.organizational_units

# ── Step 4: Apply Service Control Policies ────────────────────────────────────
terraform apply -target=module.scps

# ── Step 5: Configure IAM Identity Center ────────────────────────────────────
terraform apply -target=module.iam_identity_center

# ── Step 6: Enable Security Baseline ─────────────────────────────────────────
terraform apply -target=module.security_baseline

# ── Step 7: Vend new accounts via Account Factory ────────────────────────────
terraform apply -target=module.account_factory
# ⚠️  Each account takes 30–45 minutes. Timeouts are set to 60m.

# ── Step 8: Apply workload baselines ─────────────────────────────────────────
cd ../workloads/dev/
terraform init && terraform apply

cd ../workloads/prod/
terraform init && terraform apply
```

---

## 10. Key Gotchas & Best Practices

| # | Severity | Topic | Detail |
|---|----------|-------|--------|
| 1 | 🔴 Critical | **Never delete the Security OU** | Control Tower cannot recover. A full landing zone reset is required. |
| 2 | 🔴 Critical | **Home region is permanent** | Cannot be changed post-setup without a complete reset. Choose carefully. |
| 3 | 🟠 Warning | **Account Factory timeouts** | Each account takes 30–45 min. Set all Terraform timeouts to `60m`. |
| 4 | 🟠 Warning | **Email addresses are globally unique** | Each account email must never have been used for any AWS account ever. |
| 5 | 🟡 Note | **Guardrails are additive** | Control Tower guardrails + your SCPs both apply. Don't duplicate logic. |
| 6 | 🟡 Note | **Suspended OU for decommissioned accounts** | AWS accounts can't be instantly deleted — move to Suspended OU first. |
| 7 | 🟢 Tip | **Use email aliases** | `aws+dev@company.com` format satisfies uniqueness while all arriving in one inbox. |
| 8 | 🟢 Tip | **State file isolation** | Each environment gets its own `terraform.tfstate` keyed by path in S3. |
| 9 | 🟢 Tip | **Drift detection in CI/CD** | Run `terraform plan` on every PR to catch manual console changes early. |
| 10 | 🟢 Tip | **Use `-target` on first apply** | Dependency ordering issues are common on first apply; use `-target` per module. |

---

## 11. Quick-Reference Checklist

### Console Bootstrap
- [ ] Verify IAM admin permissions on Management Account
- [ ] Confirm no org-level CloudTrail or Config recorder exists
- [ ] Prepare 2+ unique email addresses (Log Archive & Audit)
- [ ] Choose home region (permanent decision)
- [ ] Enable Control Tower via AWS Console
- [ ] Wait for landing zone provisioning (30–60 min)
- [ ] Verify Log Archive & Audit accounts appear in AWS Organizations

### Terraform Setup
- [ ] Run `bootstrap/` Terraform (S3 state + DynamoDB)
- [ ] Apply `module.organizational_units`
- [ ] Apply `module.scps`
- [ ] Apply `module.iam_identity_center`
- [ ] Apply `module.security_baseline`
- [ ] Vend Dev account via `module.account_factory`
- [ ] Vend Prod account via `module.account_factory`
- [ ] Apply `workloads/dev` and `workloads/prod` environments

### Validation
- [ ] Test SSO login to each account via IAM Identity Center
- [ ] Verify GuardDuty is active in all member accounts
- [ ] Verify Security Hub is aggregating findings in Audit account
- [ ] Confirm CloudTrail logs are flowing to Log Archive account
- [ ] Run `terraform plan` — confirm zero drift
- [ ] Set up CI/CD pipeline for ongoing drift detection

---

## Resources

- [AWS Control Tower Documentation](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)
- [Control Tower Account Factory](https://docs.aws.amazon.com/controltower/latest/userguide/account-factory.html)
- [Customizations for AWS Control Tower (CfCT)](https://aws.amazon.com/solutions/implementations/customizations-for-aws-control-tower/)
- [AWS Organizations Terraform Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_organizational_unit)
- [IAM Identity Center Terraform](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssoadmin_permission_set)
- [AWS Security Hub Standards](https://docs.aws.amazon.com/securityhub/latest/userguide/standards-reference.html)

---

*Generated by Claude · AWS Control Tower Landing Zone Guide · Terraform Edition*
