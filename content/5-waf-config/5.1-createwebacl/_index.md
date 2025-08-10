---
title: "Create Web ACL"
date :  "2025-08-02"
weight: 1
chapter: false
pre: " <b> 5.1 </b> "
---

## Creating AWS WAF Web ACL

In this step, we will create a Web Access Control List (ACL) to protect web applications from common web exploits and implement application-layer security.

### Step 1: Navigate to AWS WAF Console

1. **Access AWS WAF**
   - In the AWS Console search bar, type "WAF"
   - Click on **AWS WAF & Shield** service
   - Ensure you are in the **Asia Pacific (Singapore)** region

### Step 2: Create Web ACL

1. **Start Creating Web ACL**
   - Click **"Create web ACL"**
   - Select **CloudFront distributions** as resource type

### Step 3: Configure Web ACL Details

1. **Basic Configuration**
   - **Name**: `ZeroTrust-WebACL`
   - **Description**: `Zero Trust Web ACL for application protection`
   - **CloudWatch metric name**: `ZeroTrustWebACL`
   - **Resource type**: CloudFront distributions

![Web ACL Details](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.1-createwebacl/waf-003-webacl-details.png)

### Step 5: Configure Default Action

1. **Thiết lập Default Action**
   - Click  **default**

![Default Action](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.1-createwebacl/waf-005-default-action.png)

### Step 6: Review and Create

1. **Review Configuration**
   - Verify Web ACL name and settings
   - Check associated resources
   - Confirm default action

2. **Create Web ACL**
   - Click **"Create web ACL"**
   - Wait for creation process to complete

![Web ACL Created](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.1-createwebacl/waf-007-created.png)

### Step 7: Verify Web ACL Creation

1. **Check Web ACL Status**
   - Verify Web ACL appears in the list

![Verify Web ACL](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.1-createwebacl/waf-008-verify.png)

### Summary

✅ **Completed Tasks:**
- Created ZeroTrust-WebACL for application protection
- Configured basic Web ACL settings
- Set default action to allow legitimate traffic
- Prepared foundation for adding security rules
- Enabled CloudWatch metrics collection

**Security Foundation:**
- **Application Layer Protection**: WAF positioned at application entry point
- **Metrics Collection**: Monitoring and visibility enabled
- **Scalable Architecture**: Ready for rule additions
- **CloudFront Integration**: Edge protection capabilities

**Next Steps:**
- Add managed rule groups for OWASP protection
- Configure rate limiting rules
- Set up geo-blocking if needed
- Enable detailed logging

**Next step:** [Add Managed Rules Groups](../5.2-addmanagedrulesgroups/)