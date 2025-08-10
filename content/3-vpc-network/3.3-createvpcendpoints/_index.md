---
title : "Create VPC Endpoints"
date :  "2025-08-02"
weight : 3
chapter : false
pre : " <b> 3.3 </b> "
---

## Create VPC Endpoints for Private AWS Service Access

In this step, we will create VPC Endpoints to enable private connectivity to AWS services without internet access, following Zero Trust principles.

### Step 1: Navigate to VPC Endpoints

1. **Access VPC Endpoints**
   - In VPC Console, click **"Endpoints"** in the left panel
   - You'll see the VPC Endpoints dashboard

### Step 2: Create S3 Gateway Endpoint

1. **Create S3 Gateway Endpoint**
   - Click **"Create endpoint"**
   - Configure as follows:

**Basic Configuration:**
- **Name tag**: `ZeroTrust-Lambda-VPC-Endpoint`
- **Service category**: AWS services
- **Service name**: `com.amazonaws.ap-southeast-1.lambda`
- **Type**: Gateway

![Tạo Lambda Gateway Endpoint](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.3-createvpcendpoints/endpoint-002-lambda-gateway.png)

2. **Configure VPC and Route Tables**
   - **VPC**: `ZeroTrust-VPC`
   - **Route tables**: Select private subnet route tables
   - **Policy**: Full access 

![S3 Endpoint Configuration](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.3-createvpcendpoints/endpoint-003-lambda-config.png)

### Step 3: Create DynamoDB Gateway Endpoint

1. **Create DynamoDB Gateway Endpoint**
   - Click **"Create endpoint"**
   - Configure as follows:

**Basic Configuration:**
- **Name tag**: `ZeroTrust-DynamoDB-Gateway-Endpoint`
- **Service category**: AWS services
- **Service name**: `com.amazonaws.ap-southeast-1.dynamodb`
- **Type**: Gateway

![Create DynamoDB Gateway Endpoint](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.3-createvpcendpoints/endpoint-004-dynamodb.png)

2. **Configure Route Tables**
   - **VPC**: `ZeroTrust-VPC`
   - **Route tables**: Select private subnet route tables
   - **Policy**: Full access

### Step 4: Create EC2 Endpoint

1. **Create EC2 Endpoint**
   - Click **"Create endpoint"**
   - Configure as follows:

**Basic Configuration:**
- **Name tag**: `ZeroTrust-EC2-VPC-Endpoint`
- **Service category**: AWS services
- **Service name**: `com.amazonaws.ap-southeast-1.ec2`, `ZeroTrust-VPCEndpoint-SG`
- **Type**: Interface


1. **Configure Subnets and Security Groups**
   - **VPC**: `ZeroTrust-VPC`
   - **Subnets**: Select private subnets 
   - **Security groups**: `ZeroTrust-App-SG`
   - **Private DNS names**: Enable
  
![EC2 Endpoint](https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.3-createvpcendpoints/endpoint-006-EC2.png)

### Step 5: Create SSM Interface Endpoint

1. **Create SSM Interface Endpoint**
   - **Name tag**: `ZeroTrust-SSM-Interface-Endpoint`
   - **Service name**: `com.amazonaws.ap-southeast-1.ssm`
   - **Type**: Interface
   - **Subnets**: Private subnets
   - **Security groups**: `ZeroTrust-VPCEndpoint-SG`

![CloudWatch Logs Endpoint](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.3-createvpcendpoints/endpoint-007-SSM.png)


### Summary

✅ **Completed Tasks:**
- Created DynamoDB Gateway Endpoint for NoSQL database access
- Created Lambda Interface Endpoint for serverless integration
- Configured security groups for endpoint access
- Verified private connectivity to AWS services

**Benefits Achieved:**
- Private connectivity to AWS services (no internet required)
- Reduced data transfer costs
- Enhanced security with no internet exposure
- Compliance with Zero Trust principles

**Next Step:** [Create Network ACLs](../3.4-createnetworkacls/)