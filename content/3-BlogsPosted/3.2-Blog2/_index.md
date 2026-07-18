---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# GPU Cost Attribution in Amazon EKS: FinOps Visibility for AI/ML Workloads

In AI/ML systems, GPU expense often grows faster than teams can track. When multiple teams share a common Amazon EKS GPU node pool, allocating GPU cost accurately becomes a critical FinOps challenge.

## Why this problem matters

Imagine an enterprise cluster running mixed workloads:

* Team A (Research): experiment with new models.
* Team B (Production AI): serve inference to real users.
* Team C (Data Science): process large datasets.

All workloads share the same GPU node pool (P4, G5, etc.). Without a clear cost attribution model, organizations face:

* **Hidden cost:** billing is split roughly or by headcount, not by actual consumption.
* **Resource waste:** teams over-provision GPU requests to avoid throttling.
* **Optimization blind spot:** no reliable signal to reduce waste.

## Proposed model: Allocated, Effective, Waste

AWS recommends splitting GPU cost into three clear layers:

1. **Allocated Cost:** based on Kubernetes resource requests for the Pod.
2. **Effective Cost:** based on actual GPU utilization of the Pod.
3. **Waste Cost:** the difference between allocated and effective cost.

That waste portion is the golden signal for FinOps and DevOps: it highlights where requested GPU capacity exceeds actual usage.

## Technical architecture

The solution combines open-source observability tools with AWS managed services:

* **NVIDIA DCGM Exporter:** collects GPU hardware metrics such as utilization and memory.
* **Kube-State-Metrics:** provides Kubernetes metadata for Pods, Namespaces, and labels.
* **OpenTelemetry Collector:** normalizes and merges GPU metrics with Kubernetes metadata.
* **Amazon Managed Service for Prometheus:** stores and queries the resulting metrics.
* **Amazon Managed Grafana:** visualizes allocated, effective, and waste cost per team.

![GPU Cost Attribution](/images/gpu-cost-attribution.png)

## How it works

1. DCGM exporter scrapes GPU telemetry from the node.
2. Kube-State-Metrics enriches each metric with Pod/Namespace/label context.
3. OpenTelemetry Collector forwards the merged stream to AMP.
4. Prometheus rules calculate utilization-based cost and map it back to Pods.
5. Grafana dashboards show per-team and per-namespace GPU chargeback.

## Why this helps FinOps

* Provides granular visibility down to Pod and Namespace level.
* Converts GPU utilization into actionable chargeback signals.
* Makes it possible to measure and reduce **waste cost**.
* Lets teams stop guessing and start right-sizing GPU requests.

## AWS services in the architecture

* Amazon EKS
* AWS Distro for OpenTelemetry (ADOT)
* Amazon Managed Service for Prometheus (AMP)
* Amazon Managed Grafana
* AWS IAM / IRSA for secure collector access

## Practical lessons

* Attach ownership labels to namespaces and pods.
* Use MIG-aware allocation where possible to share GPU resources.
* Build recording rules for time-weighted cost attribution.
* Run the model in pilot mode before enforcing cost chargeback.

## Takeaways

Cost management for AI/ML is not just about budgets. True FinOps requires observability: you need technical metrics at a granular level to align GPU spend with actual usage. Using AWS managed observability services reduces operational burden and lets teams focus on cost analysis instead of pipeline maintenance.

Link bài viết gốc:

https://aws.amazon.com/vi/blogs/mt/gpu-cost-attribution-in-amazon-eks-using-amazon-managed-service-for-prometheus-amazon-managed-grafana-and-opentelemetry/