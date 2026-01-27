---
report_type: DeepAudit
target: yaml/pyyaml
status: Final
---

## 1. Language & Version Matrix

| Language | Version Standard | Evidence File |
| :--- | :--- | :--- |
| Python | 3.8+ (tested up to 3.13) | `setup.py` |
| Cython | Extension (Unspecified version) | `setup.py` |
| YAML | 1.1 | `setup.py` |

The repository is primarily a Python project (`setup.py`, `pyproject.toml`) implementing a YAML 1.1 parser and emitter. It supports Python versions 3.8 through 3.13 as evidenced by the classifiers in `setup.py`. It uses Cython for building C extensions (`yaml/_yaml.pyx`).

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
  {"id": 907, "type": "Issue", "title": "ConstructorError handler accesses node.id causing AttributeError"},
  {"id": 906, "type": "Issue", "title": "IndexError in scan_tag() and check_key() on empty input"},
  {"id": 905, "type": "Issue", "title": "full_load() method shows inconsistent behavior when handling YAML tags."},
  {"id": 904, "type": "Issue", "title": "Reader.peek(index) throws IndexError when the stream ends, instead of returning '\\0'"},
  {"id": 903, "type": "Issue", "title": "Segfault in Python 3.14.0a5, PyYaml 6.0.3"},
  {"id": 902, "type": "Issue", "title": "Unhashable type: list in yaml.org example"}
]
```

> Audit completed by yyds