---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| --- | --- | --- |
| Data Pipeline & Documentation | Repeated confusion about dataset preprocessing and configuration (e.g., DSB2018 conversion, using own datasets, multi-class setup), leading to empty dataloaders and ZeroDivisionError in validation (issues #24, #22, #21, #16, #3). | High |
| Inference/Evaluation Robustness | Shape/channel mismatches during inference and metrics computation (e.g., broadcasting 1 vs 3 channels, ambiguous truth value in thresholding, Hausdorff distance input shape errors), indicating assumptions of single-channel binary masks (issues #23, #19, #6). | High |
| Metrics Completeness & Training Stability | Lack of integrated evaluation indices (Accuracy/Precision/Recall/F1) and reports of flat IoU/Dice or all-white predictions; default loss/metrics setup may be brittle across datasets and architectures (issues #25, #15, #14). | Medium |

## 2. Proposal: PyTorch Modernization

We propose modernizing the training and inference stack to PyTorch 2.x to improve performance, developer ergonomics, and long-term maintainability. PyTorch 2.x introduces torch.compile for ahead-of-time graph capture and optimized execution, often yielding significant speedups with minimal code changes. Additional advantages include improved autocast/mixed precision support, better memory efficiency, and enhanced profiling/debugging utilities. These updates can reduce training time, stabilize performance across architectures, and simplify future contributions.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response