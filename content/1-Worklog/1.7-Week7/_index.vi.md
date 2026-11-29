---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
draft: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Chuẩn bị pipeline webcam và OpenCV.
* Tích hợp MediaPipe Face Mesh.
* Trích xuất EAR, MAR và Head Pose.
* Khảo sát Gaze Direction như đặc trưng thử nghiệm.
* Nghiên cứu dữ liệu CSV và quy tắc theo thời gian.

### Các công việc cần triển khai trong tuần này:

Lịch trong bảng được phân bổ theo kế hoạch tại Proposal; ngày hoàn thành là mốc dự kiến, không phải xác nhận công việc đã hoàn tất.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chuẩn bị môi trường Python và thư viện OpenCV.<br>- Thiết lập luồng đọc khung hình webcam.<br>- Tìm hiểu cách xử lý kích thước và màu sắc khung hình.<br>- Xác định dữ liệu đầu vào phục vụ nhận diện khuôn mặt. | 16/11/2026 | 16/11/2026 | <https://docs.opencv.org/4.x/> |
| 3 | - Tích hợp MediaPipe Face Mesh.<br>- Tìm hiểu cấu trúc 478 điểm đặc trưng khuôn mặt trong pipeline.<br>- Xác định nhóm điểm vùng mắt và miệng.<br>- Rà soát cách xử lý trường hợp không nhận diện được khuôn mặt. | 17/11/2026 | 17/11/2026 | <https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/> |
| 4 | - Nghiên cứu cách tính Eye Aspect Ratio (EAR).<br>- Nghiên cứu Mouth Aspect Ratio (MAR).<br>- Trích xuất đặc trưng liên quan nhắm mắt và ngáp.<br>- Xem xét sự biến động theo từng người và điều kiện quan sát. | 18/11/2026 | 18/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/> |
| 5 | - Nghiên cứu Head Pose để mô tả hướng đầu.<br>- Xác định Gaze Direction là đặc trưng thử nghiệm.<br>- Phân tích ảnh hưởng của góc quay và ánh sáng.<br>- Rà soát giới hạn của nhận diện dựa trên hình ảnh. | 19/11/2026 | 19/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/> |
| 6 | - Tổng hợp đặc trưng theo chuỗi thời gian.<br>- Nghiên cứu phân tích dữ liệu CSV.<br>- Xây dựng hướng tiếp cận rule-based cho sự kiện ứng viên.<br>- Xác định nhu cầu hiệu chỉnh ngưỡng và đánh giá với dữ liệu gán nhãn. | 20/11/2026 | 20/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/> |

### Kết quả đạt được tuần 7:

* Phát triển pipeline webcam và trích xuất đặc trưng khuôn mặt theo trạng thái được ghi nhận trong Proposal.
* Sử dụng OpenCV và MediaPipe Face Mesh.
* Trích xuất EAR, MAR và Head Pose.
* Xác định Gaze Direction vẫn ở mức thử nghiệm.
* Định hình phương pháp rule-based và CSV cần tiếp tục hiệu chỉnh.
