---
title : "Tạo VPC"
date :  "2025-08-02"
weight : 1
chapter : false
pre : " <b> 3.1 </b> "
---

## Tạo Zero Trust VPC

Trong bước này, chúng ta sẽ tạo hạ tầng VPC nền tảng cho kiến trúc Zero Trust với phân đoạn mạng phù hợp.

### Bước 1: Điều hướng đến VPC Console

1. **Đăng nhập AWS Management Console**
   - Đảm bảo bạn đang ở region **Asia Pacific (Singapore) - ap-southeast-1**

2. **Mở dịch vụ VPC**
   - Trong thanh tìm kiếm AWS Console, gõ "VPC"
   - Click vào dịch vụ **VPC**
   - Bạn sẽ thấy VPC Dashboard

![Điều hướng VPC Console](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-001-console.png)

### Bước 2: Tạo VPC

1. **Bắt đầu tạo VPC**
   - Click nút **"Create VPC"**
   - Chọn tùy chọn **"VPC and more"** (sẽ tạo VPC cùng với subnets, route tables, và gateways)

![Tùy chọn Tạo VPC](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-002-create-vpc.png)

2. **Cấu hình VPC Settings**
   - **Name tag**: `ZeroTrust-VPC`
   - **IPv4 CIDR block**: `10.0.0.0/16`
   - **IPv6 CIDR block**: No IPv6 CIDR block
   - **Tenancy**: Default

![Cấu hình VPC](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-003-configuration.png)

### Bước 3: Cấu hình Subnets

**Cấu hình Subnet:**
- **Number of Availability Zones**: 2
- **Number of public subnets**: 2  
- **Number of private subnets**: 2
- **NAT gateways**: 1 per AZ
- **VPC endpoints**: None (sẽ tạo thủ công sau)

**Chi tiết Subnet:**
- Public Subnet 1: `10.0.1.0/24` (ap-southeast-1a)
- Public Subnet 2: `10.0.2.0/24` (ap-southeast-1b)  
- Private Subnet 1: `10.0.101.0/24` (ap-southeast-1a)
- Private Subnet 2: `10.0.102.0/24` (ap-southeast-1b)
- NAT gateways: 1 per AZ
- VPC endpoints: S3 Gateway

![Cấu hình Subnet](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-004-subnets.png)

### Bước 4: Cấu hình DNS Settings

- **Enable DNS hostnames**: ✅ Yes
- **Enable DNS resolution**: ✅ Yes

![Cài đặt DNS](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-005-dns-settings.png)

### Bước 5: Xem lại và Tạo

1. **Xem lại Cấu hình**
   - Xác minh tất cả subnet CIDRs đã đúng
   - Kiểm tra DNS settings đã được bật
   - Xác nhận vị trí NAT Gateway

2. **Tạo VPC**
   - Click **"Create VPC"**
   - Chờ quá trình tạo (khoảng 3-5 phút)

![Tạo VPC Thành công](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-006-success.png)


### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Đã tạo ZeroTrust-VPC (10.0.0.0/16)
- Thiết lập 4 subnets trên 2 availability zones
- Cấu hình Internet Gateway cho truy cập public
- Triển khai NAT Gateways cho outbound access của private subnet
- Bật DNS hostnames và resolution

**Bước tiếp theo:** [Tạo Security Groups](../3.2-createsecuritygroups/)