---
title : "Create Security Groups"
date :  "2025-08-02"
weight : 2
chapter : false
pre : " <b> 3.2 </b> "
---

## Create Security Groups for Zero Trust

In this step, we will implement micro-segmentation by creating Security Groups following Zero Trust principles with least privilege access.

### Step 1: Navigate to Security Groups

1. **Access Security Groups**
   - In VPC Console, click **"Security Groups"** in the left panel
   - You'll see the default security group for ZeroTrust-VPC

![Navigate to Security Groups](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-001-navigate.png)

### Step 2: Create Web Tier Security Group

1. **Create New Security Group**
   - Click **"Create security group"**
   - Configure as follows:

**Basic Settings:**
- **Security group name**: `ZeroTrust-Web-SG`
- **Description**: `Security group for web tier - only HTTP/HTTPS`
- **VPC**: `ZeroTrust-VPC`

![Create Web Security Group](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-002-create-web-sg.png)

2. **Configure Inbound Rules**

| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| HTTP | TCP | 80 | 0.0.0.0/0 | Allow HTTP from internet |
| HTTPS | TCP | 443 | 0.0.0.0/0 | Allow HTTPS from internet |


![Web Security Group Inbound Rules](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-003-web-inbound.png)

3. **Configure Outbound Rules**

- Keep default All traffic

### Step 3: Create Application Tier Security Group

1. **Create App Security Group**
   - **Security group name**: `ZeroTrust-App-SG`
   - **Description**: `Security group for application tier - restricted access`
   - **VPC**: `ZeroTrust-VPC`

![Create App Security Group](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-005-create-app-sg.png)

2. **Configure Inbound Rules**

| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| Custom TCP | TCP | 8080 | ZeroTrust-Web-SG | Allow app traffic from web tier |
| Custom TCP | TCP | 3000 | ZeroTrust-Web-SG | Allow Node.js traffic from web tier |


### Step 4: Create Database Tier Security Group

1. **Create Database Security Group**
   - **Security group name**: `ZeroTrust-DB-SG`
   - **Description**: `Zero Trust Database Tier `
   - **VPC**: `ZeroTrust-VPC`

2. **Configure Inbound Rules**

| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| MySQL/Aurora | TCP | 3306 | ZeroTrust-App-SG | MySQL database access |
| PostgreSQL | TCP | 5432 | ZeroTrust-App-SG | PostgreSQL access |

![Database Security Group](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-007-db-sg.png)

### Step 5: Create Bastion Security Group

1. **Create Bastion Security Group**
   - **Security group name**: `ZeroTrust-Bastion-SG`
   - **Description**: `Zero Trust Bastion Host - Secure admin access`
   - **VPC**: `ZeroTrust-VPC`

2. **Configure Inbound Rules**

| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| SSH | TCP | 22 | My IP | SSH access  |

![Bastion Security Group](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-008-bastion-sg.png)

### Step 6: Verify Security Groups

1. **Check All Groups Created**
   - ZT-Web-SG: Public web access
   - ZT-App-SG: Private app tier
   - ZT-DB-SG: Database isolation
   - ZT-Bastion-SG: Admin access

![Security Groups Overview](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.2-createsecuritygroups/sg-009-overview.png)

### Summary

✅ **Completed Tasks:**
- Created 4 Security Groups with least privilege rules
- Implemented micro-segmentation for each tier
- Configured cross-references between security groups
- Applied Zero Trust network access principles

**Next Step:** [Create VPC Endpoints](../3.3-createvpcendpoints/)