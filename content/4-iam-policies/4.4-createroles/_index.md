---
title : "Create Roles"
date :  "2025-08-02"
weight : 4
chapter : false
pre : " <b> 4.4 </b> "
---

## Create Zero Trust IAM Roles

In this step, we will create IAM roles that combine our policies for secure service-to-service authentication and user access following Zero Trust principles.

### Step 1: Navigate to IAM Roles

1. **Access IAM Roles**
   - In IAM Console, go to **Roles**
   - Click **"Create role"**

![Navigate to Create Role](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.4-createroles/iam-001-navigate.png)

### Step 2: Create Application Service Role

1. **Select Trusted Entity**
   - Choose **AWS service** as trusted entity type
   - Select **EC2** as the service that will assume this role
   - Click **"Next"**

![Select Trusted Entity](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.4-createroles/iam-002-trusted-entity.png)

1. **Attach Policies**
   - Search and select: `ZeroTrust-Application-Policy`
   - Search and select: `ZeroTrust-Monitoring-Policy`
   - Click **"Next: Tags"**

2. **Review and Create**
   - **Role name**: `ZeroTrust-ApplicationService-Role`
   - Click **"Create role"**

![Review Application Role](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.4-createroles/iam-005-review-app-role.png)

### Step 3: Create Database Service Role

1. **Create Database Role**
   - Click **"Create role"** again
   - Select **AWS service** → **Lambda** 
   - Click **"Next"**

![Database Role Trusted Entity](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.4-createroles/iam-006-db-trusted-entity.png)

1. **Attach Database Policies**
   - Search and select: `ZeroTrust-Database-Policy`
   - Search and select: `ZeroTrust-Monitoring-Policy`
   - Add AWS managed policy: `AWSLambdaVPCAccessExecutionRole`


2. **Configure Database Role**
   - **Role name**: `ZeroTrust-DatabaseService-Role`
   - **Role description**: `Zero Trust role for database services with VPC access and monitoring`
   - Click **"Create role"**

![Database Role Review](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.4-createroles/iam-008-db-role-review.png)


### Step 5: Configure Role Trust Relationships

1. **Edit Application Role Trust Policy**
   - Select `ZeroTrust-ApplicationService-Role`
   - Go to **Trust relationships** tab
   - Click **"Edit trust relationship"**

**Trust Policy for Application Role:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "ap-southeast-1"
        },
        "IpAddress": {
          "aws:SourceIp": [
            "10.0.3.0/24",
            "10.0.4.0/24"
          ]
        }
      }
    }
  ]
}
```


### Summary

✅ **Completed Tasks:**
- Created ZeroTrust-ApplicationService-Role for EC2 instances
- Created ZeroTrust-DatabaseService-Role for Lambda functions
- Configured trust relationships with regional and IP restrictions
- Attached appropriate policies to each role
- Set up instance profiles for EC2 deployment
- Added security conditions to trust policies

**Role Security Features:**
- **Regional Restriction**: Roles can only be assumed in ap-southeast-1
- **IP Address Filtering**: Trust policies restrict source IPs to private subnets
- **Least Privilege**: Each role has minimal required permissions
- **Policy Combination**: Multiple focused policies per role
- **Conditional Access**: Context-aware role assumption

**Zero Trust Implementation:**
- **Service-to-Service Authentication**: Secure role-based access
- **Network-Based Conditions**: IP and region restrictions
- **Minimal Permissions**: Least privilege principle applied
- **Audit Trail**: All role assumptions logged via CloudTrail

**Next Step:** [Create User Groups](../4.5-createusergroups/)