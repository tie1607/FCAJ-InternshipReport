---
title: "Worklog Tuần 8"
date: 2026-10-29
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Infrastructure as Code: CloudFormation and AWS SAM

**Thời gian:** 29/10/2026 – 04/11/2026

## Mục tiêu tuần 8

- Học cách đọc một template Infrastructure as Code và hiểu vòng đời của hạ tầng được quản lý bằng code.
- Hiểu một change set làm gì trước khi stack update được áp dụng.
- Nhận biết những tài nguyên còn sót lại sau khi xoá stack, và các thay đổi lệch (drift) do ai đó sửa trên console.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Học về Infrastructure as Code: cách tiếp cận declarative, imperative và idempotent | 29/10/2026 | 29/10/2026 | https://000037.awsfcaj.com/1-introduce/, https://000102.awsfcaj.com/1-introduction/ |
| 3 | - Học về cấu trúc template CloudFormation: Resources, Parameters, Outputs và Conditions | 30/10/2026 | 30/10/2026 | https://000037.awsfcaj.com/3-cloudformationbasic/3.2-createcloudformationtemplate/ |
| 4 | - Học về stack, change set, update, rollback và phát hiện drift | 02/11/2026 | 02/11/2026 | https://000037.awsfcaj.com/4-cloudformationadvance/4.3-driftdetection/, https://000102.awsfcaj.com/5-threetierweb/ |
| 5 | - Học về SAM template, thuộc tính Transform, resource Lambda và API, build, package và deploy | 03/11/2026 | 03/11/2026 | https://000080.awsfcaj.com/3-deploy-lambda-function/, https://000080.awsfcaj.com/4-config-api-gw/ |
| 6 | - Học về DeletionPolicy, Retain và Snapshot, dọn dẹp stack và rà soát template về mặt bảo mật | 04/11/2026 | 04/11/2026 | https://000037.awsfcaj.com/5-cleanup/, https://000102.awsfcaj.com/6-cleanup/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 8

- Chú thích được một template CloudFormation và một template SAM, đánh dấu mục đích của từng phần.
- Vẽ được vòng đời CloudFormation stack từ create qua update, rollback cho tới delete.
- Giải thích được idempotency và viết ghi chú ngắn về việc vì sao template declarative an toàn hơn script gọi lệnh imperative.
- Tạo và review một change set, xác định tài nguyên nào sẽ bị thay thế hoặc xoá trước khi apply.
- Giải thích drift xuất hiện thế nào và stack update xử lý tài nguyên bị sửa ngoài template ra sao.
- Xác định được các trường hợp tài nguyên vẫn còn lại sau khi xoá stack, và `DeletionPolicy: Retain` cùng `Snapshot` khác gì.
- Rà soát một template về các vấn đề bảo mật như quyền wildcard, bucket public và dữ liệu không được mã hóa.


## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
sam --version
sam validate
sam build
aws cloudformation list-stacks
aws cloudformation describe-stacks --stack-name STACK_NAME
```

## Câu hỏi tự kiểm tra

- Idempotency nghĩa là gì?
- Vì sao `DeletionPolicy: Retain` cần được chú ý?
- Change set giúp ích gì trước khi update stack?
- Khi nào nên dùng `DeletionPolicy: Snapshot` thay vì `Retain`?

## Nguồn học

- [Lab 37 - Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/1-introduce/)
- [Lab 37 - Basic CloudFormation](https://000037.awsfcaj.com/3-cloudformationbasic/)
- [Lab 37 - Drift Detection](https://000037.awsfcaj.com/4-cloudformationadvance/4.3-driftdetection/)
- [Lab 38 - AWS CDK Essentials](https://000038.awsfcaj.com/2-cdkbasic/)
- [Lab 76 - AWS CDK Advanced](https://000076.awsfcaj.com/)
- [Lab 80 - Deployment Automation with AWS SAM](https://000080.awsfcaj.com/3-deploy-lambda-function/)
- [Lab 102 - Infrastructure as Code Workshop Series](https://000102.awsfcaj.com/1-introduction/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

