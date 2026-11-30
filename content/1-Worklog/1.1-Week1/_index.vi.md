---
title: "Worklog Tuần 1"
date: 2026-09-15
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

# Cloud Fundamentals and AWS Global Infrastructure

**Thời gian:** 15/09/2026 – 21/09/2026

## Mục tiêu tuần 1

- Hiểu AWS là gì, các nhóm dịch vụ được tổ chức ra sao và hạ tầng toàn cầu bố trí như thế nào.
- Làm quen với AWS Management Console, AWS CLI và cách đọc tài liệu AWS.
- Xây dựng vốn từ vựng cần thiết cho các tuần sau: compute, storage, networking, database và security.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Làm quen các thành viên FCAJ và đọc, ghi chép lại quy định của đơn vị thực tập | 15/09/2026 | 15/09/2026 | |
| 2 | - Học về AWS và các nhóm dịch vụ: Compute, Storage, Networking, Database, Security và Shared Responsibility Model | 16/09/2026 | 16/09/2026 | https://000001.awsfcaj.com |
| 3 | - Học về Region, Availability Zone, Edge Location, CapEx/OpEx, elasticity, scalability và high availability | 17/09/2026 | 17/09/2026 | https://000001.awsfcaj.com/, https://000009.awsfcaj.com/1-support-plans/ |
| 4 | - Mở AWS Console, chọn Region, tìm dịch vụ và mở Billing dashboard; xem lại AWS Free Tier và trang pricing | 18/09/2026 | 18/09/2026 | https://000007.awsfcaj.com/1-create-budget/, https://000009.awsfcaj.com/1-support-plans/ |
| 5 | - Vẽ mind map các nhóm dịch vụ AWS và lập bảng so sánh on-premises với cloud | 21/09/2026 | 21/09/2026 | https://000009.awsfcaj.com/2-access-support/2.1-support-types/, https://000007.awsfcaj.com/2-cost-budgets/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 1

- Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản:
  - Compute
  - Storage
  - Networking
  - Database
  - Security
- Giải thích được sự khác biệt giữa Region và Availability Zone, và vị trí của Edge Location trong hạ tầng toàn cầu.
- Phân biệt được elasticity, scalability và high availability bằng các ví dụ cụ thể.
- Làm quen với AWS Management Console: cách đổi Region, tìm kiếm dịch vụ và mở Billing dashboard.
- Biết cách đọc tài liệu AWS: trang dịch vụ trả lời câu hỏi nào, user guide và API reference khác nhau ra sao.
- Lập được bảng so sánh cloud và on-premises về mô hình chi phí, khả năng mở rộng và vận hành.


## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
aws --version
aws configure list
aws configure --profile learning
aws sts get-caller-identity --profile learning
aws ec2 describe-regions --profile learning
```

## Câu hỏi tự kiểm tra

- Region khác Availability Zone như thế nào?
- High availability có đồng nghĩa với Auto Scaling không?
- Ai chịu trách nhiệm cập nhật hệ điều hành trên EC2?
- Vì sao không thể coi cảnh báo ngân sách là một hạn mức chi tiêu cứng?

## Nguồn học

- [Lab 1 - Creating Your First AWS Account](https://000001.awsfcaj.com/)
- [Lab 7 - Managing Costs with AWS Budgets](https://000007.awsfcaj.com/1-create-budget/)
- [Lab 9 - Getting Help with AWS Support](https://000009.awsfcaj.com/1-support-plans/)
- [Explore AWS Services (FCJ track 1)](https://cloudjourney.awsfcaj.com/1-explore/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

