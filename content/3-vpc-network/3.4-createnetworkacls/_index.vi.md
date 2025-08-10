---
title : "Tạo Network ACLs"
date :  "2025-08-02"
weight : 4
chapter : false
pre : " <b> 3.4 </b> "
---

## Tạo Network ACLs cho Lớp Bảo mật Bổ sung

Trong bước này, chúng ta sẽ tạo Network ACLs để cung cấp lọc cấp subnet như một lớp bảo mật bổ sung trong kiến trúc Zero Trust.

### Bước 1: Điều hướng đến Network ACLs

1. **Truy cập Network ACLs**
   - Trong VPC Console, click **"Network ACLs"** ở panel bên trái
   - Bạn sẽ thấy Network ACLs cho ZeroTrust-VPC

![Điều hướng đến Network ACLs](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.4-createnetworkacls/nacl-001-navigate.png)

### Bước 2: Tạo Private Subnet Network ACL

1. **Tạo Network ACL mới**
   - Click **"Create network ACL"**
   - Cấu hình như sau:

**Cài đặt Cơ bản:**
- **Name tag**: `ZeroTrust-Private-NACL`
- **VPC**: `ZeroTrust-VPC`

![Tạo Private Network ACL](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.4-createnetworkacls/nacl-002-create.png)

### Bước 3: Cấu hình Inbound Rules cho Private NACL

1. **Thêm Inbound Rules**

| Rule # | Type | Protocol | Port Range | Source | Allow/Deny |
|--------|------|----------|------------|--------|------------|
| 100 | HTTP | TCP | 80 | 10.0.0.0/24 | ALLOW |
| 110 | HTTPS | TCP | 443 | 10.0.0.0/24 | ALLOW |
| 120 | Custom TCP | TCP | 8080 | 10.0.0.0/16 | ALLOW |
| 130 | SSH | TCP | 22 | 10.0.1.0/24 | ALLOW |
| 140 | SSH | TCP | 22 | 10.0.2.0/24 | ALLOW |


![Private NACL Inbound Rules](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.4-createnetworkacls/nacl-003-inbound-rules.png)

### Bước 4: Cấu hình Outbound Rules cho Private NACL

1. **Thêm Outbound Rules**

| Rule # | Type | Protocol | Port Range | Destination | Allow/Deny |
|--------|------|----------|------------|-------------|------------|
| 100 | HTTP | TCP | 80 | 0.0.0.0/0 | ALLOW |
| 110 | HTTPS | TCP | 443 | 0.0.0.0/0 | ALLOW |
| 120 | Custom TCP | TCP | 1024-65535 | 10.0.0.0/16 | ALLOW |


![Private NACL Outbound Rules](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.4-createnetworkacls/nacl-004-outbound-rules.png)


### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo custom Network ACLs cho private và database tiers
- Cấu hình restrictive inbound và outbound rules


**Lợi ích Bảo mật:**
- Subnet-level network filtering (stateless)
- Lớp bổ sung beyond Security Groups


**Triển khai Zero Trust:**
- Không có implicit trust giữa subnets
- Explicit allow rules chỉ cho required traffic


**Bước tiếp theo:** [Tạo IAM Application Policy](../4.1-createapppolicy/)