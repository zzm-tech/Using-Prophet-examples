---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
priority: High
---

## 1. Issue Matrix

| Category | Technical Detail (Reference Required) | Impact Level |
| :--- | :--- | :--- |
| Metric | Lack of Accuracy metric (Ref: Issue #25) | Medium |
| Metric | Lack of Precision metric (Ref: Issue #25) | Medium |
| Metric | Lack of Recall metric (Ref: Issue #25) | Medium |
| Metric | Lack of F1 Score metric (Ref: Issue #25) | High |
| Visualization | Missing visualization of evaluation results (Ref: Issue #25) | Medium |
| Dataset | DSB2018 dataset conversion guide needed (Ref: Issue #24) | Medium |
| Runtime | RuntimeError: broadcast shape mismatch (Ref: Issue #23) | High |
| Runtime | ZeroDivisionError in validation loop (Ref: Issue #22) | High |
| Documentation | Lack of documentation on custom dataset usage (Ref: Issue #21) | Medium |
| Runtime | FileNotFoundError for pre-trained models (Ref: Issue #20) | Medium |
| Logic | Ambiguous truth value in prediction array (Ref: Issue #19) | High |
| Dataset | Unclear origin of liver dataset (Ref: Issue #18) | Medium |
| Training | Attention UNet loss convergence failure (Ref: Issue #17) | High |
| Preprocessing | Missing instructions for abdomen dataset (Ref: Issue #16) | Medium |
| Output | Saved predict images are all white (Ref: Issue #15) | High |
| Training | Loss stagnation during training (Ref: Issue #14) | High |
| Metric | IOU calculation bugs in Colab/Drive environment (Ref: Issue #13) | High |
| Documentation | Missing citation for channel_unet (Ref: Issue #12) | Medium |
| UI/Display | Unresolved image display error (Ref: Issue #11) | Medium |
| Feature | Guidance for multi-class segmentation (Ref: Issue #10) | Medium |
| Training | CENet binary classification failure (Ref: Issue #9) | High |
| Compatibility | Incompatibility with 3-channel datasets (Ref: Issue #8) | High |
| Runtime | Process crash with exit code 0xC0000409 (Ref: Issue #7) | High |
| Library | Scipy distance ValueError (u/v columns mismatch) (Ref: Issue #6) | High |
| CLI | Argument parsing error (--arch unknown) (Ref: Issue #5) | Medium |
| Dataset | Clarification on LIST liver dataset (Ref: Issue #4) | Medium |
| Runtime | ZeroDivisionError in DSB2018Cell training (Ref: Issue #3) | High |
| Hardware | Hardware requirements clarification (RTX2080Ti) (Ref: Issue #2) | Medium |
| Documentation | General guide for running on own dataset (Ref: Issue #1) | Medium |
| Documentation | README reproducibility improvements (Ref: PR #26) | Medium |

## 2. Proposal: PyTorch Modernization

The current implementation relies on older PyTorch paradigms. We propose modernizing the codebase to leverage PyTorch 2.x features:

1.  **`torch.compile`**: This is a Just-In-Time (JIT) compiler that can significantly speed up PyTorch models with minimal code changes. It optimizes the execution of the model by fusing operations and using efficient kernels.
2.  **Graph Capture**: utilizing mechanisms like CUDA Graphs (often integrated with `torch.compile` via modes like `reduce-overhead`) can drastically reduce CPU launch overhead, which is crucial for UNet-like models where individual kernel execution times might be small.

**Environment Requirement**: We recommend upgrading the minimum supported Python version to **Python 3.10**.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response
