---
report_type: DeepAudit
target: yaml/pyyaml
status: Final
---

## 1. Language & Version Matrix

| Language | Version Standard | Evidence File |
| :--- | :--- | :--- |
| Python | 3.8, 3.9, 3.10, 3.11, 3.12, 3.13 | setup.py, tox.ini |
| Cython | < 3.13 (older), >= 3.13 (>=3.0) | pyproject.toml |
| C | Implied (LibYAML) | setup.py, yaml/_yaml.pyx |

### Analysis
The repository primarily uses Python, supporting a wide range of versions from 3.8 to 3.13 as evidenced by `setup.py` classifiers and `tox.ini` environments. It utilizes Cython for performance extensions (`yaml/_yaml.pyx`), with specific version requirements managed in `pyproject.toml` conditional on the Python version. The presence of C-based extensions (LibYAML bindings) confirms the use of C/Cython for the underlying parser implementation.

## 2. Activity Sampling Log

Here is the raw data sample:

```json
[
  {"id": 3188481403, "type": "PR", "title": "Enable CodeQL Python code scanning"},
  {"id": 2969343122, "type": "PR", "title": "Accept `str` subclasses in SafeRepresenter (fixes support of enum.StrEnum)"},
  {"id": 2919275500, "type": "PR", "title": "SafeConstructor.yaml_flatteners, to enable pluggable flattening akin to add_constructors"},
  {"id": 2861930826, "type": "PR", "title": "Release 6.0.3"},
  {"id": 2844980997, "type": "PR", "title": "fix: Issue #886"},
  {"id": 2818888696, "type": "PR", "title": "Proposal for solving issue #379"},
  {"id": 2798535493, "type": "PR", "title": "Add multithreaded test scenarios to start testing free-threading"},
  {"id": 2777314296, "type": "PR", "title": "BLD: PEP 639 compliance (declare license-files)"},
  {"id": 2717171907, "type": "PR", "title": "allow riscv64 package wheel"},
  {"id": 2698196507, "type": "PR", "title": "Feature/rust backend migration"},
  {"id": 3788514528, "type": "Issue", "title": "ConstructorError handler accesses node.id causing AttributeError"},
  {"id": 3788321431, "type": "Issue", "title": "IndexError in scan_tag() and check_key() on empty input"},
  {"id": 3763455057, "type": "Issue", "title": "full_load() method shows inconsistent behavior when handling YAML tags."},
  {"id": 3763342113, "type": "Issue", "title": "Reader.peek(index) throws IndexError when the stream ends, instead of returning '\\0'"},
  {"id": 3721382993, "type": "Issue", "title": "Segfault in Python 3.14.0a5, PyYaml 6.0.3"},
  {"id": 3666850076, "type": "Issue", "title": "Unhashable type: list in yaml.org example"},
  {"id": 3535068640, "type": "Issue", "title": "[Bug]: Unsafe Loader Allows Arbitrary Command Execution"},
  {"id": 3535067069, "type": "Issue", "title": "[Bug]: Invalid Timestamp and Complex Scalars Raise AttributeError and Crash"},
  {"id": 3535066246, "type": "Issue", "title": "[Bug]: Malformed Numeric Scalars Crash SafeLoader with ValueError"},
  {"id": 3535065960, "type": "Issue", "title": "[Bug]: YAML Merge Keys Drive Exponential Expansion DoS"}
]
```

> Audit completed by yyds
