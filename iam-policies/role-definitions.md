# IAM Role Definitions

## Overview

This document defines the IAM roles used in the AWS Secure Architecture, following the principle of least privilege.

---

## Roles

### 1. EC2 Instance Role (Web & App Servers)

**Role Name:** `aws-secure-arch-ec2-role`

**Purpose:** Allow EC2 instances to access AWS services securely

**Permissions:**
- S3: Get application artifacts
- Secrets Manager: Retrieve database credentials
- SSM: Get configuration parameters
- CloudWatch: Send metrics and logs
- KMS: Decrypt secrets and artifacts

**Trust Relationship:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

---

### 2. Lambda Execution Role

**Role Name:** `aws-secure-arch-lambda-role`

**Purpose:** Allow Lambda functions to write logs and access AWS services

**Permissions:**
- CloudWatch Logs: Create and write logs
- Service-specific permissions (customized per function)

**Trust Relationship:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

---

### 3. Security Audit Role

**Role Name:** `aws-secure-arch-security-audit-role`

**Purpose:** Read-only access for security teams to audit configurations

**Permissions:**
- CloudTrail: Describe and get events
- GuardDuty: Get findings and statistics
- Config: Describe resources and compliance
- CloudWatch: Get alarms and metrics
- IAM: List roles and policies (read-only)

**Restrictions:**
- No write permissions
- No privilege escalation permissions
- Cannot view sensitive data (secrets, keys)

---

### 4. Administrator Role

**Role Name:** `aws-secure-arch-admin-role`

**Purpose:** Administrative access for infrastructure management

**Permissions:**
- EC2: All EC2 actions (limited)
- RDS: All RDS actions (limited)
- IAM: Limited (no role creation for high-privilege roles)
- CloudFormation: Deploy and manage stacks

**Restrictions:**
- Requires MFA
- No IAM role creation above admin level
- Cannot modify root account
- CloudTrail logs all actions

---

## Access Control Matrix

| Service | EC2 Role | Lambda Role | Security Role | Admin Role |
|---------|----------|-------------|---------------|------------|
| **S3** | Get only | Service-specific | List only | Full |
| **Secrets Manager** | Get | Service-specific | None | Full |
| **CloudTrail** | None | None | Read-only | Read-only |
| **GuardDuty** | None | None | Read-only | Full |
| **CloudWatch** | Write metrics/logs | Write logs | Read-only | Full |
| **IAM** | Assume role | Assume role | Read-only | Limited |
| **KMS** | Decrypt only | Decrypt only | Read-only | Full |

---

## Session Management

### Session Duration
- **Default:** 1 hour
- **Admin Role:** 1 hour (maximum)
- **Temporary:** 15 minutes for emergency access

### MFA Requirements
- Required for administrator roles
- Required for cross-account access
- Required for sensitive operations

---

## Policy Attachment Strategy

### Managed Policies

1. **AWS-Provided Managed Policies** (minimal use)
   - Avoid overly permissive AWS-managed policies
   - Prefer custom policies for precision

2. **Customer-Managed Policies** (recommended)
   - Version controlled in this repository
   - Reviewed and approved before attachment
   - Regularly audited

### Policy Versioning

- All policies are versioned
- Old versions retained for audit trail
- Rollback capability maintained

---

## Regular Reviews

### Quarterly Access Review

1. List all IAM users and roles
2. Verify active vs. inactive access
3. Remove unnecessary permissions
4. Document review results
5. Update this document

### Annual Policy Audit

1. Review all policies for overpermissions
2. Update policies based on AWS best practices
3. Implement new security findings
4. Update documentation

---

## Incident Response

### Compromised Credentials

1. **Immediate Actions:**
   - Revoke all sessions from the compromised role
   - Disable the role temporarily
   - Alert security team

2. **Investigation:**
   - Review CloudTrail logs for unauthorized activities
   - Identify affected resources
   - Scope the blast radius

3. **Recovery:**
   - Create new credentials
   - Rotate keys and secrets
   - Update application configurations
   - Re-enable role with new credentials

---

## References

- [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Least Privilege Access](https://docs.aws.amazon.com/IAM/latest/UserGuide/security-iam.html)
- [IAM Policies and Permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/policies.html)
