---
title : "Thêm Managed Rules Groups"
date :  "2025-08-02"
weight : 2
chapter : false
pre : " <b> 5.2 </b> "
---

## Thêm AWS Managed Rules Groups vào Web ACL

Trong bước này, chúng ta sẽ thêm AWS managed rule groups vào Web ACL để bảo vệ chống lại common web application vulnerabilities và attacks.

### Bước 1: Truy cập Web ACL Rules

1. **Điều hướng đến Web ACL**
   - Trong AWS WAF console, chọn `ZeroTrust-WebACL`
   - Đi đến tab **Rules**
   - Click **"Add rules"** → **"Add managed rule groups"**

![Truy cập Web ACL Rules](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-001-access-rules.png)

### Bước 2: Thêm AWS Core Rule Set

1. **Thêm Core Rule Set**
   - Trong managed rule groups, tìm **AWS managed rule groups**
   - Chọn **Core rule set**
   - Điều này bảo vệ chống lại OWASP Top 10 vulnerabilities

![Thêm Core Rule Set](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-002-core-ruleset.png)

2. **Cấu hình Core Rule Set**
   - **Version**: Giữ mặc định 
   - **Action**: Block

![Cấu hình Core Rule Set](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-003-configure-core.png)

### Bước 3: Thêm Known Bad Inputs Rule Set

1. **Thêm Known Bad Inputs**
   - Chọn **Known bad inputs**
   - Điều này block requests với malicious payloads

![Thêm Known Bad Inputs](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-004-known-bad-inputs.png)

2. **Cấu hình Known Bad Inputs**
   - **Action**: Block
   - **Version**: Giữ mặc định 

![Cấu hình Known Bad Inputs](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-005-configure-known-bad.png)

### Bước 4: Thêm SQL Injection Rule Set

1. **Thêm SQL Database Protection**
   - Chọn **SQL database**
   - Bảo vệ chống lại SQL injection attacks

![Thêm SQL Protection](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-006-sql-protection.png)

2. **Cấu hình SQL Protection**
   - **Action**: Block
   - **Version**: Default

![Cấu hình SQL Protection](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-007-configure-sql.png)

### Bước 5: Thêm Rate Limiting Rule

1. **Tạo Rate Limiting Rule**
   - Click **"Add rules"** → **"Add my own rules and rule groups"**
   - Chọn **Rule builder**

2. **Cấu hình Rate Limiting Rule**
   - **Name**: `ZeroTrust-RateLimit`
   - **Type**: Rate-based rule
   - **Rate limit**: 2000 requests per 5 minutes
   - **Action**: Block

![Cấu hình Rate Limiting](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-013-configure-rate-limit.png)

### Bước 6: Xem lại và Apply Rules

1. **Xem lại Tất cả Rules**
   - Core rule set (Priority 100)
   - Known bad inputs (Priority 200)
   - SQL injection protection (Priority 300)
   - Rate limiting (Priority 600)

2. **Apply Rules đến Web ACL**
   - Click **"Save"** để apply tất cả rules
   - Xác minh rules active và properly configured

![Apply Rules](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.2-addmanagedrulesgroups/waf-015-apply-rules.png)

### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Thêm AWS Core Rule Set cho OWASP Top 10 protection
- Cấu hình Known Bad Inputs rule set
- Triển khai SQL injection protection
- Cấu hình IP reputation filtering
- Thiết lập rate limiting để prevent DDoS attacks
- Tạo rule exceptions cho legitimate traffic
- Test và verify rule functionality

**Protection Layers đã thêm:**
- **OWASP Top 10**: Core rule set covers common vulnerabilities
- **SQL Injection**: Database attack prevention
- **Known Malicious Payloads**: Signature-based blocking
- **Rate Limiting**: DDoS và brute force protection

**Lợi ích Bảo mật:**
- **Multi-layered Protection**: Defense in depth approach
- **Managed Updates**: AWS tự động updates rule signatures
- **Performance Optimized**: Rules optimized cho minimal latency
- **Comprehensive Coverage**: Protection chống lại most common attacks

**Bước tiếp theo:** [Cấu hình Priority Metrics](../5.3-configureprioritymetrics/)