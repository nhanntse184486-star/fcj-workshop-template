---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
draft: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Rà soát luồng AI tại Edge.
* Rà soát tệp cảnh báo MP3 tiếng Việt.
* Tìm hiểu Edge Watchdog.
* Rà soát data/driver_events.json.
* Rà soát kịch bản hoạt động offline.

### Các công việc cần triển khai trong tuần này:

Bảng giữ lịch đã ghi trong Worklog trước dưới dạng mốc kế hoạch; ngày hoàn thành thực tế theo từng ngày chưa được ghi nhận riêng. Nội dung kỹ thuật trình bày dự án chung và phần rà soát tài liệu của tôi.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát luồng AI tại Edge.<br>- tìm hiểu EAR, MAR và Head Pose.<br>- phân tích ngưỡng theo thời gian.<br>- phân biệt cảnh báo tại chỗ và đồng bộ cloud. | 09/11/2026 | 09/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.3-s3-vpc/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://fastapi.tiangolo.com/> |
| 3 | - Rà soát tệp cảnh báo MP3 tiếng Việt.<br>- tìm hiểu tích hợp âm thanh Base64.<br>- phân tích cơ chế kích hoạt và dừng cảnh báo.<br>- xem xét quyền phát âm thanh của trình duyệt. | 10/11/2026 | 10/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.3-s3-vpc/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://fastapi.tiangolo.com/> |
| 4 | - Tìm hiểu Edge Watchdog.<br>- xác định tình huống webcam mất kết nối.<br>- xem xét trạng thái FastAPI cục bộ.<br>- ghi nhận các trường hợp xử lý lỗi. | 11/11/2026 | 11/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.3-s3-vpc/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://fastapi.tiangolo.com/> |
| 5 | - Rà soát data/driver_events.json.<br>- phân biệt sự kiện đã và chưa đồng bộ.<br>- tìm hiểu ERR-08 và retry nền.<br>- xem xét cơ chế chỉ lưu metadata. | 12/11/2026 | 12/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.3-s3-vpc/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://fastapi.tiangolo.com/> |
| 6 | - Rà soát kịch bản hoạt động offline.<br>- phân tích luồng đồng bộ khi có mạng trở lại.<br>- ghi nhận yêu cầu quyền riêng tư.<br>- tổng hợp quy trình Edge AI. | 13/11/2026 | 13/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.3-s3-vpc/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://fastapi.tiangolo.com/> |

### Kết quả tuần 6:

* Thiết kế nhóm kết hợp cảnh báo giọng nói tiếng Việt với suy luận AI cục bộ và Edge Watchdog.
* Hàng đợi offline trong tài liệu tách cảnh báo tức thời khỏi quá trình gửi dữ liệu lên cloud.
* Báo cáo giải thích lý do không truyền khung hình camera lên AWS.
