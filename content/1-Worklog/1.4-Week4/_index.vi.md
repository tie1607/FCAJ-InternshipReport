---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Amazon S3 and Object Storage

**Thời gian:** 05/10/2026 – 09/10/2026

## Mục tiêu tuần 4

- Hiểu cách object được tổ chức trong Amazon S3 và cách kiểm soát truy cập vào chúng.
- Chọn đúng storage class và hiểu mỗi khoản phí storage, request và retrieval biểu diễn cho điều gì.
- Bảo vệ dữ liệu bằng Block Public Access, versioning, encryption, lifecycle rule và presigned URL.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Học về bucket, object, key, namespace, tính nhất quán và khác biệt giữa object, block và file storage | 05/10/2026 | 05/10/2026 | https://000057.awsfcaj.com/1-introduce/, https://000057.awsfcaj.com/2-prerequiste/2.1-creates3bucket/ |
| 3 | - Học về các storage class của S3 và cách tính phí storage, request, retrieval | 06/10/2026 | 06/10/2026 | https://000057.awsfcaj.com/12-notes/, https://000069.awsfcaj.com/1-introduce/ |
| 4 | - Học về IAM policy, bucket policy, S3 Block Public Access và presigned URL | 07/10/2026 | 07/10/2026 | https://000069.awsfcaj.com/3-requirehttps/, https://000069.awsfcaj.com/5-blockpublicacls/, https://000069.awsfcaj.com/6-s3pba/ |
| 5 | - Học về versioning, delete marker, noncurrent version, SSE-S3 và SSE-KMS | 08/10/2026 | 08/10/2026 | https://000057.awsfcaj.com/8-versioning/, https://000033.awsfcaj.com/3-create-kms/ |
| 6 | - Học về lifecycle transition và expiration, replication và kiểm soát chi phí | 09/10/2026 | 09/10/2026 | https://000057.awsfcaj.com/9-moveobject/, https://000057.awsfcaj.com/10-s3ccr/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 4

- So sánh được các storage class của S3 và nói được mỗi loại hợp với trường hợp nào dựa trên tần suất truy cập và thời gian lấy dữ liệu.
- Vẽ được luồng request tới một bucket private, từ client qua bước kiểm tra quyền cho tới khi trả về object.
- Giải thích được versioning, delete marker và noncurrent version, và chứng minh việc xoá object không xoá hết các version.
- Phân biệt được IAM policy với bucket policy, và biết cái nào thắng khi cả hai cùng áp dụng cho một request.
- Cấu hình Block Public Access, default encryption và lifecycle rule trên một bucket thử nghiệm, rồi kiểm tra lại cấu hình hiệu lực.
- Giải thích presigned URL dùng để làm gì và giới hạn cửa sổ truy cập ra sao mà không cần public bucket.
- Viết được ghi chú kiểm soát chi phí gồm storage class transition, request charge và data transfer.


## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
aws s3 ls
aws s3 ls s3://BUCKET_NAME
aws s3 cp sample.txt s3://BUCKET_NAME/sample.txt
aws s3 sync ./data s3://BUCKET_NAME/data/
aws s3api get-bucket-versioning --bucket BUCKET_NAME
```

## Câu hỏi tự kiểm tra

- Vì sao xoá object không nhất thiết xoá mọi version?
- Bucket policy khác IAM policy như thế nào?
- Khi nào nên dùng presigned URL?
- Lifecycle transition nào thường là cách rẻ nhất để giữ dữ liệu ít khi truy cập?

## Nguồn học

- [Lab 57 - Static Website Hosting with Amazon S3](https://000057.awsfcaj.com/1-introduce/)
- [Lab 57 - Bucket Versioning](https://000057.awsfcaj.com/8-versioning/)
- [Lab 57 - Notes and Best Practices](https://000057.awsfcaj.com/12-notes/)
- [Lab 69 - S3 Security Best Practices](https://000069.awsfcaj.com/1-introduce/)
- [Lab 69 - Block Public ACLs](https://000069.awsfcaj.com/5-blockpublicacls/)
- [Lab 33 - Encryption with AWS KMS](https://000033.awsfcaj.com/3-create-kms/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

