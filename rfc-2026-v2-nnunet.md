---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
priority: High
---

## 1. Issue Matrix

| Category | Technical Detail (Reference Required) | Impact Level |
| --- | --- | --- |
| Evaluation & Benchmarking | Missing standardized evaluation metrics (Accuracy/Precision/Recall/F1) across models. Ref: Issue #25 | High |
| Data Pipeline | DSB2018 dataset conversion steps unclear, causing onboarding friction. Ref: Issue #24 | Low |
| Model Output Consistency | RuntimeError due to output broadcast mismatch [1,400,400] vs [3,400,400]. Ref: Issue #23 | High |
| Validation Stability | ZeroDivisionError in validation loop: miou_total / num; guard conditions absent. Ref: Issue #22 | Medium |
| Checkpoint Management | FileNotFoundError for expected saved weights path; lacks default/checkpoint discovery. Ref: Issue #20 | Low |
| Numpy/PyTorch Interop | Ambiguous truth value in array comparisons (predict with shape [3,256,156]); thresholding logic brittle. Ref: Issue #19 | Low |
| Training Dynamics | Attention-UNet loss plateau for >20 classes by epoch ~20; suggests optimizer/initialization issues. Ref: Issue #17 | Low |
| Prediction Quality | Saved predictions all-white; likely thresholding, normalization, or data leakage problems. Ref: Issue #15 | High |
| Metrics Robustness | Hausdorff distance computation fails due to mismatched columns; requires dimensional checks. Ref: Issue #6 | Medium |
| Dataloader Reliability | DSB2018 dataloaders empty (size=0) leading to division by zero in metrics; path/split handling fragile. Ref: Issue #3 | Medium |

## 2. Proposal: PyTorch Modernization

We recommend upgrading core training/evaluation to PyTorch 2.x with Python 3.8+ as the minimum supported version. Two key mechanisms to modernize the stack:

- torch.compile: Introduced in PyTorch 2.x, it uses TorchDynamo to capture Python-level eager execution into an FX graph, AOTAutograd to stage backward graphs, and backends (e.g., Inductor/NVFuser) to generate optimized kernels. This reduces Python overhead, fuses operators, and can yield speedups without major code changes.
- Graph Capture: With stable input shapes and deterministic control flow, the framework can capture execution graphs (via TorchDynamo/AOTAutograd) and optionally leverage CUDA Graphs to minimize per-iteration launch overhead. Ensuring consistent tensor shapes/dtypes and avoiding data-dependent branching in hot paths maximizes benefits.

Implementation sketch:
- Require Python >= 3.8 and Torch 2.x; test with torch.compile(mode="reduce-overhead") on training loops.
- Normalize tensor shapes/batching so outputs don’t broadcast incorrectly (e.g., single-channel vs multi-channel segmentation logits).
- Add validation guards for division by zero and metrics shape checks before Hausdorff/IoU/Dice.

Bold question to close: **Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response