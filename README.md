# 🔐 AWS Secure Architecture

A comprehensive guide to building secure, scalable, and compliant multi-tier AWS architectures with focus on **IAM least-privilege, threat detection, and incident response**.

---

## 📋 Overview

This repository demonstrates production-ready AWS security architecture best practices including:

- **Identity & Access Management (IAM)** – Least-privilege policies and role separation
- **Threat Detection & Monitoring** – GuardDuty, CloudTrail, and CloudWatch integration
- **Network Security** – VPC design, security groups, and NACLs
- **Data Protection** – KMS encryption, secrets management
- **Incident Response** – Detection rules and investigation playbooks
- **Compliance & Logging** – CloudTrail, Config, and audit trails

---

## 🏗️ Architecture Overview

### Multi-Tier Architecture Components

```
┌─────────────────────────────────────────────────────┐
│                    Internet Gateway                  │
│                   (Public Access)                    │
└────────────────┬────────────────────────────────────┘
                 │
        ┌────────┴────────┐
        │                 │
    ┌───▼──┐          ┌───▼──┐
    │ ALB  │          │ NAT  │
    └───┬──┘          └──────┘
        │
    ┌───▼──────────────────────────────┐
    │       Public Subnets (DMZ)       │
    │  - Web Servers (t3.medium)       │
    │  - Auto Scaling Group            │
    └───┬──────────────────────────────┘
        │
    ┌───▼──────────────────────────────┐
    │      Private Subnets (App)       │
    │  - Application Servers           │
    │  - Restricted Security Groups    │
    └───┬──────────────────────────────┘
        │
    ┌───▼──────────────────────────────┐
    │      Private Subnets (DB)        │
    │  - RDS (Encrypted)               │
    │  - No Internet Access            │
    └──────────────────────────────────┘
```

---

## 📂 Repository Structure

```
AWS-Secure-Architecture/
├── README.md                           # This file
├── ARCHITECTURE.md                     # Detailed architecture documentation
├── LICENSE                             # MIT License
│
├── iam-policies/                       # IAM configurations
│   ├── least-privilege-examples.json   # Sample least-privilege policies
│   ├── role-definitions.md             # IAM role descriptions
│   └── policy-templates/               # Reusable policy templates
│
├── network-security/                   # VPC & Network configs
│   ├── vpc-config.yaml                 # VPC setup
│   ├── security-groups.md              # Security group rules
│   └── nacl-rules.md                   # Network ACL configuration
│
├── cloudtrail-monitoring/              # Logging & Auditing
│   ├── cloudtrail-setup.sh             # CloudTrail automation
│   ├── log-queries.md                  # CloudTrail query examples
│   └── log-analysis-queries/           # Athena queries for log analysis
│
├── guardduty-setup/                    # Threat Detection
│   ├── enable-guardduty.sh             # Enable GuardDuty automation
│   ├── findings-analysis.md            # GuardDuty findings guide
│   └── detection-rules.json            # Custom detection patterns
│
├── kms-encryption/                     # Data Protection
│   ├── kms-policy.json                 # KMS key policy examples
│   └── encryption-setup.md             # Encryption best practices
│
├── incident-response/                  # IR Playbooks
│   ├── incident-response-guide.md      # IR procedures
│   ├── detection-queries.md            # Detection queries
│   └── investigation-playbooks/        # Step-by-step investigation guides
│
├── compliance/                         # Compliance & Standards
│   ├── cis-benchmark.md                # CIS AWS Foundations
│   ├── pci-dss-mapping.md              # PCI-DSS alignment
│   └── audit-requirements.md           # Audit & compliance checklist
│
└── scripts/                            # Automation scripts
    ├── security-audit.sh               # Security audit script
    ├── log-analysis.py                 # Log analysis automation
    └── remediation.sh                  # Auto-remediation scripts
```

---

## 🚀 Quick Start

### Prerequisites
- AWS Account with appropriate permissions
- AWS CLI v2 configured
- Bash shell
- Basic understanding of AWS services

### Step 1: Review Architecture
Start by reading [ARCHITECTURE.md](./ARCHITECTURE.md) to understand the design decisions.

### Step 2: Deploy IAM Roles & Policies
```bash
# Review least-privilege policies
cat iam-policies/least-privilege-examples.json

# Deploy roles using CloudFormation (coming soon)
aws cloudformation create-stack \
  --stack-name secure-architecture-iam \
  --template-body file://iam-policies/cloudformation/roles.yaml
```

### Step 3: Enable GuardDuty & CloudTrail
```bash
# Enable GuardDuty for threat detection
bash guardduty-setup/enable-guardduty.sh

# Configure CloudTrail for audit logging
bash cloudtrail-monitoring/cloudtrail-setup.sh
```

### Step 4: Deploy VPC with Security Groups
```bash
# Review VPC configuration
cat network-security/vpc-config.yaml

# Deploy VPC (coming soon)
aws cloudformation create-stack \
  --stack-name secure-architecture-vpc \
  --template-body file://network-security/cloudformation/vpc.yaml
```

---

## 🔍 Key Security Features

### ✅ Identity & Access Management
- Least-privilege IAM policies
- Role-based access control (RBAC)
- Separation of duties
- Regular access reviews

### ✅ Threat Detection
- **GuardDuty** for intelligent threat detection
- **CloudTrail** for comprehensive API logging
- **CloudWatch** for real-time monitoring
- Custom detection rules

### ✅ Network Security
- Multi-tier VPC design (public, private, database)
- Security groups with minimal necessary permissions
- Network ACLs for additional layer
- VPC Flow Logs for network monitoring

### ✅ Data Protection
- KMS encryption for data at rest
- TLS/SSL for data in transit
- Secrets Manager for credential management
- RDS encryption enabled

### ✅ Monitoring & Logging
- Centralized CloudTrail logging
- CloudWatch alarms for critical events
- VPC Flow Logs for network analysis
- S3 access logging

---

## 📊 Incident Response

This repository includes detection queries and investigation playbooks for common AWS security incidents:

- **Unauthorized API Calls** → [Detection Guide](./incident-response/detection-queries.md)
- **Privilege Escalation** → [Investigation Playbook](./incident-response/investigation-playbooks/privilege-escalation.md)
- **Data Exfiltration** → [Response Guide](./incident-response/investigation-playbooks/data-exfiltration.md)
- **Compromised Credentials** → [Remediation Steps](./incident-response/investigation-playbooks/compromised-credentials.md)

---

## 📚 Documentation

| Document | Purpose |
|----------|----------|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Detailed architecture design & rationale |
| [iam-policies/role-definitions.md](./iam-policies/role-definitions.md) | IAM roles & permissions breakdown |
| [network-security/security-groups.md](./network-security/security-groups.md) | Security group rules & justification |
| [guardduty-setup/findings-analysis.md](./guardduty-setup/findings-analysis.md) | GuardDuty findings guide |
| [compliance/cis-benchmark.md](./compliance/cis-benchmark.md) | CIS AWS Foundations Benchmark |
| [incident-response/incident-response-guide.md](./incident-response/incident-response-guide.md) | IR procedures & playbooks |

---

## 🔐 Security Best Practices Included

✅ Least-privilege IAM policies  
✅ Multi-factor authentication (MFA) enforcement  
✅ Encryption at rest & in transit  
✅ Centralized logging & monitoring  
✅ Network segmentation  
✅ VPC Flow Logs for network analysis  
✅ GuardDuty for threat detection  
✅ CloudTrail for API auditing  
✅ Regular security assessments  
✅ Incident response procedures  

---

## 🛠️ Technologies & Services

- **AWS Services:** IAM, VPC, EC2, RDS, S3, KMS, GuardDuty, CloudTrail, CloudWatch, Config
- **Monitoring:** CloudWatch, VPC Flow Logs, CloudTrail
- **Compliance:** CIS Benchmarks, PCI-DSS, AWS Config Rules

---

## 📖 Learning Resources

- [AWS Security Best Practices](https://aws.amazon.com/architecture/security-identity-compliance/)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [CIS AWS Foundations Benchmark](https://www.cisecurity.org/benchmark/amazon_web_services)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

---

## 🤝 Contributing

Found an issue or have suggestions? Feel free to:
1. Open an [Issue](https://github.com/Shaiknaseh/AWS-Secure-Architecture/issues)
2. Submit a [Pull Request](https://github.com/Shaiknaseh/AWS-Secure-Architecture/pulls)
3. Share feedback and improvements

---

## 📝 License

This project is licensed under the **MIT License** – see [LICENSE](./LICENSE) file for details.

---

## 👤 Author

**Shaik Mohammad Naseh**  
Cybersecurity Engineer | Cloud Security Specialist  
📧 Email: shaik.mdnaseh@gmail.com  
🔗 GitHub: [@Shaiknaseh](https://github.com/Shaiknaseh)

---

## ⚠️ Disclaimer

This repository is for **educational and authorized security testing purposes only**. Always ensure you have proper authorization before implementing these architectures in production environments. Follow your organization's security policies and compliance requirements.

---

<p align="center">🔐 Building Secure Cloud Infrastructure | One Policy at a Time 🔐</p>
