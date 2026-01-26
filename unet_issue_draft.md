---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| Evaluation & Benchmarking | Repository lacks standardized evaluation metrics (e.g., Accuracy, Precision, Recall, F1, IoU, Dice) across models; no consolidated reporting to compare architectures. | High |
| Data Pipeline Reliability | Frequent input/shape and loader errors (empty dataloaders causing ZeroDivisionError; channel/shape mismatches like [1,400,400] vs [3,400,400]; ambiguous numpy boolean checks; Hausdorff metric dimension mismatch), indicating fragile preprocessing and validation flow. | High |
| Documentation & Extensibility | Insufficient guidance for multi-class segmentation and custom datasets (preprocessing steps, configuration for multi-channel inputs, adapting losses/heads), leading to repeated support requests and misconfiguration. | Medium |

## 2. Proposal: PyTorch Modernization

Upgrading to PyTorch 2.x can modernize training and inference with compiler-based acceleration via torch.compile, improve autograd and optimization pipelines, and reduce boilerplate with better eager performance while retaining flexibility. This would enable faster experiments, more stable training loops, and easier integration with contemporary tooling (e.g., torchmetrics, AOTAutograd, optimized CUDA kernels).

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response