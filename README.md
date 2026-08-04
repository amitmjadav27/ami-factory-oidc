# AWS AMI Factory using GitHub Actions and Packer

## Overview

This project demonstrates how to create a custom Amazon Machine Image (AMI) using:

* GitHub Actions
* HashiCorp Packer
* AWS EC2

The pipeline launches a temporary EC2 instance from a base AMI, performs software installation using Packer provisioners, creates a new AMI, and outputs the generated AMI ID.

This implementation serves as the foundation for migrating an existing Jenkins-based AMI build pipeline to GitHub Actions.

---

## Architecture

```text
GitHub Actions
      │
      ▼
Checkout Repository
      │
      ▼
Configure AWS Credentials (OIDC)
      │
      ▼
Packer Build
      │
      ▼
Launch Temporary EC2 Builder
      │
      ▼
Install Software
      │
      ▼
Create New AMI
      │
      ▼
Terminate Builder Instance
      │
      ▼
Output New AMI ID
```

---

## Repository Structure

```text
.
├── .github
│   └── workflows
│       └── build-ami.yml
│
├── packer
│   └── linux-ami.pkr.hcl
│
├── ansible
│   └── playbook.yml
│
└── README.md
```

---

## Prerequisites

### AWS

Create an IAM Role with permissions to:

* Launch EC2 Instances
* Create AMIs
* Create Security Groups
* Read AMIs
* Terminate EC2 Instances

Example permissions:

* AmazonEC2FullAccess

For production environments, use least-privilege policies.

#### Setup GitHub OIDC with AWS

1. **Create an IAM Role for GitHub OIDC:**
   - Go to IAM → Roles → Create Role
   - Select "Web identity" as the trusted entity type
   - Choose "OpenID Connect (OIDC)"
   - Provider URL: `https://token.actions.githubusercontent.com`
   - Audience: `sts.amazonaws.com`
   - Add your GitHub repository as a condition: `token.actions.githubusercontent.com:sub:repo:amitmjadav27/ami-factory-oidc:ref:refs/heads/main`

2. **Attach Permissions:**
   - Attach IAM policies with EC2 and AMI permissions to this role

3. **Note the Role ARN:**
   - Copy the ARN of the created role (e.g., `arn:aws:iam::123456789012:role/github-oidc-role`)

---

### GitHub Secrets

Configure the following repository secret:

| Secret Name   | Description                           |
| ------------- | ------------------------------------- |
| AWS_ROLE_ARN  | AWS IAM Role ARN for OIDC (from above)|

Repository Settings → Secrets and Variables → Actions

**Note:** AWS Access Key ID and Secret Access Key are NOT required when using GitHub OIDC.

---

## Packer Configuration

Current implementation uses:

* Amazon EBS Builder
* Amazon Linux Base AMI
* Shell Provisioner

Example software installed:

* Git
* Wget

Future versions will use:

* Ansible Provisioner
* Environment-specific Playbooks
* Enterprise Configuration Management

---

## GitHub Actions Workflow

The workflow can be triggered manually.

### Trigger Workflow

Navigate to:

Actions → Build Linux AMI → Run Workflow

---

## Workflow Steps

1. Checkout Source Code
2. Configure AWS Credentials (via GitHub OIDC)
3. Verify AWS Identity
4. Install Ansible
5. Setup Packer
6. Packer Init
7. Validate Packer Template
8. Launch Temporary Builder Instance
9. Install Software
10. Create AMI
11. Generate Manifest File
12. Display New AMI ID

---

## Packer Build Process

```text
Base AMI
    │
    ▼
Temporary EC2 Builder
    │
    ▼
Install Packages
    │
    ▼
Create New AMI
    │
    ▼
Terminate Builder Instance
```

---

## Output

At the end of the workflow, the AMI ID is displayed in GitHub Actions logs.

Example:

```text
NEW AMI ID = ami-0123456789abcdef0
```

---

## Future Enhancements

Planned enhancements include:

* Ansible Integration
* Environment Configuration (NPE / PROD)
* build.yml Support
* AWS Systems Manager Parameter Store
* AWS CDK Integration
* CloudFormation Deployment
* Cross-Account AMI Sharing
* KMS Encryption
* Windows AMI Support
* WinRM Configuration
* Jenkins to GitHub Actions Full Migration

---

## Troubleshooting

### Packer Validate Fails

Verify:

* Base AMI ID exists
* AWS credentials are valid
* Required plugins are installed

### AMI Build Fails

Verify:

* Security Group rules
* IAM permissions
* Base AMI accessibility

### OIDC Authentication Issues

Verify:

* AWS Role ARN is correct and set in GitHub Secrets
* GitHub OIDC trust relationship is configured properly
* Role has correct permissions for EC2 and AMI operations

---

## Learning Objectives

This project demonstrates:

* Infrastructure Automation
* AWS AMI Creation
* GitHub Actions CI/CD
* Packer Fundamentals
* AWS Authentication with GitHub OIDC
* DevOps Pipeline Migration Concepts

---

## Author

Amit Jadav

AWS Cloud | DevOps | Infrastructure Automation | GitHub Actions | Packer
