---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Documentation & Usability | Users struggle with adapting the codebase for custom datasets (e.g., shape mismatches, preprocessing steps). Issues #1, #8, #16, #21. | High |
| Runtime Stability | Critical runtime errors like `ZeroDivisionError` in metric calculation and shape mismatch errors during validation. Issues #3, #6, #22, #23. | High |
| Feature Completeness | Absence of standard performance metrics (Precision, Recall, F1) limits model evaluation capabilities. Issue #25. | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces significant performance improvements and usability features. Key among them is `torch.compile`, which can optimize PyTorch models for faster inference and training with minimal code changes. Upgrading to PyTorch 2.x would also ensure compatibility with the latest libraries and hardware accelerators, providing a more robust foundation for the UNET-ZOO.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response