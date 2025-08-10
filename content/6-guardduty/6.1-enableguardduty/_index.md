---
title : "Enable GuardDuty"
date :  "2025-08-02"
weight : 1
chapter : false
pre : " <b> 6.1 </b> "
---

## Enable Amazon GuardDuty for Threat Detection

In this step, we will enable Amazon GuardDuty to provide intelligent threat detection and continuous security monitoring for our Zero Trust architecture.

### Step 1: Navigate to GuardDuty Console

1. **Access GuardDuty Service**
   - In AWS Console search bar, type "GuardDuty"
   - Click on **GuardDuty** service
   - Ensure you're in **Asia Pacific (Singapore)** region

![Navigate to GuardDuty](../..https://kim-kha.github.io/nguyenkimkha.io/images/6-guardduty/6.1-enableguardduty/gd-001-navigate.png)

### Step 2: Enable GuardDuty

1. **Start GuardDuty Setup**
   - Click **"Get started"** button
   - Review GuardDuty service overview
   - Understand pricing structure

2. **Enable GuardDuty Service**
   - Click **"Enable GuardDuty"**
   - GuardDuty will automatically start analyzing:
     - VPC Flow Logs
     - DNS Logs  
     - CloudTrail Event Logs

### Bước 5: Enable S3 Protection (Enhanced Security)

1. **S3 Protection Settings**
   - Navigate **Settings** → **S3 Protection**
   - Enable **S3 Protection**
   - 
![S3 Protection](../..https://kim-kha.github.io/nguyenkimkha.io/images/6-guardduty/6.1-enableguardduty/gd-010-s3-protection.png)

### Summary

✅ **Completed Tasks:**
- Enabled GuardDuty service in Singapore region
- Configured automatic data source analysis
- Set up finding export and CloudWatch integration
- Enabled S3 protection for malware detection
- Configured threat intelligence feeds
- Verified service operation and coverage

**Security Benefits:**
- **AI-Powered Detection**: Machine learning-based threat identification
- **Continuous Monitoring**: 24/7 analysis of network and API activity
- **Threat Intelligence**: Real-time updates on known malicious actors
- **Behavioral Analysis**: Detection of unusual activity patterns
- **Multi-Data Source**: VPC Flow Logs, DNS logs, CloudTrail integration

**GuardDuty Capabilities:**
- **Network Threats**: Cryptocurrency mining, DDoS attacks, port scanning
- **Host Threats**: Compromised instances, malware communication
- **IAM Threats**: Compromised credentials, privilege escalation
- **Data Threats**: S3 bucket compromise, data exfiltration

**Zero Trust Integration:**
- **Assume Breach**: Continuous monitoring for threats
- **Behavioral Monitoring**: Detects deviations from normal patterns
- **Automated Response**: Integration with security orchestration
- **Evidence Collection**: Detailed findings for investigation

**Next Step:** [Configure Data Sources](../6.2-configuredatasources/)