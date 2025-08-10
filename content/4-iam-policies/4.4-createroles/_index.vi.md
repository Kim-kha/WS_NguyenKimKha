---
title : "Tạo Roles"
date :  "2025-08-02"
weight : 4
chapter : false
pre : " <b> 4.4 </b> "
---

## Tạo Zero Trust IAM Roles

Trong bước này, chúng ta sẽ tạo IAM roles kết hợp các policies của chúng ta cho secure service-to-service authentication và user access theo nguyên tắc Zero Trust.

### Bước 1: Điều hướng đến IAM Roles

1. **Truy cập IAM Roles**
   - Trong IAM Console, đi đến **Roles**
   - Click **"Create role"**

![Điều hướng đến Create Role](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.4-createroles/iam-001-navigate.png)

### Bước 2: Tạo Application Service Role

1. **Chọn Trusted Entity**
   - Chọn **AWS service** làm trusted entity type
   - Chọn **EC2** làm service sẽ assume role này
   - Click **"Next"**

![Chọn Trusted Entity](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.4-createroles/iam-002-trusted-entity.png)

1. **Gắn Policies**
   - Tìm và chọn: `ZeroTrust-Application-Policy`
   - Tìm và chọn: `ZeroTrust-Monitoring-Policy`
   - Click **"Next: Tags"**

2. **Xem lại và Tạo**
   - **Role name**: `ZeroTrust-ApplicationService-Role`
   - Click **"Create role"**

![Xem lại Application Role](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.4-createroles/iam-005-review-app-role.png)

### Bước 3: Tạo Database Service Role

1. **Tạo Database Role**
   - Click **"Create role"** lại
   - Chọn **AWS service** → **Lambda** 
   - Click **"Next"**

![Database Role Trusted Entity](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.4-createroles/iam-006-db-trusted-entity.png)

1. **Gắn Database Policies**
   - Tìm và chọn: `ZeroTrust-Database-Policy`
   - Tìm và chọn: `ZeroTrust-Monitoring-Policy`
   - Thêm AWS managed policy: `AWSLambdaVPCAccessExecutionRole`


2. **Cấu hình Database Role**
   - **Role name**: `ZeroTrust-DatabaseService-Role`
   - **Role description**: `Zero Trust role for database services with VPC access and monitoring`
   - Click **"Create role"**

![Database Role Review](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.4-createroles/iam-008-db-role-review.png)

### Bước 4: Cấu hình Role Trust Relationships

1. **Chỉnh sửa Application Role Trust Policy**
   - Chọn `ZeroTrust-ApplicationService-Role`
   - Đi đến tab **Trust relationships**
   - Click **"Edit trust relationship"**

**Trust Policy cho Application Role:**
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


### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo ZeroTrust-ApplicationService-Role cho EC2 instances
- Tạo ZeroTrust-DatabaseService-Role cho Lambda functions
- Cấu hình trust relationships với regional và IP restrictions
- Gắn appropriate policies cho mỗi role
- Thiết lập instance profiles cho EC2 deployment
- Thêm security conditions vào trust policies

**Tính năng Role Security:**
- **Regional Restriction**: Roles chỉ có thể được assumed trong ap-southeast-1
- **IP Address Filtering**: Trust policies hạn chế source IPs đến private subnets
- **Least Privilege**: Mỗi role có minimal required permissions
- **Policy Combination**: Multiple focused policies per role
- **Conditional Access**: Context-aware role assumption

**Bước tiếp theo:** [Tạo User Groups](../4.5-createusergroups/)