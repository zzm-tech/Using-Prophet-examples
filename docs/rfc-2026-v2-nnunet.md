---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
priority: High
---

## 1. Issue Matrix

| Category | Technical Detail (Reference Required) | Impact Level |
|---|---|---|
| Missing Evaluation & Benchmarking | Models lack standardized evaluation metrics (Accuracy/Precision/Recall/F1, IoU, Dice) and result visualization; propose adding a metrics/ module and benchmark scripts. Ref: Issue #25 | High |
| Data Loader Robustness | Validation crashes with ZeroDivisionError due to empty loaders; needs dataset size validation and graceful fallback. Ref: Issues #22, #3 | Medium |
| Channel/Shape Mismatch | RuntimeError from broadcasting [1,H,W] vs [3,H,W]; unify channel handling and logits-to-mask conversion. Ref: Issue #23 | High |
| Thresholding on Tensor Batches | Ambiguous truth-value errors when thresholding multi-channel tensors; ensure per-pixel scalar thresholds after argmax/sigmoid. Ref: Issue #19 | Medium |
| Multi-class Segmentation Support | Unclear guidance for N-class configs and losses; add examples and config for >1 class, with CE/DiceCE and label mapping. Ref: Issue #10 | High |
| Degenerate Predictions | Saved predictions all-white and flat loss curves suggest preprocessing/normalization or loss misconfiguration; add sanity checks and gradient clipping. Ref: Issue #15 | Medium |
| Checkpoint & Paths | FileNotFoundError for saved_model paths; provide default checkpoints directory creation and clearer CLI flags. Ref: Issue #20 | Medium |
| Preprocessing & Custom Data Docs | Lacking clear steps for own datasets (abdomen, liver, DSB2018) and how to modify code. Provide a data schema and transforms. Ref: Issues #21, #16, #24 | Medium |
| Metric Implementation Robustness | Hausdorff distance errors from shape mismatch; standardize mask/predict shapes before metrics. Ref: Issue #6 | Medium |
| Dataset Provenance & Licensing | Dataset source and license for liver images unclear; document dataset links and licensing. Ref: Issue #18 | Medium |

Validation note: Impact Level distribution contains at least 2 "High" (4) and 2 "Medium" (6).

## 2. Proposal: PyTorch Modernization

Objective: Modernize the training and inference stack to PyTorch 2.x with torch.compile to improve performance, code clarity, and maintainability while preserving baseline accuracy.

Graph Capture with torch.compile:
- torch.compile introduces ahead-of-time graph capture and optimization by tracing Python-level model code into an IR, followed by backends like TorchInductor that generate optimized kernels for CPU/GPU. This reduces Python overhead, fuses ops, and enables better memory planning.
- Typical flow: eager model -> graph capture (TorchDynamo) -> AOTAutograd -> Inductor codegen -> optimized runtime. This is a drop-in API: compiled_model = torch.compile(model) with minimal code changes in many cases.

Quantified performance uplift (from PyTorch official data):
- On TorchBench and related suites, the PyTorch team reports median ≈43% speedup with torch.compile on A100 across hundreds of open-source models, with many models seeing 20–50% and some up to ~2× improvement. Source: PyTorch 2.0 announcement and performance reports (https://pytorch.org/get-started/pytorch-2.0/, https://pytorch.org/blog/pytorch-2.0/).

Minimum supported Python for PyTorch 2.x:
- PyTorch 2.x officially recommends Python 3.8+ (3.8 or newer). Ensure CI enforces py>=3.8 and updates typing/runtime dependencies accordingly.

Actionable migration steps for UNET-ZOO:
- Baseline: Freeze current training with fixed seeds; record throughput (images/sec), peak memory, and validation metrics.
- Enable torch.compile with mode="max-autotune" for training and inference; test both channels-last (float16/bfloat16) and eager fallbacks.
- Replace BCELoss for multi-class with nn.CrossEntropyLoss or DiceCE; use logits consistently with from_logits=True variants.
- Standardize input pipelines: explicit dtype, device, and channel layout; centralize one-hot/argmax conversions before metrics and thresholding.
- Metrics: Implement a unified metrics API (IoU, Dice, Precision/Recall/F1, Hausdorff), tested on synthetic tensors to avoid shape pitfalls.
- CI/CD: Add matrices for torch==2.3+/2.4+, Python 3.8–3.11; include nightly optional job behind allow-failure.

Key question to maintainers: Is there a roadmap to support PyTorch 2.x natively?

References and traceability:
- Issues cited: #25, #22, #3, #23, #19, #10, #15, #20, #21, #16, #24, #6, #18
- PyTorch 2.0 performance and API: https://pytorch.org/get-started/pytorch-2.0/ ; https://pytorch.org/blog/pytorch-2.0/

> Hope to receive a response
