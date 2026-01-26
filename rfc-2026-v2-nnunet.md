---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
priority: High
---

## 1. Issue Matrix

| Category | Technical Detail (Reference Required) | Impact Level |
| :--- | :--- | :--- |
| Documentation | Lack of comprehensive guide for running on custom datasets (Ref: Issue #1) | High |
| Hardware | Unclear hardware specifications (e.g., is RTX2080Ti sufficient?) (Ref: Issue #2) | Low |
| Data Loading | ZeroDivisionError in `aver_iou` calculation due to empty dataloader (Ref: Issue #3) | High |
| Data Loading | DataLoader fails silently resulting in zero batches (Ref: Issue #3) | Medium |
| Documentation | Ambiguity regarding the source of the liver dataset (Ref: Issue #4) | Low |
| CLI Interface | Argument parsing failure for `--arch` flag (Ref: Issue #5) | Medium |
| Metrics | `ValueError` in directed Hausdorff distance calculation (u and v shape mismatch) (Ref: Issue #6) | Medium |
| Runtime Stability | Process crash with exit code 0xC0000409 on DRIVE dataset (Ref: Issue #7) | High |
| Usability | Hardcoded single-channel logic breaks 3-channel dataset adaptation (Ref: Issue #8) | Medium |
| Model Logic | Binary classification fails on CENet with BCELoss (Ref: Issue #9) | High |
| Architecture | Input channel configuration for CENet prevents custom dataset usage (Ref: Issue #9) | Medium |
| Extensibility | Lack of guidance for modifying code for multiclass segmentation (Ref: Issue #10) | Medium |
| Runtime Stability | Unexplained graphical error shown in screenshots (Ref: Issue #11) | Low |
| Documentation | Missing academic citation for `channel_unet` implementation (Ref: Issue #12) | Low |
| Training Stability | IoU remains 0 during training (possibly Colab/Drive IO issue) (Ref: Issue #13) | High |
| Environment | Google Colab and Drive interaction causing data access bugs (Ref: Issue #13) | Medium |
| Training Stability | Loss fails to converge (stays > 1.0) after 300 iterations (Ref: Issue #14) | High |
| Inference | Predicted masks are entirely white (Ref: Issue #15) | High |
| Metrics | HD and IoU loss curves remain flat during training (Ref: Issue #15) | High |
| Preprocessing | No preprocessing pipeline provided for abdomen dataset (Ref: Issue #16) | Medium |
| Training Stability | Attention UNet loss plateaus after 20 epochs (Ref: Issue #17) | High |
| Documentation | Unclear provenance of liver image dataset (Ref: Issue #18) | Low |
| Inference | `ValueError: The truth value of an array...` in prediction thresholding (Ref: Issue #19) | Medium |
| Inference | Hardcoded prediction logic assumes specific shape `[3, 256, 156]` (Ref: Issue #19) | Medium |
| File Management | `FileNotFoundError` for saved model paths (Ref: Issue #20) | Medium |
| Usability | General confusion on how to utilize custom user datasets (Ref: Issue #21) | Medium |
| Metrics | ZeroDivisionError in validation loop line 149 (Ref: Issue #22) | High |
| Tensor Operations | RuntimeError due to broadcast shape mismatch `[1, 400, 400]` vs `[3, 400, 400]` (Ref: Issue #23) | High |
| Data Preparation | No tools to convert DSB2018 dataset to readable format (Ref: Issue #24) | Medium |
| Evaluation | Lack of standard evaluation metrics (Accuracy, Precision, Recall, F1) (Ref: Issue #25) | Medium |

## 2. Proposal: PyTorch Modernization

To modernize the codebase and improve performance, we propose adopting PyTorch 2.x features.

**Technical Details:**
*   **torch.compile:** This feature leverages JIT compilation to fuse PyTorch operations into optimized kernels, significantly reducing overhead and improving inference and training speed on modern GPUs. It captures the PyTorch graph and optimizes it.
*   **Graph Capture (CUDA Graphs):** PyTorch 2.x improves support for capturing CUDA graphs, which replay a sequence of kernel launches. This minimizes the CPU-launch overhead, essential for maximizing GPU utilization in iterative workloads like UNet training.

**Environment Requirements:**
We recommend upgrading the minimum supported Python version to **Python 3.10** to fully leverage PyTorch 2.x optimizations and ecosystem compatibility.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response
