---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
priority: High
---

## 1. Issue Matrix

| Category | Technical Detail (Reference Required) | Impact Level |
| :--- | :--- | :--- |
| Feature Request | Lack of Accuracy evaluation metric (Ref: Issue #25) | Medium |
| Feature Request | Lack of Precision evaluation metric (Ref: Issue #25) | Medium |
| Feature Request | Lack of Recall evaluation metric (Ref: Issue #25) | Medium |
| Feature Request | Lack of F1 evaluation metric (Ref: Issue #25) | Medium |
| Feature Request | Missing visualization for evaluation results (Ref: Issue #25) | Medium |
| Documentation | Dataset conversion instructions for DSB2018 (Ref: Issue #24) | Low |
| Bug | RuntimeError: Broadcast shape mismatch [1, 400, 400] vs [3, 400, 400] (Ref: Issue #23) | High |
| Bug | ZeroDivisionError in validation loop (Ref: Issue #22) | High |
| Documentation | Lack of instructions for using custom datasets (Ref: Issue #21) | Medium |
| Bug | FileNotFoundError for saved models (Ref: Issue #20) | Medium |
| Bug | Ambiguous truth value of array in prediction thresholding (Ref: Issue #19) | Medium |
| Documentation | Unclear source of Liver dataset (Ref: Issue #18) | Low |
| Model Performance | Attention UNet loss plateau / not decreasing (Ref: Issue #17) | High |
| Documentation | Lack of preprocessing guides for abdomen dataset (Ref: Issue #16) | Medium |
| Model Performance | Predicted output images are all white (Ref: Issue #15) | High |
| Model Performance | Loss remains high (>1.0) after 300 iterations (Ref: Issue #14) | High |
| Environment | IoU is 0 due to potential Colab/Drive I/O bug (Ref: Issue #13) | Medium |
| Documentation | Missing citation reference for channel_unet (Ref: Issue #12) | Low |
| Usage | Runtime image errors (Ref: Issue #11) | Low |
| Feature Request | Guidance for multi-class segmentation modification (Ref: Issue #10) | Medium |
| Bug | CENet binary classification failure (Ref: Issue #9) | High |
| Bug | Incorrect handling of background class in CENet inputs (Ref: Issue #9) | High |
| Usage | Failure when modifying for 3-channel datasets (Ref: Issue #8) | Medium |
| Environment | Process exit code 0xC0000409 on DRIVE dataset (Ref: Issue #7) | High |
| Bug | ValueError: u and v need to have the same number of columns (Ref: Issue #6) | Medium |
| Usage | Unknown condition flag --arch during test (Ref: Issue #5) | Medium |
| Documentation | Clarification on Liver dataset origin (Ref: Issue #4) | Low |
| Bug | ZeroDivisionError due to empty dataloaders (Ref: Issue #3) | High |
| Documentation | Hardware requirements inquiry (RTX2080Ti) (Ref: Issue #2) | Low |
| Documentation | Instructions for running on own dataset (Ref: Issue #1) | Medium |

## 2. Proposal: PyTorch Modernization

With the release of PyTorch 2.x, the framework has introduced significant performance improvements through compilation.

*   **torch.compile**: This is the primary API for PyTorch 2.0. It wraps your model and compiles it into optimized kernels. It reduces Python overhead and enables operator fusion, leading to faster training and inference times on current hardware like NVIDIA GPUs.
*   **Graph Capture**: This mechanism traces the execution of the model to build a static computation graph. By capturing the graph, PyTorch can analyze the whole program (or parts of it) to apply optimizations that are impossible in eager mode, such as fusing memory-bound operations.

**Recommendation:**
We strongly recommend upgrading the project environment to support **Python 3.10+** to fully leverage these modern features and ensure compatibility with the latest PyTorch ecosystem.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response
