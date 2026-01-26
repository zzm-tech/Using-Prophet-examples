---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Dataset Integration | High volume of issues (#1, #8, #16, #21, #24) regarding difficulties in adapting custom datasets, including undefined preprocessing steps and channel mismatches. | High |
| Runtime Stability | Critical runtime errors such as `ZeroDivisionError` (#3, #22) and tensor shape mismatches (#23) occur frequently, indicating insufficient input validation. | High |
| Model Evaluation | As noted in #25, the repository lacks standard evaluation metrics (Precision, Recall, F1), restricting the ability to effectively benchmark performance. | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces significant performance optimizations, most notably through `torch.compile`. This compiler technology can accelerate PyTorch models by fusing operations and generating optimized kernels, often resulting in faster training and inference times with minimal code changes. Adopting PyTorch 2.x would modernize the codebase and improve efficiency for users training these U-Net models.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response