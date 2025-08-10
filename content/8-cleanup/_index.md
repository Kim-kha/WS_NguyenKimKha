---
title : "Resource Cleanup"
date :  "2025-08-02"
weight : 8
chapter : false
pre : " <b> 8. </b> "
---

## Zero Trust Workshop Resource Cleanup

⚠️ **IMPORTANT:** This cleanup step is **MANDATORY** to avoid ongoing charges. Follow the exact order below to properly delete all resources created during the workshop.

### Step 1: Pre-Cleanup Checklist

1. **Document Important Information**
   - Save any configuration details you want to keep
   - Export CloudWatch dashboard configurations
   - Note down any custom policies or settings

2. **Estimate Current Costs**
   - Check AWS Billing dashboard
   - Review costs by service
   - Confirm no unexpected charges

### Step 2: Stop Traffic Generation

1. **Disable Any Running Applications**
   - Stop test traffic to ALB
   - Disconnect any client applications
   - Ensure no active connections to RDS

### Step 3: Cleanup Monitoring & Alerting (Phase 7)

1. **Delete SNS Subscriptions**
   - Go to SNS console
   - Delete all subscriptions first
   - Then delete SNS topics

**SNS Cleanup Order:**
- Delete `ZeroTrust-Security-Alerts` subscriptions
- Delete `ZeroTrust-Performance-Alerts` subscriptions  
- Delete SNS topics

1. **Delete CloudWatch Alarms**
   - Go to CloudWatch console → Alarms
   - Select all Zero Trust alarms
   - Delete in bulk

2. **Delete CloudWatch Dashboards**
   - Go to CloudWatch → Dashboards
   - Delete `ZeroTrust-Security-Dashboard`
   - Delete `ZeroTrust-WAF-Dashboard`

### Step 4: Cleanup GuardDuty (Phase 6)

1. **Disable GuardDuty**
   - Go to GuardDuty console
   - Go to Settings
   - Click **"Suspend GuardDuty"**
   - Confirm suspension

2. **Delete Custom Threat Intel Lists**
   - Delete uploaded threat intelligence lists
   - Delete trusted IP lists
   - Clean up any custom configurations

### Step 5: Cleanup WAF Configuration (Phase 5)

1. **Disassociate Web ACL from Resources**
   - Go to WAF console
   - Select `ZeroTrust-WebACL`
   - Remove associated CloudFront distributions or ALBs

2. **Delete Web ACL**
   - Delete all rules from Web ACL first
   - Then delete the Web ACL itself
   - Confirm deletion

### Step 6: Cleanup IAM Policies & Roles (Phase 4)

1. **Detach Policies from Roles and Groups**
   - Go to IAM console
   - For each role and group, detach custom policies

2. **Delete IAM User Groups**
   - Delete users from groups first
   - Then delete the groups:
     - `ZeroTrust-Administrators`
     - `ZeroTrust-Developers`  
     - `ZeroTrust-SecurityTeam`
     - `ZeroTrust-ReadOnly`

3. **Delete IAM Roles**
   - Delete roles in this order:
     - `ZeroTrust-ApplicationService-Role`
     - `ZeroTrust-DatabaseService-Role`

4. **Delete Custom IAM Policies**
   - Delete policies in this order:
     - `ZeroTrust-Application-Policy`
     - `ZeroTrust-Database-Policy`
     - `ZeroTrust-Monitoring-Policy`

### Step 7: Cleanup VPC & Network Resources (Phase 3)

⚠️ **CRITICAL:** Follow this exact order to avoid dependency errors

1. **Delete NAT Gateways FIRST**
   - Go to VPC console → NAT Gateways
   - Select all NAT Gateways
   - Click **"Delete NAT Gateway"**  
   - **Wait 5-10 minutes** for deletion to complete

2. **Release Elastic IPs**
   - Go to EC2 console → Elastic IPs
   - Select unassociated Elastic IPs
   - Click **"Release Elastic IP address"**

3. **Delete VPC Endpoints**
   - Go to VPC console → Endpoints
   - Delete all endpoints:
     - `ZT-S3-Gateway-Endpoint`
     - `ZT-DynamoDB-Gateway-Endpoint`
     - `ZT-Lambda-Interface-Endpoint`
     - `ZT-CloudWatchLogs-Interface-Endpoint`

4. **Delete Network ACLs**
   - Go to VPC console → Network ACLs
   - Delete custom NACLs (keep default):
     - `ZT-Private-NACL`
     - `ZT-Database-NACL`

5. **Delete Security Groups**
   - Go to VPC console → Security Groups
   - Delete in reverse dependency order:
     - `ZT-DB-SG`
     - `ZT-App-SG`
     - `ZT-Web-SG`
     - `ZT-Bastion-SG`

6. **Delete VPC**
   - Go to VPC console → Your VPCs
   - Select `ZeroTrust-VPC`
   - Click **"Delete VPC"**
   - This will delete subnets, route tables, and IGW automatically

### Step 8: Cleanup CloudWatch Logs

1. **Delete Log Groups**
   - Go to CloudWatch → Log groups
   - Delete all Zero Trust related log groups:
     - `/aws/zerotrust/*`
     - `/aws/wafv2/zerotrust`
     - `/aws/rds/zerotrust/*`

### Step 9: Cleanup S3 Resources (If Any)

1. **Empty S3 Buckets**
   - Go to S3 console
   - Empty any buckets created during workshop
   - Delete the buckets

### Step 10: Final Verification

1. **Verify All Resources Deleted**
   - Check VPC console - should show only default VPC
   - Check IAM - no custom policies or roles
   - Check CloudWatch - no custom dashboards or alarms
   - Check SNS - no custom topics

2. **Check Billing Dashboard**
   - Wait 1-2 hours for billing to update
   - Verify no ongoing charges
   - Most services should show $0.00 ongoing costs

### Step 11: Post-Cleanup Actions

1. **Download Workshop Completion Certificate**
   - Save your workshop progress
   - Document lessons learned
   - Keep configuration notes for future reference

### Common Cleanup Issues & Solutions

**Issue 1: Cannot delete NAT Gateway**
- **Solution**: Ensure no route tables reference the NAT Gateway
- Check route tables and remove NAT Gateway routes first

**Issue 2: Cannot delete VPC**  
- **Solution**: Ensure all resources in VPC are deleted first
- Check for hidden ENIs, Lambda functions, or RDS instances

**Issue 3: Security Group deletion fails**
- **Solution**: Check for cross-references between security groups
- Delete dependent security groups first

**Issue 4: Unexpected charges continue**
- **Solution**: Check for hidden resources in other regions
- Look for EBS snapshots, AMIs, or reserved instances

### Summary

✅ **Cleanup Completed Successfully When:**
- All custom VPC resources deleted
- All IAM policies and roles removed  
- All monitoring and alerting components deleted
- All AWS service configurations cleaned up
- Billing dashboard shows minimal/zero ongoing costs
- No custom resources remain in any service console

**Estimated Time for Complete Cleanup:** 15-20 minutes

**Total Workshop Cost:** Should be under $15 USD if cleaned up promptly

🎉 **Congratulations!** You have successfully completed the Zero Trust Network Security Implementation Workshop and properly cleaned up all resources.

### Next Steps
- Apply Zero Trust principles in your production environment
- Explore advanced AWS security services
- Consider AWS certification in security specialty
- Share your workshop experience with colleagues

---
**⚠️ Final Reminder:** Always verify billing dashboard 24 hours after cleanup to ensure no unexpected charges remain.