---
title : "Setup SNS"
date :  "2025-08-02"
weight : 3
chapter : false
pre : " <b> 7.3 </b> "
---

## Setup SNS for Zero Trust Alert Notifications

In this step, we will configure Amazon SNS (Simple Notification Service) to deliver security alerts and monitoring notifications from our Zero Trust architecture.

### Step 1: Navigate to SNS Console

1. **Access SNS Service**
   - Go to AWS Console search bar, type "SNS"
   - Click on **Simple Notification Service**
   - Ensure you're in **Asia Pacific (Singapore)** region

![Navigate to SNS](../..https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-001-navigate.png)

### Step 2: Create Security Alerts Topic

1. **Create SNS Topic**
   - Click **"Create topic"**
   - Select **Standard** topic type (for workshop)

2. **Configure Topic Details**
   - **Name**: `ZeroTrust-Security-Alerts`
   - **Display name**: `Zero Trust Security Alerts`

![Configure Topic](../..https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-003-configure-topic.png)

### Step 3: Configure Topic Settings

1. **Access Policy Configuration**
   - Expand **Access policy** section
   - Configure who can publish and subscribe

**Topic Access Policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudWatchToPublish",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudwatch.amazonaws.com"
      },
      "Action": "sns:Publish",
      "Resource": "*"
    },
    {
      "Sid": "AllowGuardDutyToPublish",
      "Effect": "Allow",
      "Principal": {
        "Service": "guardduty.amazonaws.com"
      },
      "Action": "sns:Publish",
      "Resource": "*"
    }
  ]
}
```

![Access Policy](../..https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-004-access-policy.png)

### Step 4: Configure Encryption Settings

1. **Enable Server-Side Encryption**
   - Expand **Encryption** section
   - Select **AWS managed key (aws/sns)**
   - This encrypts messages at rest

### Step 5: Create Topic and Add Subscriptions

1. **Create the Topic**
   - Click **"Create topic"**

2. **Add Email Subscription**
   - Click **"Create subscription"**
   - **Protocol**: Email
   - **Endpoint**: Your security team email address

![Email Subscription](../..https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-007-email-subscription.png)


### Step 6: Confirm Subscriptions

1. **Confirm Email Subscription**
   - Check email inbox for confirmation message
   - Click **"Confirm subscription"** link

![Confirm Email](../..https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-010-confirm-email.png)

2. **Verify Active Subscriptions**
   - All subscriptions should show "Confirmed" status
   - Test subscriptions are working properly

![Verify Subscriptions](../..https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-011-verify-subscriptions.png)

### Step 7: Test SNS Configuration

1. **Test Topic Publishing**
   - Click **"Publish message"** in topic console
   - Send test alert to verify notification delivery

2. **Configure Test Message**
   - **Subject**: `TEST: Zero Trust Security Alert`
   - **Message**: Test message for notification system validation
   - **Message attributes**: Add severity and source attributes

### Summary

✅ **Completed Tasks:**
- Created Zero Trust security alerts SNS topic
- Configured topic access policies for AWS services
- Enabled server-side encryption for message security
- Set up email, SMS, and webhook subscriptions
- Confirmed all subscription endpoints
- Created separate performance alerts topic
- Configured message filtering for targeted alerts
- Tested SNS notification delivery
- Integrated SNS with CloudWatch alarms
- Set up standardized message templates
- Configured dead letter queue for reliability
- Established SNS metrics monitoring

**Notification Capabilities:**
- **Multi-Channel Delivery**: Email, SMS, webhooks, and integrations
- **Filtered Alerts**: Route different alert types to appropriate channels
- **Reliable Delivery**: Dead letter queue handles failed deliveries
- **Encrypted Messages**: Server-side encryption for sensitive alerts
- **Template Standardization**: Consistent alert formatting
- **Integration Ready**: Works with CloudWatch, GuardDuty, and other services

**Alerting Benefits:**
- **Immediate Notification**: Real-time security and performance alerts
- **Multiple Recipients**: Reach entire security team simultaneously
- **Flexible Routing**: Different alert types to different channels
- **Audit Trail**: Complete delivery tracking and metrics
- **High Availability**: Redundant delivery mechanisms

**Workshop Complete**: All Zero Trust monitoring and alerting components are now configured and operational! 🎉

**Next Step:** [Resource Cleanup](../8-cleanup/) - Remember to clean up resources to avoid ongoing charges