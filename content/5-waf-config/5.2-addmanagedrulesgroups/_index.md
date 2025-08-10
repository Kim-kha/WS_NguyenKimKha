---
title : "Add Managed Rules Groups"
date :  "2025-08-02"
weight : 2
chapter : false
pre : " <b> 5.2 </b> "
---

## Add AWS Managed Rules Groups to Web ACL

In this step, we will add AWS managed rule groups to our Web ACL to protect against common web application vulnerabilities and attacks.

### Step 1: Access Web ACL Rules

1. **Navigate to Web ACL**
   - In AWS WAF console, select `ZeroTrust-WebACL`
   - Go to **Rules** tab
   - Click **"Add rules"** → **"Add managed rule groups"**

![Access Web ACL Rules](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-001-access-rules.png)

### Step 2: Add AWS Core Rule Set

1. **Add Core Rule Set**
   - In managed rule groups, find **AWS managed rule groups**
   - Select **Core rule set**
   - This protects against OWASP Top 10 vulnerabilities

![Add Core Rule Set](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-002-core-ruleset.png)

2. **Configure Core Rule Set**
   - **Version**: Keep default 
   - **Action**: Block

![Configure Core Rule Set](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-003-configure-core.png)

### Step 3: Add Known Bad Inputs Rule Set

1. **Add Known Bad Inputs**
   - Select **Known bad inputs**
   - This blocks requests with malicious payloads

![Add Known Bad Inputs](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-004-known-bad-inputs.png)

2. **Configure Known Bad Inputs**
   - **Action**: Block
   - **Version**: Default 

![Configure Known Bad Inputs](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-005-configure-known-bad.png)

### Step 4: Add SQL Injection Rule Set

1. **Add SQL Database Protection**
   - Select **SQL database**
   - Protects against SQL injection attacks

![Add SQL Protection](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-006-sql-protection.png)

2. **Configure SQL Protection**
   - **Action**: Block
   - **Version**: Default

![Configure SQL Protection](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-007-configure-sql.png)

### Step 5: Add Rate Limiting Rule

1. **Tạo Rate Limiting Rule**
   - Click **"Add rules"** → **"Add my own rules and rule groups"**
   -  **Rule builder**

2. **Configure Rate Limiting Rule**
   - **Name**: `ZeroTrust-RateLimit`
   - **Type**: Rate-based rule
   - **Rate limit**: 2000 requests per 5 minutes
   - **Action**: Block

![Cấu hình Rate Limiting](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-013-configure-rate-limit.png)

### Step 6: Review and Apply Rules

1. **Review All Rules**
   - Core rule set (Priority 100)
   - Known bad inputs (Priority 200)
   - SQL injection protection (Priority 300)
   - Rate limiting (Priority 600)

2. **Apply Rules to Web ACL**
   - Click **"Save"** to apply all rules
   - Verify rules are active and properly configured

![Apply Rules](../..https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-015-apply-rules.png)

### Summary

✅ **Completed Tasks:**
- Added AWS Core Rule Set for OWASP Top 10 protection
- Configured Known Bad Inputs rule set
- Implemented SQL injection protection
- Added Linux OS specific protection
- Configured IP reputation filtering
- Set up rate limiting to prevent DDoS attacks
- Created rule exceptions for legitimate traffic
- Tested and verified rule functionality

**Protection Layers Added:**
- **OWASP Top 10**: Core rule set covers most common vulnerabilities
- **SQL Injection**: Database attack prevention
- **Known Malicious Payloads**: Signature-based blocking
- **IP Reputation**: Known bad actor filtering
- **Rate Limiting**: DDoS and brute force protection
- **OS-Specific**: Linux-targeted attack prevention

**Security Benefits:**
- **Multi-layered Protection**: Defense in depth approach
- **Managed Updates**: AWS automatically updates rule signatures
- **Performance Optimized**: Rules optimized for minimal latency
- **Comprehensive Coverage**: Protection against most common attacks

**Monitoring Capabilities:**
- **CloudWatch Integration**: Detailed metrics for each rule group
- **Sampled Requests**: Visibility into blocked and allowed traffic
- **Real-time Monitoring**: Immediate visibility into attack patterns

**Next Step:** [Configure Priority Metrics](../5.3-configureprioritymetrics/)