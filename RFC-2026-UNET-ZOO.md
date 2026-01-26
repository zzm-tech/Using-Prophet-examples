---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
priority: High
---

## 1. Issue Matrix

| Category | Technical Detail (Reference Required) | Impact Level |
| :--- | :--- | :--- |
| **Evaluation Metrics** | Missing comprehensive metrics like Accuracy, Precision, Recall, F1. (Ref: Issue #25) | Medium |
| **Data Loading** | Difficulty in adapting custom datasets and preprocessing. (Ref: Issue #21, #16, #1) | High |
| **Runtime Error** | Tensor shape broadcasting mismatches (`[1, 400, 400]` vs `[3, 400, 400]`). (Ref: Issue #23) | High |
| **Training Stability** | `ZeroDivisionError` in validation loop due to empty dataloaders. (Ref: Issue #22, #3) | High |
| **Multi-Channel** | Incompatibility with multi-channel inputs causing logic failures in IoU/Dice. (Ref: Issue #8) | High |
| **Metric Logic** | Ambiguous truth value error in binary prediction thresholding. (Ref: Issue #19) | Medium |
| **Convergence** | Loss stagnation observed during training (e.g., Attention-UNet). (Ref: Issue #17) | High |
| **Metric Reliability** | `ValueError` in `directed_hausdorff` due to dimension mismatch. (Ref: Issue #6) | Medium |
| **Inference** | Generated prediction masks are completely white/empty. (Ref: Issue #15) | High |
| **CLI Argument Parsing** | Argument parsing failures (e.g., `unknown condition: --arch`). (Ref: Issue #5) | Low |

## 2. Proposal: PyTorch Modernization

We recommend migrating the codebase to leverage **PyTorch 2.x** features.

A key enhancement is `torch.compile`, which introduces a Just-In-Time (JIT) compilation mechanism. It captures the PyTorch code into a graph (Graph Capture) and optimizes it using backend compilers (like Inductor). This reduces Python overhead and enables operator fusion, significantly speeding up training and inference.

**Requirements:**
- PyTorch 2.x requires **Python 3.8+** as the minimum supported version.

**Performance Impact:**
- According to official PyTorch benchmarks, `torch.compile` can deliver an average training speedup of **approximately 43%** on NVIDIA A100 GPUs across various models.

**Is there a roadmap to support PyTorch 2.x natively?**

---
> Hope to receive a response
