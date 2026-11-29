---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
draft: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Phân tích bài toán và giới hạn nguyên mẫu.
* Lựa chọn kiến trúc Edge AI kết hợp AWS.
* Xác định các đặc trưng khuôn mặt và phương pháp phân tích theo thời gian.
* Thiết kế luồng metadata, backend serverless và Dashboard.
* Xác định yêu cầu bảo mật, giám sát và đồng bộ.

### Các công việc cần triển khai trong tuần này:

Lịch trong bảng được phân bổ theo kế hoạch tại Proposal; ngày hoàn thành là mốc dự kiến, không phải xác nhận công việc đã hoàn tất.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Phân tích dấu hiệu nhắm mắt kéo dài, ngáp và thay đổi hướng đầu.<br>- Xác định phạm vi phát hiện buồn ngủ và mất tập trung.<br>- Phân biệt sự kiện ứng viên với kết luận về trạng thái tài xế.<br>- Xác định giới hạn của nguyên mẫu nghiên cứu. | 09/11/2026 | 09/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/> |
| 3 | - So sánh xử lý video tại thiết bị và trên cloud.<br>- Phân tích độ trễ, băng thông và quyền riêng tư.<br>- Lựa chọn chỉ gửi metadata thay vì video thô.<br>- Xác định yêu cầu duy trì phân tích cục bộ khi mất mạng. | 10/11/2026 | 10/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/> |
| 4 | - Thiết kế luồng webcam, OpenCV và MediaPipe.<br>- Xác định vai trò của EAR, MAR, Head Pose và Gaze Direction thử nghiệm.<br>- Xây dựng hướng phân tích đặc trưng theo thời gian.<br>- Xác định nhu cầu ghi dữ liệu CSV phục vụ đánh giá. | 11/11/2026 | 11/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.opencv.org/4.x/><br><https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker> |
| 5 | - Thiết kế kiến trúc API Gateway HTTP API.<br>- Phân chia Lambda Event Writer và Event Reader.<br>- Xác định vai trò của DynamoDB trong lưu trữ sự kiện.<br>- Phác thảo luồng truy vấn lịch sử trên Dashboard. | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/apigateway/><br><https://docs.aws.amazon.com/lambda/><br><https://docs.aws.amazon.com/amazondynamodb/> |
| 6 | - Rà soát yêu cầu xác thực và phân quyền.<br>- Xác định yêu cầu đồng bộ và chống ghi trùng sự kiện.<br>- Đề xuất giám sát bằng CloudWatch và quản lý quyền với IAM.<br>- Tổng hợp luồng dữ liệu và sơ đồ kiến trúc dự án. | 13/11/2026 | 13/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/wellarchitected/> |

### Kết quả đạt được tuần 6:

* Xác định phạm vi nguyên mẫu phát hiện dấu hiệu buồn ngủ và mất tập trung.
* Định hình kiến trúc Edge AI kết hợp AWS Cloud.
* Xác định xử lý video cục bộ và truyền metadata.
* Phân chia chức năng backend và Dashboard.
* Tổng hợp các yêu cầu về quyền riêng tư, xác thực và giám sát.
