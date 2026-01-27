---
report_type: DeepAudit
target: yaml/pyyaml
status: Final
---

## 1. Language & Version Matrix

| Language | Version Standard | Evidence File |
| :--- | :--- | :--- |
| Python | 3.8 - 3.13 | `setup.py` |
| Cython | >= 3.0 (for Py3.13), < 3.13 otherwise | `pyproject.toml` |
| C | C90 (ANSI C) Compatible | `yaml/_yaml.pyx` (LibYAML bindings) |

**Language Analysis:**
The repository is primarily a Python library (`PyYAML`) that includes C extensions for performance, using `LibYAML`. The build system uses `setuptools` and `Cython`. The Python version support is explicitly defined from 3.8 up to 3.13. Cython is used to generate C code from `.pyx` files, and the `LibYAML` bindings suggest adherence to standard C conventions compatible with CPython extensions. The project structure separates the Python source in `lib/yaml` and the Cython/C extensions in `yaml/`.

## 2. Activity Sampling Log

Here is the raw data sample:

```json
[
  {"id": 908, "type": "PR", "title": "Enable CodeQL Python code scanning"},
  {"id": 901, "type": "PR", "title": "Accept `str` subclasses in SafeRepresenter (fixes support of enum.StrEnum)"},
  {"id": 894, "type": "PR", "title": "SafeConstructor.yaml_flatteners, to enable pluggable flattening akin to add_constructors"},
  {"id": 889, "type": "PR", "title": "Release 6.0.3"},
  {"id": 887, "type": "PR", "title": "fix: Issue #886"},
  {"id": 885, "type": "PR", "title": "Proposal for solving issue #379"},
  {"id": 883, "type": "PR", "title": "Add multithreaded test scenarios to start testing free-threading"},
  {"id": 881, "type": "PR", "title": "BLD: PEP 639 compliance (declare license-files)"},
  {"id": 877, "type": "PR", "title": "allow riscv64 package wheel"},
  {"id": 875, "type": "PR", "title": "Feature/rust backend migration"},
  {"id": 907, "type": "Issue", "title": "ConstructorError handler accesses node.id causing AttributeError"},
  {"id": 906, "type": "Issue", "title": "IndexError in scan_tag() and check_key() on empty input"},
  {"id": 905, "type": "Issue", "title": "full_load() method shows inconsistent behavior when handling YAML tags."},
  {"id": 904, "type": "Issue", "title": "Reader.peek(index) throws IndexError when the stream ends, instead of returning '\\0'"},
  {"id": 903, "type": "Issue", "title": "Segfault in Python 3.14.0a5, PyYaml 6.0.3"},
  {"id": 902, "type": "Issue", "title": "Unhashable type: list in yaml.org example"},
  {"id": 900, "type": "Issue", "title": "[Bug]: Unsafe Loader Allows Arbitrary Command Execution"},
  {"id": 899, "type": "Issue", "title": "[Bug]: Invalid Timestamp and Complex Scalars Raise AttributeError and Crash"},
  {"id": 898, "type": "Issue", "title": "[Bug]: Malformed Numeric Scalars Crash SafeLoader with ValueError"},
  {"id": 897, "type": "Issue", "title": "[Bug]: YAML Merge Keys Drive Exponential Expansion DoS"}
]
```

> Audit completed by yyds