---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
draft: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Hoàn thiện thiết kế metadata.
* Nghiên cứu cơ chế buffer, retry và chống trùng.
* Thiết kế API tiếp nhận sự kiện.
* Xác định phương án lưu trữ và truy vấn DynamoDB.
* Chuẩn bị kiểm thử tích hợp.

### Các công việc cần triển khai trong tuần này:

Lịch trong bảng được phân bổ theo kế hoạch tại Proposal; ngày hoàn thành là mốc dự kiến, không phải xác nhận công việc đã hoàn tất.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát luồng phân tích trạng thái theo thời gian.<br>- Xác định các trường metadata gồm event_id, device_id, loại sự kiện và thời gian.<br>- Phân biệt dữ liệu đặc trưng với hình ảnh thô.<br>- Xác định cách biểu diễn thời lượng sự kiện. | 23/11/2026 | 23/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/> |
| 3 | - Thiết kế định danh ổn định cho mỗi sự kiện.<br>- Nghiên cứu Local Event Buffer và lưu metadata chưa đồng bộ.<br>- Đề xuất retry có giới hạn và backoff.<br>- Phân tích tình huống gián đoạn mạng và gửi lại. | 24/11/2026 | 24/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/> |
| 4 | - Thiết kế POST /events trên HTTP API.<br>- Xác định trách nhiệm kiểm tra dữ liệu của Lambda Event Writer.<br>- Nghiên cứu cấu trúc phản hồi và mã trạng thái HTTP.<br>- Xác định yêu cầu xác thực thiết bị gửi dữ liệu. | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/apigateway/><br><https://docs.aws.amazon.com/lambda/> |
| 5 | - Nghiên cứu thiết kế bảng DynamoDB theo event_id.<br>- Tìm hiểu Conditional PutItem để tránh tạo bản ghi trùng.<br>- Phân tích cách nhận biết sự kiện đã được đồng bộ.<br>- Rà soát chỉ mục dự kiến cho truy vấn theo phạm vi thiết bị và thời gian. | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/> |
| 6 | - Thiết kế GET /events và Lambda Event Reader.<br>- Xác định yêu cầu phân trang và giới hạn phạm vi truy vấn.<br>- Tổng hợp luồng Edge AI đến API và cơ sở dữ liệu.<br>- Lập danh sách kiểm thử tích hợp và đồng bộ còn cần thực hiện. | 27/11/2026 | 27/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/apigateway/><br><https://docs.aws.amazon.com/amazondynamodb/> |

### Kết quả đạt được tuần 8:

* Xác định cấu trúc metadata và định danh sự kiện dự kiến.
* Hoàn thiện thiết kế backend gồm HTTP API, Lambda Writer/Reader và DynamoDB.
* Xác định hướng xử lý trùng lặp và mất mạng.
* Xác định phạm vi kiểm thử xác thực, truy vấn và đồng bộ.
* Triển khai cloud đầu cuối và cơ chế retry vẫn cần được xác nhận.
