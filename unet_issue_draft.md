---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Documentation & Usability | Multiple users unable to integrate custom datasets due to unclear data structure requirements and preprocessing steps (Issues #1, #21, #24). | High |
| Runtime Stability | Recurring crashes including `ZeroDivisionError` in metric calculation and shape mismatches during inference (Issues #3, #22, #23). | High |
| Model Reliability | Reports of non-converging loss (flat lines) and blank prediction outputs indicating potential architecture or initialization defects (Issues #15, #17). | High |

## 2. Proposal: PyTorch Modernization

The current implementation relies on older PyTorch paradigms. Upgrading to PyTorch 2.x would unlock significant performance gains, particularly through the use of `torch.compile`, which JIT-compiles the model for faster execution and reduced memory overhead. This modernization would also ensure better compatibility with the latest hardware and libraries.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response