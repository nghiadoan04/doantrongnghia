---
title: "Blogs Posted"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This page summarizes the technical blog posts published during the internship, with a focus on AI/ML performance optimization and infrastructure cost optimization on AWS.

### [Blog 1 - Optimizing Generative AI video inference on Amazon EC2 G7e](3.1-Blog1/)
This post reviews how Synthesia improved inference throughput using an asynchronous pipeline, dual CUDA streams, and double buffering. The main takeaway is reducing GPU idle time to improve utilization and lower operational cost for video generation workloads.

### [Blog 2 - Session policies in Amazon EKS Pod Identity and GPU FinOps considerations](3.2-Blog2/)
This post discusses how session policies help enforce least-privilege access per pod in EKS Pod Identity, while also connecting the topic to GPU cost governance in shared Kubernetes environments. The focus is balancing security, operational simplicity, and cost visibility.

### [Blog 3 - GPU cost attribution in Amazon EKS for FinOps optimization](3.3-Blog3/)
This post summarizes an observability-based architecture for GPU chargeback using the Allocated, Effective, and Waste Cost model with ADOT, Prometheus, and Grafana. It highlights practical ways to identify waste and improve cost efficiency with measurable signals.