yaml
---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| --- | --- | --- |
| Documentation & Dataset Integration | Multiple users report unclear guidance for custom datasets and multi-class setups (e.g., own data usage and preprocessing for DSB2018; handling three-channel inputs; multi-class segmentation modifications). Referenced issues: #24, #21, #16, #10, #8. | High |
| Evaluation & Validation Pipeline | Missing standardized evaluation metrics (Accuracy/Precision/Recall/F1) and fragile validation logic leading to errors like ZeroDivisionError when val/train loaders are empty. Referenced issues: #25, #22, #3. | High |
| Robustness in Shape/Channel Handling | Runtime errors from tensor shape/channel mismatches and ambiguous boolean operations (e.g., broadcast shape [3, H, W] vs [1, H, W], ambiguous truth value for arrays, Hausdorff dimension mismatch). Referenced issues: #23, #19, #6. | Medium |

## 2. Proposal: PyTorch Modernization

Upgrading to PyTorch 2.x can deliver notable performance and developer productivity improvements. The torch.compile API enables ahead-of-time graph capture and fused kernel generation (via TorchDynamo/Inductor), reducing Python overhead and accelerating training and inference without major code changes. PyTorch 2.x also improves support for dynamic shapes, better autograd efficiency, and enhanced operator coverage, making segmentation pipelines more robust across diverse datasets and architectures.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response