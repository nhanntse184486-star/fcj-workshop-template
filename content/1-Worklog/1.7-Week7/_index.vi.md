---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
draft: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Rà soát kiến trúc serverless tại Singapore.
* Tìm hiểu bảng DriverMonitoringEvents.
* Rà soát DriverEventWriter bằng Python 3.12.
* Rà soát DriverEventReader.
* Tìm hiểu execution role của Lambda.

### Các công việc cần triển khai trong tuần này:

Bảng giữ lịch đã ghi trong Worklog trước dưới dạng mốc kế hoạch; ngày hoàn thành thực tế theo từng ngày chưa được ghi nhận riêng. Nội dung kỹ thuật trình bày dự án chung và phần rà soát tài liệu của tôi.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát kiến trúc serverless tại Singapore.<br>- tìm hiểu DynamoDB On-Demand.<br>- xác định khóa driver_id và timestamp.<br>- xem xét cấu trúc metadata sự kiện. | 16/11/2026 | 16/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/amazondynamodb/><br><https://docs.aws.amazon.com/lambda/> |
| 3 | - Tìm hiểu bảng DriverMonitoringEvents.<br>- rà soát partition key và sort key.<br>- phân tích các kiểu truy vấn sự kiện.<br>- ghi nhận yêu cầu lưu trữ. | 17/11/2026 | 17/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/amazondynamodb/><br><https://docs.aws.amazon.com/lambda/> |
| 4 | - Rà soát DriverEventWriter bằng Python 3.12.<br>- phân tích kiểm tra payload.<br>- tìm hiểu chuyển số sang Decimal.<br>- nghiên cứu thao tác ghi DynamoDB. | 18/11/2026 | 18/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/amazondynamodb/><br><https://docs.aws.amazon.com/lambda/> |
| 5 | - Rà soát DriverEventReader.<br>- phân tích truy vấn lịch sử.<br>- tìm hiểu chuyển đổi dữ liệu phản hồi.<br>- xem xét xử lý lỗi. | 19/11/2026 | 19/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/amazondynamodb/><br><https://docs.aws.amazon.com/lambda/> |
| 6 | - Tìm hiểu execution role của Lambda.<br>- phân biệt quyền của writer và reader.<br>- rà soát quyền ghi log CloudWatch.<br>- ghi nhận thiết kế Least Privilege. | 20/11/2026 | 20/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/amazondynamodb/><br><https://docs.aws.amazon.com/lambda/> |

### Kết quả tuần 7:

* Kiến trúc nhóm xác định khóa ghép DynamoDB và hai hàm Lambda writer/reader riêng biệt.
* Workshop mô tả cấu hình cơ sở dữ liệu, xử lý serverless và IAM.
* Tôi có thể giải thích sự phân tách giữa tiếp nhận sự kiện và truy vấn lịch sử.
