---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Dataset Integration | Users struggle to adapt custom datasets (Issues #1, #8, #16, #21, #24) due to insufficient documentation and hardcoded assumptions. | High |
| Runtime Stability | Frequent crashes such as `ZeroDivisionError` (#3, #22) and shape mismatches (#23) disrupt training and validation. | High |
| Model Evaluation | Lack of comprehensive metrics (Precision, Recall, F1) and convergence issues (#14, #15, #17, #25) hinder performance assessment. | Medium |

## 2. Proposal: PyTorch Modernization

Updating to PyTorch 2.x would bring significant benefits, primarily through `torch.compile`, which allows for graph-level optimizations and faster execution without changing the model definition. It also provides better support for modern hardware.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response
