---
title : "Thiết lập SNS"
date :  "2025-08-02"
weight : 3
chapter : false
pre : " <b> 7.3 </b> "
---

## Thiết lập SNS cho Zero Trust Alert Notifications

Trong bước này, chúng ta sẽ cấu hình Amazon SNS (Simple Notification Service) để deliver security alerts và monitoring notifications từ Zero Trust architecture.

### Bước 1: Điều hướng đến SNS Console

1. **Truy cập SNS Service**
   - Đi đến AWS Console search bar, gõ "SNS"
   - Click vào **Simple Notification Service**
   - Đảm bảo bạn trong region **Asia Pacific (Singapore)**

![Điều hướng đến SNS](https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-001-navigate.png)

### Bước 2: Tạo Security Alerts Topic

1. **Tạo SNS Topic**
   - Click **"Create topic"**
   - Chọn **Standard** topic type (cho workshop)

2. **Cấu hình Topic Details**
   - **Name**: `ZeroTrust-Security-Alerts`
   - **Display name**: `Zero Trust Security Alerts`

![Cấu hình Topic](https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-003-configure-topic.png)

### Bước 3: Cấu hình Topic Settings

1. **Access Policy Configuration**
   - Expand **Access policy** section
   - Cấu hình who can publish và subscribe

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

![Access Policy](https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-004-access-policy.png)

### Bước 4: Cấu hình Encryption Settings

1. **Kích hoạt Server-Side Encryption**
   - Expand **Encryption** section
   - Chọn **AWS managed key (aws/sns)**
   - Điều này encrypts messages at rest

### Bước 5: Tạo Topic và Add Subscriptions

1. **Tạo Topic**
   - Click **"Create topic"**

2. **Thêm Email Subscription**
   - Click **"Create subscription"**
   - **Protocol**: Email
   - **Endpoint**: Security team email address của bạn

![Email Subscription](https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-007-email-subscription.png)

### Bước 6: Confirm Subscriptions

1. **Confirm Email Subscription**
   - Check email inbox cho confirmation message
   - Click **"Confirm subscription"** link

![Confirm Email](https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-010-confirm-email.png)

2. **Xác minh Active Subscriptions**
   - Tất cả subscriptions nên show "Confirmed" status
   - Test subscriptions hoạt động properly

![Xác minh Subscriptions](https://kim-kha.github.io/nguyenkimkha.io/images/7-monitoring/7.3-setupsns/sns-011-verify-subscriptions.png)

### Bước 7: Test SNS Configuration

1. **Test Topic Publishing**
   - Click **"Publish message"** trong topic console
   - Send test alert để verify notification delivery

2. **Cấu hình Test Message**
   - **Subject**: `TEST: Zero Trust Security Alert`
   - **Message**: Test message cho notification system validation
   - **Message attributes**: Thêm severity và source attributes


### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo Zero Trust security alerts SNS topic
- Cấu hình topic access policies cho AWS services
- Kích hoạt server-side encryption cho message security
- Thiết lập email, SMS, và webhook subscriptions
- Confirm tất cả subscription endpoints
- Test SNS notification delivery
- Integrate SNS với CloudWatch alarms
- Establish SNS metrics monitoring

**Notification Capabilities:**
- **Multi-Channel Delivery**: Email, SMS, webhooks, và integrations
- **Reliable Delivery**: Message delivery tracking
- **Encrypted Messages**: Server-side encryption cho sensitive alerts
- **Integration Ready**: Works với CloudWatch, GuardDuty, và other services

**Alerting Benefits:**
- **Immediate Notification**: Real-time security và performance alerts
- **Multiple Recipients**: Reach entire security team simultaneously
- **Audit Trail**: Complete delivery tracking và metrics
- **High Availability**: Redundant delivery mechanisms

**Workshop Hoàn thành**: Tất cả Zero Trust monitoring và alerting components đã được configured và operational! 🎉

**Bước tiếp theo:** [Dọn dẹp Tài nguyên](../8-cleanup/) - Nhớ clean up resources để tránh ongoing charges