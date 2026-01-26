---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| --- | --- | --- |
| Dataset Preparation & Documentation | Multiple reports of unclear preprocessing and dataloader setup leading to empty loaders and ZeroDivisionError during validation; confusion on multi-channel inputs and dataset conversion (e.g., DSB2018, abdomen, custom data). | High |
| Output Shape & Post-processing Robustness | Frequent runtime errors from shape mismatches and array truth-value ambiguity during inference/metrics (broadcast size errors, directed_hausdorff input shape mismatch). | High |
| Evaluation Metrics & Benchmarking | Lack of standard evaluation indices (Accuracy, Precision, Recall, F1) across UNet variants, making cross-model comparison and reproducibility difficult. | Medium |

## 2. Proposal: PyTorch Modernization

Upgrading to PyTorch 2.x offers significant performance and developer experience improvements. Key advantages include torch.compile for automatic graph capture and optimization, reducing Python overhead and enabling fused kernels; better support for dynamic shapes; and improved distributed training and inference performance. Aligning the codebase with PyTorch 2.x will simplify maintenance, leverage modern APIs, and provide faster training/inference out of the box.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response