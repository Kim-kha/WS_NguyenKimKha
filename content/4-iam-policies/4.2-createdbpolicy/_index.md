---
title : "Create Database Policy"
date :  "2025-08-02"
weight : 2
chapter : false
pre : " <b> 4.2 </b> "
---

## Create Zero Trust Database Policy

In this step, we will create a highly restrictive IAM policy for database access following Zero Trust principles with minimal permissions and strict access controls.

### Step 1: Navigate to IAM Policies

1. **Access IAM Policies**
   - In IAM Console, go to **Policies**
   - Click **"Create policy"**

![Navigate to Create Policy](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.2-createdbpolicy/iam-001-navigate.png)

### Step 2: Create Database Policy JSON

1. **Configure Database Policy**
   - Select **JSON** tab
   - Add the following Zero Trust database policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "RDSReadOnlyAccess",
            "Effect": "Allow",
            "Action": [
                "rds:DescribeDBInstances",
                "rds:DescribeDBClusters",
                "rds:DescribeDBSnapshots",
                "rds:ListTagsForResource"
            ],
            "Resource": "arn:aws:rds:ap-southeast-1:*:db:zerotrust-*"
        },
        {
            "Sid": "DynamoDBLimitedAccess",
            "Effect": "Allow",
            "Action": [
                "dynamodb:GetItem",
                "dynamodb:PutItem",
                "dynamodb:UpdateItem",
                "dynamodb:DeleteItem",
                "dynamodb:Query",
                "dynamodb:BatchGetItem",
                "dynamodb:BatchWriteItem"
            ],
            "Resource": [
                "arn:aws:dynamodb:ap-southeast-1:*:table/ZeroTrust-UserData",
                "arn:aws:dynamodb:ap-southeast-1:*:table/ZeroTrust-Sessions",
                "arn:aws:dynamodb:ap-southeast-1:*:table/ZeroTrust-AuditLog"
            ],
            "Condition": {
                "ForAllValues:StringEquals": {
                    "dynamodb:Attributes": [
                        "UserId",
                        "SessionId",
                        "Timestamp",
                        "Action",
                        "UserData"
                    ]
                }
            }
        },
        {
            "Sid": "SecretsManagerDBCredentials",
            "Effect": "Allow",
            "Action": [
                "secretsmanager:GetSecretValue",
                "secretsmanager:DescribeSecret"
            ],
            "Resource": "arn:aws:secretsmanager:ap-southeast-1:*:secret:zerotrust/database/*",
            "Condition": {
                "StringEquals": {
                    "aws:SourceVpc": "vpc-xxxxxxxxx"
                }
            }
        },
        {
            "Sid": "KMSDecryptionForDB",
            "Effect": "Allow",
            "Action": [
                "kms:Decrypt",
                "kms:DescribeKey",
                "kms:GenerateDataKey"
            ],
            "Resource": "arn:aws:kms:ap-southeast-1:*:key/*",
            "Condition": {
                "StringEquals": {
                    "kms:ViaService": [
                        "rds.ap-southeast-1.amazonaws.com",
                        "dynamodb.ap-southeast-1.amazonaws.com"
                    ]
                }
            }
        },
        {
            "Sid": "CloudWatchDBLogs",
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "logs:DescribeLogStreams"
            ],
            "Resource": "arn:aws:logs:ap-southeast-1:*:log-group:/aws/rds/zerotrust/*"
        }
    ]
}
```
**Note:** Replace with your actual ZeroTrust-VPC ID


### Step 3: Policy Details and Creation

1. **Policy Information**
   - **Name**: `ZeroTrust-Database-Policy`


2. **Create Policy**
   - Click **"Create policy"**
   - Verify creation success

![Policy Created](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.2-createdbpolicy/iam-004-policy-created.png)


### Summary

✅ **Completed Tasks:**
- Created restrictive database access policy
- Implemented encryption and secrets management
- Applied resource-specific permissions
- Configured VPC-based conditional access
- Enabled secure database logging

**Security Controls:**
- **Encryption**: KMS integration for data protection
- **Secrets Management**: Secure credential handling
- **Resource Restriction**: Specific databases and tables only
- **VPC Isolation**: Network-based access control

**Next Step:** [Create Monitoring Policy](../4.3-createmonitoringpolicy/)