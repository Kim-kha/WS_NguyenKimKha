---
title : "Tạo Application Policy"
date :  "2025-08-02"
weight : 1
chapter : false
pre : " <b> 4.1 </b> "
---

## Tạo Zero Trust Application Policy

Trong bước này, chúng ta sẽ tạo IAM policy cho application services theo nguyên tắc Zero Trust với least privilege access và VPC-restricted permissions.

### Bước 1: Điều hướng đến IAM Console

1. **Truy cập IAM Service**
   - Trong thanh tìm kiếm AWS Console, gõ "IAM"
   - Click vào dịch vụ **IAM**
   - Đi đến **Policies** ở panel bên trái

![Điều hướng đến IAM Policies](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.1-createapppolicy/iam-001-navigate.png)

### Bước 2: Tạo Application Policy

1. **Bắt đầu tạo Policy**
   - Click **"Create policy"**
   - Chọn tab **JSON** để tạo policy nâng cao

![Tạo Policy](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.1-createapppolicy/iam-002-create-policy.png)

### Bước 3: Cấu hình Application Policy JSON

1. **Thêm Policy Content**
   - Thay thế JSON mặc định bằng Zero Trust application policy sau:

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


**Lưu ý:** Thay thế ZeroTrust-VPC ID thực tế của bạn

### Bước 4: Xem lại và Đặt tên Policy

1. **Xem lại Policy**
   - Click **"Next: "**
 

2. **Chi tiết Policy**
   - **Name**: `ZeroTrust-Application-Policy`
   - **Description**: `Zero Trust policy cho application tier`

![Policy Review](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.1-createapppolicy/iam-004-policy-review.png)

### Bước 5: Tạo và Xác minh Policy

1. **Tạo Policy**
   - Click **"Create policy"**
   - Xác minh policy xuất hiện trong danh sách policies

![Policy Created](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.1-createapppolicy/iam-005-policy-created.png)

2. **Xem lại Policy Permissions**
   - Click vào policy đã tạo
   - Xem tab **Permissions**
   - Kiểm tra **Policy usage** (ban đầu sẽ là 0)



### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo Zero Trust Application Policy với least privilege
- Triển khai VPC-based conditional access
- Hạn chế resource access với ZeroTrust-prefixed resources
- Áp dụng granular permissions cho mỗi AWS service
- Kích hoạt secure logging và monitoring access

**Tính năng Bảo mật:**
- **VPC Restriction**: Truy cập chỉ từ ZeroTrust-VPC
- **Resource Scoping**: Giới hạn với specific resource patterns
- **Action Limitation**: Chỉ required actions được phép
- **Conditional Access**: Context-aware permissions

**Triển khai Zero Trust:**
- Không có implicit trust - explicit VPC validation bắt buộc
- Least privilege - minimal permissions được cấp
- Resource isolation - scoped chỉ với ZeroTrust resources

**Bước tiếp theo:** [Tạo Database Policy](../4.2-createdbpolicy/)