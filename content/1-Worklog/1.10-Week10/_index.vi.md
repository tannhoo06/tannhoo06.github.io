---
title: "Tuần 10: Ownword: Lightsail, RDS private và đăng nhập bằng Cognito"
date: 2026-11-13
weight: 10
description: "16/11-22/11/2026"
chapter: false
pre: " <b>1.10.</b> "
---

16/11-22/11/2026

## Mục tiêu tuần 10

- Dựng lớp hosting của Ownword trên Amazon Lightsail với cơ sở dữ liệu RDS PostgreSQL private, có mã hóa.
- Cấu hình đăng nhập bằng email và Google với Amazon Cognito.

## Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Tạo Lightsail host ở Singapore<br>- Gắn static IP và tạo bản ghi DNS cho origin<br>- Bật VPC peering cho Lightsail | 16/11/2026 | 16/11/2026 | [Workshop 5.4 bước 1](../../5-workshop/5.4-deploy/) |
| 3 | - Tạo PostgreSQL instance private:<br>&emsp;+ Single-AZ, có mã hóa, nằm trong private subnet<br>&emsp;+ Security Group chỉ mở port 5432 cho IP private của Lightsail<br>- Kiểm tra kết nối với TLS `verify-full` | 17/11/2026 | 17/11/2026 | [Workshop 5.4 bước 2](../../5-workshop/5.4-deploy/) |
| 4 | - Chuyển mã nguồn lên host<br>- Cài đặt ban đầu cho Ubuntu: Docker, Caddy, firewall<br>- Tạo tài khoản ứng dụng và một tài khoản backup chỉ đọc riêng trong PostgreSQL | 18/11/2026 | 18/11/2026 | [Workshop 5.4 bước 3-4](../../5-workshop/5.4-deploy/) |
| 5 | - Tạo Cognito user pool và public app client<br>- Cấu hình callback URL và PKCE<br>- Cấu hình Google làm identity provider | 19/11/2026 | 19/11/2026 | [Workshop 5.5 bước 1-2](../../5-workshop/5.5-auth/) |
| 6 | - Triển khai Lambda Pre sign-up để liên kết tài khoản Google đã xác minh với tài khoản có sẵn<br>- Thử đăng nhập bằng tài khoản mới và tài khoản đã có<br>- Viết và đăng ba bài blog về AWS (17-19/11) | 20/11/2026 | 20/11/2026 | [Workshop 5.5 bước 2](../../5-workshop/5.5-auth/)<br>[Các bài blog của mình](../../3-blogsposted/) |

## Kết quả đạt được tuần 10

- Triển khai Lightsail host có static IP, DNS cho origin và peering với VPC chứa RDS.
- Tạo RDS PostgreSQL private có mã hóa, chỉ nhận kết nối từ IP private /32 của Lightsail host, với tài khoản riêng cho ứng dụng và cho sao lưu.
- Thiết lập Cognito user pool cho phép đăng nhập bằng email, mật khẩu và Google, dùng luồng OAuth code có PKCE.
- Triển khai Lambda Pre sign-up để người học đã có tài khoản khi đăng nhập bằng Google vẫn giữ được WordBoard.
- Đăng ba bài blog về Savings Plans, Session Manager và web tĩnh với CloudFront + OAC.
