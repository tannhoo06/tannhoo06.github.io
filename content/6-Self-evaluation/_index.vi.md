---
title: "Tự đánh giá"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b>6.</b> "
---

Từ 14/09 đến 14/12/2026, mình tham gia kỳ thực tập First Cloud AI Journey với tư cách thành viên Gi Group. Tám tuần đầu mình xây nền tảng AWS qua các bài lab trên Cloud Journey, từ IAM, VPC đến RDS, Lightsail, CloudFront, Cognito và sao lưu. Bốn tuần cuối mình áp dụng những gì đã học vào Ownword, ứng dụng học từ vựng và luyện viết tiếng Anh của nhóm. Mình tự triển khai lại toàn bộ hệ thống trên tài khoản lab của mình, tham gia kiểm thử luồng đăng nhập, sao lưu và giám sát, đồng thời viết phần của mình trong báo cáo song ngữ này.

## Bảng tự đánh giá

| STT | Tiêu chí | Nội dung tự đánh giá | Tốt | Khá | Trung bình |
| ---: | --- | --- | :---: | :---: | :---: |
| 1 | Kiến thức chuyên môn | Hiểu các dịch vụ AWS, khái niệm và thời điểm nên dùng | ✅ | ⬜ | ⬜ |
| 2 | Khả năng tự học & nghiên cứu | Tìm tài liệu và nâng cao kiến thức khi gặp vướng mắc | ⬜ | ✅ | ⬜ |
| 3 | Tính chủ động trong công việc | Nhận ra thiếu sót, đề xuất thay đổi và hỗ trợ chủ động | ⬜ | ✅ | ⬜ |
| 4 | Kỷ luật & tuân thủ quy định | Đảm bảo tiến độ, tuân thủ quy định và bám sát kế hoạch | ⬜ | ✅ | ⬜ |
| 5 | Kỹ năng giao tiếp | Chia sẻ tiến độ rõ ràng, lắng nghe và báo sớm vấn đề | ✅ | ⬜ | ⬜ |
| 6 | Làm việc nhóm | Phối hợp với Gi Group và hỗ trợ các thành viên khi cần | ✅ | ⬜ | ⬜ |
| 7 | Năng lực giải quyết vấn đề | Phân tích lỗi, thử khắc phục và chọn hướng xử lý tiếp theo | ⬜ | ✅ | ⬜ |
| 8 | Đóng góp cho Workshop | Tái tạo lab, kiểm thử Ownword và ghi lại bằng chứng | ✅ | ⬜ | ⬜ |

Mình chấm **Tốt** ở bốn tiêu chí có bằng chứng rõ ràng. Mình giải thích được các dịch vụ AWS đã học và khi nào nên dùng, giao tiếp tiến độ rõ ràng, làm việc hiệu quả với Gi Group và góp phần vào lab cùng báo cáo. Mình chấm **Khá** ở bốn tiêu chí còn lại vì biết mình vẫn còn dư địa để tiến bộ: học và nghiên cứu hiệu quả hơn, chủ động hơn, duy trì kỷ luật khi có nhiều ưu tiên cạnh tranh và chẩn đoán các vấn đề phức tạp nhanh hơn.

## Phần đóng góp của mình trong dự án Ownword

- **Triển khai lại toàn bộ hệ thống.** Mình làm theo bài workshop trên tài khoản AWS của mình: Lightsail host, RDS PostgreSQL private kết nối qua VPC peering, đăng nhập Cognito với Google, và CloudFront kèm AWS WAF đứng trước ứng dụng. Mỗi khi một bước chưa rõ hoặc bị lỗi, mình ghi lại chuyện gì đã xảy ra và cách xử lý, để hướng dẫn được kiểm chứng trên một tài khoản mới hoàn toàn.
- **Kiểm thử đăng nhập, sao lưu và giám sát.** Mình thử đăng nhập bằng email, mật khẩu và bằng Google, kể cả trường hợp tài khoản đã có liên kết với Google mà vẫn giữ được WordBoard. Mình cũng kiểm tra bản export hằng ngày đã lên S3, khôi phục thử vào một container PostgreSQL tách biệt và xác nhận alarm `BackupFresh` gửi được email qua SNS.
- **Kiểm chứng, chi phí và tài liệu.** Mình chạy các bước kiểm chứng cho request hợp lệ, request không hợp lệ và CloudWatch Logs, cùng xem lại bảng ước tính chi phí hằng tháng và đảm bảo tài nguyên lab được dọn sạch. Mình cũng tự viết worklog, bài viết sự kiện và phần chia sẻ trong báo cáo này bằng cả tiếng Anh và tiếng Việt.

## Những điểm cần cải thiện

- **Hỏi sớm hơn.** Khi bị kẹt, chẳng hạn với lỗi `AccessDenied` lúc đẩy bản sao lưu lên S3, mình thường tự thử quá lâu. Lần sau mình sẽ đặt giới hạn thời gian, ghi lại những gì đã thử rồi mới hỏi đồng đội hoặc mentor với đầy đủ thông tin đó.
- **Hiểu cả code ứng dụng, không chỉ hạ tầng.** Giờ mình đã quen với AWS console và CLI, nhưng còn hiểu chưa nhiều về cách ứng dụng Next.js quản lý phiên đăng nhập và gọi Bedrock. Mình muốn tự đọc và thử phần code đó để có thể lần theo một lỗi từ trình duyệt xuống tận cơ sở dữ liệu.
- **Ghi chép ngay khi làm.** Một số mục worklog mình viết lại sau khi làm xong. Mình muốn ghi lệnh, lỗi và ảnh chụp ngay trong lúc làm để báo cáo chính xác hơn và đỡ mất thời gian vào cuối kỳ.
