---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# How Synthesia Optimizes Generative AI Video Inference on Amazon EC2 G7e

Synthesia builds AI-generated videos at scale by running large generative models and decoding pipelines that are both compute- and I/O-intensive. In their AWS Architecture Blog, Synthesia describe a set of engineering optimizations that remove GPU stalls during the VAE decoder (video decode) phase, dramatically increasing GPU utilization and throughput while reducing cost.

## 1. Problem and context

When decoding video frames from a variational autoencoder (VAE) or similar decoder, the pipeline often becomes I/O-bound: the GPU finishes compute for a frame but must wait while the decoded frame is copied to host memory and written to disk. That GPU idle time is wasteful and limits throughput for large-scale video generation.

Synthesia targeted this bottleneck to optimize inference for large diffusion-based video pipelines running on Amazon EC2 G7e instances (NVIDIA RTX PRO 6000 Blackwell GPUs with 96 GB VRAM).

## 2. Key technical highlights

- Asynchronous Frame Generation Pipeline: replace a strictly sequential pipeline with an asynchronous, overlapped flow so compute, device-to-host copies, and disk writes run concurrently.
- EC2 G7e instances: use the G7e family (e.g., g7e.2xlarge) to access Blackwell-class GPUs with large VRAM capacity suitable for modern generative models.
- Dual CUDA streams: split GPU work into a Compute Stream (GPU kernels) and a Copy Stream (device-to-host transfer). This enables the GPU to continue computing while older chunks are transferred.
- Double-buffer + worker thread: maintain two frame buffers and use a dedicated CPU worker thread to perform blocking disk writes. The main Python thread and GPU streams never block on I/O.
- CUDA Events synchronization: use CUDA events to coordinate when a decoded chunk is ready to copy, and when the buffer is safe to reuse, avoiding race conditions.

## 3. Measured impact

- GPU utilization increased from ~82% to ~99.9%.
- End-to-end latency reduced (~8.2% in the reported setup) and throughput increased significantly for long-running video inference workloads.
- Cost savings: on g7e.2xlarge the optimizations can translate into substantial dollar savings per 1,000 hours of decoded video (the blog reports a representative figure of ~896 USD under their assumptions).

## 4. Practical considerations and applicability

- Chunked decoding: the decoder processes video in chunks so the approach supports arbitrarily long videos without exhausting GPU memory.
- Model-agnostic: the pattern applies to many video decoding/generation pipelines (not just a single model family) as long as work can be chunked and frames can be staged off-GPU.
- Hardware-agnostic: while tested on G7e, dual-stream asynchronous overlap and double-buffering benefit other GPU types as well.

## 5. Limitations and cautions

- The reported dollar savings are idealized and assume decoding is the dominant bottleneck. Real workloads may have other contention points.
- Correct synchronization is critical; improper CUDA event usage or buffer reuse can lead to corrupted output or crashes.
- This technique optimizes the VAE/decoder stage and device-host transfers, not the diffusion denoising compute itself.

## 6. Conclusion

Shifting from a blocking sequential pipeline to an asynchronous, overlapped design lets teams fully utilize GPU compute for generative video workloads. For production video inference at scale, these engineering patterns unlock both performance and cost benefits and are widely applicable across models and GPU hardware.

---

Reference: https://aws.amazon.com/blogs/architecture/how-synthesia-optimizes-generative-ai-video-inference-on-amazon-ec2-g7e-instances/

![Sơ đồ thời gian Inference](/images/synthesia-inference-timeline.png)
