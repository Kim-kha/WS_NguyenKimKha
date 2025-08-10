---
title : "Create User Groups"
date :  "2025-08-02"
weight : 5
chapter : false
pre : " <b> 4.5 </b> "
---

## Create Zero Trust User Groups

In this step, we will create IAM user groups with different access levels following Zero Trust principles and least privilege access for different team roles.

### Step 1: Navigate to IAM Groups

1. **Access IAM User Groups**
   - In IAM Console, go to **User groups**
   - Click **"Create group"**

![Navigate to User Groups](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.5-createusergroups/iam-001-navigate.png)

### Step 2: Create Zero Trust Administrators Group

1. **Create Admin Group**
   - **Group name**: `ZeroTrust-Administrators`

2. **Attach Policies to Admin Group**
   - `ZeroTrust-Application-Policy`
   - `ZeroTrust-Database-Policy`
   - `ZeroTrust-Monitoring-Policy`
   - AWS Managed: `IAMReadOnlyAccess`
   - AWS Managed: `AWSCloudTrailReadOnlyAccess`
   - Click **"Create group"**

### Step 3: Create Zero Trust Developers Group

1. **Create Developer Group**
   - **Group name**: `ZeroTrust-Developers`

2. **Attach Developer Policies**
   - `ZeroTrust-Application-Policy` (read-only version)
   - `ZeroTrust-Monitoring-Policy` (metrics access only)
   - AWS Managed: `AmazonEC2ReadOnlyAccess`
   - AWS Managed: `CloudWatchReadOnlyAccess`


### Step 4: Create Zero Trust Security Team Group

1. **Create Security Team Group**
   - **Group name**: `ZeroTrust-SecurityTeam`

2. **Attach Security Team Policies**
   - `ZeroTrust-Monitoring-Policy`
   - AWS Managed: `SecurityAudit`
   - AWS Managed: `GuardDutyReadOnlyAccess`
   - AWS Managed: `WAFReadOnlyAccess`

### Step 5: Verify Group Configuration

1. **Review All Groups**
   - `ZeroTrust-Administrators`: Full administrative access with MFA
   - `ZeroTrust-Developers`: Limited development access
   - `ZeroTrust-SecurityTeam`: Security monitoring and audit
   - `ZeroTrust-ReadOnly`: Read-only access for external auditors

### Summary

✅ **Completed Tasks:**
- Created 4 user groups with different access levels
- Implemented least privilege access for each role
- Configured MFA requirements for administrative access
- Set up role-based access control (RBAC)
- Created custom policies for specific team needs
- Documented access control matrix

**Group Security Features:**
- **Role-Based Access**: Different permissions for different job functions
- **Least Privilege**: Minimal access required for each role
- **MFA Enforcement**: Multi-factor authentication for sensitive operations
- **Resource Scoping**: Access limited to Zero Trust resources only
- **Regional Restrictions**: All access limited to Singapore region

**Zero Trust Implementation:**
- **Identity Verification**: Every user must be in appropriate group
- **Conditional Access**: MFA and regional restrictions
- **Continuous Monitoring**: All group activities logged and monitored
- **Principle of Least Privilege**: Minimal access granted to each group

**Next Step:** [Create Web ACL](../5.1-createwebacl/)