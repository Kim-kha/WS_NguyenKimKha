---
title : "Create Network ACLs"
date :  "2025-08-02"
weight : 4
chapter : false
pre : " <b> 3.4 </b> "
---

## Create Network ACLs for Additional Security Layer

In this step, we will create Network ACLs to provide subnet-level filtering as an additional security layer in our Zero Trust architecture.

### Step 1: Navigate to Network ACLs

1. **Access Network ACLs**
   - In VPC Console, click **"Network ACLs"** in the left panel
   - You'll see the Network ACLs for ZeroTrust-VPC

![Navigate to Network ACLs](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.4-createnetworkacls/nacl-001-navigate.png)

### Step 2: Create Private Subnet Network ACL

1. **Create New Network ACL**
   - Click **"Create network ACL"**
   - Configure as follows:

**Basic Settings:**
- **Name tag**: `ZeroTrust-Private-NACL`
- **VPC**: `ZeroTrust-VPC`

![Create Private Network ACL](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.4-createnetworkacls/nacl-002-create.png)

### Step 3: Configure Inbound Rules for Private NACL

1. **Add Inbound Rules**

| Rule # | Type | Protocol | Port Range | Source | Allow/Deny |
|--------|------|----------|------------|--------|------------|
| 100 | HTTP | TCP | 80 | 10.0.0.0/24 | ALLOW |
| 110 | HTTPS | TCP | 443 | 10.0.0.0/24 | ALLOW |
| 120 | Custom TCP | TCP | 8080 | 10.0.0.0/16 | ALLOW |
| 130 | SSH | TCP | 22 | 10.0.1.0/24 | ALLOW |
| 140 | SSH | TCP | 22 | 10.0.2.0/24 | ALLOW |

![Private NACL Inbound Rules](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.4-createnetworkacls/nacl-003-inbound-rules.png)

### Step 4: Configure Outbound Rules for Private NACL

1. **Add Outbound Rules**

| Rule # | Type | Protocol | Port Range | Destination | Allow/Deny |
|--------|------|----------|------------|-------------|------------|
| 100 | HTTP | TCP | 80 | 0.0.0.0/0 | ALLOW |
| 110 | HTTPS | TCP | 443 | 0.0.0.0/0 | ALLOW |
| 120 | Custom TCP | TCP | 1024-65535 | 10.0.0.0/16 | ALLOW |


![Private NACL Outbound Rules](../..https://kim-kha.github.io/nguyenkimkha.io/images/3-vpc-network/3.4-createnetworkacls/nacl-004-outbound-rules.png)


### Summary

✅ **Completed Tasks:**
- Created custom Network ACLs for private and database tiers
- Configured restrictive inbound and outbound rules


**Security Benefits:**
- Subnet-level network filtering (stateless)
- Additional layer beyond Security Groups


**Zero Trust Implementation:**
- No implicit trust between subnets
- Explicit allow rules for required traffic only


**Next Step:** [Create IAM Application Policy](../4.1-createapppolicy/)