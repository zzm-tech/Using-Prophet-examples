---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---
## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Dataset Integration | Limited documentation and support for custom datasets (multi-class/channel configuration). | High |
| Runtime Stability | Recurring runtime errors in evaluation metrics (e.g., ZeroDivisionError, Shape Mismatch). | High |
| Training Convergence | Reports of loss stagnation and blank predictions indicating potential architectural or hyperparameter issues. | Medium |

## 2. Proposal: PyTorch Modernization

The current codebase could benefit significantly from upgrading to PyTorch 2.x. Key advantages include `torch.compile` which offers substantial speedups by JIT-compiling PyTorch code into optimized kernels, reducing Python overhead and improving memory usage without requiring code modifications. This would enhance training efficiency for the various U-Net architectures provided.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response