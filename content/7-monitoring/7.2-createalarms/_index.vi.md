---
title : "Tạo Alarms"
date :  "2025-08-02"
weight : 2
chapter : false
pre : " <b> 7.2 </b> "
---

## Tạo CloudWatch Alarms cho Zero Trust Monitoring

Trong bước này, chúng ta sẽ tạo comprehensive CloudWatch alarms để monitor critical security events và performance metrics trong Zero Trust architecture.

### Bước 1: Điều hướng đến CloudWatch Alarms

1. **Truy cập CloudWatch Alarms**
   - Đi đến CloudWatch console
   - Click vào **Alarms** ở panel bên trái
   - Click **"Create alarm"**

![Điều hướng đến Alarms](https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.2-createalarms/cw-001-navigate-alarms.png)

### Bước 2: Tạo VPC Security Alarm

1. **Tạo Network Traffic Anomaly Alarm**
   - **Metric**: AWS/VPC - PacketsDropped
   - **Statistic**: Sum
   - **Period**: 5 minutes


### Bước 3: Tạo WAF Security Alarm

1. **Tạo WAF Block Rate Alarm**
   - **Metric**: AWS/WAFV2 - BlockedRequests
   - **Dimensions**: WebACL = ZeroTrust-WebACL
   - **Statistic**: Sum
   - **Period**: 5 minutes


2. **Cấu hình WAF Alarm Settings**
   - **Threshold**: Greater than 100 blocked requests
   - **Evaluation period**: 2 consecutive periods
   - **Alarm name**: `ZeroTrust-WAF-HighBlockRate`
   - **Description**: High number của blocked requests indicating potential attack


### Bước 4: Tạo GuardDuty Findings Alarm

1. **Tạo GuardDuty High Severity Alarm**
   - **Metric**: AWS/GuardDuty - FindingCount
   - **Dimensions**: Severity = High
   - **Statistic**: Sum
   - **Period**: 5 minutes


2. **Cấu hình GuardDuty Alarm**
   - **Threshold**: Greater than or equal to 1 high severity finding
   - **Evaluation period**: 1 out of 1 datapoint
   - **Alarm name**: `ZeroTrust-GuardDuty-HighSeverity`
   - **Description**: High severity security finding detected


### Bước 5: Tạo Application Performance Alarm

1. **Tạo ALB Response Time Alarm**
   - **Metric**: AWS/ApplicationELB - TargetResponseTime
   - **Statistic**: Average
   - **Period**: 5 minutes


2. **Cấu hình ALB Alarm**
   - **Threshold**: Greater than 2 seconds
   - **Evaluation period**: 3 consecutive periods
   - **Alarm name**: `ZeroTrust-ALB-HighLatency`
   - **Description**: Application response time exceeding acceptable threshold

### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo VPC network security alarms
- Thiết lập WAF attack detection alarms
- Cấu hình GuardDuty high-severity finding alerts
- Establish application performance monitoring
- Tạo database connection monitoring
- Thiết lập IAM unusual activity detection
- Cấu hình cost monitoring và budget alerts
- Test tất cả alarm configurations và notifications

**Alarm Coverage:**
- **Network Security**: VPC traffic anomalies và blocked packets
- **Application Security**: WAF blocks và application performance  
- **Threat Detection**: GuardDuty findings và security events
- **Identity Security**: Failed authentication attempts
- **Performance Monitoring**: Application và database metrics
- **Cost Control**: Budget monitoring và cost alerts

**Alerting Benefits:**
- **Proactive Monitoring**: Early warning của security incidents
- **Automated Response**: Immediate notification của critical events
- **Performance Optimization**: Application performance degradation alerts
- **Cost Management**: Budget overrun prevention
- **Comprehensive Coverage**: Multi-layered monitoring approach

**Bước tiếp theo:** [Thiết lập SNS](../7.3-setupsns/)