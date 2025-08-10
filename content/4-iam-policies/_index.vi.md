---
title: "Cấu hình IAM Policies"
date: "2025-08-02"
weight: 4
chapter: false
pre : " <b> 4. </b> "
---

## Cấu hình IAM Policies cho Zero Trust

Trong phần này, bạn sẽ học cách:
- Tạo các IAM policies chi tiết với least privilege access
- Triển khai VPC-restricted permissions để tăng cường bảo mật
- Thiết lập role-based access control (RBAC) cho các chức năng team khác nhau
- Cấu hình yêu cầu multi-factor authentication
- Thiết lập secure service-to-service authentication

### Các bước thực hiện

1. [Tạo Application Policy](./4.1-createapppolicy/)
2. [Tạo Database Policy](./4.2-createdbpolicy/)
3. [Tạo Monitoring Policy](./4.3-createmonitoringpolicy/)
4. [Tạo Roles](./4.4-createroles/)
5. [Tạo User Groups](./4.5-createusergroups/)

Sau khi hoàn thành các bước này, bạn sẽ có một thiết lập IAM toàn diện tuân theo nguyên tắc Zero Trust với strict access controls, conditional permissions, và proper separation of duties cho môi trường AWS của bạn.