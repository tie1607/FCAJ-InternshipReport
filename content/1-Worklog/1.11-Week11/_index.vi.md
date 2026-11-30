---
title: "Worklog Tuần 11"
date: 2026-11-18
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Security, Cost Optimization, and Well-Architected

**Thời gian:** 18/11/2026 – 23/11/2026

## Mục tiêu tuần 11

- Đánh giá một kiến trúc dựa trên sáu trụ cột của AWS Well-Architected Framework.
- Suy luận về yêu cầu độ tin cậy bằng RTO, RPO, backup và hành vi failover.
- Xác định các yếu tố chi phí chính và biến chúng thành quyết định tối ưu cụ thể.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Học về sáu trụ cột của AWS Well-Architected Framework và các câu hỏi của từng trụ cột | 18/11/2026 | 18/11/2026 | https://000101.awsfcaj.com/5-well-architected-integration/, https://000033.awsfcaj.com/3-create-kms/, https://000013.awsfcaj.com/3-createbackupplan/ |
| 3 | - Học về defense in depth, least privilege và mã hóa khi lưu trữ và khi truyền | 19/11/2026 | 19/11/2026 | https://000026.awsfcaj.com/3-useawswaf/, https://000044.awsfcaj.com/1-iam-intro/1.2-authenrequest/ |
| 4 | - Học về availability, durability, fault tolerance, backup, RTO và RPO | 20/11/2026 | 20/11/2026 | https://000013.awsfcaj.com/3-createbackupplan/, https://000101.awsfcaj.com/3-run-a-scan/ |
| 5 | - Học về các yếu tố chi phí: compute, storage, request, data transfer, NAT và log | 21/11/2026 | 21/11/2026 | https://000064.awsfcaj.com/1-preparation/, https://000042.awsfcaj.com/1-what-is-savings-plan/ |
| 6 | - Học về trade-off, Architecture Decision Record và reference architecture | 23/11/2026 | 23/11/2026 | https://000034.awsfcaj.com/2-filter-and-group/, https://000040.awsfcaj.com/3-costandusageanalysis/3.3-taggingandcost/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 11

- Hoàn thành một checklist Well-Architected mẫu và xác định được trụ cột yếu nhất trong thiết kế được xem lại.
- Lập được bảng rủi ro và biện pháp giảm thiểu, bao gồm lộ hở public, lưu trữ không mã hóa và điểm lỗi đơn.
- Viết hai ADR, một cho lựa chọn database và một cho pattern mạng, theo đúng cấu trúc ADR.
- Xác định được các yếu tố chi phí chính của kiến trúc và giải thích cái nào tăng theo lưu lượng, cái nào là chi phí cố định.
- Phân biệt high availability với disaster recovery và viết một câu mô tả khác biệt.
- Giải thích RTO và RPO mỗi cái trả lời câu hỏi gì, và dùng chúng để viết yêu cầu khôi phục cho một thành phần.
- Liệt kê các khoản phí vẫn còn khi một instance EC2 bị stop và giải thích vì sao.


## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
aws ce get-cost-and-usage --time-period Start=2026-10-01,End=2026-11-01 --granularity MONTHLY --metrics BlendedCost
aws compute-optimizer get-recommendations
aws health describe-events
```

## Câu hỏi tự kiểm tra

- Chi phí nào vẫn còn khi instance EC2 bị stop?
- High availability khác disaster recovery như thế nào?
- RTO và RPO trả lời những câu hỏi khác nhau ra sao?
- NAT Gateway thường xung đột với trụ cột nào của Well-Architected Framework?

## Nguồn học

- [Lab 13 - Data Protection with AWS Backup](https://000013.awsfcaj.com/3-createbackupplan/)
- [Lab 26 - Application Protection with AWS WAF](https://000026.awsfcaj.com/3-useawswaf/)
- [Lab 33 - Encryption with AWS KMS](https://000033.awsfcaj.com/3-create-kms/)
- [Lab 34 - Cost Visualization and Analytics](https://000034.awsfcaj.com/1-cost-explorer/)
- [Lab 40 - Tagging and Cost Allocation](https://000040.awsfcaj.com/3-costandusageanalysis/3.3-taggingandcost/)
- [Lab 42 - Savings Plans and Reserved Instances](https://000042.awsfcaj.com/1-what-is-savings-plan/)
- [Lab 44 - Introduction about IAM](https://000044.awsfcaj.com/1-iam-intro/)
- [Lab 64 - Cost and Usage Governance](https://000064.awsfcaj.com/1-preparation/)
- [Lab 101 - Well-Architected Integration](https://000101.awsfcaj.com/5-well-architected-integration/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

