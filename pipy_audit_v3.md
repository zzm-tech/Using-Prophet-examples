---
report_type: DeepAudit
target: yaml/pyyaml
status: Final
---

## 1. Language & Version Matrix

| Language | Version Standard | Evidence File |
| :--- | :--- | :--- |
| Python | >= 3.8 | `setup.py`, `tox.ini` |
| Cython | > 3 (implied) | `setup.py`, `yaml/_yaml.pyx` |
| C | C90 (LibYAML) | `setup.py`, `LIBYAML_CHECK` |

### Language Analysis
The repository is primarily a Python package (`pyyaml`) that provides YAML parsing and emitting. It supports Python versions 3.8 through 3.13 as evidenced by `setup.py` classifiers and `tox.ini` environments. The core performance-critical components are implemented in Cython (`yaml/_yaml.pyx`) which compiles to C and links against the `libyaml` C library. The build system in `setup.py` handles the compilation of these extensions, with a fallback to pure Python if compilation fails or is disabled.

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
  {"id": 3788514528, "type": "Issue", "title": "ConstructorError handler accesses node.id causing AttributeError"},
  {"id": 3788321431, "type": "Issue", "title": "IndexError in scan_tag() and check_key() on empty input"},
  {"id": 3763455057, "type": "Issue", "title": "full_load() method shows inconsistent behavior when handling YAML tags."},
  {"id": 3763342113, "type": "Issue", "title": "Reader.peek(index) throws IndexError when the stream ends, instead of returning '\\0'"},
  {"id": 3721382993, "type": "Issue", "title": "Segfault in Python 3.14.0a5, PyYaml 6.0.3"},
  {"id": 3666850076, "type": "Issue", "title": "Unhashable type: list in yaml.org example"}
]
```

> Audit completed by yyds
