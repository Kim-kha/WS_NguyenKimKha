---
title : "Tạo Web ACL"
date :  "2025-08-02"
weight : 1
chapter : false
pre : " <b> 5.1 </b> "
---

## Tạo AWS WAF Web ACL

Trong bước này, chúng ta sẽ tạo Web Access Control List (ACL) để bảo vệ web applications khỏi common web exploits và implement application-layer security.

### Bước 1: Điều hướng đến AWS WAF Console

1. **Truy cập AWS WAF**
   - Trong thanh tìm kiếm AWS Console, gõ "WAF"
   - Click vào dịch vụ **AWS WAF & Shield**
   - Đảm bảo bạn đang trong region **Asia Pacific (Singapore)**

### Bước 2: Tạo Web ACL

1. **Bắt đầu tạo Web ACL**
   - Click **"Create web ACL"**
   - Chọn **CloudFront distributions** làm resource type

### Bước 3: Cấu hình Web ACL Details

1. **Cấu hình Cơ bản**
   - **Name**: `ZeroTrust-WebACL`
   - **Description**: `Zero Trust Web ACL cho application protection`
   - **CloudWatch metric name**: `ZeroTrustWebACL`
   - **Resource type**: CloudFront distributions

![Web ACL Details](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.1-createwebacl/waf-003-webacl-details.png)

### Bước 5: Cấu hình Default Action

1. **Thiết lập Default Action**
   - Chọn  **default**


![Default Action](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.1-createwebacl/waf-005-default-action.png)

### Bước 6: Xem lại và Tạo

1. **Xem lại Configuration**
   - Xác minh Web ACL name và settings
   - Kiểm tra associated resources
   - Xác nhận default action

2. **Tạo Web ACL**
   - Click **"Create web ACL"**
   - Chờ quá trình tạo hoàn thành

![Web ACL đã tạo](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.1-createwebacl/waf-007-created.png)

### Bước 7: Xác minh Web ACL Creation

1. **Kiểm tra Web ACL Status**
   - Xác minh Web ACL xuất hiện trong danh sách

![Xác minh Web ACL](https://kim-kha.github.io/nguyenkimkha.io/images/5-waf-config/5.1-createwebacl/waf-008-verify.png)


### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo ZeroTrust-WebACL cho application protection
- Cấu hình basic Web ACL settings
- Thiết lập default action để allow legitimate traffic
- Chuẩn bị foundation cho adding security rules
- Kích hoạt CloudWatch metrics collection

**Security Foundation:**
- **Application Layer Protection**: WAF positioned tại application entry point
- **Metrics Collection**: Monitoring và visibility enabled
- **Scalable Architecture**: Ready cho rule additions
- **CloudFront Integration**: Edge protection capabilities

**Các Bước Tiếp theo:**
- Thêm managed rule groups cho OWASP protection
- Cấu hình rate limiting rules
- Thiết lập geo-blocking nếu cần
- Kích hoạt detailed logging

**Bước tiếp theo:** [Thêm Managed Rules Groups](../5.2-addmanagedrulesgroups/)