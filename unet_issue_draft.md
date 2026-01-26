---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Documentation & Onboarding | High friction in adapting custom datasets (Issues #1, #8, #21) and unclear preprocessing steps (#16, #24). | High |
| Stability & Validation | Critical runtime errors like `ZeroDivisionError` in IoU calculation (#3, #22) and tensor shape mismatches (#23). | High |
| Evaluation Capability | Lack of standard performance metrics (Accuracy, Precision, Recall, F1) limits benchmarking capability (#25). | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces significant performance improvements and usability enhancements, primarily through `torch.compile`. This feature allows for JIT compilation of PyTorch models into optimized kernels, reducing overhead and speeding up inference and training without requiring changes to the model architecture code. Adopting PyTorch 2.x ensures the library remains performant and leverages the latest hardware optimizations.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response