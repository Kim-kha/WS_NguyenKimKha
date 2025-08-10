---
title : "Create Dashboard"
date :  "2025-08-02"
weight : 1
chapter : false
pre : " <b> 7.1 </b> "
---

## Create Zero Trust Security Dashboard

In this step, we will create a comprehensive CloudWatch dashboard to monitor all aspects of our Zero Trust architecture with real-time visibility.

### Step 1: Navigate to CloudWatch Console

1. **Access CloudWatch Service**
   - In AWS Console search bar, type "CloudWatch"
   - Click on **CloudWatch** service
   - Go to **Dashboards** in the left panel

![Navigate to CloudWatch](../..https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.1-createdashboard/cw-001-navigate.png)

### Step 2: Create New Dashboard

1. **Start Dashboard Creation**
   - Click **"Create dashboard"**
   - Enter dashboard name: `ZeroTrust-Security-Dashboard`
   - Select dashboard type: **Line** (we'll add various widget types)

![Create Dashboard](../..https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.1-createdashboard/cw-002-create-dashboard.png)

### Step 3: Add EC2 Logs Widget

1. **Add Line Widget for Network Traffic**
   - Click **"Add widget"** → **Line**
   - Configure data source: **Metrics**
   - Metric namespace: **AWS/EC2**

**Metrics to Add:**
- **NetworkIn**
- **NetworkOut**
- **NetworkPacketsIn**
- **NetworkPacketsOut**

![VPC Flow Logs Widget](../..https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.1-createdashboard/cw-003-vpc-widget.png)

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

### Summary

✅ **Completed Tasks:**
- Created comprehensive Zero Trust security dashboard
- Added VPC network traffic monitoring
- Configured WAF protection metrics
- Integrated GuardDuty security findings
- Set up IAM authentication tracking
- Added application and database performance metrics
- Created security status summary
- Optimized dashboard layout and permissions

**Dashboard Components:**
- **Network Security**: VPC Flow Logs analysis
- **Application Protection**: WAF metrics and ALB performance
- **Threat Detection**: GuardDuty findings and alerts
- **Identity Management**: IAM authentication activity
- **Database Security**: RDS performance and connections
- **Overall Status**: Security posture summary

**Monitoring Capabilities:**
- **Real-time Visibility**: Live security and performance metrics
- **Historical Analysis**: Trend analysis and pattern detection
- **Alert Integration**: Visual indicators of security events
- **Performance Correlation**: Link security events to performance impact

**Next Step:** [Create Alarms](../7.2-createalarms/)