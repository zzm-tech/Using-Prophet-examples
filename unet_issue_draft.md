---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---
## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Documentation / Usability | Multiple users (#1, #8, #16, #21) struggle with adapting the codebase for custom datasets due to unclear data format requirements and preprocessing steps. | High |
| Runtime Stability | Frequent runtime errors reported (ZeroDivisionError #22, Shape Mismatch #23, FileNotFoundError #20) indicating fragile error handling and hardcoded paths. | High |
| Model Evaluation | Missing standard performance metrics (Accuracy, Precision, Recall #25) and bugs in existing metrics calculation (Hausdorff distance #6). | Medium |

## 2. Proposal: PyTorch Modernization

PyTorch 2.x introduces significant performance improvements and usability features. Key among them is `torch.compile`, which can optimize models for faster inference and training without requiring changes to the model architecture. This upgrade would benefit the UNET-ZOO by reducing training time and improving inference latency, making the models more accessible for research and production use. Additionally, newer PyTorch versions offer better support for modern hardware and clearer error messages.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response
