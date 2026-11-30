---
title: "Worklog Tuần 5"
date: 2026-10-10
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Networking: VPCs, Subnets, Routing, and Endpoints

**Thời gian:** 10/10/2026 – 15/10/2026

## Mục tiêu tuần 5

- Hiểu địa chỉ, định tuyến và cơ chế kiểm soát truy cập quyết định luồng traffic mạng trong AWS như thế nào.
- Thiết kế một VPC có subnet public và private trên hai Availability Zone và giải thích lý do chọn từng thiết kế.
- Dùng VPC Endpoint để tới S3 và các dịch vụ AWS khác mà không phải đi qua internet.

## Các nhiệm vụ trong tuần

| Thứ | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Học về IPv4/CIDR, VPC, subnet, lập kế hoạch địa chỉ và Availability Zone | 10/10/2026 | 10/10/2026 | https://000003.awsfcaj.com/1-introduce/1.1-subnets/, https://000003.awsfcaj.com/3-prerequisite/3.1-createvpc/, https://000092.awsfcaj.com/3-vpcs/ |
| 3 | - Học về route table, local route, Internet Gateway và NAT Gateway | 12/10/2026 | 12/10/2026 | https://000003.awsfcaj.com/1-introduce/1.2-routetable/, https://000003.awsfcaj.com/1-introduce/1.3-internetgateway/, https://000003.awsfcaj.com/1-introduce/1.4-natgateway/ |
| 4 | - Học về việc một subnet là public hay private do định tuyến quyết định, chứ không phải do tên gọi | 13/10/2026 | 13/10/2026 | https://000092.awsfcaj.com/3-vpcs/, https://000003.awsfcaj.com/2-firewallinvpc/2.3-vpc-resource-map/ |
| 5 | - Học về Security Group có trạng thái và Network ACL không có trạng thái | 14/10/2026 | 14/10/2026 | https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/, https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/ |
| 6 | - Học về VPC Endpoint: S3 Gateway Endpoint và Interface Endpoint, hành vi DNS, kết nối và chi phí | 15/10/2026 | 15/10/2026 | https://000111.awsfcaj.com/3-s3-vpc/, https://000111.awsfcaj.com/4-s3-onprem/4.2-create-interface-enpoint/, https://000111.awsfcaj.com/5-policy/ |

Tuần này tập trung vào lý thuyết. Các liên kết tài liệu tham khảo trỏ tới phần giải thích khái niệm của từng lab FCJ; các bước thực hành được đọc để hiểu quy trình thay vì thực thi.

## Kết quả đạt được trong tuần 5

- Hoàn thành bảng IP plan và vẽ sơ đồ VPC hai AZ với subnet public và private.
- Giải thích được luồng packet từ EC2 tới S3 qua Gateway Endpoint, bao gồm chỗ DNS phân giải endpoint.
- So sánh Security Group với Network ACL và ghi lại mỗi loại xử lý traffic trả về như thế nào.
- Giải thích điều gì thực sự làm một subnet trở thành public: có route tới Internet Gateway, chứ không phải tên hay dải CIDR.
- Mô tả được đường đi traffic của subnet public và subnet private, và giải thích vì sao subnet private không nhận được traffic inbound trực tiếp từ internet.
- Xác định được khi nào VPC Endpoint có thể thay thế NAT Gateway và chi phí của cả hai trường hợp.
- Xem lại vai trò của Network ACL như lớp lọc thứ hai ở cấp subnet, không có trạng thái.


## Lệnh cơ bản để đọc hiểu

Các lệnh dưới đây nhằm để nhận biết cú pháp và mục đích; không cần chạy nếu chưa có môi trường và quyền phù hợp.

```bash
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-route-tables
aws ec2 describe-vpc-endpoints
```

## Câu hỏi tự kiểm tra

- Điều gì làm một subnet trở thành public?
- Security Group và Network ACL xử lý traffic khác nhau như thế nào?
- Khi nào VPC Endpoint giúp tránh được NAT Gateway?
- Vì sao Network ACL cần quy tắc tường minh cho traffic trả về?

## Nguồn học

- [Lab 3 - Networking Essentials with Amazon VPC](https://000003.awsfcaj.com/1-introduce/)
- [Lab 3 - Firewall in VPC](https://000003.awsfcaj.com/2-firewallinvpc/)
- [Lab 92 - VPC Components Deep Dive](https://000092.awsfcaj.com/3-vpcs/)
- [Lab 92 - VPC Endpoints for AWS Services](https://000092.awsfcaj.com/6-vpcendpointaws/)
- [Lab 111 - Access S3 from a VPC](https://000111.awsfcaj.com/3-s3-vpc/)
- [Lab 111 - VPC Endpoint Policies](https://000111.awsfcaj.com/5-policy/)

Các lab trên là tài liệu chính thức của FCJ; phần lý thuyết được ưu tiên đọc trước khi thực hành.

