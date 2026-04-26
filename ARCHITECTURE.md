# 🏗️ AWS Secure Architecture - Detailed Design

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Design Principles](#design-principles)
3. [Component Breakdown](#component-breakdown)
4. [Security Controls](#security-controls)
5. [Network Design](#network-design)
6. [IAM Strategy](#iam-strategy)
7. [Monitoring & Detection](#monitoring--detection)
8. [Disaster Recovery](#disaster-recovery)
9. [Implementation Roadmap](#implementation-roadmap)

---

## Architecture Overview

### High-Level Design

This architecture implements a **three-tier, multi-availability zone (AZ) secure AWS infrastructure** with emphasis on:

- **Least-privilege access** across all layers
- **Defense in depth** with multiple security boundaries
- **Comprehensive logging and monitoring**
- **Automated threat detection**
- **Incident response capabilities**

### Key Design Decisions

| Decision | Rationale |
|----------|----------|
| **Multi-AZ Deployment** | High availability and disaster recovery |
| **Private Database Tier** | No direct internet exposure reduces attack surface |
| **Bastion Host / Session Manager** | Secure administrative access without SSH keys |
| **GuardDuty + CloudTrail** | Real-time threat detection and compliance auditing |
| **KMS Encryption** | Data protection and key separation |
| **Security Groups** | Principle of least privilege at network layer |

---

## Design Principles

### 1. **Least Privilege Access**
- Grant minimum permissions required for function
- Regularly audit and revoke unnecessary access
- Separate duties across roles and accounts

### 2. **Defense in Depth**
- Multiple layers of security controls
- No single point of failure
- Layered network security (SGs, NACLs, WAF)

### 3. **Zero Trust**
- Verify every request
- Assume breach mindset
- Monitor all network traffic
- Authenticate all access

### 4. **Immutability**
- Infrastructure as Code (IaC)
- Immutable infrastructure patterns
- Version control for all configurations

### 5. **Observability**
- Comprehensive logging
- Real-time monitoring
- Alerting for anomalies
- Incident investigation capabilities

---

## Component Breakdown

### **Tier 1: Internet Gateway & Load Balancer**

```
Internet Gateway (IGW)
    ↓
Application Load Balancer (ALB)
- SSL/TLS termination
- Request routing
- DDoS protection (CloudFront)
```

**Security Controls:**
- WAF rules for application protection
- DDoS mitigation via CloudFront
- Security group restrictions

---

### **Tier 2: Public Subnets (DMZ)**

```
Public Subnets (2 AZs)
├── Web Servers (Auto Scaling Group)
│   ├── t3.medium instances
│   ├── VPC Endpoints (private access to AWS services)
│   └── CloudWatch agent
├── NAT Gateway (for outbound traffic)
└── Security Groups
    └── Allow: 443 (HTTPS), 80 (HTTP)
```

**Security Controls:**
- Restricted security groups
- VPC endpoints for private AWS service access
- Session Manager for administrative access
- CloudWatch agent for monitoring

---

### **Tier 3: Private Subnets (Application)**

```
Private Subnets (2 AZs)
├── Application Servers
│   ├── Auto Scaling Group
│   ├── Internal ALB
│   └── CloudWatch agent
└── Security Groups
    └── Allow: Only from Web Tier SG
```

**Security Controls:**
- Restricted inbound (only from web tier)
- No direct internet access
- VPC endpoints for AWS service communication
- Secrets Manager for credential management

---

### **Tier 4: Private Subnets (Database)**

```
Private Database Subnets (2 AZs)
├── RDS (Multi-AZ Deployment)
│   ├── Encryption at rest (KMS)
│   ├── Encryption in transit (SSL)
│   └── No public endpoint
├── Database Security Group
│   └── Allow: Only from App Tier SG
└── CloudWatch monitoring
```

**Security Controls:**
- Multi-AZ for high availability
- KMS encryption for data at rest
- Secrets Manager for database credentials
- Restricted security group
- No public accessibility
- Enhanced monitoring enabled

---

## Security Controls

### Identity & Access Management (IAM)

**Role Strategy:**

1. **EC2 Instance Role** (Web & App Servers)
   ```json
   Permissions:
   - s3:GetObject (for application artifacts)
   - secrets-manager:GetSecretValue (for credentials)
   - ssm:GetParameter (for configuration)
   - cloudwatch:PutMetricData (for monitoring)
   - logs:PutLogEvents (for centralized logging)
   ```

2. **Lambda Execution Role** (if using Lambda)
   ```json
   Permissions:
   - logs:CreateLogGroup
   - logs:CreateLogStream
   - logs:PutLogEvents
   - (Service-specific permissions)
   ```

3. **Administrator Role** (Limited access)
   ```json
   Permissions:
   - CloudTrail read-only
   - GuardDuty read-only
   - CloudWatch Logs read-only
   - No privilege escalation permissions
   ```

### Data Protection

**Encryption Strategy:**

| Layer | Method | Key Management |
|-------|--------|----------------|
| **Data at Rest** | KMS encryption | AWS-managed or Customer-managed keys |
| **Data in Transit** | TLS 1.2+ | ACM certificates |
| **Secrets** | Secrets Manager | KMS encrypted |
| **EBS Volumes** | EBS encryption | KMS |
| **S3 Buckets** | S3 encryption | KMS |

---

## Network Design

### VPC Configuration

```
VPC: 10.0.0.0/16
│
├── Public Subnets (2 AZs)
│   ├── us-east-1a: 10.0.1.0/24
│   └── us-east-1b: 10.0.2.0/24
│
├── Private App Subnets (2 AZs)
│   ├── us-east-1a: 10.0.11.0/24
│   └── us-east-1b: 10.0.12.0/24
│
└── Private Database Subnets (2 AZs)
    ├── us-east-1a: 10.0.21.0/24
    └── us-east-1b: 10.0.22.0/24
```

### Security Groups

**Web Tier Security Group:**
```
Inbound Rules:
- HTTP (80) from 0.0.0.0/0
- HTTPS (443) from 0.0.0.0/0

Outbound Rules:
- All traffic to App Tier SG
- TCP 443 to 0.0.0.0/0 (HTTPS for updates)
```

**App Tier Security Group:**
```
Inbound Rules:
- TCP 8080 from Web Tier SG
- TCP 443 from Web Tier SG

Outbound Rules:
- TCP 3306 to Database SG (MySQL)
- TCP 443 to 0.0.0.0/0 (HTTPS for APIs)
```

**Database Tier Security Group:**
```
Inbound Rules:
- TCP 3306 from App Tier SG only

Outbound Rules:
- Restricted (no outbound needed)
```

### VPC Flow Logs

- **Enable VPC Flow Logs** to CloudWatch Logs
- **Log Format:** Include version, account-id, interface-id, srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, start, end, action, log-status
- **Retention:** 7 days minimum (adjust based on compliance requirements)
- **Analysis:** Use CloudWatch Insights to detect anomalies

---

## IAM Strategy

### Policy Structure

**Deny-First, Allow-Second Approach:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "secretsmanager:GetSecretValue"
      ],
      "Resource": [
        "arn:aws:s3:::app-bucket/artifacts/*",
        "arn:aws:secretsmanager:us-east-1:ACCOUNT:secret:db-password-*"
      ]
    }
  ]
}
```

### MFA Enforcement

- Require MFA for all console access
- Require MFA for privilege escalation
- Use hardware security keys when possible

### Cross-Account Access

- Use assume-role with external ID for cross-account access
- Implement session duration limits (max 1 hour)
- Log all assume-role actions in CloudTrail

---

## Monitoring & Detection

### CloudTrail Configuration

**Logging Scope:**
- All API calls
- All events
- All management events
- Data events for S3 and Lambda (optional)

**Log Destination:**
- S3 bucket with versioning enabled
- CloudTrail digest files for log integrity
- CloudWatch Logs for real-time alerting

### GuardDuty Findings

**High-Priority Findings to Monitor:**

| Finding | Severity | Action |
|---------|----------|--------|
| Unauthorized API Calls | HIGH | Immediate investigation |
| Crypto Mining Activity | HIGH | Immediate isolation |
| Privilege Escalation | HIGH | Immediate investigation |
| Reconnaissance | MEDIUM | Investigate within 24hrs |
| Backdoor Activity | HIGH | Immediate isolation |

### CloudWatch Alarms

**Critical Alarms:**

1. **Root Account Usage**
   - Trigger: CloudTrail event with root account
   - Action: SNS notification to security team

2. **Unauthorized API Calls**
   - Trigger: Multiple failed API calls
   - Action: SNS + Lambda for investigation

3. **Privilege Escalation**
   - Trigger: IAM policy changes or assume-role abuse
   - Action: SNS notification + auto-remediation

4. **Network Anomalies**
   - Trigger: Unusual VPC Flow Log patterns
   - Action: SNS notification

---

## Disaster Recovery

### Backup Strategy

| Component | Frequency | Retention | Storage |
|-----------|-----------|-----------|----------|
| **RDS Database** | Daily | 7 days | AWS Backup |
| **Application Config** | On-change | 30 days | S3 with versioning |
| **Secrets** | On-change | Indefinite | Secrets Manager |
| **CloudTrail Logs** | Real-time | 1 year | S3 Glacier |

### Recovery Objectives

- **RTO (Recovery Time Objective):** 4 hours
- **RPO (Recovery Point Objective):** 1 hour

### Failover Procedure

1. Detect outage (CloudWatch alarm)
2. Initiate RDS failover to standby AZ
3. Update Route 53 DNS if needed
4. Validate application connectivity
5. Document incident and root cause

---

## Implementation Roadmap

### Phase 1: Foundation (Week 1-2)
- [ ] Create VPC and subnets
- [ ] Set up Internet Gateway and NAT Gateway
- [ ] Create security groups
- [ ] Enable CloudTrail and VPC Flow Logs

### Phase 2: IAM & Access Control (Week 2-3)
- [ ] Create IAM roles and policies
- [ ] Implement least-privilege policies
- [ ] Set up Secrets Manager
- [ ] Enable MFA enforcement

### Phase 3: Compute & Database (Week 3-4)
- [ ] Launch EC2 instances (web tier)
- [ ] Configure Auto Scaling Group
- [ ] Deploy RDS (multi-AZ)
- [ ] Configure Application Load Balancer

### Phase 4: Monitoring & Security (Week 4-5)
- [ ] Enable GuardDuty
- [ ] Configure CloudWatch alarms
- [ ] Set up incident response procedures
- [ ] Create runbooks and playbooks

### Phase 5: Testing & Hardening (Week 5-6)
- [ ] Penetration testing
- [ ] Vulnerability assessment
- [ ] Security audit
- [ ] Documentation finalization

---

## Compliance Alignment

### CIS AWS Foundations Benchmark

- ✅ **1.x:** Identity and Access Management
- ✅ **2.x:** Logging
- ✅ **3.x:** Monitoring
- ✅ **4.x:** Networking
- ✅ **5.x:** Identity and Access Management

### PCI-DSS Relevance

- Encryption of cardholder data (if applicable)
- Access control and authentication
- Network segmentation
- Logging and monitoring

---

## Conclusion

This architecture provides a **secure, scalable foundation** for AWS deployments with emphasis on:

✅ Security by design  
✅ Compliance readiness  
✅ Operational visibility  
✅ Incident response capabilities  
✅ High availability  

For questions or updates, see the main [README.md](./README.md).
