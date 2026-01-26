---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
priority: High
---

## 1. Issue Matrix

| Category | Technical Detail (Reference Required) | Impact Level |
| :--- | :--- | :--- |
| Model Architecture | Shape broadcast mismatch [1, 400, 400] vs [3, 400, 400] (Ref: Issue #23) | High |
| Training Stability | Division by zero in validation loop (Ref: Issue #22) | High |
| Code Quality | Numpy boolean ambiguity error (Ref: Issue #19) | High |
| Model Convergence | Attention-UNet loss not decreasing (Ref: Issue #17) | High |
| Inference Output | Saved prediction images are all white (Ref: Issue #15) | High |
| Metrics | Lack of comprehensive evaluation indexes (Ref: Issue #25) | Medium |
| Documentation | Lack of instructions for custom datasets (Ref: Issue #21) | Medium |
| Usage/Pathing | Hardcoded paths causing FileNotFoundError (Ref: Issue #20) | Medium |
| Metric Calculation | Metric dimension mismatch (u and v columns) (Ref: Issue #6) | Medium |
| CLI Usage | Argument parsing error: unknown condition --arch (Ref: Issue #5) | Medium |

## 2. Proposal: PyTorch Modernization

We recommend migrating the codebase to support PyTorch 2.x natively.

**Core Upgrade: `torch.compile`**
PyTorch 2.0 introduces `torch.compile` as a primary API, which uses Graph Capture to analyze the model and compile it into optimized kernels. This mechanism captures the execution graph of PyTorch programs, allowing for fusion of operations and efficient code generation via the TorchInductor backend, significantly reducing overhead and improving inference and training throughput.

**Requirements:**
- The recommended minimum Python version for PyTorch 2.x is **Python 3.8+**.

**Performance Impact:**
According to official PyTorch benchmarks, `torch.compile` can deliver an average training speedup of **43%** on NVIDIA A100 GPUs across a wide range of models.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response