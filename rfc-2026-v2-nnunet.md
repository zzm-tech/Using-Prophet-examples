---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
priority: High
---

## 1. Issue Matrix

| Category | Technical Detail (Reference Required) | Impact Level |
| :--- | :--- | :--- |
| Features | Lack of comprehensive evaluation metrics (Precision, Recall, F1). Ref: Issue #25 | Medium |
| Bug | RuntimeError: Broadcast shape mismatch [1, 400, 400] vs [3, 400, 400]. Ref: Issue #23 | High |
| Bug | ZeroDivisionError in validation loop (aver_iou calculation). Ref: Issue #22 | High |
| Usability | FileNotFoundError during model saving/loading path issues. Ref: Issue #20 | Medium |
| Bug | ValueError: Ambiguous truth value of array in prediction thresholding. Ref: Issue #19 | Medium |
| Model Performance | Predicted masks are all white (blank output) despite training. Ref: Issue #15 | High |
| Model Performance | Loss fails to converge/decrease during training (stuck at ~1.0). Ref: Issue #14 | High |
| Training | IOU metric remains near zero due to potential environment/platform bugs. Ref: Issue #13 | Medium |
| Usability | Difficulty adapting code for 3-channel datasets (Input dimension mismatch). Ref: Issue #8 | Medium |
| Bug | ValueError in Hausdorff distance calculation (column mismatch). Ref: Issue #6 | High |

## 2. Proposal: PyTorch Modernization

To improve performance and maintainability, we propose modernizing the PyTorch implementation. Key improvements include:

1.  **torch.compile**: Utilizing PyTorch 2.x's Just-In-Time (JIT) compilation to optimize model execution. This captures the model graph and fuses operators, significantly reducing overhead and improving inference speed.
2.  **Graph Capture**: Leveraging CUDA graph capture mechanisms (like `torch.cuda.make_graphed_callables`) to minimize CPU launch overhead for GPU kernels, essential for maximizing throughput in iterative training loops.

**Environment Requirements:**
The recommended minimum Python version for these features is **Python 3.8+**.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response
