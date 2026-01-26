---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Evaluation Metrics | Missing standard classification metrics (F1/Recall); ZeroDivisionError in IoU calculation; Hausdorff distance `scipy` compatibility issues. | High |
| Dataset Pipeline | Hardcoded channel assumptions (1-channel vs 3-channel); Lack of clear preprocessing scripts for custom/multi-class datasets. | High |
| Model Execution | Broadcast shape mismatches (e.g., `[1, 400, 400]` vs `[3, 400, 400]`); Ambiguous boolean array value errors in prediction. | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces significant performance improvements and usability enhancements, most notably with `torch.compile`. This feature allows for just-in-time compilation of PyTorch models into optimized kernels, often resulting in faster training and inference times without requiring changes to the model code. Adopting PyTorch 2.x would also ensure better compatibility with modern hardware and libraries, and provide access to the latest features in the PyTorch ecosystem.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response