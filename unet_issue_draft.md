---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---
## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Dataset Integration | Ambiguous instructions for custom datasets impede adoption (Issues #1, #8, #16, #21). | High |
| Runtime Stability | Critical crashes like ZeroDivisionError and shape mismatches occur frequently (Issues #3, #22). | High |
| Evaluation Metrics | Lack of standard metrics (Precision, Recall, F1) limits performance assessment (Issue #25). | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces significant performance improvements, particularly with `torch.compile`, which can optimize model execution graphs for faster training and inference. Adopting 2.x would also ensure compatibility with the latest hardware and libraries, reducing technical debt.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response