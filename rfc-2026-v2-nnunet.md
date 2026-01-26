---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
priority: High
---

## 1. Issue Matrix

| Category | Technical Detail (Reference Required) | Impact Level |
| :--- | :--- | :--- |
| Metric | Missing Accuracy metric for model evaluation. Ref: Issue #25 | Medium |
| Metric | Missing Precision metric for model evaluation. Ref: Issue #25 | Medium |
| Metric | Missing Recall metric for model evaluation. Ref: Issue #25 | Medium |
| Metric | Missing F1 score for model evaluation. Ref: Issue #25 | Medium |
| Dataset | DSB2018 dataset format incompatibility (conversion needed). Ref: Issue #24 | Medium |
| Dataset | Lack of data conversion scripts for public datasets. Ref: Issue #24 | Medium |
| Runtime | RuntimeError: output shape [1, 400, 400] vs broadcast shape [3, 400, 400]. Ref: Issue #23 | High |
| Runtime | Broadcast mismatch error during validation step. Ref: Issue #23 | High |
| Runtime | ZeroDivisionError in `aver_iou = miou_total / num`. Ref: Issue #22 | High |
| Runtime | Unhandled empty validation set causing division by zero. Ref: Issue #22 | High |
| Documentation | Lack of documentation for integrating custom datasets. Ref: Issue #21 | Medium |
| Runtime | FileNotFoundError: Model checkpoint path hardcoded or missing. Ref: Issue #20 | High |
| Runtime | ValueError: Ambiguous truth value in numpy array (use a.any() or a.all()). Ref: Issue #19 | High |
| Logic | Incorrect thresholding logic causing boolean ambiguity error. Ref: Issue #19 | High |
| Training | Loss stagnation (convergence failure) in Attention UNet. Ref: Issue #17 | High |
| Inference | Saved prediction images are all white (inference degradation). Ref: Issue #15 | High |
| Training | High loss persistence (>1.0) after 300 epochs. Ref: Issue #14 | High |
| Metric | IoU calculation returning zero or very small values constantly. Ref: Issue #13 | High |
| Environment | Interaction bug between Colab and Google Drive causing data issues. Ref: Issue #13 | Medium |
| Data Loading | Image loading or processing error causing blank/wrong input. Ref: Issue #11 | High |
| Logic | Binary Cross Entropy Loss used with single input channel incorrectly. Ref: Issue #9 | High |
| Logic | Background class handling missing in CENet implementation. Ref: Issue #9 | High |
| Model | Hardcoded channel numbers incompatible with 3-channel datasets. Ref: Issue #8 | Medium |
| Runtime | Process finished with exit code -1073740791 (0xC0000409) - Segmentation Fault. Ref: Issue #7 | High |
| Runtime | ValueError: `u` and `v` need to have the same number of columns in SciPy `directed_hausdorff`. Ref: Issue #6 | High |
| Interface | Argument parsing error: unknown condition `--arch`. Ref: Issue #5 | Medium |
| Runtime | ZeroDivisionError in average IoU calculation (DSB2018Cell). Ref: Issue #3 | High |
| Environment | Unclear hardware requirements (RTX2080Ti sufficiency). Ref: Issue #2 | Medium |
| Documentation | Missing guide for "own dataset" integration and preprocessing. Ref: Issue #1 | Medium |
| Documentation | Reproducibility improvements needed (README update). Ref: PR #26 | Medium |

## 2. Proposal: PyTorch Modernization

To modernize the codebase and improve performance, we propose adopting **PyTorch 2.x** features.

1.  **`torch.compile`**: This is a Just-In-Time (JIT) compiler for PyTorch code. It wraps your model and compiles it into optimized kernels, significantly speeding up training and inference with minimal code changes (often just `model = torch.compile(model)`).
2.  **Graph Capture**: PyTorch 2.x uses graph capture mechanisms (like TorchDynamo) to analyze the execution graph of the model. This allows for whole-graph optimizations, reducing Python overhead and enabling efficient fusion of operations.

**Recommended Environment**:
We explicitly recommend upgrading the project to support **Python 3.10+**.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response
