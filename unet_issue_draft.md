---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---
## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Documentation | Missing instructions/scripts for custom dataset adaptation (DSB2018, user's own data). | High |
| Reliability | Frequent RuntimeErrors (Shape mismatch, ZeroDivision) during training/validation. | High |
| Features | Absence of comprehensive evaluation metrics (Precision, Recall, F1) beyond basic loss/IOU. | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces significant performance improvements and usability enhancements, primarily through `torch.compile`. This feature allows for just-in-time compilation of PyTorch models into optimized kernels, potentially yielding substantial speedups in training and inference without requiring code changes. Adopting PyTorch 2.x would ensure the repository stays current with the latest deep learning ecosystem advancements and benefits from better hardware utilization.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response