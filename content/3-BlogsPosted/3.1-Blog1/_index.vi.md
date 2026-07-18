---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---
## Tối Ưu Hóa Inference Video Generative AI: Cách Synthesia Đột Phá Hiệu Suất Trên Amazon EC2 G7e

Synthesia là nền tảng tạo video AI ở quy mô doanh nghiệp. Để chạy các mô hình tạo video dựa trên diffusion và decoder VAE lớn, họ phải giải quyết nút thắt khi lưu khung hình ra host và ổ đĩa khiến GPU bị idle. Bài viết này tóm tắt các kỹ thuật chính mà Synthesia đã dùng để tối ưu hệ thống trên EC2 G7e.

### 1. Vai trò và bối cảnh

Giai đoạn giải mã (VAE decoder) thường tạo ra tình trạng I/O-bound: GPU hoàn thành tính toán cho khung hình nhưng phải chờ copy device→host và ghi đĩa, làm giảm hiệu suất tổng thể. Synthesia tập trung tối ưu phần này để tăng tính liên tục cho GPU trong các pipeline inference video.

### 2. Điểm nổi bật kỹ thuật

- Luồng tạo khung hình bất đồng bộ: thay quy trình tuần tự bằng luồng bất đồng bộ để nhân tính toán, truyền dữ liệu và ghi đĩa chồng lấp với nhau.
- Dùng EC2 G7e (RTX PRO 6000 Blackwell, 96GB VRAM) phù hợp cho mô hình AI nặng về bộ nhớ.
- Hai luồng CUDA: tách Compute Stream (kernel) và Copy Stream (D2H) để cho phép GPU vừa tính toán vừa chuyển dữ liệu.
- Double-buffer + worker thread: hai bộ đệm và một luồng CPU chuyên để ghi đĩa, tránh blocking luồng chính Python.
- Đồng bộ bằng CUDA Events để đảm bảo an toàn khi tái sử dụng buffer.

### 3. Hiệu quả đo được

- Tỷ lệ sử dụng GPU tăng từ ~82% lên ~99.9%.
- Độ trễ tổng thể giảm (khoảng 8.2% trong thiết lập báo cáo) và thông lượng xử lý video tăng rõ rệt.
- Tiết kiệm chi phí: với g7e.2xlarge, bài viết đưa ra con số tham khảo ~896 USD/1.000 giờ decode video trong điều kiện tối ưu.

### 4. Ứng dụng thực tế

- Giải mã theo phân đoạn (chunk) giúp xử lý video dài mà không bị giới hạn bởi VRAM.
- Phương pháp không phụ thuộc mô hình hay phần cứng cụ thể — có thể áp dụng cho nhiều pipeline khác nhau.

### 5. Hạn chế và lưu ý

- Con số tiết kiệm là lý tưởng hóa; thực tế có thể có nút thắt khác.
- Cần đồng bộ chính xác (CUDA Events) để tránh lỗi dữ liệu hoặc crash.
- Tối ưu này tập trung vào phần decode/transfer chứ không tăng tốc phần diffusion compute.

### 6. Kết luận

Chuyển từ pipeline tuần tự sang bất đồng bộ giúp tận dụng tối đa khả năng song song của GPU, đem lại lợi ích về hiệu suất và chi phí cho các ứng dụng Generative AI. Các team triển khai inference video quy mô lớn nên xem xét áp dụng pattern này.

---

Nguồn: https://aws.amazon.com/blogs/architecture/how-synthesia-optimizes-generative-ai-video-inference-on-amazon-ec2-g7e-instances/

![Sơ đồ thời gian Inference](/images/synthesia-inference-timeline.png)