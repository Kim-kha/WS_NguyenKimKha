---
title : "Tạo VPC Endpoints"
date :  "2025-08-02"
weight : 3
chapter : false
pre : " <b> 3.3 </b> "
---

## Tạo VPC Endpoints cho Truy cập Dịch vụ AWS Riêng tư

Trong bước này, chúng ta sẽ tạo VPC Endpoints để kích hoạt kết nối riêng tư đến các dịch vụ AWS mà không cần truy cập internet, tuân theo nguyên tắc Zero Trust.

### Bước 1: Điều hướng đến VPC Endpoints

1. **Truy cập VPC Endpoints**
   - Trong VPC Console, click **"Endpoints"** ở panel bên trái
   - Bạn sẽ thấy dashboard VPC Endpoints

### Bước 2: Tạo Lambda Endpoint

1. **Tạo Lambda Endpoint**
   - Click **"Create endpoint"**
   - Cấu hình như sau:

**Cấu hình Cơ bản:**
- **Name tag**: `ZeroTrust-Lambda-VPC-Endpoint`
- **Service category**: AWS services
- **Service name**: `com.amazonaws.ap-southeast-1.lambda`
- **Type**: Gateway

![Tạo Lambda Gateway Endpoint](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.3-createvpcendpoints/endpoint-002-lambda-gateway.png)

1. **Cấu hình VPC và Route Tables**
   - **VPC**: `ZeroTrust-VPC`
   - **Route tables**: Chọn private subnet route tables
   - **Policy**: Full access 

![Cấu hình lambda Endpoint](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.3-createvpcendpoints/endpoint-003-lambda-config.png)

### Bước 3: Tạo DynamoDB Gateway Endpoint

1. **Tạo DynamoDB Gateway Endpoint**
   - Click **"Create endpoint"**
   - Cấu hình như sau:

**Cấu hình Cơ bản:**
- **Name tag**: `ZeroTrust-DynamoDB-Gateway-Endpoint`
- **Service category**: AWS services
- **Service name**: `com.amazonaws.ap-southeast-1.dynamodb`
- **Type**: Gateway

![Tạo DynamoDB Gateway Endpoint](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.3-createvpcendpoints/endpoint-004-dynamodb.png)

2. **Cấu hình Route Tables**
   - **VPC**: `ZeroTrust-VPC`
   - **Route tables**: Chọn private subnet route tables
   - **Policy**: Full access

### Bước 4: Tạo EC2 Endpoint

1. **Tạo EC2 Endpoint**
   - Click **"Create endpoint"**
   - Cấu hình như sau:

**Basic Configuration:**
- **Name tag**: `ZeroTrust-EC2-VPC-Endpoint`
- **Service category**: AWS services
- **Service name**: `com.amazonaws.ap-southeast-1.ec2`, `ZeroTrust-VPCEndpoint-SG`
- **Type**: Interface

1. **Cấu hình Subnets và Security Groups**
   - **VPC**: `ZeroTrust-VPC`
   - **Subnets**: Chọn private subnets 
   - **Security groups**: `ZeroTrust-App-SG`
   - **Private DNS names**: Enable

![EC2 Endpoint](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.3-createvpcendpoints/endpoint-006-EC2.png)

### Bước 5: Tạo SSM Interface Endpoint

1. **Tạo SSM Interface Endpoint**
   - **Name tag**: `ZeroTrust-SSM-Interface-Endpoint`
   - **Service name**: `com.amazonaws.ap-southeast-1.ssm`
   - **Type**: Interface
   - **Subnets**: Private subnets
   - **Security groups**: `ZeroTrust-VPCEndpoint-SG`

![SSM Interface Endpoint](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.3-createvpcendpoints/endpoint-007-SSM.png)


### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo DynamoDB Gateway Endpoint cho NoSQL database access
- Tạo Lambda Interface Endpoint cho serverless integration
- Cấu hình security groups cho endpoint access
- Xác minh private connectivity đến AWS services

**Lợi ích Đạt được:**
- Kết nối riêng tư đến AWS services (không cần internet)
- Giảm chi phí data transfer
- Tăng cường bảo mật với không có internet exposure
- Tuân thủ nguyên tắc Zero Trust

**Bước tiếp theo:** [Tạo Network ACLs](../3.4-createnetworkacls/)