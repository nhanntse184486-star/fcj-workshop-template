---
title: "Worklog Tuần 9"
date: 2026-11-25
weight: 9
chapter: false
draft: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Rà soát cấu trúc frontend React 19 và Vite.
* Rà soát lưu trữ trên S3 private.
* Tìm hiểu phân phối qua CloudFront HTTPS.
* Rà soát Dashboard và Cloud Sync.
* Rà soát xu hướng theo tuần và phân bố vi phạm.

### Các công việc cần triển khai trong tuần này:

Các ngày trong bảng là mốc kế hoạch đã ghi nhận, không phải ngày xác nhận hoàn thành thực tế. Nội dung kỹ thuật tập trung vào dự án nhóm và việc rà soát tài liệu.

| Thứ | Công việc | Ngày bắt đầu dự kiến | Hạn hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát cấu trúc frontend React 19 và Vite.<br>- tìm hiểu npm run build.<br>- xác định gói dist.<br>- xem xét cấu hình production. | 30/11/2026 | 30/11/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/><br><https://vite.dev/> |
| 3 | - Rà soát lưu trữ trên S3 private.<br>- xác định tài nguyên tĩnh.<br>- tìm hiểu Block Public Access.<br>- xem xét quyền origin của CloudFront OAC. | 01/12/2026 | 01/12/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/><br><https://vite.dev/> |
| 4 | - Tìm hiểu phân phối qua CloudFront HTTPS.<br>- xem xét chuyển hướng HTTP sang HTTPS.<br>- rà soát yêu cầu secure context của webcam.<br>- xác định điều kiện truy cập demo. | 02/12/2026 | 02/12/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/><br><https://vite.dev/> |
| 5 | - Rà soát Dashboard và Cloud Sync.<br>- phân tích GET /events.<br>- tìm hiểu bộ lọc Event History và xuất CSV/JSON.<br>- xem xét trạng thái lỗi và không có dữ liệu. | 03/12/2026 | 03/12/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/><br><https://vite.dev/> |
| 6 | - Rà soát xu hướng theo tuần và phân bố vi phạm.<br>- tìm hiểu biểu đồ rủi ro theo giờ.<br>- đối chiếu luồng dữ liệu frontend và backend.<br>- tổng hợp hướng dẫn hosting trong Workshop. | 04/12/2026 | 04/12/2026 | <https://nhanntse184486-star.github.io/fcj-workshop-template/5-workshop/5.4-s3-onprem/><br><https://nhanntse184486-star.github.io/fcj-workshop-template/2-proposal/><br><https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/><br><https://vite.dev/> |

### Tình trạng dự án và báo cáo tại ngày 30/11/2026:

* Workshop của nhóm mô tả lưu trữ React trên S3 và phân phối HTTPS qua CloudFront OAC.
* Nhóm đã cung cấp địa chỉ demo chung và mô tả các chức năng Dashboard, Event History và Analytics.
* Tôi tổng hợp quy trình hosting và telemetry trong báo cáo song ngữ.
