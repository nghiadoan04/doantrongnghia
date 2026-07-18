---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trang này tổng hợp các bài blog kỹ thuật đã đăng trong quá trình thực tập, tập trung vào tối ưu hiệu năng AI/ML và tối ưu chi phí hạ tầng trên AWS.

### [Blog 1 - Tối ưu inference video Generative AI trên Amazon EC2 G7e](3.1-Blog1/)
Bài viết phân tích cách Synthesia tối ưu pipeline giải mã video bằng kiến trúc bất đồng bộ, dual CUDA streams và double-buffering để giảm GPU idle time. Nội dung nhấn mạnh hiệu quả tăng GPU utilization và giảm chi phí vận hành cho workload Generative AI.

### [Blog 2 - Session Policies trong Amazon EKS Pod Identity và bài toán FinOps GPU](3.2-Blog2/)
Bài viết trình bày cách thu hẹp quyền IAM theo từng pod với session policies trong EKS Pod Identity, đồng thời mở rộng sang góc nhìn FinOps cho AI/ML trên EKS. Trọng tâm là cân bằng giữa bảo mật quyền truy cập, khả năng vận hành và tính minh bạch chi phí.

### [Blog 3 - Định danh và phân bổ chi phí GPU trên Amazon EKS](3.3-Blog3/)
Bài viết tổng hợp kiến trúc đo lường chi phí GPU theo mô hình Allocated, Effective và Waste Cost bằng ADOT, Prometheus và Grafana. Nội dung giúp xác định phần lãng phí tài nguyên và hỗ trợ tối ưu chi phí dựa trên dữ liệu observability thực tế.