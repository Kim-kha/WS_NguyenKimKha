---
title : "Create Alarms"
date :  "2025-08-02"
weight : 2
chapter : false
pre : " <b> 7.2 </b> "
---

## Create CloudWatch Alarms for Zero Trust Monitoring

In this step, we will create comprehensive CloudWatch alarms to monitor critical security events and performance metrics in our Zero Trust architecture.

### Step 1: Navigate to CloudWatch Alarms

1. **Access CloudWatch Alarms**
   - Go to CloudWatch console
   - Click on **Alarms** in the left panel
   - Click **"Create alarm"**

![Navigate to Alarms](../..https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.2-createalarms/cw-001-navigate-alarms.png)

### Step 2: Create VPC Security Alarm

1. **Create Network Traffic Anomaly Alarm**
   - **Metric**: AWS/VPC - PacketsDropped
   - **Statistic**: Sum
   - **Period**: 5 minutes

### Step 3: Create WAF Security Alarm

1. **Create WAF Block Rate Alarm**
   - **Metric**: AWS/WAFV2 - BlockedRequests
   - **Dimensions**: WebACL = ZeroTrust-WebACL
   - **Statistic**: Sum
   - **Period**: 5 minutes

2. **Configure WAF Alarm Settings**
   - **Threshold**: Greater than 100 blocked requests
   - **Evaluation period**: 2 consecutive periods
   - **Alarm name**: `ZeroTrust-WAF-HighBlockRate`
   - **Description**: High number of blocked requests indicating potential attack

### Step 4: Create GuardDuty Findings Alarm

1. **Create GuardDuty High Severity Alarm**
   - **Metric**: AWS/GuardDuty - FindingCount
   - **Dimensions**: Severity = High
   - **Statistic**: Sum
   - **Period**: 5 minutes

2. **Configure GuardDuty Alarm**
   - **Threshold**: Greater than or equal to 1 high severity finding
   - **Evaluation period**: 1 out of 1 datapoint
   - **Alarm name**: `ZeroTrust-GuardDuty-HighSeverity`
   - **Description**: High severity security finding detected

### Step 5: Create Application Performance Alarm

1. **Create ALB Response Time Alarm**
   - **Metric**: AWS/ApplicationELB - TargetResponseTime
   - **Statistic**: Average
   - **Period**: 5 minutes

2. **Configure ALB Alarm**
   - **Threshold**: Greater than 2 seconds
   - **Evaluation period**: 3 consecutive periods
   - **Alarm name**: `ZeroTrust-ALB-HighLatency`
   - **Description**: Application response time exceeding acceptable threshold

### Summary

✅ **Completed Tasks:**
- Created VPC network security alarms
- Set up WAF attack detection alarms
- Configured GuardDuty high-severity finding alerts
- Established application performance monitoring
- Created database connection monitoring
- Set up IAM unusual activity detection
- Configured cost monitoring and budget alerts
- Created composite alarms for intelligent alerting
- Tested all alarm configurations and notifications

**Alarm Coverage:**
- **Network Security**: VPC traffic anomalies and blocked packets
- **Application Security**: WAF blocks and application performance  
- **Threat Detection**: GuardDuty findings and security events
- **Identity Security**: Failed authentication attempts
- **Performance Monitoring**: Application and database metrics
- **Cost Control**: Budget monitoring and cost alerts

**Alerting Benefits:**
- **Proactive Monitoring**: Early warning of security incidents
- **Automated Response**: Immediate notification of critical events
- **Performance Optimization**: Application performance degradation alerts
- **Cost Management**: Budget overrun prevention
- **Comprehensive Coverage**: Multi-layered monitoring approach

**Next Step:** [Setup SNS](../7.3-setupsns/)