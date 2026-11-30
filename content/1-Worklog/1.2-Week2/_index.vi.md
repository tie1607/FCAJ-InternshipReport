---
title: "Worklog Tuần 2"
date: 2026-09-22
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# AWS Account, IAM, STS, CLI, and Budgets

**Thời gian:** 22/09/2026 – 26/09/2026

## Mục tiêu tuần 2

- Hiểu AWS nhận diện và cấp quyền cho các principal như thế nào: root user, IAM user, group, role và credential tạm thời.
- Đọc được một tài liệu IAM policy JSON và dự đoán được kết quả đánh giá policy.
- Dùng AWS CLI và AWS STS để kiểm tra danh tính đang gọi AWS và thông tin session trả về.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Học về root user, MFA, IAM user, group, role và IAM Identity Center | 22/09/2026 | 22/09/2026 | https://000002.awsfcaj.com/1-introduction/1.1-group-user/, https://000002.awsfcaj.com/1-introduction/1.3-iam-role/ |
| 3 | - Nghiên cứu cấu trúc JSON policy: Version, Statement, Effect, Action, Resource và Condition | 23/09/2026 | 23/09/2026 | https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/, https://000030.awsfcaj.com/1-introduce/ |
| 4 | - Học về allow, implicit deny, explicit deny, identity-based policy, resource-based policy và permissions boundary | 24/09/2026 | 24/09/2026 | https://000044.awsfcaj.com/1-iam-intro/, https://000044.awsfcaj.com/4-configure-iam-role-with-condition/3-condition/, https://000030.awsfcaj.com/2-createpolicy/ |
| 5 | - Cài AWS CLI v2, cấu hình profile và dùng STS AssumeRole để lấy credential tạm thời | 25/09/2026 | 25/09/2026 | https://000011.awsfcaj.com/1-introduce/, https://000011.awsfcaj.com/3-installcli/, https://000012.awsfcaj.com/2-aws-cli-access/ |
| 6 | - Tạo AWS Budget, xem lại Cost Explorer và viết checklist bảo mật tài khoản | 26/09/2026 | 26/09/2026 | https://000007.awsfcaj.com/1-create-budget/, https://000034.awsfcaj.com/1-cost-explorer/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 2

- Vẽ được quan hệ giữa root user, user, group, role và policy.
- Giải thích được mọi trường trong một tài liệu IAM policy và tự viết một policy có khối `Condition`.
- Hiểu thứ tự đánh giá: explicit deny, implicit deny, rồi mới đến allow, và permissions boundary nằm ở đâu.
- Phân biệt được identity-based policy với resource-based policy và giải thích khi nào dùng cái nào.
- Cài đặt và cấu hình AWS CLI v2 trên máy tính, bao gồm:
  - Access Key
  - Secret Key
  - Default Region
  - Named profile
- Dùng AWS CLI và AWS STS để thực hiện các thao tác cơ bản như:
  - Kiểm tra thông tin tài khoản và cấu hình
  - Lấy danh sách region
  - Xác nhận danh tính đang gọi bằng `get-caller-identity`
  - Assume một role và đọc credential trả về
- Có khả năng chuyển đổi qua lại giữa giao diện web và CLI để quản lý tài nguyên AWS song song.
- Tạo được budget tháng kèm ngưỡng chi phí và giải thích vì sao cảnh báo ngân sách là thông báo chứ không phải hạn mức cứng.


## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
aws --version
aws configure list
aws configure sso --profile learning
aws sso login --profile learning
aws sts get-caller-identity --profile learning
aws ec2 describe-regions --profile learning
```

## Câu hỏi tự kiểm tra

- Khi nào nên dùng IAM role thay vì IAM user?
- Explicit deny ảnh hưởng thế nào đến một allow?
- Vì sao `iam:PassRole` khác `iam:CreateRole`?
- Session token sau khi `AssumeRole` sẽ thế nào khi hết hạn?

## Nguồn học

- [Lab 2 - IAM Group and IAM User](https://000002.awsfcaj.com/1-introduction/1.1-group-user/)
- [Lab 2 - IAM Policy](https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/)
- [Lab 2 - IAM Role](https://000002.awsfcaj.com/1-introduction/1.3-iam-role/)
- [Lab 11 - Command Line Operations with AWS CLI](https://000011.awsfcaj.com/1-introduce/)
- [Lab 12 - AWS CLI Access with IAM Identity Center](https://000012.awsfcaj.com/2-aws-cli-access/)
- [Lab 30 - IAM Permission Boundaries](https://000030.awsfcaj.com/2-createpolicy/)
- [Lab 44 - IAM Policies and Conditions](https://000044.awsfcaj.com/4-configure-iam-role-with-condition/3-condition/)
- [Lab 34 - Cost Visualization and Analytics](https://000034.awsfcaj.com/1-cost-explorer/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

