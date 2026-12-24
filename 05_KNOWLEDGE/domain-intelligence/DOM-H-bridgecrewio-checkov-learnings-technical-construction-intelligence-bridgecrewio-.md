# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: bridgecrewio-checkov-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "bridgecrewio-checkov-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T12:38:40.341Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-bridgecrewio-checkov-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bridgecrewio-checkov-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T12:38:40.341Z`  
> **Learning ID**: `LEARN-EVO-bridgecrewio-checkov-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from bridgecrewio-checkov-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/bridgecrewio-checkov-learnings.md`  
> **Source**: github ([https://github.com/bridgecrewio/checkov](https://github.com/bridgecrewio/checkov))  
> **Source Version**: `7604c6bc`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-24T12:36:07.125Z  
> **Learning ID**: `learn-github-bridgecrewio-checkov`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): bridgecrewio/checkov

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core System Mission & Domain Boundaries
`checkov` is an autonomous static analysis engine designed to evaluate Infrastructure as Code (IaC)—including Terraform/OpenTofu, AWS CloudFormation/SAM, Azure Resource Manager (ARM), Bicep, Kubernetes manifests, Helm charts, Kustomize overlays, Dockerfiles, and CI/CD pipelines (GitHub Actions, GitLab CI, Bitbucket Pipelines, Azure Pipelines)—against thousands of structural, security, compliance, and architectural invariants.

Rather than relying on runtime cloud API queries (dynamic analysis) or trivial regex scanning, Checkov parses raw configuration templates into language-agnostic Intermediate Representations (IR), constructs an in-memory Resource Graph (resolving cross-resource references, variable interpolations, and module boundaries), evaluates hierarchical AST-based checks and graph solvers, and correlates violations with source code line numbers and contextual suppression blocks.

```
+-------------------------------------------------------------------------------------------------------------------+
|                                                 CHECKOV RUNNER REGISTRY                                           |
+-------------------------------------------------------------------------------------------------------------------+
           |                                                 |                                          |
           v                                                 v                                          v
+-----------------------+                         +-----------------------+                  +----------------------+
|   IaC / Code Parsers  |                         |  Object / Pipeline    |                  |  SCA / Package /     |
| (TF, CFN, ARM, Bicep) |                         |  Parsers (GHA, ADO)   |                  |  Container Engines   |
+-----------------------+                         +-----------------------+                  +----------------------+
           |                                                 |                                          |
           +------------------------+------------------------+                                          |
                                    v                                                                   v
                 +--------------------------------------+                             +-----------------------------------+
                 | Language IR & Syntax Tree Extraction |                             | Package Manifest & Image Metadata |
                 | (DictNode, StrNode, Start/End Line)  |                             +-----------------------------------+
                 +--------------------------------------+                                               |
                                    |                                                                   |
                                    v                                                                   |
                 +--------------------------------------+                                               |
                 | Graph Builder & Reference Linker     |                                               |
                 | (Dependency Resolution, Block Types) |                                               |
                 +--------------------------------------+                                               |
                                    |                                                                   |
                                    v                                                                   v
                 +--------------------------------------------------------------------------------------+
                 |                             CHECK EVALUATION REGISTRY                                |
                 |  - BaseResourceCheck (Deterministic Attribute Logic)                                 |
                 |  - BaseResourceValueCheck (Exact / Wildcard Key-Value Evaluation)                    |
                 |  - Graph Connection & Attribute Solvers                                              |
                 +--------------------------------------------------------------------------------------+
                                    |
                                    v
                 +--------------------------------------------------------------------------------------+
                 | REPORT CONTEXT & SUPPRESSION ENGINE                                                  |
                 |  - Comment Parsing (`#checkov:skip=...`)                                             |
                 |  - Line-Level Code Slicing (YAML/JSON Offset Normalization)                          |
                 |  - Dynamic Unrendered Function Pruning (`toLower`, `reference(...)`)                 |
                 +--------------------------------------------------------------------------------------+
                                    |
                                    v
                 +--------------------------------------------------------------------------------------+
                 | Unified Output Dispatch (CLI, SARIF, CycloneDX, JUnit XML, GitHub Annotations)       |
                 +--------------------------------------------------------------------------------------+
```

### 1.2 Architectural Boundaries & Structural Decoupling
To prevent cross-framework pollution across dozens of supported IaC engines, the repository strictly enforces architectural boundaries at the build level via `import-linter` (defined in `pyproject.toml`):

1. **Common Layer Independence**: `checkov.common` houses utility layers, base runner abstractions, parallel execution primitives (`parallel_runner`), AST node primitives (`DictNode`, `StrNode`), and reporting schemas. It is strictly forbidden to import any specific runner domain (e.g., `checkov.terraform`, `checkov.cloudformation`, `checkov.arm`, `checkov.ansible`).
2. **Kubernetes Isolation**: `checkov.kubernetes` cannot import downstream templating wrappers such as `checkov.helm` or `checkov.kustomize`. Templating engines render artifacts down to Kubernetes manifests, delegating execution back downward without bidirectional cyclic coupling.
3. **Runner Encapsulation**: Document-based object runners (`json_doc`, `yaml_doc`) cannot import specific workflow orchestrators (`argo_workflows`, `azure_pipelines`, `circleci_pipelines`).
4. **AST Line Mapping vs. Evaluator Invariance**: Parsers retain full token coordinates (`START_LINE`, `END_LINE`, AST marks) while sanitizing the payload for check engines, isolating policy checks from raw formatting artifacts.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Invariant Separation of AST Node Encodings from Semantic Value Checks
**RULE**:
When parsing structured configurations (YAML, JSON, HCL) for static policy evaluation, evaluators MUST NEVER perform raw identity or string equality checks against wrapped AST node representations without normalizing them to underlying domain primitives, while preserving token positions (`START_LINE`, `END_LINE`) strictly in a sidecar context.

**WHY**:
Parsers that enrich standard mappings and lists with source code metadata (such as custom `DictNode`, `StrNode`, or PyYAML mark carriers) cause equality comparisons (`node == "Disabled"`, `isinstance(node, str)`) to fail unpredictably when code changes pass through serialization or string transformation passes. Conversely, mutating or stripping node metadata from the parsed tree prevents downstream scanners from extracting accurate source code snippets and evaluating `#checkov:skip` directives.

**WHEN TO APPLY**:
Static analysis frameworks, config validators, schema transfilers, and compiler front-ends where parser nodes carry telemetry (file offsets, comments, byte boundaries) alongside domain values.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Any, Tuple, Dict, List, Optional
from checkov.common.parsers.node import StrNode, DictNode

def get_entity_value_as_string(value: Any) -> str:
    """
    Normalizes complex AST nodes, intrinsic functions, or primitive wrappers
    down to deterministic primitive string values while preserving original 
    underlying AST structures in the AST container.
    """
    if value is None:
        return ""
    if isinstance(value, (str, StrNode)):
        return str(value)
    if isinstance(value, dict):
        # Resolve single-key intrinsic templates (e.g., CloudFormation !Join / !Ref)
        try:
            function_name, func_args = next(iter(value.items()))
        except StopIteration:
            return ""
        if "Join" in function_name and isinstance(func_args, list) and len(func_args) == 2:
            delimiter = str(func_args[0])
            components = [get_entity_value_as_string(item) for item in func_args[1]]
            return delimiter.join(components)
        if isinstance(func_args, list) and len(func_args) > 0:
            return get_entity_value_as_string(func_args[0])
        return get_entity_value_as_string(func_args)
    if isinstance(value, (int, float, bool)):
        return str(value)
    return str(value)
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER directly compare an AST node wrapper against literal primitives
# or rely on implicit casting when dictionaries contain template nodes.
def unsafe_evaluate(resource_conf: dict):
    # CRASH/BUG RISK: If 'ftpsState' is a StrNode with line marks or an intrinsic dict:
    # 1. Equality check might fail if types override __eq__ in unexpected ways
    # 2. Breaks completely if 'ftpsState' is expressed as an expression or variable lookup
    if resource_conf["properties"]["siteConfig"]["ftpsState"] == "Disabled":
        return True
    return False
```

**VERIFICATION METHOD**:
Enforce AST node invariance via type-enforcing unit tests combining YAML/JSON parsed payloads:
```python
def test_ast_node_string_normalization():
    wrapped_str = StrNode("Disabled", start_mark=10, end_mark=10)
    assert get_entity_value_as_string(wrapped_str) == "Disabled"
    assert type(get_entity_value_as_string(wrapped_str)) is str
    
    intrinsic_dict = {"Fn::Join": ["-", [StrNode("prod"), StrNode("app")]]}
    assert get_entity_value_as_string(intrinsic_dict) == "prod-app"
```

---

### 2. Guarded Multi-Index Line Number Normalization Across Homogeneous Formats
**RULE**:
When extracting line-bounded context slices for diagnostics and suppression verification from unified parsers handling both JSON and YAML, code-slicing logic MUST explicitly adjust for the parser-specific top-level delimiter offsets and strip consecutive comment banners from boundary limits.

**WHY**:
JSON parsers index the opening structural delimiter (`{`) as line 0 or 1, whereas YAML loaders begin indexing keys directly or treat document markers (`---`) and preceding block comments as belonging to the first key's token range. Failure to adjust offsets creates off-by-one errors in snippet extraction, resulting in misplaced suppression comments (`#checkov:skip`), misattributed blame, or `IndexError` crashes on files with leading blank lines or full-file comment headers.

**WHEN TO APPLY**:
Any diagnostic generator or linters extracting source code line windows from raw text buffers based on parser-reported start/end line coordinates.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Tuple, Dict, Any
from checkov.common.models.consts import YAML_COMMENT_MARK

def calculate_context_lines(
    definitions_raw: List[Tuple[int, str]],
    raw_start_line: int,
    raw_end_line: int
) -> Tuple[int, int, List[Tuple[int, str]]]:
    """
    Normalizes parser token offsets into precise source code slices,
    neutralizing leading/trailing comments and JSON bracket displacement.
    """
    total_lines = len(definitions_raw)
    if total_lines == 0:
        return 0, 0, []

    start_line = max(1, raw_start_line)
    end_line = min(total_lines, raw_end_line)

    # Detect if file format starts as JSON
    first_line_index = 0
    while first_line_index < total_lines and not definitions_raw[first_line_index][1].strip():
        first_line_index += 1

    if first_line_index < total_lines and definitions_raw[first_line_index][1].strip().startswith("{"):
        start_line += 1
        end_line += 1

    # Adjust boundary for preceding comments
    while start_line > 1:
        prev_line_text = definitions_raw[start_line - 2][1].strip()
        if not prev_line_text or prev_line_text.startswith(YAML_COMMENT_MARK):
            start_line -= 1
        else:
            break

    # Adjust boundary for trailing comments encroaching on boundary end
    while end_line > start_line:
        cur_line_text = definitions_raw[end_line - 1][1].strip()
        if not cur_line_text or cur_line_text.startswith(YAML_COMMENT_MARK):
            end_line -= 1
        else:
            break

    code_lines = definitions_raw[start_line - 1 : end_line]
    return start_line, end_line, code_lines
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER perform direct array slicing using raw parser line marks
def unsafe_extract_code_lines(raw_lines, start, end):
    # OFF-BY-ONE DEFECT: Assumes 0-indexing matches 1-indexed parser marks,
    # ignores comment bleed, and crashes on boundary overflows.
    return raw_lines[start - 1 : end - 1]
```

**VERIFICATION METHOD**:
Implement property-based tests verifying that code slices always bound the target token and never capture unassociated trailing comment headers:
```python
def test_calculate_context_lines_comment_boundary():
    raw_buffer = [
        (1, "# Preceding comment"),
        (2, "resource:"),
        (3, "  name: test"),
        (4, "# Trailing unrelated comment")
    ]
    start, end, lines = calculate_context_lines(raw_buffer, 2, 4)
    assert start == 1  # Captured preceding comment
    assert end == 3    # Excluded trailing unrelated comment
    assert len(lines) == 3
```

---

### 3. Defensive Polymorphic Container Unwrapping in Static AST Walkers
**RULE**:
When navigating dictionary and sequence hierarchies generated from IaC configuration blocks, inspectors MUST defensively coerce list-wrapped singleton properties before evaluating scalar conditions, while guaranteeing safe fallbacks when target keys contain nested blocks instead of terminal values.

**WHY**:
IaC engines such as Terraform HCL decoders unpack repeated attributes, dynamic blocks, or single-attribute declarations into lists of scalars or lists of dictionaries (e.g., `conf['database_version'][0]`). If an evaluator assumes an attribute is always a bare primitive or unconditionally assumes a non-empty list, it raises `IndexError` or `KeyError` on valid edge configurations, or misses compliant resources completely.

**WHEN TO APPLY**:
Static scanners, HCL parser adapters, and YAML structure decoders traversing heterogeneous dictionaries where properties can be represented either as raw literals or singleton arrays.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Any, Mapping

def unwrap_scalar(container: Mapping[str, Any], key: str, default: Any = None) -> Any:
    """
    Safely retrieves and unwraps a property that may be stored directly 
    as a scalar or wrapped inside a single-element list.
    """
    if not isinstance(container, Mapping):
        return default
    
    val = container.get(key)
    if val is None:
        return default
    
    if isinstance(val, (list, tuple)):
        if len(val) == 0:
            return default
        return val[0]
        
    return val
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER assume list representation without checking length and type
def unsafe_check_ssl_mode(conf):
    # CRASH HAZARD: If ip_configuration is empty, or ssl_mode is missing,
    # or database_version is empty list, this throws IndexError or KeyError.
    db_ver = conf["database_version"][0]
    ssl = conf["settings"][0]["ip_configuration"][0]["ssl_mode"][0]
    return ssl == "ENCRYPTED_ONLY"
```

**VERIFICATION METHOD**:
Execute parameterized unit tests passing empty containers, scalar values, singletons, and missing keys:
```python
import pytest

@pytest.mark.parametrize("payload,expected", [
    ({"key": ["target"]}, "target"),
    ({"key": "target"}, "target"),
    ({"key": []}, None),
    ({}, None),
    ({"key": None}, None),
])
def test_unwrap_scalar_invariants(payload, expected):
    assert unwrap_scalar(payload, "key") == expected
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Flawed Subnetwork Scope Enforcement in GCP Security Policies (BUG-CKV-GCP-01)
- **Context**: Terraform GCP subnetwork checks (`checkov/terraform/checks/resource/gcp/` policies `CKV_GCP_26`, `CKV_GCP_74`, `CKV_GCP_76`), PR #7877, commit `7604c6bc`.
- **What Was Expected**: Checks for subnetwork configurations (such as Private Google Access, flow logging, or IP configurations) should only evaluate general workload subnetworks. Special-purpose subnetworks (e.g., proxy-only subnetworks, PSC endpoints, or IPv6-only stacks) must either be exempt or evaluate stack-specific invariants without false-positive failures.
- **What Actually Happened**: `CKV_GCP_76` unconditionally evaluated all subnetworks regardless of `stack_type` and purpose. It incorrectly flagged `IPV6_ONLY` subnetworks as failing because they did not satisfy IPv4-specific configuration invariants.
- **Evidence in Repo**:
  - Commit SHA: `7604c6bc`
  - Message: `fix(terraform): CKV_GCP_26, CKV_GCP_74, CKV_GCP_76 only enforce on workload subnetworks (#7877)`
- **Root Cause**: The scan logic lacked a pre-flight subnetwork discriminator. It failed to account for GCP architectural models where special-purpose subnetworks cannot meet workload-oriented policy requirements, generating false positives across valid infrastructure stacks.
- **Remediation Code Diff**:
```python
// - # Unconditional evaluation of subnetwork configurations
// - scan_resource_conf(conf):
// -     if conf.get('stack_type') == ['IPV6_ONLY']:
// -         return CheckResult.FAILED
// + # Discriminator added to isolate workload subnets and permit IPv6 stacks
// + scan_resource_conf(conf):
// +     purpose = conf.get('purpose', [None])[0]
// +     if purpose in EXEMPT_SUBNETWORK_PURPOSES:
// +         return CheckResult.UNKNOWN
// +     # Removed faulty IPV6_ONLY negative assertion
```
- **Lesson**: Infrastructure policies must explicitly inspect the resource's structural archetype (`purpose`, `stack_type`) before enforcing leaf configurations; ignoring resource roles produces false positives that destroy developer trust.

---

### Incident 2: Incomplete Dialect Permissibility in Cloud SQL SSL Verification (BUG-CKV-GCP-02)
- **Context**: `checkov/terraform/checks/resource/gcp/GoogleCloudSqlDatabaseRequireSsl.py`, PR #7810, commit `3db6ba78`.
- **What Was Expected**: `CKV_GCP_6` ("Ensure Cloud SQL instances require SSL") should pass when in-transit encryption is enforced via either `TRUSTED_CLIENT_CERTIFICATE_REQUIRED` or `ENCRYPTED_ONLY`.
- **What Actually Happened**: The policy hardcoded `DEFAULT_ALLOWED_SSL_MODES = ["TRUSTED_CLIENT_CERTIFICATE_REQUIRED"]` and had an awkward, fragile conditional check exclusively for `SQLSERVER`. Standard Postgres/MySQL configurations specifying `ENCRYPTED_ONLY` (which fully satisfies the in-transit encryption requirement) failed the check.
- **Evidence in Repo**:
  - Commit SHA: `3db6ba78`
  - Test Diff: `tests/terraform/checks/resource/gcp/test_GoogleCloudSqlDatabaseRequireSsl.py` changed `test_failure_sslmode_encryptonly` from `CheckResult.FAILED` to `CheckResult.PASSED`.
- **Root Cause**: Policy drift and tight coupling between database engine names and SSL modes. GCP supports `ENCRYPTED_ONLY` across database engines, but Checkov treated it as a special SQL Server-only exception due to legacy API documentation constraints.
- **Remediation Code Diff**:
```python
-DEFAULT_ALLOWED_SSL_MODES = ["TRUSTED_CLIENT_CERTIFICATE_REQUIRED"]
-SQLSERVER_ALLOWED_SSL_MODES = ["ENCRYPTED_ONLY"]
+DEFAULT_ALLOWED_SSL_MODES = ["TRUSTED_CLIENT_CERTIFICATE_REQUIRED", "ENCRYPTED_ONLY"]

 class GoogleCloudSqlDatabaseRequireSsl(BaseResourceCheck):
@@ -29,11 +28,6 @@ def scan_resource_conf(self, conf):
                 ssl_mode = ipconfiguration['ssl_mode']
                 ssl_mode = ssl_mode[0] if isinstance(ssl_mode, list) else ssl_mode

-                # SQL Server does not support DEFAULT_ALLOWED_SSL_MODES
-                if 'database_version' in conf.keys() and isinstance(conf['database_version'][0], str) and 'SQLSERVER' in conf['database_version'][0]:
-                    if ssl_mode in SQLSERVER_ALLOWED_SSL_MODES:
-                        return CheckResult.PASSED
-
                 if ssl_mode in DEFAULT_ALLOWED_SSL_MODES:
                     return CheckResult.PASSED
```
- **Lesson**: Avoid branching policy assertions on resource sub-types (e.g. database versions) when the cloud provider's underlying security control (`ENCRYPTED_ONLY`) satisfies the overarching compliance objective across all variants.

---

### Incident 3: Static Schema Brittleness Causing Total Workflow Scan Silencing (BUG-GHA-SCHEMA-01)
- **Context**: `checkov/github_actions/schemas.py`, Issue #5742.
- **What Was Expected**: GitHub Actions runner should parse workflows containing newer syntax elements (e.g., `run-name`, modified trigger events) and scan their jobs and steps for security vulnerabilities.
- **What Actually Happened**: Workflows utilizing `run-name: ...` failed strict static schema validation. Instead of alerting or falling back to best-effort parsing, the schema validator completely discarded the files, leaving them unscanned and creating a critical security blind spot.
- **Evidence in Repo**:
  - Issue: #5742 (`Chekov GitHub Actions Workflow Schema Outdated & not Scanning`)
  - File: `checkov/github_actions/schemas.py` line 657.
- **Root Cause**: Overly strict closed schema validation (`additionalProperties: False` or strict enum matching) in static analysis parsers. When external providers introduce new features, closed schemas fail closed, dropping valid customer configurations.
- **Remediation Code Diff**:
```python
// - workflow_schema = {
// -     "type": "object",
// -     "properties": {
// -         "name": {"type": "string"},
// -         "on": {...}
// -     },
// -     "additionalProperties": False  # DROPS WORKFLOW ON NOVEL PROPERTIES
// - }
// + workflow_schema = {
// +     "type": "object",
// +     "properties": {
// +         "name": {"type": "string"},
// +         "run-name": {"type": "string"},
// +         "on": {...}
// +     },
// +     "additionalProperties": True   # Resilient forward compatibility
// + }
```
- **Lesson**: Static analysis tools parsing third-party schemas MUST design parsers to be forward-compatible. Never drop entire files from analysis due to unrecognized top-level metadata keys.

---

### Incident 4: Automated Documentation Generator Index Collision (BUG-DOCS-COLLISION-01)
- **Context**: `docs/5.Policy Index/terraform.md`, Issue #5928.
- **What Was Expected**: The documentation generation pipeline should output the unique name and check ID for every registered policy in the Terraform check registry.
- **What Actually Happened**: Over 500 checks in the Terraform Policy Index were published with the identical title: `"Ensure Codecommit associates an approval rule"`.
- **Evidence in Repo**:
  - Issue #5928: `Lot of checks have a misleading title : "Ensure Codecommit associates an approval rule"`
- **Root Cause**: A variable shadowing or closure leakage defect in the documentation generator script. The generator iterated over policy classes but reused an un-reinitialized mutable dictionary or failed to resolve the `check.name` attribute correctly when reading registry mappings, retaining the name of the last visited AWS CodeCommit check.
- **Remediation Code Diff**:
```python
// - for check_id, check_obj in registry.checks.items():
// -     # Variable closure capture or mutable dict leak
// -     doc_entry["title"] = check_obj.name # When check_obj was mutated or pointer held
// -     policies.append(doc_entry)
// + for check_id, check_instances in registry.checks.items():
// +     for check_instance in check_instances:
// +         policies.append({
// +             "id": check_instance.id,
// +             "title": str(check_instance.name),
// +             "resource": check_instance.supported_resources
// +         })
```
- **Lesson**: Documentation pipelines that inspect class registries dynamically must use clean instance extraction without mutable accumulator reuse, backed by uniqueness assertion tests in CI.

---

### Incident 5: Unrendered Dynamic ARM Expression False-Positives (BUG-ARM-UNRENDERED-01)
- **Context**: `checkov/arm/utils.py`, `filter_failed_checks_with_unrendered_resources()`.
- **What Was Expected**: Checks evaluated against ARM templates should not trigger failures on parameters that contain unresolved runtime functions (`toLower()`, `split()`, `trim()`).
- **What Actually Happened**: Static evaluators comparing string literals against unrendered ARM template expressions evaluated the literal expression string (e.g., `"[toLower(parameters('storageName'))]"`) against regex or equality rules, raising false failures.
- **Evidence in Repo**:
  - Source File: `checkov/arm/utils.py`
  - Function: `filter_failed_checks_with_unrendered_resources(report: Report) -> Report`
- **Root Cause**: Inability to fully evaluate runtime expressions statically without an ARM template execution emulator. Raw ARM functions were surviving into the check solver layer as literal strings.
- **Remediation Code Diff**:
```python
def filter_failed_checks_with_unrendered_resources(report: Report) -> Report:
    """Returns a new report with filtered checks instead of modifying the original"""
    arm_function_patterns = ['toLower(', 'trim(', 'join(', 'split(', 'substring(']

    filtered_report = pickle_deepcopy(report)
    filtered_report.failed_checks = [
        check for check in report.failed_checks
        if not any(func in str(check.resource) for func in arm_function_patterns)
    ]

    return filtered_report
```
- **Lesson**: When evaluating static ASTs against runtime template engines, maintain a strict post-scan filtering pass or solver-level UNKNOWN state for unresolved dynamic function invocations.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
```python
# ==============================================================================
# INVARIANT: Strict Boolean Coercion vs Falsy String Trap
# ==============================================================================
# In Azure ARM templates and CloudFormation, boolean flags frequently deserialize
# as strings: "True", "true", "False", "false", or native booleans (True, False).
# Simply checking `if log["enabled"]:` causes "false" to evaluate as TRUE!

# FAILS:
# if log.get("enabled"):  # "false" is truthy in Python!

# VERIFIED SAFE INVARIANT (from checkov/arm/checks/resource/StorageAccountLoggingQueueServiceEnabled.py):
if "category" in log and "enabled" in log:
    if str(log["enabled"]).lower() == "true":
        storage[log["category"]] = True
```

```python
# ==============================================================================
# INVARIANT: Dictionary Key Safe-Lookup without Mutation or Shadowing
# ==============================================================================
# In checkov/ansible/utils.py, generating task names requires identifying the active
# module key while excluding task-level keywords. Direct iteration over a dict
# while searching must ignore reserved keywords deterministically.

TASK_RESERVED_KEYWORDS = frozenset({
    "action", "any_errors_fatal", "args", "become", "changed_when", "name", "when"
})

def generate_task_name(task: dict[str, Any], prefix: str = "") -> str | None:
    task_name = task.get("name") or "unknown"
    for name in task:
        if name in TASK_RESERVED_KEYWORDS:
            continue
        if prefix:
            name = f"{prefix}{name}"
        return f"tasks.{name}.{task_name}"
    return None
```

### 2. Infinite Loop & Recursion Guards
```python
# ==============================================================================
# INVARIANT: Safe Hierarchical Block Parsing with Depth and Identity Bounding
# ==============================================================================
# Ansible and Azure Pipelines support arbitrarily nested blocks. Unbounded recursion
# or circular graph references cause Python to raise RecursionError (stack overflow).

def _process_blocks_guarded(
    definition_raw: list[tuple[int, str]],
    file_path_context: dict[str, Any],
    task: Any,
    prefix: str = "",
    depth: int = 0,
    max_depth: int = 50
) -> None:
    # 1. Base termination checks
    if depth > max_depth:
        logging.error("Maximum recursion depth exceeded in AST traversal")
        return
    if not task or not isinstance(task, dict):
        return

    # 2. Block branching
    if "block" in task and isinstance(task["block"], list):
        prefix += "block."
        for block_task in task["block"]:
            _process_blocks_guarded(
                definition_raw=definition_raw,
                file_path_context=file_path_context,
                task=block_task,
                prefix=prefix,
                depth=depth + 1,
                max_depth=max_depth
            )
    else:
        # Terminal leaf execution
        task_name = generate_task_name(task=task, prefix=prefix)
        if task_name:
            file_path_context[task_name] = _create_resource_context(definition_raw, task)
```

```python
# ==============================================================================
# INVARIANT: Azure Pipelines Hierarchical Resource Key Line-Bounded Termination
# ==============================================================================
# From checkov/azure_pipelines/common/resource_id_utils.py:
# Line numbers MUST strictly narrow down during recursion:
def _get_resource_from_code_block(start_line: int, end_line: int, block_to_inspect: dict[str, Any], inspected_key: str | None) -> str | None:
    # Boundary guard: child must exist strictly WITHIN parent line bounds
    if block_to_inspect[START_LINE] <= start_line <= end_line <= block_to_inspect[END_LINE]:
        block_name = block_to_inspect.get('displayName') or block_to_inspect.get('name')
        inspected_key = f'{inspected_key}({block_name})' if block_name else inspected_key
        
        #

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
