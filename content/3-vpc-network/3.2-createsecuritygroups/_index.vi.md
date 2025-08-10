---
title : "Tạo Security Groups"
date :  "2025-08-02"
weight : 2
chapter : false
pre : " <b> 3.2 </b> "
---

## Tạo Security Groups cho Zero Trust

Trong bước này, chúng ta sẽ triển khai micro-segmentation bằng cách tạo Security Groups theo nguyên tắc Zero Trust với quyền truy cập tối thiểu.

### Bước 1: Điều hướng đến Security Groups

1. **Truy cập Security Groups**
   - Trong VPC Console, click **"Security Groups"** ở panel bên trái
   - Bạn sẽ thấy default security group cho ZeroTrust-VPC

![Điều hướng đến Security Groups](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-001-navigate.png)

### Bước 2: Tạo Web Tier Security Group

1. **Tạo Security Group mới**
   - Click **"Create security group"**
   - Cấu hình như sau:

**Cài đặt Cơ bản:**
- **Security group name**: `ZeroTrust-Web-SG`
- **Description**: `Security group for web tier - only HTTP/HTTPS`
- **VPC**: `ZeroTrust-VPC`

![Tạo Web Security Group](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-002-create-web-sg.png)

2. **Cấu hình Inbound Rules**

| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| HTTP | TCP | 80 | 0.0.0.0/0 | Allow HTTP from internet |
| HTTPS | TCP | 443 | 0.0.0.0/0 | Allow HTTPS from internet |


![Web Security Group Inbound Rules](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-003-web-inbound.png)

3. **Cấu hình Outbound Rules**

- Giữ default All traffic


### Bước 3: Tạo Application Tier Security Group

1. **Tạo App Security Group**
   - **Security group name**: `ZeroTrust-App-SG`
   - **Description**: `Security group for application tier - restricted access`
   - **VPC**: `ZeroTrust-VPC`

![Tạo App Security Group](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-005-create-app-sg.png)

2. **Cấu hình Inbound Rules**

| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| Custom TCP | TCP | 8080 | ZeroTrust-Web-SG | Allow app traffic from web tier |
| Custom TCP | TCP | 3000 | ZeroTrust-Web-SG | Allow Node.js traffic from web tier |


### Bước 4: Tạo Database Tier Security Group

1. **Tạo Database Security Group**
   - **Security group name**: `ZeroTrust-DB-SG`
   - **Description**: `Zero Trust Database Tier `
   - **VPC**: `ZeroTrust-VPC`

2. **Cấu hình Inbound Rules**

| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| MySQL/Aurora | TCP | 3306 | ZeroTrust-App-SG | MySQL database access |
| PostgreSQL | TCP | 5432 | ZeroTrust-App-SG | PostgreSQL access |

![Database Security Group](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-007-db-sg.png)

### Bước 5: Tạo Bastion Security Group

1. **Tạo Bastion Security Group**
   - **Security group name**: `ZT-Bastion-SG`
   - **Description**: `Zero Trust Bastion Host - Secure admin access`
   - **VPC**: `ZeroTrust-VPC`

2. **Cấu hình Inbound Rules**

| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| SSH | TCP | 22 | My IP | SSH access  |

![Bastion Security Group](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-008-bastion-sg.png)

### Bước 6: Xác minh Security Groups

1. **Kiểm tra Tất cả Groups đã tạo**
   - ZT-Web-SG: Public web access
   - ZT-App-SG: Private app tier
   - ZT-DB-SG: Database isolation
   - ZT-Bastion-SG: Admin access

![Tổng quan Security Groups](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-009-overview.png)

### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo 4 Security Groups với quy tắc least privilege
- Triển khai micro-segmentation cho từng tier
- Cấu hình cross-references giữa các security groups
- Áp dụng nguyên tắc Zero Trust network access

**Bước tiếp theo:** [Tạo VPC Endpoints](../3.3-createvpcendpoints/)