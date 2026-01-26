---
title: Community Feedback Report
target_repo: Andy-zhujunwen/UNET-ZOO
type: RFC
---

## 1. Issue Matrix

| Category | Technical Detail | Impact Level |
| :--- | :--- | :--- |
| Data Pipeline | High friction in adapting custom datasets due to rigid data loading logic and lack of multi-channel support, leading to blocking errors like `ZeroDivisionError`. | High |
| Robustness | Frequent runtime crashes caused by unhandled shape mismatches (`RuntimeError`) and metric calculation edge cases (e.g., `ValueError` in Hausdorff distance). | High |
| Observability | Lack of comprehensive performance indicators (Precision, Recall, F1) hampers the ability to scientifically evaluate and compare model effectiveness. | Medium |

## 2. Proposal: PyTorch Modernization

The current codebase could significantly benefit from migrating to PyTorch 2.x. Features like `torch.compile` offer substantial performance improvements by optimizing the execution graph, reducing training latency and memory overhead without requiring major architectural changes. This would also align the project with the modern deep learning ecosystem, ensuring better compatibility and long-term maintainability.

**Is there a roadmap to support PyTorch 2.x natively?**

> Hope to receive a response