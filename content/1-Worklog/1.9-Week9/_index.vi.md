---
title: "Worklog Tuần 9"
date: 2026-11-25
weight: 9
chapter: false
draft: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Lập kế hoạch xác thực Cognito và JWT.
* Thiết kế luồng truy vấn và giao diện Dashboard.
* Nghiên cứu S3 private và CloudFront OAC.
* Rà soát quyền IAM và giám sát CloudWatch.
* Chuẩn bị kiểm thử bảo mật.

### Các công việc cần triển khai trong tuần này:

Lịch trong bảng được phân bổ theo kế hoạch tại Proposal; ngày hoàn thành là mốc dự kiến, không phải xác nhận công việc đã hoàn tất.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon Cognito User Pool và luồng đăng nhập.<br>- Xác định cách cấp và sử dụng JWT.<br>- Lập kế hoạch cấu hình JWT authorizer trên API Gateway.<br>- Phân biệt xác thực danh tính và kiểm tra quyền đối với dữ liệu. | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/cognito/><br><https://docs.aws.amazon.com/apigateway/> |
| 3 | - Thiết kế kết nối Dashboard với GET /events.<br>- Xác định cách truyền token qua HTTPS.<br>- Lập kế hoạch xử lý phản hồi, phân trang và lỗi truy cập.<br>- Xác định cách giới hạn lịch sử theo phạm vi được phép. | 01/12/2026 | 01/12/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/apigateway/> |
| 4 | - Thiết kế giao diện hiển thị lịch sử sự kiện.<br>- Xác định các trường thời gian, loại sự kiện và thời lượng.<br>- Xem xét trạng thái không có dữ liệu và lỗi kết nối.<br>- Chuẩn bị luồng kiểm thử giao diện bằng dữ liệu mẫu. | 02/12/2026 | 02/12/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/> |
| 5 | - Lập kế hoạch lưu frontend trên S3 private.<br>- Nghiên cứu CloudFront Origin Access Control.<br>- Xác định cách phân phối frontend qua HTTPS.<br>- Rà soát Block Public Access và quyền truy cập origin. | 03/12/2026 | 03/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/> |
| 6 | - Rà soát IAM theo nguyên tắc Least Privilege.<br>- Xác định log, metrics và cảnh báo CloudWatch.<br>- Nghiên cứu CloudTrail và AWS Budgets.<br>- Lập kế hoạch kiểm thử quyền truy cập và ghi log không chứa dữ liệu nhạy cảm. | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/iam/><br><https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/><br><https://docs.aws.amazon.com/awscloudtrail/> |

### Kết quả dự kiến tuần 9:

* Luồng đăng nhập Cognito và JWT được cấu hình và kiểm thử theo phạm vi được phép.
* Dashboard có phương án truy vấn và hiển thị lịch sử sự kiện.
* Frontend được phân phối qua S3 private và CloudFront OAC.
* Quyền IAM và giám sát CloudWatch được rà soát.
* Kết quả thực tế được ghi nhận sau kiểm thử.
