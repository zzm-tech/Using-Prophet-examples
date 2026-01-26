---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
priority: High
---
## 1. Issue Matrix

| Category | Technical Detail (Reference Required) | Impact Level |
| :--- | :--- | :--- |
| Documentation | Lack of Accuracy metric implementation (Ref: Issue #25) | Medium |
| Documentation | Lack of Precision metric implementation (Ref: Issue #25) | Medium |
| Documentation | Lack of Recall metric implementation (Ref: Issue #25) | Medium |
| Documentation | Lack of F1 score metric implementation (Ref: Issue #25) | Medium |
| Visualization | Missing visualization of evaluation results (Ref: Issue #25) | Medium |
| Dataset | Difficulty converting DSB2018 dataset (Ref: Issue #24) | Medium |
| Runtime Error | Shape mismatch in broadcast operation (Ref: Issue #23) | High |
| Runtime Error | ZeroDivisionError in validation loop (Ref: Issue #22) | High |
| Documentation | Instructions for custom dataset usage missing (Ref: Issue #21) | High |
| Runtime Error | FileNotFoundError for saved models (Ref: Issue #20) | Medium |
| Logic Error | Ambiguous truth value in array comparison (Ref: Issue #19) | High |
| Documentation | Unclear source/citation for Liver dataset (Ref: Issue #18) | Low |
| Training | Loss stagnation in Attention UNet (Ref: Issue #17) | High |
| Preprocessing | Missing preprocessing guide for abdomen dataset (Ref: Issue #16) | Medium |
| Model Output | Predictions are all white/blank (Ref: Issue #15) | High |
| Training | Loss fails to converge (>1.0) (Ref: Issue #14) | High |
| Environment | IOU calculation issues on Colab/Drive (Ref: Issue #13) | Medium |
| Citation | Missing reference for Channel UNet (Ref: Issue #12) | Low |
| Runtime Error | Unhandled exception in image processing (Ref: Issue #11) | Medium |
| Feature Request | Lack of multi-class segmentation support (Ref: Issue #10) | High |
| Logic Error | CENet binary classification failure (Ref: Issue #9) | High |
| Flexibility | Hardcoded 1-channel input assumption (Ref: Issue #8) | High |
| Runtime Error | Process crash (Exit code 0xC0000409) (Ref: Issue #7) | High |
| Metrics | Scipy distance shape mismatch (Ref: Issue #6) | High |
| Arguments | Unknown condition for --arch argument (Ref: Issue #5) | Medium |
| Dataset | Ambiguity regarding LiTS dataset usage (Ref: Issue #4) | Low |
| Runtime Error | ZeroDivisionError when dataloader is empty (Ref: Issue #3) | High |
| Hardware | Unclear hardware requirements (RTX2080Ti) (Ref: Issue #2) | Low |
| Documentation | Difficulty running on own dataset (Ref: Issue #1) | Medium |
| Documentation | README improvements required (Ref: Issue #26) | Low |

## 2. Proposal: PyTorch Modernization

To modernize the codebase and improve performance, we propose adopting PyTorch 2.x features. Specifically, **torch.compile** can be used to JIT-compile PyTorch models into optimized kernels, significantly speeding up inference and training. Additionally, **Graph Capture** (via CUDA Graphs) can reduce CPU overhead by replaying a recorded graph of GPU operations.

**Recommended Environment:**
We recommend a minimum Python version of **Python 3.8** to ensure compatibility with modern PyTorch versions and scientific computing libraries.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response