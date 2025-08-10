---
title : "Create VPC"
date :  "2025-08-02"
weight : 1
chapter : false
pre : " <b> 3.1 </b> "
---

## Create Zero Trust VPC

In this step, we will create the foundational VPC infrastructure for our Zero Trust architecture with proper network segmentation.

### Step 1: Navigate to VPC Console

1. **Login to AWS Management Console**
   - Ensure you are in **Asia Pacific (Singapore) - ap-southeast-1** region

2. **Open VPC Service**
   - In the AWS Console search bar, type "VPC"
   - Click on **VPC** service
   - You should see the VPC Dashboard

![VPC Console Navigation](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-001-console.png)

### Step 2: Create VPC

1. **Start VPC Creation**
   - Click **"Create VPC"** button
   - Select **"VPC and more"** option (this will create VPC with subnets, route tables, and gateways)

![Create VPC Option](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-002-create-vpc.png)

2. **Configure VPC Settings**
   - **Name tag**: `ZeroTrust-VPC`
   - **IPv4 CIDR block**: `10.0.0.0/16`
   - **IPv6 CIDR block**: No IPv6 CIDR block
   - **Tenancy**: Default

![VPC Configuration](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-003-configuration.png)

### Step 3: Configure Subnets

**Subnet Configuration:**
- **Number of Availability Zones**: 2
- **Number of public subnets**: 2  
- **Number of private subnets**: 2
- **NAT gateways**: 1 per AZ
- **VPC endpoints**: None (we'll create manually later)

**Subnet Details:**
- Public Subnet 1: `10.0.1.0/24` (ap-southeast-1a)
- Public Subnet 2: `10.0.2.0/24` (ap-southeast-1b)  
- Private Subnet 1: `10.0.101.0/24` (ap-southeast-1a)
- Private Subnet 2: `10.0.102.0/24` (ap-southeast-1b)
- NAT gateways: 1 per AZ
- VPC endpoints: S3 Gateway

![Subnet Configuration](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-004-subnets.png)

### Step 4: Configure DNS Settings

- **Enable DNS hostnames**: ✅ Yes
- **Enable DNS resolution**: ✅ Yes

![DNS Settings](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-005-dns-settings.png)

### Step 5: Review and Create

1. **Review Configuration**
   - Verify all subnet CIDRs are correct
   - Check DNS settings are enabled
   - Confirm NAT Gateway placement

2. **Create VPC**
   - Click **"Create VPC"**
   - Wait for creation process (approximately 3-5 minutes)

![VPC Creation Success](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.1-createvpc/vpc-006-success.png)


### Summary

✅ **Completed Tasks:**
- Created ZeroTrust-VPC (10.0.0.0/16)
- Set up 4 subnets across 2 availability zones
- Configured Internet Gateway for public access
- Deployed NAT Gateways for private subnet outbound access
- Enabled DNS hostnames and resolution

**Next Step:** [Create Security Groups](../3.2-createsecuritygroups/)