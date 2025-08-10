---
title : "Kích hoạt GuardDuty"
date :  "2025-08-02"
weight : 1
chapter : false
pre : " <b> 6.1 </b> "
---

## Kích hoạt Amazon GuardDuty cho Threat Detection

Trong bước này, chúng ta sẽ kích hoạt Amazon GuardDuty để cung cấp intelligent threat detection và continuous security monitoring cho Zero Trust architecture.

### Bước 1: Điều hướng đến GuardDuty Console

1. **Truy cập GuardDuty Service**
   - Trong thanh tìm kiếm AWS Console, gõ "GuardDuty"
   - Click vào dịch vụ **GuardDuty**
   - Đảm bảo bạn đang trong region **Asia Pacific (Singapore)**

![Điều hướng đến GuardDuty](https://kim-kha.github.io/nguyenkimkha.io/images/6-guardduty/6.1-enableguardduty/gd-001-navigate.png)

### Bước 2: Kích hoạt GuardDuty

1. **Bắt đầu GuardDuty Setup**
   - Click nút **"Get started"**
   - Xem lại GuardDuty service overview
   - Hiểu pricing structure

2. **Kích hoạt GuardDuty Service**
   - Click **"Enable GuardDuty"**
   - GuardDuty sẽ tự động bắt đầu analyzing:
     - VPC Flow Logs
     - DNS Logs  
     - CloudTrail Event Logs

### Bước 3: Kích hoạt S3 Protection (Enhanced Security)

1. **S3 Protection Settings**
   - Đi đến **Settings** → **S3 Protection**
   - Kích hoạt **S3 Protection**

![S3 Protection](https://kim-kha.github.io/nguyenkimkha.io/images/6-guardduty/6.1-enableguardduty/gd-010-s3-protection.png)


### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Kích hoạt GuardDuty service trong Singapore region
- Cấu hình automatic data source analysis
- Thiết lập finding export và CloudWatch integration
- Kích hoạt S3 protection cho malware detection
- Cấu hình threat intelligence feeds
- Xác minh service operation và coverage

**Lợi ích Bảo mật:**
- **AI-Powered Detection**: Machine learning-based threat identification
- **Continuous Monitoring**: 24/7 analysis của network và API activity
- **Threat Intelligence**: Real-time updates về known malicious actors
- **Behavioral Analysis**: Detection của unusual activity patterns
- **Multi-Data Source**: VPC Flow Logs, DNS logs, CloudTrail integration

**GuardDuty Capabilities:**
- **Network Threats**: Cryptocurrency mining, DDoS attacks, port scanning
- **Host Threats**: Compromised instances, malware communication
- **IAM Threats**: Compromised credentials, privilege escalation
- **Data Threats**: S3 bucket compromise, data exfiltration

**Zero Trust Integration:**
- **Assume Breach**: Continuous monitoring cho threats
- **Behavioral Monitoring**: Detects deviations từ normal patterns
- **Automated Response**: Integration với security orchestration
- **Evidence Collection**: Detailed findings cho investigation

