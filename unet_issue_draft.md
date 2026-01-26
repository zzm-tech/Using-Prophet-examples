---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| Dataset Preparation & Usage | Documentation and scripts for dataset conversion/preprocessing are insufficient (e.g., DSB2018, custom multi-organ/abdomen datasets), leading to empty dataloaders and unclear steps for training/validation split. | High |
| Tensor Shape/Channel Handling | Frequent runtime errors from mismatched tensor shapes/channels (e.g., broadcasting [1,H,W] vs [3,H,W], ambiguous truth values on multi-channel predictions), indicating inconsistent assumptions about input/output formats. | High |
| Metrics & Validation Pipeline | Missing standardized evaluation metrics (Accuracy/Precision/Recall/F1) and fragile validation logic (ZeroDivisionError when no valid samples), limiting model comparison and reproducibility. | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces torch.compile for ahead-of-time graph capture and runtime optimizations that often deliver significant speedups with minimal code changes. It enables better fusion of operators, reduces Python overhead, and can improve throughput on both GPUs and CPUs. Upgrading to PyTorch 2.x also brings more consistent autograd behavior, improved performance for convolutional blocks, and better support for modern tooling in the ecosystem.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response