---
title : "Create Application Policy"
date :  "2025-08-02"
weight : 1
chapter : false
pre : " <b> 4.1 </b> "
---

## Create Zero Trust Application Policy

In this step, we will create an IAM policy for application services following Zero Trust principles with least privilege access and VPC-restricted permissions.

### Step 1: Navigate to IAM Console

1. **Access IAM Service**
   - In AWS Console search bar, type "IAM"
   - Click on **IAM** service
   - Go to **Policies** in the left panel

![Navigate to IAM Policies](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.1-createapppolicy/iam-001-navigate.png)

### Step 2: Create Application Policy

1. **Start Policy Creation**
   - Click **"Create policy"**
   - Select **JSON** tab for advanced policy creation

![Create Policy](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.1-createapppolicy/iam-002-create-policy.png)

### Step 3: Configure Application Policy JSON

1. **Add Policy Content**
   - Replace the default JSON with the following Zero Trust application policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ZeroTrustS3Access",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::zero-trust-app-bucket/*",
      "Condition": {
        "StringEquals": {
          "aws:SourceVpc": "vpc-05f49474c4394d5bb"
        },
        "Bool": {
          "aws:SecureTransport": "true"
        },
        "DateGreaterThan": {
          "aws:CurrentTime": "2025-01-01T00:00:00Z"
        }
      }
    },
    {
      "Sid": "ZeroTrustDynamoDBAccess",
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query",
        "dynamodb:Scan"
      ],
      "Resource": [
        "arn:aws:dynamodb:ap-southeast-1:*:table/ZeroTrust*"
      ],
      "Condition": {
        "ForAllValues:StringEquals": {
          "dynamodb:Attributes": [
            "UserID",
            "Timestamp",
            "Data",
            "Status"
          ]
        },
        "StringEquals": {
          "aws:SourceVpc": "vpc-05f49474c4394d5bb"
        }
      }
    },
    {
      "Sid": "ZeroTrustCloudWatchLogs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:ap-southeast-1:*:log-group:/aws/zerotrust/*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "ap-southeast-1"
        }
      }
    },
    {
      "Sid": "ZeroTrustVPCEndpointAccess",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeVpcEndpoints",
        "ec2:DescribeRouteTables",
        "ec2:DescribeNetworkInterfaces"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "ap-southeast-1",
          "aws:SourceVpc": "vpc-05f49474c4394d5bb"
        }
      }
    }
  ]
}
```


**Note:** Replace with your actual ZeroTrust-VPC ID

### Step 4: Review and Name Policy

1. **Review Policy**
   - Click **"Next: Tags"** 


2. **Policy Details**
   - **Name**: `ZeroTrust-Application-Policy`
   - **Description**: `Zero Trust policy for application tier`

![Policy Review](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.1-createapppolicy/iam-004-policy-review.png)

### Step 5: Create and Verify Policy

1. **Create Policy**
   - Click **"Create policy"**
   - Verify policy appears in policies list

![Policy Created](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.1-createapppolicy/iam-005-policy-created.png)

2. **Review Policy Permissions**
   - Click on the created policy
   - Review **Permissions** tab
   - Check **Policy usage** (should be 0 initially)


### Summary

✅ **Completed Tasks:**
- Created Zero Trust Application Policy with least privilege
- Implemented VPC-based conditional access
- Restricted resource access to ZeroTrust-prefixed resources
- Applied granular permissions for each AWS service
- Enabled secure logging and monitoring access

**Security Features:**
- **VPC Restriction**: Access only from ZeroTrust-VPC
- **Resource Scoping**: Limited to specific resource patterns
- **Action Limitation**: Only required actions permitted
- **Conditional Access**: Context-aware permissions

**Zero Trust Implementation:**
- No implicit trust - explicit VPC validation required
- Least privilege - minimal permissions granted
- Resource isolation - scoped to ZeroTrust resources only

**Next Step:** [Create Database Policy](../4.2-createdbpolicy/)