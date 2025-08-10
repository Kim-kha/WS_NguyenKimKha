---
title : "Tạo Monitoring Policy"
date :  "2025-08-02"
weight : 3
chapter : false
pre : " <b> 4.3 </b> "
---

## Tạo Zero Trust Monitoring Policy

Trong bước này, chúng ta sẽ tạo IAM policy cho monitoring và logging services với appropriate permissions cho CloudWatch, GuardDuty, và security audit functions.

### Bước 1: Điều hướng đến IAM Policies

1. **Truy cập IAM Policies**
   - Trong IAM Console, đi đến **Policies**
   - Click **"Create policy"**

![Điều hướng đến Create Policy](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.3-createmonitoringpolicy/iam-001-navigate.png)

### Bước 2: Tạo Monitoring Policy JSON

1. **Cấu hình Monitoring Policy**
   - Chọn tab **JSON**
   - Thêm Zero Trust monitoring policy sau:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "CloudWatchMetricsAndLogs",
            "Effect": "Allow",
            "Action": [
                "cloudwatch:PutMetricData",
                "cloudwatch:GetMetricStatistics",
                "cloudwatch:GetMetricData",
                "cloudwatch:ListMetrics",
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "logs:DescribeLogGroups",
                "logs:DescribeLogStreams",
                "logs:FilterLogEvents"
            ],
            "Resource": [
                "arn:aws:cloudwatch:ap-southeast-1:*:metric/ZeroTrust/*",
                "arn:aws:logs:ap-southeast-1:*:log-group:/aws/zerotrust/*"
            ]
        },
        {
            "Sid": "GuardDutyReadAccess",
            "Effect": "Allow",
            "Action": [
                "guardduty:GetDetector",
                "guardduty:GetFindings",
                "guardduty:ListDetectors",
                "guardduty:ListFindings",
                "guardduty:GetFindingsStatistics",
                "guardduty:ListMembers"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws:RequestedRegion": "ap-southeast-1"
                }
            }
        },
        {
            "Sid": "VPCFlowLogsAccess",
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeFlowLogs",
                "ec2:DescribeVpcs",
                "ec2:DescribeSubnets",
                "ec2:DescribeNetworkInterfaces",
                "ec2:DescribeSecurityGroups"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "ec2:Region": "ap-southeast-1"
                }
            }
        },
        {
            "Sid": "CloudTrailAuditAccess",
            "Effect": "Allow",
            "Action": [
                "cloudtrail:LookupEvents",
                "cloudtrail:GetTrailStatus",
                "cloudtrail:DescribeTrails",
                "cloudtrail:GetEventSelectors"
            ],
            "Resource": "arn:aws:cloudtrail:ap-southeast-1:*:trail/ZeroTrust-*"
        },
        {
            "Sid": "WAFMetricsAccess",
            "Effect": "Allow",
            "Action": [
                "wafv2:GetWebACL",
                "wafv2:GetWebACLForResource",
                "wafv2:ListWebACLs",
                "wafv2:GetSampledRequests",
                "wafv2:GetRateBasedStatementManagedKeys"
            ],
            "Resource": "arn:aws:wafv2:ap-southeast-1:*:*/webacl/ZeroTrust-*/*"
        },
        {
            "Sid": "SNSNotificationAccess",
            "Effect": "Allow",
            "Action": [
                "sns:Publish",
                "sns:GetTopicAttributes",
                "sns:ListTopics"
            ],
            "Resource": "arn:aws:sns:ap-southeast-1:*:ZeroTrust-*"
        },
        {
            "Sid": "EventBridgeIntegration",
            "Effect": "Allow",
            "Action": [
                "events:PutEvents",
                "events:ListRules",
                "events:DescribeRule"
            ],
            "Resource": "arn:aws:events:ap-southeast-1:*:rule/ZeroTrust-*"
        }
    ]
}
```


### Bước 3: Chi tiết Policy và Tạo

1. **Thông tin Policy**
   - **Name**: `ZeroTrust-Monitoring-Policy`


2. **Tạo Policy**
   - Click **"Create policy"**
   - Xác minh tạo thành công

![Policy đã tạo](https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.3-createmonitoringpolicy/iam-004-policy-created.png)



### Tóm tắt

✅ **Các Nhiệm vụ Hoàn thành:**
- Tạo comprehensive monitoring policy
- Cấu hình CloudWatch metrics và logs access
- Kích hoạt GuardDuty findings integration
- Thiết lập VPC Flow Logs monitoring permissions
- Thêm CloudTrail audit capabilities
- Cấu hình WAF metrics access
- Kích hoạt SNS notification permissions

**Khả năng Monitoring:**
- **Security Metrics**: CloudWatch custom metrics cho Zero Trust
- **Threat Detection**: GuardDuty findings và statistics
- **Network Analysis**: VPC Flow Logs examination
- **Audit Trail**: CloudTrail event analysis
- **Application Security**: WAF metrics và sampling
- **Alerting**: SNS topic publishing cho notifications

**Bước tiếp theo:** [Tạo Roles](../4.4-createroles/)