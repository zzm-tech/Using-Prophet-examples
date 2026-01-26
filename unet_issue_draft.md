---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Documentation & Usability | Multiple users report difficulties in adapting the codebase for custom datasets due to unclear data preprocessing instructions (e.g., Issues #1, #16, #21). | High |
| Runtime Stability | Recurring unhandled exceptions such as `ZeroDivisionError` and tensor shape mismatches during validation loops cause training failures (e.g., Issues #3, #22, #23). | High |
| Feature Completeness | The repository lacks comprehensive built-in evaluation metrics (Precision, Recall, F1), limiting the ability to benchmark model performance standardly (Issue #25). | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces significant performance improvements and usability enhancements, primarily through `torch.compile`. This feature allows for JIT compilation of PyTorch models into optimized kernels, potentially yielding substantial speedups in training and inference without requiring code changes. Adopting PyTorch 2.x would also ensure long-term maintainability and access to the latest ecosystem tools.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response