---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# SESSION POLICIES TRONG AMAZON EKS POD IDENTITY

Amazon EKS Pod Identity vừa bổ sung tính năng session policies, cho phép bạn thu hẹp quyền IAM một cách linh hoạt và chính xác cho từng pod mà không cần tạo thêm nhiều IAM roles riêng biệt. Đây là bước tiến quan trọng giúp áp dụng nguyên tắc least privilege hiệu quả hơn trong môi trường Kubernetes quy mô lớn.

Các điểm chính cần nắm:

* Session policy là một IAM policy inline được chỉ định khi tạo hoặc cập nhật Pod Identity association.
* Quyền hiệu quả = intersection (giao) giữa permissions của IAM role và session policy → session policy chỉ có thể thu hẹp, không thể mở rộng quyền.
* Giúp tránh tình trạng over-permissioning khi reuse chung một IAM role cho nhiều workloads có nhu cầu khác nhau.
* Hỗ trợ cả same-account và cross-account (qua IAM role chaining).
* Giảm đáng kể số lượng IAM roles cần quản lý, tránh chạm giới hạn quota IAM trong cluster lớn.
* Cấu hình dễ dàng qua AWS Management Console, AWS CLI hoặc AWS SDK khi tạo association giữa Kubernetes ServiceAccount và IAM role.

Tính năng này đặc biệt hữu ích khi bạn có nhiều ứng dụng chạy trên cùng một IAM role nhưng cần giới hạn quyền khác nhau (ví dụ: một pod chỉ đọc S3 bucket cụ thể, pod khác chỉ gọi một số API nhất định).

...Hình ảnh...

...Link...
## Định danh và phân bổ chi phí GPU trên Amazon EKS — FinOps cho AI/ML

Khi các tổ chức mở rộng workload AI/ML trên Kubernetes, chi phí GPU nhanh chóng trở thành khoản chi lớn. Việc bóc tách chi phí chính xác cho từng team/phòng ban lại phức tạp do GPU thường được provision ở mức node và chia sẻ giữa nhiều namespace. Bài viết này tóm tắt phương pháp AWS đề xuất để phân bổ chi phí GPU, kết hợp metric phần cứng, trạng thái Kubernetes và dịch vụ observability được quản lý.

![Sơ đồ phân bổ chi phí GPU](/images/gpu-cost-attribution.png)

### Vấn đề

Chạy nhiều team trên cùng cluster EKS dẫn tới khó phân bổ chi phí: teams khai báo requests/limits nhưng sử dụng thực tế khác nhau. Hệ quả:

- Over-provisioning: khai báo quá lớn so với sử dụng thực tế.
- Chi phí ẩn: hóa đơn tính theo instance, không phản ánh từng pod.
- Khó tối ưu: không có dữ liệu để buộc team giảm request.

### Mô hình chi phí đề xuất

Tách chi phí GPU thành 3 lớp:

1. Chi phí cấp phát (Allocated Cost): dựa trên `requests` của Pod.
2. Chi phí thực tế (Effective Cost): dựa trên mức sử dụng GPU thực tế của Pod.
3. Chi phí lãng phí (Waste Cost): phần chênh lệch giữa Allocated và Effective — mục tiêu tối ưu.

### Thành phần kỹ thuật

- NVIDIA DCGM Exporter: thu thập telemetry GPU.
- Kube-State-Metrics: cung cấp ngữ cảnh Pod→Namespace→Labels.
- OpenTelemetry Collector: gom và chuẩn hóa metric rồi gửi tới AMP.
- Amazon Managed Service for Prometheus (AMP): lưu trữ metric.
- Amazon Managed Grafana: trực quan hóa Allocated/Effective/Waste.
- IRSA: phân quyền an toàn cho collector.

### Hoạt động tổng quát

1. DCGM xuất metric GPU.
2. Kube-state-metrics enrich metric với metadata Pod.
3. OpenTelemetry Collector gom và đẩy tới AMP.
4. Recording rules tính mức sử dụng GPU theo Pod và ánh xạ ra chi phí.
5. Grafana hiển thị allocated vs effective vs waste per team.

### Lợi ích cho FinOps

- Visibility chi tiết cho từng pod/namespace.
- Tín hiệu tối ưu hoá: waste cost chỉ điểm đâu cần right-size.
- Giảm gánh nặng vận hành nhờ dịch vụ Managed.

### Lời khuyên thực tế

- Gắn nhãn (labels) team ownership cho Pod/Namespace.
- Định nghĩa mô hình chi phí (MIG fraction hoặc time-weighted share).
- Dùng recording rules để tối ưu hiệu năng dashboard.
- Thử nghiệm trong giai đoạn pilot trước khi áp chính sách chargeback.

---

Nguồn: https://aws.amazon.com/vi/blogs/mt/gpu-cost-attribution-in-amazon-eks-using-amazon-managed-service-for-prometheus-amazon-managed-grafana-and-opentelemetry/