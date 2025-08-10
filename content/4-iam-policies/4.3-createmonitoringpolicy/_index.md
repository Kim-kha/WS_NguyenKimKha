---
title : "Create Monitoring Policy"
date :  "2025-08-02"
weight : 3
chapter : false
pre : " <b> 4.3 </b> "
---

## Create Zero Trust Monitoring Policy

In this step, we will create an IAM policy for monitoring and logging services with appropriate permissions for CloudWatch, GuardDuty, and security audit functions.

### Step 1: Navigate to IAM Policies

1. **Access IAM Policies**
   - In IAM Console, go to **Policies**
   - Click **"Create policy"**

![Navigate to Create Policy](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.3-createmonitoringpolicy/iam-001-navigate.png)

### Step 2: Create Monitoring Policy JSON

1. **Configure Monitoring Policy**
   - Select **JSON** tab
   - Add the following Zero Trust monitoring policy:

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


### Step 3: Policy Details and Creation

1. **Policy Information**
   - **Name**: `ZeroTrust-Monitoring-Policy`


2. **Create Policy**
   - Click **"Create policy"**
   - Verify creation success

![Policy Created](../..https://kim-kha.github.io/nguyenkimkha.io/images/4-iam-policies/4.3-createmonitoringpolicy/iam-004-policy-created.png)



### Summary

✅ **Completed Tasks:**
- Created comprehensive monitoring policy
- Configured CloudWatch metrics and logs access
- Enabled GuardDuty findings integration
- Set up VPC Flow Logs monitoring permissions
- Added CloudTrail audit capabilities
- Configured WAF metrics access
- Enabled SNS notification permissions

**Monitoring Capabilities:**
- **Security Metrics**: CloudWatch custom metrics for Zero Trust
- **Threat Detection**: GuardDuty findings and statistics
- **Network Analysis**: VPC Flow Logs examination
- **Audit Trail**: CloudTrail event analysis
- **Application Security**: WAF metrics and sampling
- **Alerting**: SNS topic publishing for notifications

**Next Step:** [Create Roles](../4.4-createroles/)