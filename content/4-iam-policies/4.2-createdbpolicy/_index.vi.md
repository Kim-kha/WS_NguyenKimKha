---
title : "Tạo Database Policy"
date :  "2025-08-02"
weight : 2
chapter : false
pre : " <b> 4.2 </b> "
---

## Tạo Zero Trust Database Policy

Trong bước này, chúng ta sẽ tạo IAM policy rất hạn chế cho database access theo nguyên tắc Zero Trust với minimal permissions và strict access controls.

### Bước 1: Điều hướng đến IAM Policies

1. **Truy cập IAM Policies**
   - Trong IAM Console, đi đến **Policies**
   - Click **"Create policy"**

![Điều hướng đến Create Policy](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.2-createdbpolicy/iam-001-navigate.png)

### Bước 2: Tạo Database Policy JSON

1. **Cấu hình Database Policy**
   - Chọn tab **JSON**
   - Thêm Zero Trust database policy sau:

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
**Lưu ý:** Thay thế ZeroTrust-VPC ID thực tế của bạn


### Bước 3: Chi tiết Policy và Tạo

1. **Thông tin Policy**
   - **Name**: `ZeroTrust-Database-Policy`


2. **Tạo Policy**
   - Click **"Create policy"**
   - Xác minh tạo thành công

![Policy đã tạo](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.2-createdbpolicy/iam-004-policy-created.png)


### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo restrictive database access policy
- Triển khai encryption và secrets management
- Áp dụng resource-specific permissions
- Cấu hình VPC-based conditional access
- Kích hoạt secure database logging

**Kiểm soát Bảo mật:**
- **Encryption**: KMS integration cho data protection
- **Secrets Management**: Secure credential handling
- **Resource Restriction**: Chỉ specific databases và tables
- **VPC Isolation**: Network-based access control

**Bước tiếp theo:** [Tạo Monitoring Policy](../4.3-createmonitoringpolicy/)