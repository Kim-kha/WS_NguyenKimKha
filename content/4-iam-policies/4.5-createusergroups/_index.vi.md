---
title : "Tạo User Groups"
date :  "2025-08-02"
weight : 5
chapter : false
pre : " <b> 4.5 </b> "
---

## Tạo Zero Trust User Groups

Trong bước này, chúng ta sẽ tạo IAM user groups với different access levels theo nguyên tắc Zero Trust và least privilege access cho different team roles.

### Bước 1: Điều hướng đến IAM Groups

1. **Truy cập IAM User Groups**
   - Trong IAM Console, đi đến **User groups**
   - Click **"Create group"**

![Điều hướng đến User Groups](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.5-createusergroups/iam-001-navigate.png)

### Bước 2: Tạo Zero Trust Administrators Group

1. **Tạo Admin Group**
   - **Group name**: `ZeroTrust-Administrators`

2. **Gắn Policies cho Admin Group**
   - `ZeroTrust-Application-Policy`
   - `ZeroTrust-Database-Policy`
   - `ZeroTrust-Monitoring-Policy`
   - AWS Managed: `IAMReadOnlyAccess`
   - AWS Managed: `AWSCloudTrailReadOnlyAccess`
   - Click **"Create group"**


### Bước 3: Tạo Zero Trust Developers Group

1. **Tạo Developer Group**
   - **Group name**: `ZeroTrust-Developers`

2. **Gắn Developer Policies**
   - `ZeroTrust-Application-Policy` (read-only version)
   - `ZeroTrust-Monitoring-Policy` (metrics access only)
   - AWS Managed: `AmazonEC2ReadOnlyAccess`
   - AWS Managed: `CloudWatchReadOnlyAccess`


### Bước 4: Tạo Zero Trust Security Team Group

1. **Tạo Security Team Group**
   - **Group name**: `ZeroTrust-SecurityTeam`

2. **Gắn Security Team Policies**
   - `ZeroTrust-Monitoring-Policy`
   - AWS Managed: `SecurityAudit`
   - AWS Managed: `GuardDutyReadOnlyAccess`
   - AWS Managed: `WAFReadOnlyAccess`


### Bước 5: Xác minh Group Configuration

1. **Xem lại Tất cả Groups**
   - `ZeroTrust-Administrators`: Full administrative access với MFA
   - `ZeroTrust-Developers`: Limited development access
   - `ZeroTrust-SecurityTeam`: Security monitoring và audit
   - `ZeroTrust-ReadOnly`: Read-only access cho external auditors

### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo 4 user groups với different access levels
- Triển khai least privilege access cho mỗi role
- Cấu hình MFA requirements cho administrative access
- Thiết lập role-based access control (RBAC)
- Tạo custom policies cho specific team needs
- Document access control matrix

**Group Security Features:**
- **Role-Based Access**: Different permissions cho different job functions
- **Least Privilege**: Minimal access required cho mỗi role
- **MFA Enforcement**: Multi-factor authentication cho sensitive operations
- **Resource Scoping**: Access limited đến Zero Trust resources only
- **Regional Restrictions**: Tất cả access limited đến Singapore region

**Bước tiếp theo:** [Tạo Web ACL](../5.1-createwebacl/)