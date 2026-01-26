---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| --- | --- | --- |
| Evaluation and Benchmarking | The repository lacks built-in, standardized evaluation metrics across models (e.g., Accuracy, Precision, Recall, F1, IoU, Dice), making it hard to compare architectures and configurations consistently. | High |
| Data Pipeline and Dataset Support | Guidance for custom datasets and multi-class segmentation is fragmented or missing; frequent reports on preprocessing, channel mismatches (e.g., 1 vs 3 channels), and DSB2018 conversion lead to empty dataloaders and ZeroDivisionError during validation. | High |
| Error Handling and Training Robustness | Recurring runtime errors (broadcast shape mismatches, Hausdorff distance input shape mismatches, missing saved_model files) and instability symptoms (loss not decreasing, all-white predictions) lack diagnostics and safeguards. | Medium |

## 2. Proposal: PyTorch Modernization

We recommend modernizing the training and inference stack to PyTorch 2.x. PyTorch 2.x introduces torch.compile for ahead-of-time graph capture and optimization, often yielding substantial training and inference speedups with minimal code changes. It streamlines performance tuning, reduces framework overhead, and improves compatibility with modern tooling and dynamic control flows. Migrating core training loops, metrics, and model definitions to be torch.compile-friendly can enable faster experimentation and more reliable deployments.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response