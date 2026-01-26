---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Dataset Integration | High frequency of inquiries regarding custom dataset adaptation (Issues #1, #8, #16, #21) and preprocessing steps. Lack of clear documentation/scripts for data ingestion. | High |
| Runtime Stability | Recurring unhandled exceptions such as `ZeroDivisionError` (Issues #3, #22), shape mismatches (Issue #23), and `ValueError` in metrics calculation (#6, #19). | High |
| Model Evaluation | Reports of non-converging loss (#14, #17), blank predictions (#15), and missing standard performance metrics like Precision/Recall/F1 (Issue #25). | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces significant performance improvements and usability enhancements, primarily through `torch.compile`. This feature allows for JIT compilation of PyTorch models into optimized kernels, potentially offering substantial speedups for U-Net architectures without requiring changes to the model code itself. Adopting PyTorch 2.x would also ensure compatibility with the latest ecosystem tools and optimizations.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response