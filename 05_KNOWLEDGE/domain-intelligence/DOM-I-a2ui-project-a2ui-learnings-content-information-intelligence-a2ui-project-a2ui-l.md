# Domain I — Content & Information Intelligence: Content & Information Intelligence: a2ui-project-a2ui-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "a2ui-project-a2ui-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T04:16:24.028Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-a2ui-project-a2ui-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [a2ui-project-a2ui-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T04:16:24.028Z`  
> **Learning ID**: `LEARN-EVO-a2ui-project-a2ui-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from a2ui-project-a2ui-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/a2ui-project-a2ui-learnings.md`  
> **Source**: github ([https://github.com/a2ui-project/a2ui](https://github.com/a2ui-project/a2ui))  
> **Source Version**: `9b695fb3`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T04:16:09.296Z  
> **Learning ID**: `learn-github-a2ui-project-a2ui`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): a2ui-project/a2ui

> **Canonical Artifact**: `07_PROJECT_LEARNING/a2ui-project-a2ui-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/a2ui-project/a2ui](https://github.com/a2ui-project/a2ui))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T04:16:09.290Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `a2ui-project/a2ui`
- **Description**: Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md
- **Stars / Engagement**: 19811 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.agents/skills/a2ui-generate-pydantic-models/scripts/engine.py`
```
# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Core Pydantic v2 code generation engine for converting JSON Schemas to Python types."""

import inspect
import json
import math
from typing import Any
from utils import (
    ensure_v_prefix,
    to_pascal_case,
    to_snake_case,
    version_to_underscore,
)

# Property key through which a generator supplies a field's exact Python type.
PYTHON_TYPE_KEY = "x-python-type"

# Keywords that `map_json_type_to_python` turns into a type, or that only
# annotate one. Strict mode rejects any other keyword, which the type would
# not enforce.
_STRICT_TYPE_KEYWORDS = frozenset({
    "$ref",
    "additionalProperties",
    "allOf",
    "anyOf",
    "const",
    "default",
    "description",
    "enum",
    "items",
    "oneOf",
    "properties",
    "required",
    "type",
})

# Keywords that only annotate a schema, which may sit next to a keyword that
# determines the whole type (`$ref`, `const`, a union or a one-item `allOf`).
_ANNOTATION_KEYWORDS = frozenset({"description", "default"})

# Keywords that only apply to a schema with an explicit `type`.
_TYPED_KEYWORDS = frozenset({"properties", "required", "items", "additionalProperties"})

# References to common types from other documents, which those documents do
# not import as named aliases, mapped to their plain Python type.
_CROSS_DOCUMENT_REF_TYPES: dict[str, str] = {"CallId": "str"}

# Validation keywords of a property that spec-faithful models enforce as
# Pydantic field constraints, which also emit the keyword.
_CONSTRAINT_KEYWORDS: dict[str, str] = {
    "minimum": "ge",
    "maximum": "le",
    "exclusiveMinimum": "gt",
    "exclusiveMaximum": "lt",
    "minItems": "min_length",
    "maxItems": "max_length",
    "minLength": "min_length",
    "maxLength": "max_length",
}

# Annotation keywords of a property that spec-faithful models only publish.
_PUBLISHED_KEYWORDS: tuple[str, ...] = ("format",)


def json_type_name(value: Any) -> str:
    """Returns the JSON schema type name of a JSON value."""
    if value is None:
        return "null"
    if isinstance(value, bool):
        return "boolean"
    if isinstance(value, int):
        return "integer"
    if isinstance(value, float):
        return "number"
    if isinstance(value, str):
        return "string"
    if isinstance(value, list):
        return "array"
    if isinstance(value, dict):
        return "object"
    raise ValueError(f"Not a JSON value: {value!r}")


def python_literal(value: Any) -> str:
    """Renders a JSON value as a Python literal, strings with double quotes.

    Booleans and null become `True`, `False` and `None`, and containers are
    rendered recursively, so the result is valid Python for any JSON value.

    Raises:
        ValueError: If `value` is not a JSON value.
    """
    if isinstance(value, str):
        return json.dumps(value, ensure_ascii=False)
    if value is None or isinstance(value, (bool, int)):
        return repr(value)
    if isinstance(value, float):
        if not math.isfinite(value):
            raise ValueError(f"Not a JSON value: {value!r}")
        return repr(value)
    if isinstance(value, list):
        return "[" + ", ".join(python_literal(item) for item in value) + "]"
    if isinstance(value, dict):
        items = (f"{python_literal(k)}: {python_literal(v)}" for k, v in value.items())
        return "{" + ", ".join(items) + "}"
    raise ValueError(f"Not a JSON value: {value!r}")


def _is_docstring_safe(text: str) -> bool:
    """Returns whether a docstring would carry `text` unchanged.

    Pydantic reads a model's description from its docstring through
    `inspect.cleandoc`, which strips surrounding whitespace and indentation.
    """
    return "\n" not in text and inspect.cleandoc(text) == text


def _docstring_literal(text: str) -> str:
    """Renders `text` as a triple-quoted docstring that evaluates to `text`."""
    escaped = text.replace("\\", "\\\\").replace('"""', '\\"\\"\\"')
    if escaped.endswith('"'):
        escaped = escaped[:-1] + '\\"'
    return f'"""{escaped}"""'


class PydanticCodegen:
    """Deterministic Pydantic v2 code generator from JSON Schema."""

    def __init__(self, version: str):
        self.version = ensure_v_prefix(version)
        self.dir_name = version_to_underscore(self.version)
        self.spec_dot = "v" + self.dir_name[1:].replace("_", ".")
        self.inline_objects: dict[str, dict[str, Any]] = {}
        self.allow_inline = True
        # When set, spec defaults are emitted as JSON schema defaults instead of
        # being appended to the field description.
        self.schema_defaults = False
        # Component models get their `component` discriminator elsewhere, so
        # the property is skipped unless a generator needs it as a field.
        self.skip_component_property = True
        # Whether a required `const` property defaults to its value. When
        # unset, the property must be present, as the schema requires.
        self.required_const_default = True
        # When set, shapes that would map to a looser type (for example `Any`)
        # or drop keywords raise `ValueError` instead.
        self.strict = False
        # In strict mode, the names that a local `#/$defs/` reference may
        # target; None accepts any name.
        self.known_local_refs: set[str] | None = None
        # Optional mapping from local `$defs` schema name to Python symbol name.
        self.local_def_symbols: dict[str, str] = {}
        # When set, the models keep what the specification says about a
        # property beyond its type, so their JSON schema matches it:
        # validation keywords such as `minimum` become field constraints,
        # `format` is published, extra `allOf` members are kept (`SpecAllOf`)
        # and descriptions keep their line breaks.
        self.spec_fidelity = False
        # When set, extra `allOf` members beyond the first are preserved via
        # `SpecAllOf` even when `spec_fidelity` is False.
        self.preserve_allof = False
        # The `a2ui.core.schema._json_schema` helpers the generated code uses.
        self.used_helpers: set[str] = set()
        # When set, the models keep what a catalog document without common
        # types (v0.8) says about its nested objects, so the catalog can
        # rebuild the document from them: descriptions keep their line breaks
        # and stay on the fields rather than becoming docstrings of the shared
        # nested object models, and two nested objects of different shapes
        # never share a model.
        self.document_fidelity = False
        # The name that prefixes a nested object model whose name another
        # shape already took, under `document_fidelity`. Generators set it to
        # the component or model whose properties they compile.
        self.name_context = ""

    def _register_inline_object(self, class_name: str, prop: dict[str, Any]) -> str:
        """Registers a nested object model and returns its class name.

        Under `document_fidelity`, a name that a nested object of another
        shape already took is prefixed with `name_context`, so each model
        keeps its own properties. Shapes are compared without the object's
        own description, which the fields carry.
        """
        if not self.document_fidelity:
            self.inline_objects[class_name] = prop
            return class_name
        shape = {k: v for k, v in prop.items() if k != "description"}
        candidate = class_name
        while candidate in self.inline_objects:
            existing = self.inline_objects[candidate]
            if {k: v for k, v in existing.items() if k != "description"} == shape:
                return candidate
            prefix = to_pascal_case(self.name_context) if self.name_context else ""
            if not prefix or candidate.startswith(prefix):
                raise ValueError(
                    f"Cannot name the nested object {class_name} of"
                    f" {self.name_context or 'a model'} uniquely: {prop}"
                )
            candidate = f"{prefix}{candidate}"
        self.inline_objects[candidate] = shape
        return candidate

    def _unsupported(self, prop_name: str, prop: dict[str, Any]) -> ValueError:
        return ValueError(f"Unsupported schema for {prop_name or 'a type'}: {prop}")

    def _check_strict_shape(self, prop_name: str, prop: dict[str, Any]) -> None:
        """Raises if `prop` has keywords that its mapped type would drop."""
        keys = set(prop)
        if (
            keys - _STRICT_TYPE_KEYWORDS
            or ("oneOf" in prop and "anyOf" in prop)
            or len(prop.get("allOf", [])) > 1
            or isinstance(prop.get("type"), list)
            # `properties`, `required`, `items` and `additionalProperties`
            # constrain nothing without the `type` that maps them.
            or ("type" not in prop and keys & _TYPED_KEYWORDS)
        ):
            raise self._unsupported(prop_name, prop)
        if "$ref" in prop and keys - {"$ref"} - _ANNOTATION_KEYWORDS:
            raise self._unsupported(prop_name, prop)
        if "const" in prop:
            siblings = keys - {"const"} - _ANNOTATION_KEYWORDS
            const_type = json_type_name(prop["const"])
            type_matches = prop.get("type") == const_type or (
                prop.get("type") == "number" and const_type == "integer"
            )
            if siblings - 
```

### Core Architecture Module: `.agents/skills/a2ui-generate-pydantic-models/scripts/utils.py`
```
# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Shared utilities for A2UI Pydantic model generation."""

import ast
import re
from typing import Any

FILE_HEADER = """# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

# Auto-generated. Do not edit manually.
from __future__ import annotations"""


def ensure_v_prefix(version: str) -> str:
    """Ensures a version string has a 'v' or 'V' prefix (e.g. '0.9' -> 'v0.9')."""
    if not version:
        raise ValueError("version is required")
    v = version.strip()
    return v if v.startswith("v") or v.startswith("V") else f"v{v}"


def version_to_underscore(version: str) -> str:
    """Converts a dotted version string (e.g. 'v0.9', '0.8') to underscore format (e.g. 'v0_9', 'v0_8')."""
    v = ensure_v_prefix(version)
    return v.lower().replace(".", "_")


def is_modern_terminology(version: str, a2r_name: str = "") -> bool:
    """Returns True if modern A2UI terminology (agent_to_renderer / renderer_to_agent) is used."""
    if "agent_to_renderer" in a2r_name:
        return True
    if "server_to_client" in a2r_name:
        return False

    import os

    dir_name = version_to_underscore(version)
    repo_root = os.path.abspath(os.path.join(os.path.dirname(__file__), "../../../.."))
    spec_path = os.path.join(repo_root, "specification", dir_name)
    if os.path.exists(
        os.path.join(spec_path, "json", "agent_to_renderer.json")
    ) or os.path.exists(os.path.join(spec_path, "agent_to_renderer.json")):
        return True
    if os.path.exists(
        os.path.join(spec_path, "json", "server_to_client.json")
    ) or os.path.exists(os.path.join(spec_path, "server_to_client.json")):
        return False

    return dir_name not in ("v0_8", "v0_9", "v0_9_1")


def is_at_least_v10(version: str) -> bool:
    """Returns True if the protocol version is v1.0 or higher."""
    dir_name = version_to_underscore(version)
    return dir_name not in ("v0_8", "v0_9", "v0_9_1")


def to_snake_case(name: str) -> str:
    """Converts a camelCase or PascalCase identifier to snake_case."""
    if name == "$schema":
        return "schema_uri"
    if name == "$id":
        return "schema_id"
    if name == "$defs":
        return "defs"
    if name.startswith("$"):
        name = name[1:]
    if name.startswith("@"):
        name = name.lstrip("@") or "at"
    if re.match(r"^v\d+(?:_\d+)*$", name):
        return name
    name = name.replace("-", "_")
    s1 = re.sub(r"(.)([A-Z][a-z]+)", r"\1_\2", name)
    return re.sub(r"([a-z0-9])([A-Z])", r"\1_\2", s1).lower()


def to_pascal_case(name: str) -> str:
    """Converts a camelCase or snake_case string to PascalCase preserving camelCase segments."""
    if not name:
        return name
    if name.isalnum():
        return name[0].upper() + name[1:]
    clean = re.sub(r"[^a-zA-Z0-9_]", "_", name)
    parts = clean.split("_")
    return "".join(p[0].upper() + p[1:] for p in parts if p)


def extract_exported_symbols(code: str) -> list[str]:
    """Extracts top-level public class names, function names, and variable/alias assignments from Python code."""
    try:
        tree = ast.parse(code)
    except SyntaxError:
        return []
    for node in tree.body:
        if isinstance(node, ast.Assign):
            for target in node.targets:
                if isinstance(target, ast.Name) and target.id == "__all__":
                    if isinstance(node.value, (ast.List, ast.Tuple)):
                        return [
                            elt.value
                            for elt in node.value.elts
                            if isinstance(elt, ast.Constant)
                            and isinstance(elt.value, str)
                        ]
    symbols: list[str] = []
    for node in tree.body:
        if isinstance(node, (ast.ClassDef, ast.FunctionDef, ast.AsyncFunctionDef)):
            if not node.name.startswith("_"):
                symbols.append(node.name)
        elif isinstance(node, ast.Assign):
            for target in node.targets:
                if isinstance(target, ast.Name) and not target.id.startswith("_"):
                    symbols.append(target.id)
        elif isinstance(node, ast.AnnAssign):
            if isinstance(node.target, ast.Name) and not node.target.id.startswith("_"):
                symbols.append(node.target.id)
    return list(dict.fromkeys(symbols))


def extract_class_names(code: str) -> set[str]:
    """Extracts the names of top-level classes defined in Python code."""
    try:
        tree = ast.parse(code)
    except SyntaxError:
        return set()
    return {node.name for node in tree.body if isinstance(node, ast.ClassDef)}


def _read_base_common_source(common_types_path: str | None = None) -> str:
    """Reads the source of the hand-written base schema/common_types.py."""
    import os

    if not common_types_path:
        script_dir = os.path.dirname(os.path.abspath(__file__))
        repo_root = os.path.abspath(os.path.join(script_dir, "../../../.."))
        common_types_path = os.path.join(
            repo_root, "python/a2ui_core/src/a2ui/core/schema/common_types.py"
        )
    if os.path.exists(common_types_path):
        with open(common_types_path, "r", encoding="utf-8") as f:
            return f.read()
    return ""


def get_base_common_symbols(common_types_path: str | None = None) -> list[str]:
    """Extracts public symbols defined in schema/common_types.py dynamically via AST."""
    source = _read_base_common_source(common_types_path)
    return extract_exported_symbols(source) if source else []


def get_base_common_class_names(common_types_path: str | None = None) -> set[str]:
    """Extracts the class names defined in schema/common_types.py via AST."""
    return extract_class_names(_read_base_common_source(common_types_path))


def get_schema_dependencies(node: Any, deps: set[str] | None = None) -> set[str]:
    """Recursively extracts all local #/$defs/ references from a schema node."""
    if deps is None:
        deps = set()
    if not node or not isinstance(node, (dict, list)):
        return deps
    if isinstance(node, list):
        for item in node:
            get_schema_dependencies(item, deps)
        return deps
    if isinstance(node, dict):
        if "$ref" in node and isinstance(node["$ref"], str):
            ref = node["$ref"]
            if "#/$defs/" in ref:
                deps.add(ref.split("#/$defs/")[-1])
            elif ref.startswith("#/definitions/"):
                deps.add(ref.split("#/definitions/")[-1])
        for v in node.values():
            get_schema_dependencies(v, deps)
    return deps


def _is_def_ref(item: Any, def_name: str) -> bool:
    return isinstance(item, dict) and item.get("$ref") == f"#/$defs/{def_name}"


def is_function_call_branch(item: Any) -> bool:
    """Checks if a union branch is a `FunctionCall` (directly or via `allOf`)."""
    if _is_def_ref(item, "FunctionCall"):
        return True
    all_of = item.get("allOf") if isinstance(item, dict) else None
    return isinstance(all_of, list) and any(
        _is_def_ref(sub, "FunctionCall") for sub in all_of
    )


def is_dynamic_def(spec: Any) -> bool:
    """Checks if a spec def is a dynamic value union.

    A dynamic def is a `oneOf` that accepts a `DataBinding`, a `FunctionCall`,
    and literal values (e.g. `DynamicString`, `DynamicValue`).
    """
    items = spec.get("oneOf") if isinstance(spec, dict) else None
    if not isinstance(items, list):
        return False
    return any(_is_def_ref(it, "DataBinding") for it in items) and any(
        is_function_call_branch(it) for it in items
    )


def topological_sort_defs(defs: dict[str, Any]) -> list[str]:
    """Topologically sorts schema definitions by their internal $defs dependencies."""
    graph: dict[str, set[str]] = {}
    for name, def_spec in defs.items():
        deps = get_schema_dependencies(def_spec)
        # Break cycles between dynamic values and function calls:
        # In Python, dynamic value unions are type aliases (... | FunctionCall)
        # evaluated at import time, so FunctionCall must precede them.
        # The reference from FunctionCall.args to a dynamic value is an annotation
        # resolved via `from __future__ import annotations`.
        if name == "FunctionCall":
            deps.discard("IndexSystemFunction")
            deps = {d for d in deps if not is_dynamic_def(defs.get(d))}
        graph[name] = {d for d in deps if d in defs and d != name}

    visited: set[str] = set()
    order: list[str] = []
    # Dependencies are visited in spec order, so the output does not depend on
    # set iteration order (which varies with string hashing between runs).
    spec_index = {name: index for index, name in enumerate(defs)}

    def visit(name: str) -> None:
        if name in visited:
            return
        visited.add(name)
        for dep in sorted(graph.get(name, set()), key=spec_index.__getitem__
```

### Core Architecture Module: `eval/a2ui_eval/report_hooks.py`
```
# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Stdlib-only strategy reporting hooks for eval summary and comparison CLIs.

Kept free of `inspect_ai` and `a2ui` imports so standalone CLI scripts such as
`eval/bin/run_ci_evals.py` and `eval/bin/report_evals.py` can run under system
Python without activating the eval virtualenv.
"""

from __future__ import annotations

from collections.abc import Callable, Mapping, Sequence
from dataclasses import dataclass
import statistics
from typing import Any

SampleColumn = tuple[str, Callable[[Mapping[str, Any]], str]]

_DECISION_METADATA_KEYS: tuple[str, ...] = (
    "decision_backend",
    "decision_model_id",
    "decision_latency_ms",
    "decision_calls",
    "decision_fallback",
    "decision_tier",
    "decision_template_id",
)


def _has_decision_metadata(samples: Sequence[Mapping[str, Any]]) -> bool:
    """Returns True when any sample carries decision strategy metadata."""
    for sample in samples:
        meta = sample.get("metadata") or {}
        if any(meta.get(key) is not None for key in _DECISION_METADATA_KEYS):
            return True
    return False


def _first_meta_str(samples: Sequence[Mapping[str, Any]], key: str) -> str | None:
    """Returns the first truthy string value for `key` in sample metadata."""
    for sample in samples:
        val = (sample.get("metadata") or {}).get(key)
        if val:
            return str(val)
    return None


def numeric_metadata_values(
    samples: Sequence[Mapping[str, Any]], key: str
) -> list[float]:
    """Collects non-null numeric metadata values for `key` across `samples`."""
    values: list[float] = []
    for sample in samples:
        val = (sample.get("metadata") or {}).get(key)
        if val is not None:
            values.append(float(val))
    return values


def decision_summarize_samples(
    samples: Sequence[Mapping[str, Any]],
) -> dict[str, Any]:
    """Extracts decision-specific aggregate metrics for `report_evals.strategy_summary`."""
    if not samples or not _has_decision_metadata(samples):
        return {}

    decision_lats = numeric_metadata_values(samples, "decision_latency_ms")
    decision_calls = numeric_metadata_values(samples, "decision_calls")
    fallback_count = sum(
        1 for s in samples if (s.get("metadata") or {}).get("decision_fallback")
    )
    return {
        "median_decision_latency_ms": (
            statistics.median(decision_lats) if decision_lats else None
        ),
        "round_trips_per_surface": (
            statistics.mean(decision_calls) if decision_calls else None
        ),
        "fallback_rate": fallback_count / len(samples),
        "decision_backend": _first_meta_str(samples, "decision_backend"),
        "decision_model_id": _first_meta_str(samples, "decision_model_id"),
    }


def decision_group_variant(samples: Sequence[Mapping[str, Any]]) -> str | None:
    """Returns the decision backend name used by `samples`, if any."""
    return _first_meta_str(samples, "decision_backend")


def _format_decision_path(sample: Mapping[str, Any]) -> str:
    """Formats the `Path` column cell from `decision_tier` and `decision_template_id`."""
    meta = sample.get("metadata") or {}
    tier = meta.get("decision_tier") or "-"
    template_id = meta.get("decision_template_id") or "-"
    return f"{tier} · {template_id}"


def _format_decision_ms(sample: Mapping[str, Any]) -> str:
    """Formats the `Decision ms` column cell from `decision_latency_ms`."""
    meta = sample.get("metadata") or {}
    dec_ms = meta.get("decision_latency_ms")
    return f"{float(dec_ms):.1f}ms" if dec_ms is not None else "-"


def decision_sample_columns(
    samples: Sequence[Mapping[str, Any]],
) -> list[tuple[str, Callable[[Mapping[str, Any]], str]]]:
    """Returns extra markdown summary columns when `samples` carry decision metadata."""
    if not _has_decision_metadata(samples):
        return []
    return [
        ("Path", _format_decision_path),
        ("Decision ms", _format_decision_ms),
    ]


@dataclass(frozen=True)
class StrategyReportHooks:
    """Optional strategy-specific hooks for eval summary and comparison reports."""

    summarize_samples: (
        Callable[[Sequence[Mapping[str, Any]]], dict[str, Any]] | None
    ) = None
    group_variant: Callable[[Sequence[Mapping[str, Any]]], str | None] | None = None
    sample_columns: (
        Callable[[Sequence[Mapping[str, Any]]], Sequence[SampleColumn]] | None
    ) = None


STRATEGY_REPORT_HOOKS: dict[str, StrategyReportHooks] = {
    "decision": StrategyReportHooks(
        summarize_samples=decision_summarize_samples,
        group_variant=decision_group_variant,
        sample_columns=decision_sample_columns,
    ),
}


def _matching_report_hooks(strategy: str | None) -> Sequence[StrategyReportHooks]:
    """Returns the report hooks applicable to `strategy` (or all hooks if unset)."""
    if strategy is not None:
        hook = STRATEGY_REPORT_HOOKS.get(strategy)
        return (hook,) if hook is not None else ()
    return tuple(STRATEGY_REPORT_HOOKS.values())


def collect_strategy_summary(
    samples: Sequence[Mapping[str, Any]],
    strategy: str | None = None,
) -> dict[str, Any]:
    """Collects strategy-specific aggregate summary fields for `samples`."""
    merged: dict[str, Any] = {}
    for hook in _matching_report_hooks(strategy):
        if hook.summarize_samples is not None:
            merged.update(hook.summarize_samples(samples))
    return merged


def collect_sample_columns(
    samples: Sequence[Mapping[str, Any]],
    strategy: str | None = None,
) -> list[SampleColumn]:
    """Collects extra markdown summary columns contributed by strategy hooks."""
    columns: list[SampleColumn] = []
    for hook in _matching_report_hooks(strategy):
        if hook.sample_columns is not None:
            columns.extend(hook.sample_columns(samples))
    return columns


def collect_group_variant(
    samples: Sequence[Mapping[str, Any]],
    strategy: str | None = None,
) -> str | None:
    """Returns an optional strategy-defined grouping variant label for `samples`."""
    for hook in _matching_report_hooks(strategy):
        if hook.group_variant is not None:
            variant = hook.group_variant(samples)
            if variant:
                return variant
    return None


__all__ = [
    "STRATEGY_REPORT_HOOKS",
    "SampleColumn",
    "StrategyReportHooks",
    "collect_group_variant",
    "collect_sample_columns",
    "collect_strategy_summary",
    "decision_group_variant",
    "decision_sample_columns",
    "decision_summarize_samples",
    "numeric_metadata_values",
]

```

### Core Architecture Module: `eval/a2ui_eval/scorers.py`
```
# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Scorers for A2UI evaluation.

Scoring runs in three separate stages, in the order the scorers are listed on the
task:

1. `stage1_schema_scorer` compiles and validates the payload with the Python
   Agent SDK (or enforces plain-text replies on `expect_no_ui` samples) and
   records `state.metadata["a2ui_stage1_passed"]` plus Stage 1 failure taxonomy
   and one-shot telemetry.
2. `stage2_assertions_scorer` checks the dataset's deterministic `assertions`
   against the compiled messages and records `state.metadata["a2ui_stage12_passed"]`.
3. `stage3_rubric_judge` evaluates atomic binary `rubric_criteria` with an LLM
   judge (`1.0` / `0.0` / `NOANSWER`), gated on Stage 1 and 2 unless
   `score_all=True`.
"""

from __future__ import annotations

import asyncio
from collections.abc import Iterable, Mapping
from dataclasses import dataclass, field
import json
import re
import time
from typing import Any, Literal

from inspect_ai.model import (
    ChatMessageAssistant,
    ChatMessageSystem,
    ChatMessageUser,
    ModelUsage,
    get_model,
)
from inspect_ai.model._model import sample_model_usage
from inspect_ai.scorer import (
    NOANSWER,
    Score,
    Scorer,
    Target,
    accuracy,
    scorer,
    stderr,
)
from inspect_ai.solver import TaskState

from .runner import (
    DEFAULT_PARSE_TIMEOUT_SEC,
    RunnerOptions,
    Stage2Assertions,
    parse_and_validate,
    runner_options_from_metadata,
)
from .shared.utils import GIT_ROOT

__all__ = [
    "GRADER_VERSION",
    "PayloadFacts",
    "STAGE12_PASSED_KEY",
    "STAGE1_PASSED_KEY",
    "STAGE2_PASSED_KEY",
    "SUBAGENT_TOOL_CALLED_KEY",
    "collect_payload_facts",
    "evaluate_stage2_assertions",
    "stage1_schema_scorer",
    "stage2_assertions_scorer",
    "stage3_rubric_judge",
]

GRADER_VERSION = "2.0"
"""Version identifier stamped onto Stage 3 judge metadata."""

STAGE1_PASSED_KEY = "a2ui_stage1_passed"
STAGE2_PASSED_KEY = "a2ui_stage2_passed"
STAGE12_PASSED_KEY = "a2ui_stage12_passed"
SUBAGENT_TOOL_CALLED_KEY = "subagent_tool_called"
"""Metadata keys shared across solver and staged scorers."""

_SENTINEL_BLOCK_RE = re.compile(r"<a2ui(?:-json)?\b[^>]*>", re.IGNORECASE)
_WHITESPACE_RE = re.compile(r"\s+")
_JSON_FENCE_RE = re.compile(r"```(?:json)?\s*(.*?)\s*```", re.DOTALL | re.IGNORECASE)

_JUDGE_SKIPPED_AFTER_FAILURE = "Skipped LLM judge because Stage 1/2 validation failed."
_JUDGE_SKIPPED_NO_JUDGE = "Skipped LLM judge (--no-judge mode); Stage 1/2 passed."

BINARY_RUBRIC_SYSTEM_PROMPT = """You are an impartial UI evaluation judge for A2UI payloads.
Evaluate the assistant's output against every binary criterion in the checklist.

Rules:
1. Evaluate semantic outcome, not exact widget names, component IDs, or JSON Pointer paths, unless a criterion explicitly demands them.
2. Accept minor wording, capitalization, or formatting differences that preserve meaning.
3. Accept either Markdown headings or catalog heading variants, and either arrays or object maps for collections.
4. For each criterion, write concise reasoning BEFORE deciding `pass` (true or false).
5. Reply with valid JSON ONLY matching this exact schema:
{"criteria": [{"id": "<criterion id>", "reasoning": "<brief justification>", "pass": true}], "overall_pass": true}
Set `overall_pass` to true if and only if EVERY criterion has `"pass": true`."""


@dataclass
class PayloadFacts:
    """Names found in a compiled payload, checked against Stage 2 assertions.

    Attributes:
        component_types: Component names rendered in the payload.
        bound_paths: Data model paths bound or written by the payload.
        action_names: Action event or function call names in the payload.
        message_types: Top-level message types present in the payload.
        catalog_ids: Catalog identifiers referenced by the payload.
    """

    component_types: set[str] = field(default_factory=set)
    bound_paths: set[str] = field(default_factory=set)
    action_names: set[str] = field(default_factory=set)
    message_types: set[str] = field(default_factory=set)
    catalog_ids: set[str] = field(default_factory=set)
    data_values: list[str] = field(default_factory=list)


_PayloadFacts = PayloadFacts


def _collect_dict_facts(node: Mapping[str, Any], facts: _PayloadFacts) -> None:
    """Records the facts carried directly by one JSON object."""
    component = node.get("component")
    if isinstance(component, str):
        facts.component_types.add(component)
    elif isinstance(component, Mapping):
        # v0.8 shape: {"component": {"Button": {...}}}
        facts.component_types.update(str(k) for k in component)
    catalog_id = node.get("catalogId")
    if isinstance(catalog_id, str):
        facts.catalog_ids.add(catalog_id)
    for key in ("path", "@path"):
        path = node.get(key)
        if isinstance(path, str):
            facts.bound_paths.add(path)
    # Data written by the payload counts as bound: the `updateDataModel` path
    # and every nested key under it, and (v1.0) every key of the inline
    # `createSurface.dataModel`, which is where Express compiles `$/x = ...`.
    update = node.get("updateDataModel")
    if isinstance(update, Mapping):
        path_val = update.get("path") if isinstance(update.get("path"), str) else ""
        facts.bound_paths.update(_written_paths(path_val, update.get("value")))
        _collect_scalar_values(update.get("value"), facts.data_values)
    create = node.get("createSurface")
    if isinstance(create, Mapping):
        facts.bound_paths.update(_written_paths("", create.get("dataModel")))
        _collect_scalar_values(create.get("dataModel"), facts.data_values)
    for text_key in (
        "text",
        "content",
        "label",
        "caption",
        "title",
        "placeholder",
        "description",
        "value",
    ):
        val = node.get(text_key)
        if isinstance(val, (str, int, float, bool)):
            facts.data_values.append(str(val))
    _collect_action_names(node, facts)


def _collect_scalar_values(value: Any, out: list[str]) -> None:
    """Flattens scalar values inside a dataModel or updateDataModel payload."""
    if value is None:
        return
    if isinstance(value, (str, int, float, bool)):
        out.append(str(value))
        return
    if isinstance(value, Mapping):
        for child in value.values():
            _collect_scalar_values(child, out)
        return
    if isinstance(value, list):
        for item in value:
            _collect_scalar_values(item, out)


def _written_paths(prefix: str, value: Any) -> set[str]:
    """Returns `prefix` plus the path of every nested object key in `value`."""
    paths = {prefix} if prefix else set()
    if isinstance(value, Mapping):
        base = prefix.rstrip("/")
        for key, child in value.items():
            paths |= _written_paths(f"{base}/{key}", child)
    return paths


def _collect_action_names(node: Mapping[str, Any], facts: _PayloadFacts) -> None:
    """Records action names in their `event`, `functionCall` and `@call` forms."""
    event = node.get("event")
    if isinstance(event, Mapping) and isinstance(event.get("name"), str):
        facts.action_names.add(event["name"])
    function_call = node.get("functionCall")
    if isinstance(function_call, Mapping) and isinstance(
        function_call.get("call"), str
    ):
        facts.action_names.add(function_call["call"])
    at_call = node.get("@call")
    if isinstance(at_call, str):
        facts.action_names.add(at_call)


def _walk_payload(value: Any, facts: _PayloadFacts) -> None:
    """Recursively collects facts from nested objects, lists and JSON strings."""
    if isinstance(value, list):
        for item in value:
            _walk_payload(item, facts)
        return
    if isinstance(value, str):
        # Some formats keep a binding as a JSON string, e.g. '{"path": "/x"}'.
        if value.lstrip().startswith("{"):
            try:
                _walk_payload(json.loads(value), facts)
            except ValueError:
                pass
        return
    if isinstance(value, Mapping):
        _walk_mapping(value, facts)


def _walk_mapping(node: Mapping[str, Any], facts: _PayloadFacts) -> None:
    """Collects the facts of one object and recurses into its children.

    `updateDataModel.value` and `createSurface.dataModel` hold user data, not
    A2UI structure, so a data key that happens to be named `event`, `path` or
    `component` must not register as an action, binding or component.
    """
    _collect_dict_facts(node, facts)
    for key, child in node.items():
        if key == "updateDataModel" and isinstance(child, Mapping):
            child = {k: v for k, v in child.items() if k != "value"}
        elif key == "createSurface" and isinstance(child, Mapping):
            child = {k: v for k, v in child.items() if k != "dataModel"}
        _walk_payload(child, facts)


def collect_payload_facts(
    messages: Iterable[Mapping[str, Any]],
) -> PayloadFacts:
    """Collects component types, bindings, actions, message types and catalogs.

    The top-level keys of each message other than `version` are its message
    types (`createSurface`, `updateComponents`, `updateDataModel`,
    `deleteSurface`, ...). Everything else is found by walking the message
    tree, so inline children and v0.8/v0.9.1/v1.0 shapes are all covered.

    Args:
        messages: Compiled A2UI message dictionarie
```

### Core Architecture Module: `eval/a2ui_eval/shared/utils.py`
```
# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

from collections.abc import MutableMapping
from pathlib import Path
import time
from typing import Any

from inspect_ai.model._model import sample_model_usage
from inspect_ai.solver import Generate, Solver, TaskState, solver

GIT_ROOT = (Path(__file__).resolve().parent / "../../..").resolve()


def snapshot_model_usage(model_name: str) -> tuple[int, int, int, int]:
    """Returns `(total_input, cached, output, reasoning)` tokens for `model_name`."""
    usage = sample_model_usage().get(model_name)
    if not usage:
        return (0, 0, 0, 0)
    raw_input = usage.input_tokens or 0
    cache_read = usage.input_tokens_cache_read or 0
    cache_write = usage.input_tokens_cache_write or 0
    return (
        raw_input + cache_read + cache_write,
        cache_read + cache_write,
        usage.output_tokens or 0,
        usage.reasoning_tokens or 0,
    )


def record_usage_delta(
    metadata: MutableMapping[str, Any],
    model_name: str,
    before: tuple[int, int, int, int],
    duration: float,
    *,
    accumulate: bool = False,
) -> None:
    """Writes or accumulates `inference_*` token and duration deltas into `metadata`."""
    after_total_input, after_cached, after_output, after_reasoning = (
        snapshot_model_usage(model_name)
    )
    before_total_input, before_cached, before_output, before_reasoning = before
    deltas: dict[str, int | float] = {
        "inference_duration_seconds": duration,
        "inference_input_tokens": after_total_input - before_total_input,
        "inference_output_tokens": after_output - before_output,
        "inference_cached_tokens": after_cached - before_cached,
        "inference_reasoning_tokens": after_reasoning - before_reasoning,
    }
    for key, delta in deltas.items():
        if accumulate:
            metadata[key] = (metadata.get(key) or 0) + delta
        else:
            metadata[key] = delta


def extract_working_time(output: Any, start_time: float) -> float:
    """Returns pure model working time from `output`, falling back to wall time."""
    working_time = getattr(output, "time", None)
    if working_time is None:
        output_call = getattr(output, "call", None)
        if output_call and getattr(output_call, "time", None):
            working_time = output_call.time
    return (
        float(working_time) if working_time is not None else (time.time() - start_time)
    )


@solver
def measured_generate() -> Solver:
    """Solver that wraps generate() and records the duration in metadata."""

    async def solve(state: TaskState, generate: Generate) -> TaskState:
        start_time = time.time()
        model_name = str(state.model)
        before = snapshot_model_usage(model_name)

        state = await generate(state)

        duration = extract_working_time(getattr(state, "output", None), start_time)
        record_usage_delta(state.metadata, model_name, before, duration)

        return state

    return solve

```

### Core Architecture Module: `eval/iterative_format_optimizer/skills/inference-format-optimizer/scripts/utils/__init__.py`
```
# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Helper utilities for A2UI inference format optimization."""

```

### Core Architecture Module: `eval/iterative_format_optimizer/skills/inference-format-optimizer/scripts/utils/archiver.py`
```
# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Atomic run archiving and history synchronization helper utility."""

import glob
import json
import os
import re
import shutil
import subprocess
import sys
from pathlib import Path
from typing import Any

SCRIPT_DIR = Path(__file__).resolve().parent.parent
if str(SCRIPT_DIR) not in sys.path:
    sys.path.insert(0, str(SCRIPT_DIR))

from sync_history import sync_worktree_history  # type: ignore[import-not-found]
from utils.runner import load_log_data, get_git_diff  # type: ignore[import-not-found]
from utils.reporter import extract_metrics_from_log  # type: ignore[import-not-found]


def _slugify(text: str) -> str:
    """Converts arbitrary hypothesis text into a filesystem-friendly slug.

    Args:
        text: The raw text string to slugify.

    Returns:
        A cleaned slug string capped at 40 characters.
    """
    slug = text.lower()
    slug = re.sub(r"[^\w\s-]", "", slug)
    slug = re.sub(r"[\s_-]+", "_", slug).strip("_")
    return slug[:40] if slug else "run"


def _get_git_commit_sha(workspace_root: str) -> str:
    """Retrieves the current short git commit SHA for the workspace.

    Args:
        workspace_root: The filesystem path to the git workspace root directory.

    Returns:
        The seven-character short git SHA string, or "0000000" if unavailable.
    """
    try:
        cmd = ["git", "rev-parse", "--short", "HEAD"]
        res = subprocess.run(cmd, cwd=workspace_root, capture_output=True, text=True)
        return res.stdout.strip() or "0000000"
    except Exception:
        return "0000000"


def archive_run(
    format_name: str,
    hypothesis: str,
    status: str,
    notes: str | None = None,
    log_dir: str | None = None,
    custom_history_dir: str | None = None,
    model: str = "google/gemini-3.6-flash",
    thinking_budget: int | None = None,
) -> str:
    """Atomically archives optimization run artifacts into the history directory.

    Args:
        format_name: The name of the target inference format (e.g., "atom").
        hypothesis: A short description of the optimization hypothesis tested.
        status: The decision status of the run (e.g., "Kept" or "Backtracked").
        notes: Optional qualitative notes or rationale for the decision.
        log_dir: Optional path to the directory containing evaluation logs.
        custom_history_dir: Optional custom directory path for history archiving.

    Returns:
        The absolute path to the newly created archive directory.
    """
    script_dir = Path(__file__).resolve().parent.parent
    skill_dir = script_dir.parent
    if custom_history_dir:
        history_base = Path(custom_history_dir)
        workspace_root = str(
            skill_dir.parents[2] if len(skill_dir.parents) > 2 else skill_dir
        )
    else:
        detected_root = None
        for p in [skill_dir] + list(skill_dir.parents):
            if (p / "specification").exists() and (p / "python").exists():
                detected_root = p
                break
        if detected_root:
            history_base = (
                detected_root / "eval" / "iterative_format_optimizer" / "history"
            )
        else:
            base = skill_dir.parents[1] if len(skill_dir.parents) > 1 else skill_dir
            history_base = base / "history"
        workspace_root = str(detected_root or skill_dir)

    history_dir = history_base / format_name
    history_dir.mkdir(parents=True, exist_ok=True)

    # Pre-sync sibling worktree histories to avoid ID collisions
    try:
        sync_worktree_history(skip_index_regen=True)
    except Exception:
        pass

    # 1. Determine next run ID index
    max_id = 0
    for entry in history_dir.iterdir():
        if entry.is_dir() and entry.name.startswith("run_"):
            parts = entry.name.split("_")
            if len(parts) >= 2 and parts[1].isdigit():
                max_id = max(max_id, int(parts[1]))

    next_id = max_id + 1
    sha = _get_git_commit_sha(workspace_root)
    slug = _slugify(hypothesis)
    dir_name = f"run_{next_id:03d}_{sha}_{slug}"
    target_dir = history_dir / dir_name
    target_dir.mkdir(parents=True, exist_ok=True)

    # 2. Save git diff patch
    diff_text = get_git_diff(workspace_root)
    (target_dir / "patch.diff").write_text(diff_text, encoding="utf-8")

    # 3. Copy current report
    report_src = script_dir / "current_report.md"
    if report_src.exists():
        shutil.copy(report_src, target_dir / "report.md")

    # 4. Extract metrics & write run_meta.json
    temp_dir = log_dir
    if not temp_dir or not os.path.exists(temp_dir):
        base_opt_dir = (
            detected_root / "eval" / "iterative_format_optimizer"
            if detected_root
            else (skill_dir.parents[1] if len(skill_dir.parents) > 1 else skill_dir)
        )
        logs_parent = base_opt_dir / "logs"
        matching_dirs = sorted(
            glob.glob(str(logs_parent / f"temp_optimization_{format_name}*")),
            key=lambda d: os.path.getmtime(d) if os.path.exists(d) else 0.0,
            reverse=True,
        ) or sorted(
            glob.glob(str(logs_parent / "temp_optimization*")),
            key=lambda d: os.path.getmtime(d) if os.path.exists(d) else 0.0,
            reverse=True,
        )
        temp_dir = (
            matching_dirs[0]
            if matching_dirs
            else str(logs_parent / "temp_optimization")
        )

    eval_logs = sorted(
        glob.glob(os.path.join(temp_dir, "*.eval")),
        key=lambda f: os.path.getmtime(f) if os.path.exists(f) else 0.0,
        reverse=True,
    )

    metrics_extracted: dict[str, Any] = {}
    results_json_src = os.path.join(temp_dir, "results.json")
    if os.path.exists(results_json_src):
        try:
            shutil.copy(results_json_src, target_dir / "results.json")
            with open(results_json_src, "r", encoding="utf-8") as f:
                log_data = json.load(f)
                metrics_extracted = extract_metrics_from_log(log_data)
        except Exception as e:
            print(f"Warning: Could not parse results.json: {e}", file=sys.stderr)

    if not metrics_extracted and eval_logs:
        try:
            log_data = load_log_data(eval_logs[0])
            metrics_extracted = extract_metrics_from_log(log_data)
            with open(target_dir / "results.json", "w", encoding="utf-8") as f:
                json.dump(log_data, f, indent=2)
        except Exception as e:
            print(
                f"Warning: Could not load eval log {eval_logs[0]}: {e}",
                file=sys.stderr,
            )

    if not metrics_extracted and os.path.exists(
        os.path.join(temp_dir, "run_meta.json")
    ):
        try:
            with open(
                os.path.join(temp_dir, "run_meta.json"), "r", encoding="utf-8"
            ) as f:
                meta_json = json.load(f)
                metrics_extracted = meta_json.get("metrics", {})
        except Exception as e:
            print(
                f"Warning: Could not load fallback run_meta.json: {e}",
                file=sys.stderr,
            )

    meta_payload = {
        "format": format_name,
        "hypothesis": hypothesis,
        "status": status,
        "notes": notes or ("Pytest PASS" if status == "Kept" else "Reverted"),
        "model": model,
        "thinking_budget": thinking_budget,
        "metrics": {
            "schema_acc": metrics_extracted.get(
                "algo_accuracy", metrics_extracted.get("schema_acc", 0.0)
            ),
            "quality_acc": metrics_extracted.get(
                "overall_accuracy", metrics_extracted.get("quality_acc", 0.0)
            ),
            "code_tokens_median": metrics_extracted.get(
                "median_output_tokens",
                metrics_extracted.get(
                    "avg_output_tokens",
                    metrics_extracted.get("code_tokens_median", 0.0),
                ),
            ),
            "reasoning_tokens_median": metrics_extracted.get(
                "median_reasoning_tokens",
                metrics_extracted.get(
                    "avg_reasoning_tokens",
                    metrics_extracted.get("reasoning_tokens_median", 0.0),
                ),
            ),
            "input_tokens_median": metrics_extracted.get(
                "median_input_tokens",
                metrics_extracted.get(
                    "avg_input_tokens",
                    metrics_extracted.get("input_tokens_median", 0.0),
                ),
            ),
            "latency_seconds_median": metrics_extracted.get(
                "median_latency_seconds",
                metrics_extracted.get(
                    "avg_latency_seconds",
                    metrics_extracted.get("latency_seconds_median", 0.0),
                ),
            ),
            "total_samples": metrics_extracted.get("total_samples", 0),
        },
    }

    with open(target_dir / "run_meta.json", "w", encoding="utf-8") as f:
        json.dump(meta_payload, f, indent=2)

    # 5. Synchronize master index
    s_dir = str(script_dir)
    if s_dir not in sys.path:
        sys.path.insert(0, s_dir)

    try:
        from sync_history import sync_worktree_history  # type: ignore[import-not-found]

        sync_worktree_history(skip_index_regen=True)
    except Exception:
        pass

    from optimize_format import regenerate_master_index  # type: ignore[import-not-found]

    re
```

### Core Architecture Module: `eval/iterative_format_optimizer/skills/inference-format-optimizer/scripts/utils/format_tools.py`
```
# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Quick-compiler and decompiler CLI utility tools for testing inference formats."""

import json
import os
import sys
from pathlib import Path
from typing import Any

current = Path(__file__).resolve()
REPO_ROOT = current.parents[5]
for p in [current] + list(current.parents):
    if (p / "specification").exists() and (p / "python").exists():
        REPO_ROOT = p
        break

SDK_SRC = str(REPO_ROOT / "python/a2ui_agent/src")
SDK_CORE_SRC = str(REPO_ROOT / "python/a2ui_core/src")
if SDK_SRC not in sys.path:
    sys.path.insert(0, SDK_SRC)
if SDK_CORE_SRC not in sys.path:
    sys.path.insert(0, SDK_CORE_SRC)

from a2ui.processor import CatalogConfig


def _load_basic_catalog() -> Any:
    """Loads and resolves the basic component catalog instance.

    Returns:
        The loaded catalog instance for basic components.
    """
    cat_path = str(REPO_ROOT / "catalogs/basic/v1/catalog.json")
    cat_cfg = CatalogConfig.from_path(cat_path)
    return cat_cfg.transformed_catalog


def test_compile_snippet(format_name: str, snippet: str) -> str:
    """Compiles an inference format snippet into an A2UI v1.0 JSON payload string.

    Args:
        format_name: The target format strategy name (e.g., "atom", "express").
        snippet: The raw code snippet string to compile.

    Returns:
        A formatted JSON string representing the compiled surface update.

    Raises:
        ValueError: If the format strategy name is unsupported.
    """
    cat = _load_basic_catalog()
    fmt_lower = format_name.lower()

    from a2ui.inference_formats import to_message_dicts

    if fmt_lower == "atom":
        from a2ui.inference_formats.experimental.atom import AtomCompiler

        compiler = AtomCompiler([cat])
        res = to_message_dicts(compiler.compile(snippet))
    elif fmt_lower in ("direct_json", "transport", "direct"):
        res = json.loads(snippet) if isinstance(snippet, str) else snippet
    elif fmt_lower == "express":
        from a2ui.inference_formats.express import ExpressParser

        parser = ExpressParser([cat])
        res = to_message_dicts(parser.compile(snippet))
    elif fmt_lower == "elemental":
        from a2ui.inference_formats.experimental.elemental import ElementalParser

        parser = ElementalParser([cat])
        res = to_message_dicts(parser.compile(snippet))
    else:
        raise ValueError(
            f"Unsupported format strategy for compilation: '{format_name}'"
        )

    return json.dumps(res, indent=2)


def test_decompile_payload(format_name: str, json_str_or_dict: Any) -> str:
    """Decompiles an A2UI v1.0 JSON surface payload into a target format string.

    Args:
        format_name: The target format strategy name (e.g., "atom", "express").
        json_str_or_dict: A JSON file path, JSON string, or payload dictionary.

    Returns:
        The decompiled target format string representation.

    Raises:
        ValueError: If the format strategy name is unsupported.
    """
    from a2ui.inference_formats import to_message_models

    cat = _load_basic_catalog()
    fmt_lower = format_name.lower()

    payload: dict[str, Any] | list[dict[str, Any]]
    if isinstance(json_str_or_dict, str):
        if os.path.isfile(json_str_or_dict):
            with open(json_str_or_dict, "r", encoding="utf-8") as f:
                payload = json.load(f)
        else:
            payload = json.loads(json_str_or_dict)
    else:
        payload = json_str_or_dict

    if fmt_lower == "atom":
        from a2ui.inference_formats.experimental.atom import AtomDecompiler

        decompiler = AtomDecompiler([cat])
        return decompiler.decompile(to_message_models(payload))
    elif fmt_lower in ("direct_json", "transport", "direct"):
        return json.dumps(payload, indent=2)
    elif fmt_lower == "express":
        from a2ui.inference_formats.express import ExpressParser

        parser = ExpressParser([cat])
        return parser.decompile(to_message_models(payload))
    elif fmt_lower == "elemental":
        from a2ui.inference_formats.experimental.elemental import ElementalParser

        parser = ElementalParser([cat])
        return parser.decompile(to_message_models(payload))
    else:
        raise ValueError(
            f"Unsupported format strategy for decompilation: '{format_name}'"
        )


def test_parse_ast(format_name: str, snippet: str) -> str:
    """Parses an inference format snippet into its abstract syntax tree representation.

    Args:
        format_name: The target format strategy name (e.g., "atom", "express").
        snippet: The raw code snippet string to parse.

    Returns:
        A formatted string representation of the parsed AST nodes.

    Raises:
        ValueError: If the format strategy name is unsupported.
    """
    cat = _load_basic_catalog()
    fmt_lower = format_name.lower()
    if fmt_lower == "atom":
        from a2ui.inference_formats.experimental.atom import parse_sexpr

        return json.dumps(parse_sexpr(snippet), indent=2)
    elif fmt_lower in ("direct_json", "transport", "direct"):
        return json.dumps(json.loads(snippet), indent=2)
    elif fmt_lower == "express":
        from a2ui.inference_formats.express import ExpressParser

        parser = ExpressParser([cat])
        parts = parser.unwrap(snippet)
        return str([str(p) for p in parts])
    elif fmt_lower == "elemental":
        from a2ui.inference_formats.experimental.elemental import ElementalParser

        parser = ElementalParser([cat])
        parts = parser.unwrap(snippet)
        return str([str(p) for p in parts])
    else:
        raise ValueError(
            f"Unsupported format strategy for AST parsing: '{format_name}'"
        )

```

### Core Architecture Module: `eval/iterative_format_optimizer/skills/inference-format-optimizer/scripts/utils/reporter.py`
```
# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Markdown report generation and evaluation log metric extraction."""

import statistics
from typing import Any

from compare_results import format_delta_pct  # type: ignore[import-not-found]


def extract_metrics_from_log(log_data: dict[str, Any]) -> dict[str, Any]:
    """Extracts summary metrics from an inspect log dictionary or run metadata dictionary.

    Args:
        log_data: The dictionary containing evaluation log data or run metadata.

    Returns:
        A dictionary containing aggregated pass rates, latency, and token counts.
    """
    if "metrics" in log_data and not log_data.get("results"):
        m = log_data["metrics"]

        def _get_first_not_none(
            d: dict[str, Any], keys: list[str], default: float = 0.0
        ) -> float:
            for k in keys:
                val = d.get(k)
                if val is not None:
                    return float(val)
            return default

        med_lat = _get_first_not_none(
            m, ["latency_seconds_median", "avg_latency_seconds"]
        )
        med_c = _get_first_not_none(m, ["code_tokens_median", "avg_output_tokens"])
        med_r = _get_first_not_none(
            m, ["reasoning_tokens_median", "avg_reasoning_tokens"]
        )
        med_in = _get_first_not_none(m, ["input_tokens_median", "avg_input_tokens"])
        s_acc = _get_first_not_none(m, ["schema_acc", "algo_accuracy"])
        q_acc = _get_first_not_none(m, ["quality_acc", "overall_accuracy"])
        tot_samp = int(
            m.get("total_samples") if m.get("total_samples") is not None else 0
        )
        return {
            "algo_accuracy": s_acc,
            "overall_accuracy": q_acc,
            "avg_latency_seconds": med_lat,
            "median_latency_seconds": med_lat,
            "avg_input_tokens": med_in,
            "median_input_tokens": med_in,
            "avg_output_tokens": med_c,
            "median_output_tokens": med_c,
            "avg_reasoning_tokens": med_r,
            "median_reasoning_tokens": med_r,
            "total_samples": tot_samp,
        }

    results = log_data.get("results") or {}
    scores = results.get("scores") or []

    algo_acc = 0.0
    overall_acc = 0.0

    for s in scores:
        if isinstance(s, dict):
            m_dict = s.get("metrics") or {}
            acc_obj = m_dict.get("accuracy")
            acc_val = acc_obj.get("value") if isinstance(acc_obj, dict) else acc_obj
            name = s.get("name")
            if name in ("a2ui_scorer", "stage1_schema_scorer"):
                algo_acc = float(acc_val or 0.0)
            elif name in ("measured_model_graded_qa", "stage3_rubric_judge"):
                overall_acc = float(acc_val or 0.0)

    samples = log_data.get("samples") or []
    if isinstance(samples, dict):
        samples = list(samples.values())

    durations: list[float] = []
    input_toks: list[float] = []
    output_toks: list[float] = []
    reasoning_toks: list[float] = []

    for sample in samples:
        meta = sample.get("metadata") or {}
        s_duration = None
        s_reasoning = None

        events = sample.get("events") or []
        model_events = [
            e
            for e in events
            if isinstance(e, dict)
            and e.get("event") == "model"
            and e.get("working_time") is not None
        ]
        if model_events:
            m = model_events[0]
            s_duration = m.get("working_time") or m.get("time")
            call_res = (
                m.get("call", {}).get("response", {})
                if isinstance(m.get("call"), dict)
                else {}
            )
            if isinstance(call_res, dict):
                usage_meta = call_res.get("usageMetadata")
                if isinstance(usage_meta, dict):
                    s_reasoning = usage_meta.get("thoughtsTokenCount")

        if s_duration is None and "inference_duration_seconds" in meta:
            s_duration = meta["inference_duration_seconds"]

        if s_duration is None:
            for e in events:
                if isinstance(e, dict) and e.get("event") == "model":
                    w = e.get("working_time") or e.get("time") or e.get("duration")
                    if w is not None:
                        s_duration = w
                        break

        if s_reasoning is None and "inference_reasoning_tokens" in meta:
            s_reasoning = meta["inference_reasoning_tokens"]

        if s_duration is not None:
            durations.append(float(s_duration))

        if s_reasoning is not None:
            reasoning_toks.append(float(s_reasoning))

        s_input = meta.get("inference_input_tokens")
        s_output = meta.get("inference_output_tokens")

        for e in events:
            if isinstance(e, dict) and e.get("event") == "model":
                usage = e.get("usage") or {}
                if isinstance(usage, dict):
                    if s_input is None and "input_tokens" in usage:
                        s_input = usage["input_tokens"]
                    if s_output is None and "output_tokens" in usage:
                        s_output = usage["output_tokens"]

        if s_input is not None:
            input_toks.append(float(s_input))

        if s_output is not None:
            output_toks.append(float(s_output))

    avg_latency = float(statistics.mean(durations)) if durations else 0.0
    med_latency = float(statistics.median(durations)) if durations else 0.0

    avg_input = float(statistics.mean(input_toks)) if input_toks else 0.0
    med_input = float(statistics.median(input_toks)) if input_toks else 0.0

    avg_output = float(statistics.mean(output_toks)) if output_toks else 0.0
    med_output = float(statistics.median(output_toks)) if output_toks else 0.0

    avg_reasoning = float(statistics.mean(reasoning_toks)) if reasoning_toks else 0.0
    med_reasoning = float(statistics.median(reasoning_toks)) if reasoning_toks else 0.0

    return {
        "overall_accuracy": overall_acc,
        "algo_accuracy": algo_acc,
        "avg_latency_seconds": avg_latency,
        "median_latency_seconds": med_latency,
        "avg_input_tokens": avg_input,
        "median_input_tokens": med_input,
        "avg_output_tokens": avg_output,
        "median_output_tokens": med_output,
        "avg_reasoning_tokens": avg_reasoning,
        "median_reasoning_tokens": med_reasoning,
        "total_samples": len(samples),
    }


def generate_optimization_report(
    log_data: dict[str, Any],
    pytest_results: dict[str, Any],
    baseline_data: dict[str, Any] | None,
    git_diff: str,
    format_name: str,
    model: str,
) -> str:
    """Generates a detailed markdown report for evaluation run inspection.

    Args:
        log_data: The current evaluation run log dictionary.
        pytest_results: The dictionary containing unit test execution results.
        baseline_data: Optional baseline evaluation log dictionary.
        git_diff: The active git diff patch string.
        format_name: The target format strategy name.
        model: The evaluation model name.

    Returns:
        The complete markdown report string.
    """
    metrics = extract_metrics_from_log(log_data)
    pytest_status = "PASS" if pytest_results["success"] else "FAIL"

    base_pytest = "-"
    base_overall = "-"
    base_algo = "-"
    base_latency = "-"
    base_input = "-"
    base_output = "-"
    base_reasoning = "-"

    diff_overall = ""
    diff_algo = ""
    diff_latency = ""
    diff_input = ""
    diff_output = ""
    diff_reasoning = ""

    if baseline_data:
        base_pytest = "PASS"
        base_metrics = extract_metrics_from_log(baseline_data)

        base_overall_val = float(base_metrics.get("overall_accuracy") or 0.0)
        base_algo_val = float(base_metrics.get("algo_accuracy") or 0.0)
        base_lat_val = float(base_metrics.get("avg_latency_seconds") or 0.0)
        base_in_val = float(base_metrics.get("avg_input_tokens") or 0.0)
        base_out_val = float(base_metrics.get("avg_output_tokens") or 0.0)
        base_reas_val = float(base_metrics.get("avg_reasoning_tokens") or 0.0)

        base_overall = f"{base_overall_val * 100:.1f}%"
        base_algo = f"{base_algo_val * 100:.1f}%"
        base_latency = f"{base_lat_val:.2f}s"
        base_input = f"{base_in_val:.0f}"
        base_output = f"{base_out_val:.0f}"
        base_reasoning = f"{base_reas_val:.0f}"

        diff_overall = format_delta_pct(
            metrics["overall_accuracy"],
            base_metrics["overall_accuracy"],
            is_percentage_points=True,
        )
        diff_algo = format_delta_pct(
            metrics["algo_accuracy"],
            base_metrics["algo_accuracy"],
            is_percentage_points=True,
        )
        diff_latency = format_delta_pct(
            metrics["avg_latency_seconds"], base_metrics["avg_latency_seconds"]
        )
        diff_input = format_delta_pct(
            metrics["avg_input_tokens"], base_metrics["avg_input_tokens"]
        )
        diff_output = format_delta_pct(
            metrics["avg_output_tokens"], base_metrics["avg_output_tokens"]
        )
        diff_reasoning = format_delta_pct(
            metrics["avg_reasoning_tokens"], base_metrics["avg_reasoning_tokens"]
        )

    report = []
    report.append("# Inference Format Optimization Report")
    report.append(f"- **Strategy (Format)**: `{format_name}`")
```

### Core Architecture Module: `eval/iterative_format_optimizer/skills/inference-format-optimizer/scripts/utils/runner.py`
```
# Copyright 2024 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Subprocess execution runners for pytest, Inspect AI evaluations, and git diffs."""

import json
import os
import shutil
import subprocess
import sys
from typing import Any


def _get_uv_binary() -> str:
    """Resolves the system path to the `uv` executable.

    Returns:
        The absolute path or executable name string for `uv`.
    """
    user_uv = os.path.expanduser("~/.local/bin/uv")
    if os.path.exists(user_uv):
        return user_uv
    cargo_uv = os.path.expanduser("~/.cargo/bin/uv")
    if os.path.exists(cargo_uv):
        return cargo_uv
    return shutil.which("uv") or "uv"


def run_unit_tests() -> dict[str, Any]:
    """Runs pytest unit tests for the Python SDK package.

    Returns:
        A dictionary containing success boolean, stdout, stderr, and returncode.
    """
    print("Running pytest unit tests...")
    curr = os.path.dirname(os.path.abspath(__file__))
    while curr and not (
        os.path.exists(os.path.join(curr, "python"))
        and os.path.exists(os.path.join(curr, "eval"))
    ):
        parent = os.path.dirname(curr)
        if parent == curr:
            break
        curr = parent
    workspace_root = curr

    cmd = [
        sys.executable,
        "-m",
        "pytest",
        "python/a2ui_agent/tests/express/",
    ]
    env = dict(os.environ)
    pythonpath_dirs = [
        os.path.join(workspace_root, "python/a2ui_agent/src"),
        os.path.join(workspace_root, "python/a2ui_core/src"),
    ]
    env["PYTHONPATH"] = ":".join(pythonpath_dirs) + (
        ":" + env["PYTHONPATH"] if "PYTHONPATH" in env else ""
    )

    result = subprocess.run(
        cmd,
        cwd=workspace_root,
        capture_output=True,
        text=True,
        encoding="utf-8",
        env=env,
    )

    return {
        "success": result.returncode == 0,
        "stdout": result.stdout,
        "stderr": result.stderr,
        "returncode": result.returncode,
    }


def run_evaluation(
    format_name: str,
    model: str,
    prompts: list[str] | None,
    sanity: bool,
    log_dir: str,
    thinking_budget: int | None = None,
    epochs: int | None = None,
    temperature: float | None = None,
    split: str = "dev",
    dataset: str | None = None,
) -> bool:
    """Runs the evaluation framework for a target format strategy.

    Enforces `split == "dev"` so the optimizer never hillclimbs on `held_out`.
    """
    if split != "dev":
        raise ValueError(
            f"Optimizer must run on split='dev' to prevent leakage; got '{split}'."
        )
    print(f"Running evaluation for strategy '{format_name}' using model '{model}'...")
    curr = os.path.dirname(os.path.abspath(__file__))
    while curr and not os.path.exists(os.path.join(curr, "main.py")):
        parent = os.path.dirname(curr)
        if parent == curr:
            break
        curr = parent
    eval_root = curr

    strategy_name = (
        "direct" if format_name in ("direct_json", "transport") else format_name
    )
    cmd = [
        _get_uv_binary(),
        "run",
        "python",
        "main.py",
        "--strategies",
        strategy_name,
        "--model",
        model,
        "--log-dir",
        log_dir,
        "--split",
        split,
    ]
    if dataset:
        cmd.extend(["--dataset", dataset])

    if thinking_budget is not None:
        cmd.extend(["--thinking-budget", str(thinking_budget)])

    if epochs is not None:
        cmd.extend(["--epochs", str(epochs)])

    if temperature is not None:
        cmd.extend(["--temperature", str(temperature)])

    if sanity:
        cmd.append("--sanity")

    if prompts:
        for p in prompts:
            cmd.extend(["--prompt", p])

    print(f"Executing: {' '.join(cmd)}")
    result = subprocess.run(cmd, cwd=eval_root, capture_output=False)
    return result.returncode == 0


def load_log_data(log_path: str) -> dict[str, Any]:
    """Dumps and parses an Inspect AI evaluation log file into a dictionary.

    Args:
        log_path: The filesystem path to the `.eval` log file.

    Returns:
        The parsed JSON log dictionary.
    """
    dump_cmd = [_get_uv_binary(), "run", "inspect", "log", "dump", log_path]
    output = subprocess.check_output(dump_cmd, text=True, encoding="utf-8")
    return json.loads(output)


def get_git_diff(workspace_root: str) -> str:
    """Retrieves the git diff patch for active changes under `python/`.

    Args:
        workspace_root: The filesystem path to the git workspace root.

    Returns:
        The git diff string for `python/`, or an empty string if unchanged.
    """
    cmd = ["git", "diff", "HEAD", "--", "python/"]
    try:
        result = subprocess.run(
            cmd,
            cwd=workspace_root,
            capture_output=True,
            text=True,
            encoding="utf-8",
        )
        return result.stdout.strip()
    except Exception:
        return ""

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4829** (2026-12-16): **feat(skills): add catalog skill generator and foundation catalog skill**
  *Symptoms*: ## Problem  External partners and developers authoring A2UI (Agent-to-User Interface) JSON against the Foundation Catalog (`catalogs/foundation/v1/catalog.json`) need a single, freestanding coding-agent skill they can drop into any repository to write conforming payloads or migrate payloads from older protocol versions (v0.8, v0.9, v0.9.1) and other catalogs (such as Basic or custom design-system catalogs). Maintaining that skill by hand would drift out of sync as the Foundation Catalog schema iterates, and the same workflow applies to other catalogs in this repository.  ## Summary  ```text tools/catalog_skills/catalog_skills.json + catalogs/<name>/v1/catalog.json         │  (tools/catalog_skills/generate_catalog_skills.py via a2ui.agent)         ▼ catalogs/<name>/v1/skills/<skill-name>/SKILL.md  ──►  CI sync check (--check) + skills_lint ```  1. **Reusable catalog skill generator (`tools/catalog_skills/`):** Added a catalog-agnostic CLI (`tools/catalog_skills/generate_catalog_skills.py`) alongside `tools/build_catalog/`, built strictly on the public `a2ui.agent` and `a2ui.core` facades. Each generated skill inlines the protocol message envelope schema, the referenced shared protocol types, and the full catalog JSON Schema alongside generated component/function/token tables, SDK-validated JSON examples, and authoring, migration, and validation guides. 2. **Co-located Foundation Catalog skill:** Registered `a2ui-foundation` in `tools/catalog_skills/catalog_skills.json` and gen

- **Issue #4820** (2026-12-15): **chore(deps): bump the npm_and_yarn group across 3 directories with 10 updates**
  *Symptoms*: Bumps the npm_and_yarn group with 7 updates in the / directory:  | Package | From | To | | --- | --- | --- | | [dompurify](https://github.com/cure53/DOMPurify) | `3.4.18` | `3.5.0` | | [hono](https://github.com/honojs/hono) | `4.12.25` | `4.13.16` | | [next](https://github.com/vercel/next.js) | `16.3.6` | `16.4.5` | | [cross-spawn](https://github.com/moxystudio/node-cross-spawn) | `7.0.6` | `7.1.2` | | [css-what](https://github.com/fb55/css-what) | `8.0.0` | `8.1.0` | | [engine.io](https://github.com/socketio/socket.io) | `6.6.9` | `6.6.13` | | [protobufjs](https://github.com/protobufjs/protobuf.js) | `7.6.5` | `7.6.6` |  Bumps the npm_and_yarn group with 3 updates in the /docs/site directory: [dompurify](https://github.com/cure53/DOMPurify), [astro](https://github.com/withastro/astro/tree/HEAD/packages/astro) and [i18next](https://github.com/i18next/i18next). Bumps the npm_and_yarn group with 5 updates in the /samples/community directory:  | Package | From | To | | --- | --- | --- | | [hono](https://github.com/honojs/hono) | `4.12.25` | `4.13.27` | | [cross-spawn](https://github.com/moxystudio/node-cross-spawn) | `7.0.6` | `7.1.2` | | [css-what](https://github.com/fb55/css-what) | `8.0.0` | `8.1.0` | | [protobufjs](https://github.com/protobufjs/protobuf.js) | `7.6.5` | `7.6.6` | | [ws](https://github.com/websockets/ws) | `8.21.0` | `8.23.2` |   Updates `dompurify` from 3.4.18 to 3.5.0 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `da6f3016` (2026-12-15)
**Commit Message**: fix(python/a2ui_core): guard DataModel array index parsing against int digit limit (#4764)

## Summary

Fixes #4763. Guards `DataModel` array index parsing in
`python/a2ui_core` against Python's `int_max_str_digits` `ValueError`
limit and rejects trailing-newline tokens on array indices so untrusted
JSON Pointer paths never crash `DataModel` or `MessageProcessor`.

## Changes

- Tightened `NUMERIC_PATTERN` in
`python/a2ui_core/src/a2ui/core/state/data_model.py` from `$` to `\Z`
and switched its four call sites to `.fullmatch()` so tokens ending in
`\n` cannot match as numeric array indices.
- Guarded `int(token)` in `_parse_array_index` with a digit-length check
against `len(str(MAX_ARRAY_INDEX))` so canonical numeric tokens longer
than `MAX_ARRAY_INDEX` raise `A2uiDataError` directly without calling
`int()`.
- Added private helper `_try_parse_list_index(token, list_len)` checking
`len(token) > _MAX_LIST_INDEX_DIGITS` (`len(str(sys.maxsize))`) before
matching `NUMERIC_PATTERN` and parsing `int(token)`, and updated
`DataModel.get` and `DataModel.has_path` to use it. This prevents
`ValueError` and avoids scanning oversized segments while preserving
reads on initial lists longer than 

**File**: `python/a2ui_core/src/a2ui/core/state/data_model.py` (modified, +27/-11)
```diff
@@ -14,29 +14,45 @@
 
 import copy
 import re
+import sys
 from typing import Any, Callable, Final
 from ..common.events import Subscription, batch
 from ..exceptions import A2uiDataError
 
 # Regex to check if path segment is numeric (representing array index)
-NUMERIC_PATTERN = re.compile(r"^(?:0|[1-9][0-9]*)$")
+NUMERIC_PATTERN = re.compile(r"^(?:0|[1-9][0-9]*)\Z")
 
 # Maximum supported array index during path traversal and setting to prevent OOM/DoS.
 MAX_ARRAY_INDEX: Final[int] = 10_000
 
+# Upper bound on decimal digits for any valid in-memory Python list index.
+_MAX_LIST_INDEX_DIGITS: Final[int] = len(str(sys.maxsize))
+
 # Keys forbidden in path resolution to prevent prototype pollution vulnerabilities.
 FORBIDDEN_KEYS: Final[frozenset[str]] = frozenset(
     {"__proto__", "constructor", "prototype"}
 )
 
 
+def _try_parse_list_index(token: str, list_len: int) -> int | None:
+    """Parses a numeric array index within ``[0, list_len)``, or returns None."""
+    if len(token) > _MAX_LIST_INDEX_DIGITS or not NUMERIC_PATTERN.fullmatch(token):
+        return None
+    idx = int(token)
+    return idx if idx < list_len else None
+
+
 def _parse_array_index(token: str, path: str) -> int:
-    if not NUMERIC_PATTERN.match(token):
+    if not NUMERIC_PATTERN.fullmatch(token):
         raise A2uiDataError(
             f"Cannot use non-numeric segment '{token}' on an array in path '{path}'.",
             path=path,
         )
-    index = int(token)
+    # A canonical index (no leading zeros) with more digits than MAX_ARRAY_INDEX
+    # is out of range. Skipping int() avoids CPython's int_max_str_digits ValueError.
+    index = (
+        MAX_ARRAY_INDEX + 1 if len(token) > len(str(MAX_ARRAY_INDEX)) else int(token)
+    )
     if index > MAX_ARRAY_INDEX:
         raise A2uiDataError(
             f"Cannot set path '{path}': array index '{token}' exceeds"
@@ -66,7 +82,7 @@ def _validate_set_path(root: Any, tokens: list[str], path: str) -> None:
             return
 
         if next_value is None:
-            current = [] if NUMERIC_PATTERN.match(tokens[i + 1]) else {}
+            current = [] if NUMERIC_PATTERN.fullmatch(tokens[i + 1]) else {}
         elif isinstance(next_value, (dict, list)):
             current = next_value
         else:
@@ -148,9 +164,9 @@ def get(self, path: str) -> Any:
         for token in tokens:
             if isinstance(current, dict) and token in current:
                 current = current[token]
-            elif isinstance(current, list) and NUMERIC_PATTERN.match(token):
-                idx = int(token)
-                if 0 <= idx < len(current):
+            elif isinstance(current, list):
+                idx = _try_parse_list_index(token, len(current))
+                if idx is not None:
                     current = current[idx]
                 else:
                     return None
@@ -178,9 +194,9 @@ def has_path(self, path: str) -> bool:
         for token in tokens:
             if isinstance(current, dict) and token in current:
                 current = current[token]
-            elif isinstance(current, list) and NUMERIC_PATTERN.match(token):
-                idx = int(token)
-                if 0 <= idx < len(current):
+            elif isinstance(current, list):
+                idx = _try_parse_list_index(token, len(current))
+                if idx is not None:
                     current = current[idx]
                 else:
                     return False
@@ -228,7 +244,7 @@ def set(self, path: str, value: Any) -> "DataModel":
         current = self._data
         for i, token in enumerate(tokens[:-1]):
             next_token = tokens[i + 1]
-            is_next_numeric = bool(NUMERIC_PATTERN.match(next_token))
+            is_next_numeric = bool(NUMERIC_PATTERN.fullmatch(next_token))
 
             if isinstance(current, dict):
                 if current.get(token) is None:
```

**File**: `python/a2ui_core/tests/test_state.py` (modified, +115/-0)
```diff
@@ -12,7 +12,9 @@
 # See the License for the specific language governing permissions and
 # limitations under the License.
 
+import sys
 from typing import Any
+
 import pytest
 
 from a2ui.core.state import (
@@ -446,6 +448,119 @@ def test_data_model_set_allows_large_numeric_key_on_existing_dict():
     assert model.get("/map/10001") == "x"
 
 
+def _huge_numeric_segment() -> str:
+    return "9" * (sys.get_int_max_str_digits() + 1)
+
+
+@pytest.mark.parametrize(
+    ("initial", "path_template"),
+    [
+        ({"items": ["a"]}, "/items/{huge}"),
+        ({"items": []}, "/items/{huge}"),
+        ({}, "/newArray/{huge}"),
+        ({"items": ["a"]}, "/items/5/{huge}"),
+    ],
+)
+def test_data_model_huge_numeric_index_raises_data_error_on_set(
+    initial: dict[str, Any], path_template: str
+) -> None:
+    huge = _huge_numeric_segment()
+    path = path_template.format(huge=huge)
+    model = DataModel(initial)
+    notifications: list[Any] = []
+    model.subscribe("/", notifications.append)
+
+    with pytest.raises(A2uiDataError, match="exceeds maximum supported index"):
+        model.set(path, "x")
+
+    assert model.get("/") == initial
+    assert notifications == []
+
+
+def test_data_model_huge_numeric_index_safe_on_read_delete_and_subscribe() -> None:
+    huge = _huge_numeric_segment()
+
+    empty_model = DataModel({"items": []})
+    assert empty_model.get(f"/items/{huge}") is None
+    assert empty_model.has_path(f"/items/{huge}") is False
+    empty_model.delete(f"/items/{huge}")
+    assert empty_model.get("/items") == []
+
+    model = DataModel({"items": ["a"], "map": {}})
+    assert model.get(f"/items/{huge}") is None
+    assert model.has_path(f"/items/{huge}") is False
+    assert model.get("/items/0\n") is None
+    assert model.has_path("/items/0\n") is False
+    with pytest.raises(A2uiDataError, match="non-numeric segment"):
+        model.set("/items/0\n", "x")
+
+    model.delete(f"/items/{huge}")
+    model.set(f"/items/{huge}", None)
+    assert model.get("/items") == ["a"]
+
+    seen: list[Any] = []
+    sub = model.subscribe(f"/items/{huge}", seen.append)
+    assert sub.value is None
+    # Mutate ancestor path so both old_values and _trigger_cascade evaluate the watched path.
+    model.set("/items", ["a", "b"])
+    assert seen == []
+    sub.unsubscribe()
+
+    model.set(f"/map/{huge}", "ok")
+    assert model.has_path(f"/map/{huge}") is True
+    assert model.get(f"/map/{huge}") == "ok"
+
+
+def test_data_model_get_and_has_path_support_lists_larger_than_max_array_index() -> (
+    None
+):
+    items = [None] * 10_002
+    items[10_001] = "target"
+    model = DataModel({"items": items})
+
+    assert model.has_path("/items/10001") is True
+    assert model.get("/items/10001") == "target"
+    assert model.has_path("/items/10002") is False
+    assert model.get("/items/10002") is None
+
+
+def test_message_processor_update_data_model_huge_index_raises_data_error() -> None:
+    from a2ui.core import MessageProcessor
+
+    huge = _huge_numeric_segment()
+    path = f"/items/{huge}"
+    catalog = BasicCatalog("1.0")
+    processor = MessageProcessor([catalog])
+    processor.process_messages([
+        {
+            "version": "1.0",
+            "createSurface": {"surfaceId": "s1", "catalogId": catalog.catalog_id},
+        },
+        {
+            "version": "1.0",
+            "updateDataModel": {
+                "surfaceId": "s1",
+                "path": "/items",
+                "value": ["a"],
+            },
+        },
+    ])
+
+    with pytest.raises(A2uiDataError, match="exceeds maximum supported index") as exc:
+        processor.process_messages([{
+            "version": "1.0",
+            "updateDataModel": {
+                "surfaceId": "s1",
+                "path": path,
+                "value": "x",
+            },
+        }])
+
+    assert exc.value.surface_id == "s1"
+    assert exc.value.path == path
+    assert processor.model.get_surface("s1").data_model.get("/items") == ["a"]
+
+
 def test_exception_hierarchy_normalization():
     from a2ui.core.exceptions import (
         A2uiError,
```

---

### Incident Patch 2: `bca22d08` (2026-12-12)
**Commit Message**: fix(angular): isolate closure-compiler output dir from Karma test-out (#4747)

## Description

Fixes a Wireit directory race condition in `@a2ui/angular-explorer` that
caused `ci-renderers` to fail on `main` and PRs.

### Root Cause

In `typescript/renderers/angular/a2ui_explorer/package.json`, the `test`
target depends on both `test:integration` and `test:closure-compiler`,
which Wireit runs in parallel:
- `test:integration` runs `ng test a2ui_explorer`, which writes its test
bundle to `dist/test-out/<uuid>/`.
- `test:closure-compiler` runs `build:closure-compiler`, which began
with `rm -rf dist && ng build a2ui_explorer ...`.

Running both concurrently caused `rm -rf dist` to delete
`dist/test-out/<uuid>/` out from under Karma mid-startup, producing
`Pattern ".../dist/test-out/.../*.js" does not match any file` warnings
and crashing Karma with `TypeError: Cannot set properties of undefined
(setting 'jasmineRequire')`.

### Summary of Changes

- `typescript/renderers/angular/a2ui_explorer/package.json`: Point
`build:closure-compiler` to `dist/closure-compiler` (`rm -rf
dist/closure-compiler && ng build a2ui_explorer --configuration
development --output-path dist/closure-compiler &

**File**: `typescript/renderers/angular/a2ui_explorer/package.json` (modified, +1/-1)
```diff
@@ -44,7 +44,7 @@
       ]
     },
     "build:closure-compiler": {
-      "command": "rm -rf dist && ng build a2ui_explorer --configuration development && node scripts/closure-compiler/apply-closure-compiler.mjs",
+      "command": "rm -rf dist/closure-compiler && ng build a2ui_explorer --configuration development --output-path dist/closure-compiler && node scripts/closure-compiler/apply-closure-compiler.mjs",
       "dependencies": [
         "build:deps"
       ]
```

**File**: `typescript/renderers/angular/a2ui_explorer/scripts/closure-compiler/apply-closure-compiler.mjs` (modified, +1/-1)
```diff
@@ -34,7 +34,7 @@ import {createRequire} from 'module';
 
 const require = createRequire(import.meta.url);
 const __dirname = path.dirname(fileURLToPath(import.meta.url));
-const distDir = path.resolve(__dirname, '../../dist/browser');
+const distDir = path.resolve(__dirname, '../../dist/closure-compiler/browser');
 
 console.log('Starting Google Closure Compiler pipeline for Angular production bundle...');
 
```

**File**: `typescript/renderers/angular/a2ui_explorer/scripts/closure-compiler/serve-dist.mjs` (modified, +2/-2)
```diff
@@ -16,7 +16,7 @@
 
 /**
  * Static HTTP server for the minified A2UI Explorer build.
- * Serves artifacts from `dist/a2ui_explorer/browser` during Playwright
+ * Serves artifacts from `dist/closure-compiler/browser` during Playwright
  * E2E testing (`test:closure-compiler`) and local verification (`dev:closure-compiler`).
  */
 import http from 'http';
@@ -25,7 +25,7 @@ import path from 'path';
 import {fileURLToPath} from 'url';
 
 const __dirname = path.dirname(fileURLToPath(import.meta.url));
-const distDir = path.resolve(__dirname, '../../dist/browser');
+const distDir = path.resolve(__dirname, '../../dist/closure-compiler/browser');
 const port = 4200;
 
 const mimeTypes = {
```

---

### Incident Patch 3: `35351bb7` (2026-12-14)
**Commit Message**: fix(swiftui): allocate Row child widths by numeric weight (#4730)

# Description

SwiftUI `A2UIRow` previously checked only whether a child had a `weight`
value and gave every weighted child the same equal flexible width.
Because of that, a 328 point `Row` with an 8 point gap and two empty
`Column` children weighted 3 and 7 rendered both columns at 160 points,
even when the weights were swapped.

This change allocates horizontal width in weighted rows from each
child's finite numeric weight using CSS numeric `flex` allocation rules
(with zero flex basis for weighted children):

- Added `FlexRowLayout` to divide available width after gaps, clamp
items that hit their minimum width and redistribute remaining space,
scale very large weights safely against overflow, and keep `justify`
spacing when weights add up to less than 1.
- Added `A2UIWeightedRowChildKey` so `A2UIRow` passes the direct
weighted child identity through the SwiftUI environment following the
repository `EnvironmentKey` pattern.
- Updated `A2UIRow` to use `FlexRowLayout` when at least one child has a
valid weight (zero or greater) while keeping unweighted rows on the
existing `HStack` path.
- Updated `A2UIColumn` so a 

**File**: `swift/swiftui/Sources/BasicCatalog/A2UIColumn.swift` (modified, +5/-1)
```diff
@@ -33,6 +33,7 @@ extension BasicCatalogImplementation {
 public struct A2UIColumn: View {
   public let node: Node
 
+  @Environment(\.a2uiWeightedRowChildID) private var weightedRowChildID
   @Environment(\.a2uiCatalogs) private var catalogs
   @Environment(\.a2uiDefaultCatalogID) private var defaultCatalogID
 
@@ -78,7 +79,10 @@ public struct A2UIColumn: View {
         Spacer(minLength: 0)
       }
     }
-    .frame(maxWidth: align == "stretch" ? .infinity : nil, alignment: frameAlignment)
+    .frame(
+      maxWidth: (align == "stretch" || weightedRowChildID == node.identity) ? .infinity : nil,
+      alignment: frameAlignment
+    )
     .a2uiAccessibilityElement(for: node, children: .contain)
   }
 
```

**File**: `swift/swiftui/Sources/BasicCatalog/A2UIRow.swift` (modified, +30/-5)
```diff
@@ -36,6 +36,8 @@ public struct A2UIRow: View {
   @Environment(\.a2uiCatalogs) private var catalogs
   @Environment(\.a2uiDefaultCatalogID) private var defaultCatalogID
 
+  private static let defaultSpacing: CGFloat = 8
+
   public init(node: Node) {
     self.node = node
   }
@@ -56,8 +58,34 @@ public struct A2UIRow: View {
     justify == "spaceBetween" || justify == "spaceAround" || justify == "spaceEvenly"
   }
 
+  private func childWeight(for childNode: Node) -> Double? {
+    let value = childNode.double(for: "weight") ?? childNode.int(for: "weight").map(Double.init)
+    guard let value, value.isFinite, value >= 0 else { return nil }
+    return value
+  }
+
   public var body: some View {
     let renderedChildren = children
+    let weightedChildren = renderedChildren.map { (node: $0, weight: childWeight(for: $0)) }
+    Group {
+      if weightedChildren.contains(where: { $0.weight != nil }) {
+        FlexRowLayout(align: align, justify: justify, gap: Self.defaultSpacing) {
+          ForEach(weightedChildren, id: \.node.id) { child in
+            let isWeighted = child.weight != nil
+            ComponentNodeView(node: child.node)
+              .frame(maxWidth: isWeighted ? .infinity : nil, alignment: .leading)
+              .environment(\.a2uiWeightedRowChildID, isWeighted ? child.node.identity : nil)
+              .layoutValue(key: FlexRowLayout.WeightKey.self, value: child.weight)
+          }
+        }
+      } else {
+        unweightedRow(renderedChildren)
+      }
+    }
+    .a2uiAccessibilityElement(for: node, children: .contain)
+  }
+
+  private func unweightedRow(_ renderedChildren: [Node]) -> some View {
     HStack(alignment: verticalAlignment, spacing: spacing) {
       if justify == "end" || justify == "center" || justify == "spaceAround"
         || justify == "spaceEvenly"
@@ -66,10 +94,8 @@ public struct A2UIRow: View {
       }
 
       ForEach(Array(renderedChildren.enumerated()), id: \.element.id) { index, childNode in
-        let isWeighted =
-          childNode.double(for: "weight") != nil || childNode.int(for: "weight") != nil
         ComponentNodeView(node: childNode)
-          .frame(maxWidth: (isWeighted || justify == "stretch") ? .infinity : nil)
+          .frame(maxWidth: justify == "stretch" ? .infinity : nil)
 
         if isDistributed, index < renderedChildren.count - 1 {
           Spacer(minLength: 0)
@@ -81,7 +107,6 @@ public struct A2UIRow: View {
       }
     }
     .frame(maxWidth: (isDistributed || justify == "stretch") ? .infinity : nil)
-    .a2uiAccessibilityElement(for: node, children: .contain)
   }
 
   private var verticalAlignment: VerticalAlignment {
@@ -97,6 +122,6 @@ public struct A2UIRow: View {
     if isDistributed {
       return 0
     }
-    return 8
+    return Self.defaultSpacing
   }
 }
```

**File**: `swift/swiftui/Sources/BasicCatalog/A2UIWeightedRowChildKey.swift` (added, +29/-0)
```diff
@@ -0,0 +1,29 @@
+// Copyright 2024 Google LLC
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     https://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+import SwiftUI
+
+/// Environment key passing the identity of a direct weighted child from ``A2UIRow`` so
+/// ``A2UIColumn`` expands across its allocated slot width even when `align` is not `"stretch"`.
+struct A2UIWeightedRowChildKey: EnvironmentKey {
+  static let defaultValue: ObjectIdentifier? = nil
+}
+
+extension EnvironmentValues {
+  /// Identity of the direct weighted ``A2UIRow`` child, or `nil` outside one.
+  var a2uiWeightedRowChildID: ObjectIdentifier? {
+    get { self[A2UIWeightedRowChildKey.self] }
+    set { self[A2UIWeightedRowChildKey.self] = newValue }
+  }
+}
```

**File**: `swift/swiftui/Sources/BasicCatalog/FlexRowLayout.swift` (added, +183/-0)
```diff
@@ -0,0 +1,183 @@
+// Copyright 2024 Google LLC
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     https://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+import SwiftUI
+
+/// Horizontal layout for ``A2UIRow`` when at least one direct child declares a numeric `weight`,
+/// matching CSS numeric `flex` shorthand allocation (`flex-basis: 0` for weighted items).
+struct FlexRowLayout: Layout {
+  enum WeightKey: LayoutValueKey {
+    static let defaultValue: Double? = nil
+  }
+
+  let align: String
+  let justify: String
+  let gap: CGFloat
+
+  private func resolveWidths(
+    maxWidth: CGFloat?,
+    proposedHeight: CGFloat?,
+    subviews: Subviews
+  ) -> [CGFloat] {
+    guard !subviews.isEmpty else { return [] }
+    let idealWidths = subviews.map {
+      $0.sizeThatFits(ProposedViewSize(width: nil, height: proposedHeight)).width
+    }
+    guard let maxWidth, maxWidth.isFinite else { return idealWidths }
+
+    let totalGap = gap * CGFloat(max(0, subviews.count - 1))
+    let availableWidth = max(0, maxWidth - totalGap)
+    let minWidths = subviews.map {
+      $0.sizeThatFits(ProposedViewSize(width: 0, height: proposedHeight)).width
+    }
+    let weights = subviews.map { $0[WeightKey.self] }
+    let baseWidths = idealWidths.indices.map { weights[$0] == nil ? idealWidths[$0] : 0 }
+    let hypotheticalTotal = zip(baseWidths, minWidths).reduce(CGFloat.zero) {
+      $0 + max($1.0, $1.1)
+    }
+    let isGrowing = hypotheticalTotal < availableWidth
+    let factors = isGrowing ? weights.map { CGFloat($0 ?? 0) } : baseWidths
+
+    var resolved = baseWidths
+    var active: [Int] = []
+    active.reserveCapacity(subviews.count)
+    for index in baseWidths.indices {
+      if factors[index] > 0 {
+        active.append(index)
+      } else {
+        resolved[index] = max(minWidths[index], baseWidths[index])
+      }
+    }
+
+    let initialFree = availableWidth - resolved.reduce(0, +)
+    while !active.isEmpty {
+      let currentFree = availableWidth - resolved.reduce(0, +)
+      let maxFactor = active.map { factors[$0] }.max() ?? 1
+      let scaledSum = active.reduce(CGFloat.zero) { $0 + factors[$1] / maxFactor }
+      guard scaledSum > 0 else {
+        for index in active {
+          resolved[index] = max(minWidths[index], baseWidths[index])
+        }
+        break
+      }
+
+      let growCap: CGFloat =
+        if maxFactor >= 1 || scaledSum >= 1 / maxFactor {
+          1
+        } else {
+          scaledSum * maxFactor
+        }
+      let distributable = isGrowing ? min(currentFree, initialFree * growCap) : currentFree
+
+      var nextActive: [Int] = []
+      var clampedAny = false
+      for index in active {
+        let ratio = (factors[index] / maxFactor) / scaledSum
+        let candidate = baseWidths[index] + distributable * ratio
+        if candidate < minWidths[index] {
+          resolved[index] = minWidths[index]
+          clampedAny = true
+        } else {
+          nextActive.append(index)
+        }
+      }
+
+      if !clampedAny {
+        for index in active {
+          let ratio = (factors[index] / maxFactor) / scaledSum
+          resolved[index] = max(0, baseWidths[index] + distributable * ratio)
+        }
+        break
+      }
+      active = nextActive
+    }
+
+    return resolved
+  }
+
+  private func horizontalDistribution(extraSpace: CGFloat, count: Int) -> (CGFloat, CGFloat) {
+    let itemCount = CGFloat(count)
+    switch justify {
+    case "end":
+      return (extraSpace, gap)
+    case "center":
+      return (extraSpace / 2, gap)
+    case "spaceBetween" where count > 1:
+      return (0, gap + extraSpace / (itemCount - 1))
+    case "spaceAround" where count > 0:
+      let slot = extraSpace / itemCount
+      return (slot / 2, gap + slot)
+    case "spaceEvenly":
+      let slot = extraSpace / (itemCount + 1)
+      return (slot, gap + slot)
+    default:
+      return (0, gap)
+    }
+  }
+
+  private var placementAnchor: UnitPoint {
+    switch align {
+    case "end": return .bottomLeading
+    case "center": return .leading
+    default: return .topLeading
+    }
+  }
+
+  func sizeThatFits(proposal: ProposedViewSize, subviews: Subviews, cache: inout ()) -> CGSize {
+    guard !subviews.isEmpty else { return .zero }
+    let widths = resolveWidths(
+      maxWidth: proposal.width,
+      proposedHeight: proposal.height,
+      subviews: subviews
+    )
+    let height =
+      zip(subviews, widths).map { subview, width in
+        subview.sizeThatFits(ProposedViewSize
```

**File**: `swift/swiftui/Tests/A2UISwiftUITests/A2UIRowTests.swift` (added, +623/-0)
```diff
@@ -0,0 +1,623 @@
+// Copyright 2024 Google LLC
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     https://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+import A2UICore
+import A2UISwiftUI
+import BasicCatalog
+import BasicCatalogSwiftUI
+import JSONSchema
+import SwiftUI
+import Testing
+
+@MainActor
+private final class RowFrameRecorder {
+  var frames: [String: CGRect] = [:]
+}
+
+@Suite(.serialized)
+@MainActor
+struct A2UIRowTests {
+  @Test func allocatesRowWidthByNumericWeightAndSwaps() throws {
+    let forward = measureColumnRow(weights: [3, 7])
+    #expect(abs(try #require(forward["c0"]).width - 96) < 0.5)
+    #expect(abs(try #require(forward["c1"]).width - 224) < 0.5)
+    #expect(abs(try #require(forward["c1"]).minX - 104) < 0.5)
+
+    let swapped = measureColumnRow(weights: [7, 3])
+    #expect(abs(try #require(swapped["c0"]).width - 224) < 0.5)
+    #expect(abs(try #require(swapped["c1"]).width - 96) < 0.5)
+    #expect(abs(try #require(swapped["c1"]).minX - 232) < 0.5)
+  }
+
+  @Test func allocatesRowWidthWithSpaceBetween() throws {
+    let frames = measureColumnRow(weights: [3, 7], justify: "spaceBetween")
+    #expect(abs(try #require(frames["c0"]).width - 96) < 0.5)
+    #expect(abs(try #require(frames["c1"]).width - 224) < 0.5)
+  }
+
+  @Test func allocatesEqualWidthsForEqualAndVeryLargeWeights() throws {
+    let equal = measureColumnRow(weights: [1, 1])
+    #expect(abs(try #require(equal["c0"]).width - 160) < 0.5)
+    #expect(abs(try #require(equal["c1"]).width - 160) < 0.5)
+
+    let large = measureColumnRow(weights: [1e308, 1e308])
+    #expect(abs(try #require(large["c0"]).width - 160) < 0.5)
+    #expect(abs(try #require(large["c1"]).width - 160) < 0.5)
+  }
+
+  @Test func leavesFreeSpaceAndJustifiesWhenWeightsSumBelowOne() throws {
+    let start = measureColumnRow(weights: [0.25, 0.25], justify: "start")
+    #expect(abs(try #require(start["c0"]).width - 80) < 0.5)
+    #expect(abs(try #require(start["c1"]).width - 80) < 0.5)
+    #expect(abs(try #require(start["c0"]).minX - 0) < 0.5)
+
+    let center = measureColumnRow(weights: [0.25, 0.25], justify: "center")
+    #expect(abs(try #require(center["c0"]).minX - 80) < 0.5)
+    #expect(abs(try #require(center["c1"]).minX - 168) < 0.5)
+
+    let end = measureColumnRow(weights: [0.25, 0.25], justify: "end")
+    #expect(abs(try #require(end["c0"]).minX - 160) < 0.5)
+    #expect(abs(try #require(end["c1"]).minX - 248) < 0.5)
+
+    let between = measureColumnRow(weights: [0.25, 0.25], justify: "spaceBetween")
+    #expect(abs(try #require(between["c0"]).minX - 0) < 0.5)
+    #expect(abs(try #require(between["c1"]).minX - 248) < 0.5)
+
+    let around = measureColumnRow(weights: [0.25, 0.25], justify: "spaceAround")
+    #expect(abs(try #require(around["c0"]).minX - 40) < 0.5)
+    #expect(abs(try #require(around["c1"]).minX - 208) < 0.5)
+
+    let evenly = measureColumnRow(weights: [0.25, 0.25], justify: "spaceEvenly")
+    #expect(abs(try #require(evenly["c0"]).minX - (160.0 / 3.0)) < 0.5)
+    #expect(abs(try #require(evenly["c1"]).minX - (80.0 + 8.0 + 320.0 / 3.0)) < 0.5)
+  }
+
+  @Test func givesZeroWeightEmptyColumnZeroWidth() throws {
+    let frames = measureColumnRow(weights: [0, 1])
+    #expect(abs(try #require(frames["c0"]).width - 0) < 0.5)
+    #expect(abs(try #require(frames["c1"]).width - 320) < 0.5)
+  }
+
+  @Test func ignoresNegativeWeights() throws {
+    let (fixedAPI, fixedUI) = try makeFixedBoxComponent()
+    let mixedComponents = [
+      ComponentModel(
+        id: "root",
+        type: "Row",
+        properties: ["children": .array([.string("negative"), .string("weighted")])]
+      ),
+      ComponentModel(
+        id: "negative",
+        type: "FixedBox",
+        properties: ["width": .number(48), "weight": .number(-1)]
+      ),
+      ComponentModel(
+        id: "weighted",
+        type: "Column",
+        properties: ["weight": .number(1), "children": .array([])]
+      ),
+    ]
+    let mixed = measureComponents(
+      mixedComponents,
+      extraCore: [fixedAPI],
+      extraUI: [fixedUI]
+    )
+    #expect(abs(try #require(mixed["negative"]).width - 48) < 0.5)
+    #expect(abs(try #require(mixed["weighted"]).width - 272) < 0.5)
+
+    let allNegativeComponents = [
+      ComponentModel(
+        id: "root",
+        type: "Row",
+        properties: ["children": .array([.string("first"), .string("second")])]
+      ),
+      ComponentModel(
+        id: "first",
+        type: "FixedBox",
+        properties: ["wid
```

#### Recent Merged Pull Requests:
- **PR #4829** (2026-12-16): feat(skills): add catalog skill generator and foundation catalog skill (@jacobsimionato)
- **PR #4820** (closed): chore(deps): bump the npm_and_yarn group across 3 directories with 10 updates (@dependabot[bot])
- **PR #4804** (2026-12-14): fix(core): coerce DynamicString component properties to string and align functions.yaml (@gspencergoog)
- **PR #4803** (2026-12-14): fix(core): validate v1.0 catalog metadata and omit theme from v1.0 catalogs (@gspencergoog)
- **PR #4801** (2026-12-15): fix(core)!: propagate addCatalog to active surfaces and parse null keyword in expressions (@gspencergoog)
- **PR #4798** (2026-12-15): fix(spec,catalogs,blueprints): align v1.0 wire schemas, protocol docs, and module blueprints (@gspencergoog)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. python/a2ui_core): guard DataModel array index parsing against int digit limit

**RULE**:
When implementing operations in `python/a2ui_core/src/a2ui/core/state/data_model.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in a2ui-project/a2ui. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `da6f3016`: python/a2ui_core): guard DataModel array index parsing against int digit limit. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `python/a2ui_core/src/a2ui/core/state/data_model.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import sys
NUMERIC_PATTERN = re.compile(r"^(?:0|[1-9][0-9]*)\Z")
# Upper bound on decimal digits for any valid in-memory Python list index.
_MAX_LIST_INDEX_DIGITS: Final[int] = len(str(sys.maxsize))

def _try_parse_list_index(token: str, list_len: int) -> int | None:
    """Parses a numeric array index within ``[0, list_len)``, or returns None."""
    if len(token) > _MAX_LIST_INDEX_DIGITS or not NUMERIC_PATTERN.fullmatch(token):
        return None
    idx = int(token)
    return idx if idx < list_len else None


    if not NUMERIC_PATTERN.fullmatch(token):
    # A canonical index (no leading zeros) with more digits than MAX_ARRAY_INDEX
    # is out of range. Skipping int() avoids CPython's int_max_str_digits ValueError.
    index = (
        MAX_ARRAY_INDEX + 1 if len(token) > len(str(MAX_ARRAY_INDEX)) else int(token)
    )
            current = [] if NUMERIC_PATTERN.fullmatch(tokens[i + 1]) else {}
            elif isinstance(current, list):
                idx = _try_parse_list_index(token, len(current))
                if idx is not None:
            elif isinstance(current, list):
                idx = _try_parse_list_index(token, len(current))
                if idx is not N
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
NUMERIC_PATTERN = re.compile(r"^(?:0|[1-9][0-9]*)$")
    if not NUMERIC_PATTERN.match(token):
    index = int(token)
            current = [] if NUMERIC_PATTERN.match(tokens[i + 1]) else {}
            elif isinstance(current, list) and NUMERIC_PATTERN.match(token):
                idx = int(token)
                if 0 <= idx < len(current):
            elif isinstance(current, list) and NUMERIC_PATTERN.match(token):
                idx = int(token)
                if 0 <= idx < len(current):
            is_next_numeric = bool(NUMERIC_PATTERN.match(next_token))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `da6f3016` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
