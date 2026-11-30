---
title: "Tự đánh giá"
date: 2026-11-25
weight: 6
chapter: false
pre: " <b> 6. </b> "
draft: false
---

## 1. Nhìn lại quá trình thực tập

Qua 10 tuần được ghi nhận trong báo cáo **First Cloud AI Journey (FCAJ)**, tôi có cái nhìn rộng hơn về trí tuệ nhân tạo: từ việc tìm hiểu mô hình nhận diện đến cách xây dựng một ứng dụng hoàn chỉnh. Là sinh viên Công nghệ thông tin theo định hướng AI tại Đại học FPT, tôi đặc biệt quan tâm đến cách một hệ thống thông minh phục vụ người dùng trong những điều kiện thực tế về kết nối mạng, bảo mật và chi phí vận hành.

Dự án nhóm **Driver Drowsiness & Distraction Detection – Hệ thống phát hiện tài xế buồn ngủ và mất tập trung** là bối cảnh để tôi tiếp cận những vấn đề này. Giải pháp chung kết hợp thị giác máy tính tại thiết bị biên với AWS Cloud: thành phần Edge phân tích đặc trưng khuôn mặt bằng OpenCV, MediaPipe và MobileNetV3-Small; tầng Cloud tiếp nhận metadata sự kiện qua API Gateway và Lambda, lưu bản ghi trong DynamoDB, đồng thời hỗ trợ Dashboard React được phân phối qua S3 và CloudFront. CloudWatch và IAM là nền tảng quan trọng cho giám sát và kiểm soát quyền truy cập.

Trong báo cáo này, tôi tập trung vào việc hiểu sự phối hợp giữa các thành phần, tổng hợp tài liệu kỹ thuật của nhóm và duy trì website thực tập song ngữ. Kiến trúc dự án là kết quả chung của các thành viên, không phải toàn bộ công việc do một cá nhân thực hiện. Nhật ký theo tuần, ba bài blog kỹ thuật và ba báo cáo sự kiện cũng giúp tôi kết nối quá trình học chuyên môn với sự phát triển kỹ năng nghề nghiệp.

## 2. Bảng tự đánh giá

Bảng dưới đây thể hiện mức độ năng lực hiện tại của tôi và những khía cạnh cần tiếp tục rèn luyện.

| STT | Tiêu chí | Nhận xét cá nhân | Tốt | Khá | Trung bình |
| --- | --- | --- | :---: | :---: | :---: |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Tôi có thể giải thích mối liên hệ giữa suy luận AI tại biên, API sự kiện, lưu trữ đám mây và giao diện giám sát trong cùng một hệ thống, thay vì xem chúng là những công nghệ rời rạc. | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Tôi sử dụng tài liệu kỹ thuật, bài thực hành và tài liệu dự án để tìm hiểu các dịch vụ mới, sau đó hệ thống hóa kiến thức đã tiếp thu. | ✅ | ☐ | ☐ |
| 3 | **Tính chủ động** | Tôi chủ động rà soát các quyết định kiến trúc và phát hiện những điểm chưa thống nhất trong báo cáo, bao gồm mô tả dịch vụ cũ, đường dẫn hình ảnh và nội dung song ngữ. | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Tôi có trách nhiệm với báo cáo thực tập của mình, bao gồm nhật ký 10 tuần, ba bài blog, ba báo cáo sự kiện và phần trình bày dự án chung. | ✅ | ☐ | ☐ |
| 5 | **Tính kỷ luật và quản lý thời gian** | Tôi cần phân bổ công việc rà soát và viết tài liệu đều hơn trong quá trình thực tập, hạn chế tập trung nhiều chỉnh sửa vào thời điểm gần hạn nộp. | ☐ | ✅ | ☐ |
| 6 | **Tinh thần cầu tiến** | Tôi sẵn sàng điều chỉnh báo cáo khi kiến trúc của nhóm thay đổi và xem những điểm chưa đồng nhất là cơ hội để củng cố kiến thức. | ✅ | ☐ | ☐ |
| 7 | **Kỹ năng giao tiếp** | Việc diễn giải kỹ thuật bằng hai ngôn ngữ giúp tôi sắp xếp ý tưởng rõ ràng hơn. Tôi vẫn cần luyện cách trình bày súc tích và demo trực tiếp. | ☐ | ✅ | ☐ |
| 8 | **Kỹ năng làm việc nhóm** | Tôi tham gia tổng hợp tài liệu kỹ thuật chung, đối chiếu báo cáo cá nhân với thiết kế thống nhất của nhóm và tôn trọng sự phân công công việc. | ✅ | ☐ | ☐ |
| 9 | **Tác phong chuyên nghiệp** | Tôi nhận thức được tầm quan trọng của việc bảo vệ thông tin người dùng, ghi nhận công việc chính xác và sử dụng tài nguyên đám mây có trách nhiệm. | ✅ | ☐ | ☐ |
| 10 | **Kỹ năng giải quyết vấn đề** | Tôi có thể tìm hiểu các lỗi tài liệu và xuất bản theo từng bước; tôi cần thực hành thêm việc truy vết lỗi ứng dụng thông qua log và các kịch bản kiểm thử có thể tái lập. | ☐ | ✅ | ☐ |
| 11 | **Đóng góp cho dự án và tập thể** | Phần đóng góp của tôi bao gồm tổng hợp tài liệu kỹ thuật chung, rà soát luồng hoạt động của hệ thống và duy trì website báo cáo thực tập song ngữ. | ✅ | ☐ | ☐ |
| 12 | **Đánh giá chung** | Tôi đã xây dựng nền tảng tốt hơn để tiếp tục học tập về AI và điện toán đám mây, đồng thời nhận thức được nhu cầu tăng cường kinh nghiệm triển khai và kiểm thử độc lập. | ✅ | ☐ | ☐ |

## 3. Những bài học từ dự án

### 3.1. Thiết kế xuất phát từ nhu cầu người dùng

Đối với bài toán giám sát tài xế, cảnh báo kịp thời có giá trị hơn việc chỉ thu thập thật nhiều dữ liệu. Việc đặt chức năng nhận diện và cảnh báo giọng nói tại Edge cho phép thiết kế luồng giám sát chính không phụ thuộc hoàn toàn vào kết nối Cloud liên tục. Đồng bộ dữ liệu lên Cloud có thể phục vụ phân tích lịch sử và quản lý tập trung. Đây là bài học quan trọng về phân chia trách nhiệm giữa các thành phần trong ứng dụng AI.

### 3.2. Hiểu toàn bộ hành trình dữ liệu

Theo dõi kiến trúc từ lúc phát sinh sự kiện đến khi hiển thị trên Dashboard giúp tôi hiểu vì sao đặc tả API, định dạng dữ liệu, quyền truy cập và giám sát cần được xem xét cùng nhau. DynamoDB, Lambda và API Gateway đảm nhiệm những chức năng khác nhau. Thay đổi một thành phần có thể ảnh hưởng đến các thành phần khác, vì vậy tài liệu kỹ thuật phải phản ánh đúng phiên bản hệ thống mà nhóm đã thống nhất.

### 3.3. Xem chi phí và quyền riêng tư là yêu cầu thiết kế

Kiến trúc của nhóm sử dụng metadata sự kiện thay vì tải hình ảnh thô từ camera lên Cloud. Cách tiếp cận này cho thấy yêu cầu quyền riêng tư và băng thông có thể ảnh hưởng đến lựa chọn công nghệ. Việc rà soát dự toán chi phí cũng giúp tôi nhận thức rằng các dịch vụ serverless không mặc nhiên miễn phí: lượt yêu cầu, dữ liệu lưu trữ, log và các hình thức sử dụng khác vẫn có thể phát sinh chi phí.

### 3.4. Trình bày công việc kỹ thuật để người khác có thể hiểu

Duy trì báo cáo bằng Hugo, Git và GitHub Pages đòi hỏi sự cẩn thận về phiên bản ngôn ngữ, cấu trúc thư mục, liên kết và hình ảnh. Tôi nhận ra rằng một báo cáo kỹ thuật hữu ích phải nhất quán với dự án, đồng thời giúp người đọc hiểu được lý do lựa chọn từng thành phần. Viết tài liệu là một phần của công việc kỹ thuật, không chỉ là nhiệm vụ hành chính khi kết thúc dự án.

## 4. Kế hoạch phát triển bản thân

| Khía cạnh | Hành động tiếp theo | Cách đánh giá tiến bộ |
| --- | --- | --- |
| Triển khai độc lập | Xây dựng một bài thực hành serverless xử lý sự kiện và ghi lại cấu hình. | Có thể tái lập quá trình triển khai và dọn dẹp theo hướng dẫn của chính mình. |
| Đánh giá AI | Thiết kế kịch bản kiểm thử về ánh sáng, góc camera và hành vi tài xế. | Ghi nhận cảnh báo sai và trường hợp bỏ sót thay vì chỉ quan sát trực quan. |
| Xử lý sự cố | Luyện theo dõi một sự kiện qua phản hồi API, log Lambda và bản ghi DynamoDB. | Giải thích nguyên nhân lỗi và xác minh cách khắc phục bằng kiểm thử có thể tái lập. |
| Quản lý thời gian | Rà soát nhiệm vụ và minh chứng vào cuối mỗi tuần. | Giảm số tài liệu còn thiếu và chỉnh sửa sát hạn. |
| Giao tiếp chuyên môn | Chuẩn bị phần giải thích kiến trúc và demo ngắn bằng tiếng Anh. | Trình bày hệ thống rõ ràng mà không phụ thuộc hoàn toàn vào kịch bản viết sẵn. |

## 5. Đánh giá tổng kết

FCAJ giúp tôi xác định rõ hướng phát triển mong muốn: kết hợp kỹ thuật AI với hạ tầng đám mây thực tế. Tiến bộ quan trọng nhất của tôi là khả năng nhìn nhận ứng dụng như một hệ thống hoàn chỉnh, bao gồm các yêu cầu kỹ thuật, vận hành và trải nghiệm người dùng. Tôi sẽ tiếp tục phát triển nền tảng này bằng việc tăng cường triển khai độc lập, kiểm thử dựa trên số liệu và giao tiếp chuyên môn.
