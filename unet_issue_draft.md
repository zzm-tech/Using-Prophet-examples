---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Dataset Usability | Lack of clear instructions/scripts for custom dataset adaptation (Issues #1, #8, #16, #21). | High |
| Runtime Stability | Unhandled exceptions like `ZeroDivisionError` and shape mismatches in `main.py` (Issues #3, #6, #22, #23). | High |
| Evaluation Completeness | Missing standard metrics (Precision, Recall, F1) for comprehensive model assessment (Issue #25). | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces significant performance improvements, primarily through `torch.compile`. This feature allows for JIT compilation of PyTorch models into optimized kernels, reducing overhead and potentially speeding up training and inference times for U-Net architectures without requiring code changes.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response