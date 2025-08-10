---
title : "Tạo Dashboard"
date :  "2025-08-02"
weight : 1
chapter : false
pre : " <b> 7.1 </b> "
---

## Tạo Zero Trust Security Dashboard

Trong bước này, chúng ta sẽ tạo comprehensive CloudWatch dashboard để monitor tất cả aspects của Zero Trust architecture với real-time visibility.

### Bước 1: Điều hướng đến CloudWatch Console

1. **Truy cập CloudWatch Service**
   - Trong thanh tìm kiếm AWS Console, gõ "CloudWatch"
   - Click vào dịch vụ **CloudWatch**
   - Đi đến **Dashboards** ở panel bên trái

![Điều hướng đến CloudWatch](https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.1-createdashboard/cw-001-navigate.png)

### Bước 2: Tạo Dashboard mới

1. **Bắt đầu tạo Dashboard**
   - Click **"Create dashboard"**
   - Nhập dashboard name: `ZeroTrust-Security-Dashboard`
   - Chọn dashboard type: **Line** (chúng ta sẽ thêm various widget types)

![Tạo Dashboard](https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.1-createdashboard/cw-002-create-dashboard.png)

### Bước 3: Thêm EC2 Logs Widget

1. **Thêm Line Widget cho Network Traffic**
   - Click **"Add widget"** → **Line**
   - Cấu hình data source: **Metrics**
   - Metric namespace: **AWS/EC2**

**Metrics cần thêm:**
- **NetworkIn**
- **NetworkOut**
- **NetworkPacketsIn**
- **NetworkPacketsOut**

![VPC Flow Logs Widget](https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.1-createdashboard/cw-003-vpc-widget.png)

## 🔐 Security Layers Active
- ✅ WAF Protection: Enabled
- ✅ GuardDuty Monitoring: Active  
- ✅ VPC Flow Logs: Collecting
- ✅ IAM Policies: Enforced

## 📊 Current Status
- Network Segmentation: **SECURE**
- Identity Verification: **ACTIVE**
- Threat Detection: **MONITORING**
- Compliance: **COMPLIANT**

### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo comprehensive Zero Trust security dashboard
- Thêm VPC network traffic monitoring
- Cấu hình WAF protection metrics
- Tích hợp GuardDuty security findings
- Thiết lập application performance metrics
- Tạo security status summary
- Optimize dashboard layout và permissions

**Dashboard Components:**
- **Network Security**: VPC Flow Logs analysis
- **Application Protection**: WAF metrics và ALB performance
- **Threat Detection**: GuardDuty findings và alerts
- **Overall Status**: Security posture summary

**Monitoring Capabilities:**
- **Real-time Visibility**: Live security và performance metrics
- **Historical Analysis**: Trend analysis và pattern detection
- **Alert Integration**: Visual indicators của security events
- **Performance Correlation**: Link security events đến performance impact

**Bước tiếp theo:** [Tạo Alarms](../7.2-createalarms/)