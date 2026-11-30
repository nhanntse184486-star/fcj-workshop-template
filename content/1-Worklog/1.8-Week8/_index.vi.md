---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
draft: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Rà soát cấu hình HTTP API.
* Tìm hiểu cấu hình CORS.
* Rà soát đăng ký và đăng nhập ứng dụng.
* Rà soát khôi phục mật khẩu bằng OTP 6 chữ số qua Gmail SMTP.
* Phân tích đồng bộ metadata qua HTTP API.

### Các công việc cần triển khai trong tuần này:

Bảng giữ lịch đã ghi trong Worklog trước dưới dạng mốc kế hoạch; ngày hoàn thành thực tế theo từng ngày chưa được ghi nhận riêng. Nội dung kỹ thuật trình bày dự án chung và phần rà soát tài liệu của tôi.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát cấu hình HTTP API.<br>- xác định POST /events và GET /events.<br>- tìm hiểu tích hợp Lambda.<br>- phân tích luồng request và response. | 23/11/2026 | 23/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |
| 3 | - Tìm hiểu cấu hình CORS.<br>- xem xét GET, POST và OPTIONS.<br>- rà soát origin và header được phép.<br>- phân tích lỗi tích hợp trình duyệt. | 24/11/2026 | 24/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |
| 4 | - Rà soát đăng ký và đăng nhập ứng dụng.<br>- tìm hiểu băm thông tin xác thực SHA-256 theo thiết kế.<br>- xem xét quản lý phiên.<br>- phân biệt xác thực và phân quyền. | 25/11/2026 | 25/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |
| 5 | - Rà soát khôi phục mật khẩu bằng OTP 6 chữ số qua Gmail SMTP.<br>- tìm hiểu đồng bộ tài khoản với DynamoDB theo tài liệu.<br>- xác định yêu cầu bảo vệ bí mật SMTP.<br>- xem xét thời hạn OTP và chống lạm dụng. | 26/11/2026 | 26/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |
| 6 | - Phân tích đồng bộ metadata qua HTTP API.<br>- xem xét kết nối lại và retry.<br>- rà soát xử lý lỗi API.<br>- tổng hợp tài liệu tích hợp. | 27/11/2026 | 27/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |

### Kết quả tuần 8:

* Proposal hiện tại của nhóm mô tả các route HTTP API, CORS và xác thực tại tầng ứng dụng thay cho thiết kế Cognito/JWT trước đây.
* Cơ chế khôi phục mật khẩu trong tài liệu sử dụng Gmail SMTP OTP.
* Lưu trữ mật khẩu và kiểm soát truy cập phía máy chủ vẫn là các nội dung cần rà soát bảo mật.
