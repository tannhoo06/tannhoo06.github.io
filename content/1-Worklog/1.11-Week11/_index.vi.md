---
title: "Tuần 11: Ownword: chạy ứng dụng, CloudFront, sao lưu và kiểm chứng"
date: 2026-11-13
weight: 11
description: "23/11-29/11/2026"
chapter: false
pre: " <b>1.11.</b> "
---

23/11-29/11/2026

## Mục tiêu tuần 11

- Chạy Ownword và public qua CloudFront và AWS WAF.
- Sao lưu database lên S3, cảnh báo khi bản sao lưu bị cũ và kiểm chứng hệ thống.

## Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Chuẩn bị thông tin xác thực cho các nhà cung cấp model (Amazon Bedrock và OpenRouter), chỉ lưu key trên server<br>- Build và chạy ứng dụng kết nối RDS<br>- Chạy migration database và kiểm tra log ứng dụng | 23/11/2026 | 23/11/2026 | [Workshop 5.5 bước 3–4](../../5-workshop/5.5-auth/#launch-app) |
| 3 | - Yêu cầu chứng chỉ ACM cho tên miền public<br>- Tạo CloudFront distribution đứng trước origin Caddy<br>- Gắn web ACL của AWS WAF và kiểm tra URL public | 24/11/2026 | 24/11/2026 | [Workshop 5.5 bước 5](../../5-workshop/5.5-auth/) |
| 4 | - Tạo S3 bucket private cho bản sao lưu, bucket lưu access log và một định danh riêng cho việc sao lưu<br>- Kiểm tra bản sao trên S3<br>- Khôi phục bản export vào một container PostgreSQL tách biệt | 25/11/2026 | 25/11/2026 | [Workshop 5.6 bước 1–3](../../5-workshop/5.6-operations/) |
| 5 | - Gửi metric `BackupFresh` mỗi giờ<br>- Tạo CloudWatch alarm và SNS topic được mã hóa bằng KMS<br>- Kiểm tra email cảnh báo có đến | 26/11/2026 | 26/11/2026 | [Workshop 5.6 bước 4–5](../../5-workshop/5.6-operations/) |
| 6 | - Chạy các bước kiểm chứng:<br>&emsp;+ Request hợp lệ được lưu vào database<br>&emsp;+ Kiểm tra CloudWatch Logs<br>&emsp;+ Request không hợp lệ bị từ chối<br>- Ước tính chi phí hằng tháng bằng AWS Pricing Calculator | 27/11/2026 | 27/11/2026 | [Workshop 5.7 Kiểm chứng](../../5-workshop/5.7-verification/) |

## Kết quả đạt được tuần 11

- Chạy được Ownword trên Lightsail, kết nối với RDS private.
- Public ứng dụng qua CloudFront với chứng chỉ ACM và web ACL của AWS WAF.
- Thiết lập export PostgreSQL hằng ngày lên S3 bucket private có mã hóa và thử khôi phục thành công vào database tách biệt.
- Cấu hình CloudWatch alarm `BackupFresh` gửi email cho người vận hành qua SNS topic được mã hóa bằng KMS.
- Vượt qua các bước kiểm chứng cho request hợp lệ, ghi log và request không hợp lệ, đồng thời ước tính chi phí hằng tháng cho bản pilot.
