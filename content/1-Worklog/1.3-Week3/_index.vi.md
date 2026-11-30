---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Compute: EC2, EBS, and Systems Manager

**Thời gian:** 28/09/2026 – 02/10/2026

## Mục tiêu tuần 3

- Hiểu vòng đời của một máy ảo trên EC2: instance family, AMI, storage, networking và cách truy cập.
- Biết các mô hình tính giá thay đổi chi phí workload đang chạy như thế nào.
- Vận hành instance không có public IP thông qua Systems Manager Session Manager.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Học về EC2, AMI, instance family và type, vCPU/RAM và shared tenancy | 28/09/2026 | 28/09/2026 | https://000004.awsfcaj.com/1-introduce/, https://000004.awsfcaj.com/3-launchwindowsinstance/ |
| 3 | - Học về On-Demand, Savings Plans, Spot Instances và các yếu tố chi phí của từng mô hình | 29/09/2026 | 29/09/2026 | https://000042.awsfcaj.com/1-what-is-savings-plan/1.1-saving-plan-types/, https://000032.awsfcaj.com/1-launch-ec2/ |
| 4 | - Học về EBS volume, snapshot, instance store và tính bền vững của dữ liệu | 30/09/2026 | 30/09/2026 | https://000004.awsfcaj.com/5-amazonec2basic/5.2-createec2snapshot/, https://000088.awsfcaj.com/3-singlepolicyschedule/ |
| 5 | - Học về Security Group, IAM instance profile, các cách kết nối SSH và Elastic IP | 01/10/2026 | 01/10/2026 | https://000048.awsfcaj.com/3-iamroleec2/, https://000058.awsfcaj.com/3-accessibilitytoinstances/ |
| 6 | - Học về vòng đời EC2: launch, reboot, stop, start, terminate và chi phí của địa chỉ public IPv4 | 02/10/2026 | 02/10/2026 | https://000004.awsfcaj.com/5-amazonec2basic/, https://000004.awsfcaj.com/8-costusagegovernance/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 3

- Vẽ được sơ đồ quan hệ giữa EC2, AMI, EBS volume, Security Group và IAM role.
- So sánh được ba mô hình giá và phân biệt mô hình nào phù hợp với workload production ổn định, mô hình nào hợp với batch job chấp nhận fault-tolerant.
- Giải thích được dữ liệu trên instance store và EBS thay đổi thế nào khi instance bị stop.
- Liệt kê được các nguyên nhân thường gặp khiến không kết nối được vào EC2 và cách kiểm tra từng nguyên nhân:
  - Quy tắc Security Group
  - Định tuyến subnet và Network ACL
  - Key pair không khớp
  - Thiếu quyền IAM cho Session Manager
- Thực hành launch instance, gắn key pair và kết nối bằng Session Manager thay vì SSH.
- Hiểu sự khác biệt giữa Stop, Reboot và Terminate, kèm hệ quả chi phí của từng thao tác.


## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
aws ec2 describe-instances --region ap-southeast-1
aws ec2 describe-volumes --region ap-southeast-1
aws ec2 describe-security-groups --region ap-southeast-1
aws ssm describe-instance-information --region ap-southeast-1
```

## Câu hỏi tự kiểm tra

- EBS có tiếp tục tính phí khi instance EC2 bị stop không?
- "Stateful" nghĩa là gì đối với Security Group?
- Session Manager cần những điều kiện tiên quyết nào?
- Khi nào Elastic IP không còn bị tính phí?

## Nguồn học

- [Lab 4 - Compute Essentials with Amazon EC2](https://000004.awsfcaj.com/1-introduce/)
- [Lab 4 - Amazon EC2 Basic](https://000004.awsfcaj.com/5-amazonec2basic/)
- [Lab 32 - EC2 Resource Optimization](https://000032.awsfcaj.com/1-launch-ec2/)
- [Lab 42 - Savings Plans and Reserved Instances](https://000042.awsfcaj.com/1-what-is-savings-plan/)
- [Lab 48 - IAM Roles for EC2](https://000048.awsfcaj.com/3-iamroleec2/)
- [Lab 58 - Systems Manager Session Manager](https://000058.awsfcaj.com/3-accessibilitytoinstances/)
- [Lab 88 - EBS Data Lifecycle Manager](https://000088.awsfcaj.com/3-singlepolicyschedule/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

