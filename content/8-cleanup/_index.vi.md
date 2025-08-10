---
title : "Dọn dẹp Tài nguyên"
date :  "2025-08-02"
weight : 8
chapter : false
pre : " <b> 8. </b> "
---

## Dọn dẹp Tài nguyên Zero Trust Workshop

⚠️ **QUAN TRỌNG:** Bước dọn dẹp này là **BẮT BUỘC** để tránh phí phát sinh. Tuân theo đúng thứ tự dưới đây để xóa đúng cách tất cả tài nguyên đã tạo trong workshop.

### Bước 1: Danh sách Kiểm tra Trước khi Dọn dẹp

1. **Lưu trữ Thông tin Quan trọng**
   - Lưu bất kỳ configuration details nào bạn muốn giữ
   - Export CloudWatch dashboard configurations
   - Ghi chú custom policies hoặc settings

2. **Ước tính Chi phí Hiện tại**
   - Kiểm tra AWS Billing dashboard
   - Xem lại costs theo service
   - Xác nhận không có unexpected charges

### Bước 2: Dừng Traffic Generation

1. **Disable Any Running Applications**
   - Dừng test traffic đến ALB
   - Ngắt kết nối client applications
   - Đảm bảo không có active connections đến RDS

### Bước 3: Dọn dẹp Monitoring & Alerting (Phase 7)

1. **Xóa SNS Subscriptions**
   - Đi đến SNS console
   - Xóa tất cả subscriptions trước
   - Sau đó xóa SNS topics

**SNS Cleanup Order:**
- Xóa `ZeroTrust-Security-Alerts` subscriptions
- Xóa `ZeroTrust-Performance-Alerts` subscriptions  
- Xóa SNS topics

1. **Xóa CloudWatch Alarms**
   - Đi đến CloudWatch console → Alarms
   - Chọn tất cả Zero Trust alarms
   - Delete in bulk

2. **Xóa CloudWatch Dashboards**
   - Đi đến CloudWatch → Dashboards
   - Xóa `ZeroTrust-Security-Dashboard`
   - Xóa `ZeroTrust-WAF-Dashboard`

### Bước 4: Dọn dẹp GuardDuty (Phase 6)

1. **Disable GuardDuty**
   - Đi đến GuardDuty console
   - Đi đến Settings
   - Click **"Suspend GuardDuty"**
   - Xác nhận suspension

2. **Xóa Custom Threat Intel Lists**
   - Xóa uploaded threat intelligence lists
   - Xóa trusted IP lists
   - Clean up bất kỳ custom configurations

### Bước 5: Dọn dẹp WAF Configuration (Phase 5)

1. **Disassociate Web ACL từ Resources**
   - Đi đến WAF console
   - Chọn `ZeroTrust-WebACL`
   - Remove associated CloudFront distributions hoặc ALBs

2. **Xóa Web ACL**
   - Xóa tất cả rules từ Web ACL trước
   - Sau đó xóa Web ACL itself
   - Xác nhận deletion

### Bước 6: Dọn dẹp IAM Policies & Roles (Phase 4)

1. **Detach Policies từ Roles và Groups**
   - Đi đến IAM console
   - Cho mỗi role và group, detach custom policies

2. **Xóa IAM User Groups**
   - Xóa users từ groups trước
   - Sau đó xóa groups:
     - `ZeroTrust-Administrators`
     - `ZeroTrust-Developers`  
     - `ZeroTrust-SecurityTeam`
     - `ZeroTrust-ReadOnly`

3. **Xóa IAM Roles**
   - Xóa roles theo thứ tự:
     - `ZeroTrust-ApplicationService-Role`
     - `ZeroTrust-DatabaseService-Role`

4. **Xóa Custom IAM Policies**
   - Xóa policies theo thứ tự:
     - `ZeroTrust-Application-Policy`
     - `ZeroTrust-Database-Policy`
     - `ZeroTrust-Monitoring-Policy`

### Bước 7: Dọn dẹp VPC & Network Resources (Phase 3)

⚠️ **QUAN TRỌNG:** Tuân theo đúng thứ tự này để tránh dependency errors

1. **Xóa NAT Gateways TRƯỚC TIÊN**
   - Đi đến VPC console → NAT Gateways
   - Chọn tất cả NAT Gateways
   - Click **"Delete NAT Gateway"**  
   - **Chờ 5-10 phút** để deletion hoàn thành

2. **Release Elastic IPs**
   - Đi đến EC2 console → Elastic IPs
   - Chọn unassociated Elastic IPs
   - Click **"Release Elastic IP address"**

3. **Xóa VPC Endpoints**
   - Đi đến VPC console → Endpoints
   - Xóa tất cả endpoints:
     - `ZT-S3-Gateway-Endpoint`
     - `ZT-DynamoDB-Gateway-Endpoint`
     - `ZT-Lambda-Interface-Endpoint`
     - `ZT-CloudWatchLogs-Interface-Endpoint`

4. **Xóa Network ACLs**
   - Đi đến VPC console → Network ACLs
   - Xóa custom NACLs (giữ default):
     - `ZT-Private-NACL`
     - `ZT-Database-NACL`

5. **Xóa Security Groups**
   - Đi đến VPC console → Security Groups
   - Xóa theo reverse dependency order:
     - `ZT-DB-SG`
     - `ZT-App-SG`
     - `ZT-Web-SG`
     - `ZT-Bastion-SG`

6. **Xóa VPC**
   - Đi đến VPC console → Your VPCs
   - Chọn `ZeroTrust-VPC`
   - Click **"Delete VPC"**
   - Điều này sẽ xóa subnets, route tables, và IGW automatically

### Bước 8: Xác minh Cuối cùng

1. **Xác minh Tất cả Resources đã Xóa**
   - Check VPC console - chỉ nên show default VPC
   - Check IAM - không có custom policies hoặc roles
   - Check CloudWatch - không có custom dashboards hoặc alarms
   - Check SNS - không có custom topics

2. **Check Billing Dashboard**
   - Chờ 1-2 tiếng để billing update
   - Xác minh không có ongoing charges
   - Hầu hết services nên show $0.00 ongoing costs

### Các Vấn đề Cleanup Phổ biến & Giải pháp

**Vấn đề 1: Không thể xóa NAT Gateway**
- **Giải pháp**: Đảm bảo không có route tables reference NAT Gateway
- Check route tables và remove NAT Gateway routes trước

**Vấn đề 2: Không thể xóa VPC**  
- **Giải pháp**: Đảm bảo tất cả resources trong VPC đã xóa trước
- Check cho hidden ENIs, Lambda functions, hoặc RDS instances

**Vấn đề 3: Security Group deletion fails**
- **Giải pháp**: Check cho cross-references giữa security groups
- Xóa dependent security groups trước

**Vấn đề 4: Unexpected charges tiếp tục**
- **Giải pháp**: Check cho hidden resources trong other regions
- Look cho EBS snapshots, AMIs, hoặc reserved instances

### Tóm tắt

✅ **Cleanup Hoàn thành Thành công Khi:**
- Tất cả custom VPC resources deleted
- Tất cả IAM policies và roles removed  
- Tất cả monitoring và alerting components deleted
- Tất cả AWS service configurations cleaned up
- Billing dashboard shows minimal/zero ongoing costs
- Không có custom resources remain trong bất kỳ service console

**Thời gian Ước tính cho Complete Cleanup:** 15-20 phút

**Tổng Chi phí Workshop:** Nên dưới $15 USD nếu cleaned up kịp thời

🎉 **Chúc mừng!** Bạn đã hoàn thành thành công Zero Trust Network Security Implementation Workshop và properly cleaned up tất cả resources.

### Các Bước Tiếp theo
- Apply Zero Trust principles trong production environment
- Explore advanced AWS security services
- Consider AWS certification trong security specialty
- Share workshop experience với colleagues

---
**⚠️ Nhắc nhở Cuối:** Luôn verify billing dashboard 24 tiếng sau cleanup để đảm bảo không có unexpected charges remain.