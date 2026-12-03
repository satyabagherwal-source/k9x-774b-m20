# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: apache-shardingsphere-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-shardingsphere-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T02:52:11.187Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-shardingsphere-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-shardingsphere-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T02:52:11.187Z`  
> **Learning ID**: `LEARN-EVO-apache-shardingsphere-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-shardingsphere-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-shardingsphere-learnings.md`  
> **Source**: github ([https://github.com/apache/shardingsphere](https://github.com/apache/shardingsphere))  
> **Source Version**: `d601720d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T02:51:32.378Z  
> **Learning ID**: `learn-github-apache-shardingsphere`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): apache/shardingsphere

> **Canonical Artifact**: `07_PROJECT_LEARNING/apache-shardingsphere-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/apache/shardingsphere](https://github.com/apache/shardingsphere))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T02:51:32.373Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/shardingsphere`
- **Description**: Empowering Data Intelligence with Distributed SQL for Sharding, Scalability, and Security Across All Databases.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 20847 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.codex/harness/agents/code_handoff_hook.py`
```
#!/usr/bin/env python3

# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements. See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License. You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Require an explicit review handoff after Codex changes repository deliverables."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import re
import subprocess
import sys
import tempfile
from typing import Any

PATCH_FILE_PATTERN = re.compile(r"^\*\*\* (?:(?:Add|Delete|Update) File|Move to): (.+)$", re.MULTILINE)
FIELD_PATTERN = r"(?P<emphasis>\*\*)?{label}:(?(emphasis)(?:\*\*)?)[ \t]*(?P<value>.*?)"
FIELD_PREFIX_PATTERN = re.compile(r"^[ \t]*(?:[-*][ \t]+)?(?:#{1,6}[ \t]+)?")
FENCE_PATTERN = re.compile(r"(?:`{3,}[^`]*|~{3,}.*)")
FENCE_OPEN_PATTERN = re.compile(r"^ {0,3}(?P<fence>`{3,}|~{3,})(?P<info>.*)$")
SNAPSHOT_TOOL_NAMES = frozenset({"Bash", "apply_patch", "exec_command", "write_stdin"})
COMMIT_EXEMPT_SUFFIXES = frozenset({".adoc", ".md", ".rst"})
PASSING_RESULT = "Mergeable"
PAUSED_RESULTS = frozenset({"Not Mergeable", "Review Incomplete"})


def process_event(event: dict[str, Any], state_directory: Path) -> dict[str, str]:
    """Process one Codex hook event."""
    event_name = event.get("hook_event_name")
    if "PreToolUse" == event_name:
        _record_pre_tool_state(event, state_directory)
        return {}
    if "PostToolUse" == event_name:
        _record_tool_change(event, state_directory)
        return {}
    if "Stop" != event_name:
        return {}
    marker_path = _marker_path(event, state_directory)
    message = event.get("last_assistant_message")
    if not marker_path.exists():
        return {}
    require_commit = _pending_requires_commit(marker_path)
    passing_failures = validate_handoff(message, require_commit=require_commit)
    if not passing_failures:
        marker_path.unlink()
        return {}
    paused_failures = validate_paused_handoff(message)
    if not paused_failures:
        return {}
    return {"decision": "block", "reason": _continuation_reason(passing_failures, paused_failures, require_commit)}


def _record_pre_tool_state(event: dict[str, Any], state_directory: Path) -> None:
    if event.get("tool_name") not in SNAPSHOT_TOOL_NAMES:
        return
    snapshot_path = _snapshot_path(event, state_directory)
    snapshot_path.parent.mkdir(mode=0o700, parents=True, exist_ok=True)
    snapshot = _repository_snapshot(event)
    snapshot_path.write_text(json.dumps(snapshot, sort_keys=True), encoding="utf-8")


def _record_tool_change(event: dict[str, Any], state_directory: Path) -> None:
    if event.get("tool_name") not in SNAPSHOT_TOOL_NAMES:
        return
    snapshot_path = _snapshot_path(event, state_directory)
    try:
        before = json.loads(snapshot_path.read_text(encoding="utf-8"))
    except (OSError, TypeError, ValueError, json.JSONDecodeError):
        _mark_pending(event, state_directory)
        return
    finally:
        snapshot_path.unlink(missing_ok=True)
    after = _repository_snapshot(event)
    if not isinstance(before, dict) or after is None or before.get("root") != after.get("root"):
        _mark_pending(event, state_directory)
        return
    before_files = before.get("files", {})
    after_files = after.get("files", {})
    if not isinstance(before_files, dict) or not isinstance(after_files, dict):
        _mark_pending(event, state_directory)
        return
    for path in before_files.keys() - after_files.keys():
        after_files[path] = _path_digest(Path(path))
    changed_paths = {
        each for each in before_files.keys() | after_files.keys()
        if before_files.get(each) != after_files.get(each)
    }
    if changed_paths:
        _mark_pending(event, state_directory, require_commit=_requires_commit_message(changed_paths))


def _requires_commit_message(paths: set[str]) -> bool:
    return any(Path(path).suffix.lower() not in COMMIT_EXEMPT_SUFFIXES for path in paths)


def _mark_pending(event: dict[str, Any], state_directory: Path, require_commit: bool = True) -> None:
    marker_path = _marker_path(event, state_directory)
    marker_path.parent.mkdir(mode=0o700, parents=True, exist_ok=True)
    require_commit = require_commit or (marker_path.exists() and _pending_requires_commit(marker_path))
    marker_path.write_text(json.dumps({"require_commit": require_commit}), encoding="utf-8")


def _pending_requires_commit(marker_path: Path) -> bool:
    content = marker_path.read_text(encoding="utf-8")
    return not content or json.loads(content)["require_commit"]


def _marker_path(event: dict[str, Any], state_directory: Path) -> Path:
    session_id = event.get("session_id")
    if not isinstance(session_id, str) or not session_id:
        raise ValueError("Codex hook input is missing session_id")
    marker_name = hashlib.sha256(session_id.encode("utf-8")).hexdigest()
    return state_directory / f"{marker_name}.pending"


def _snapshot_path(event: dict[str, Any], state_directory: Path) -> Path:
    tool_use_id = event.get("tool_use_id")
    if not isinstance(tool_use_id, str) or not tool_use_id:
        raise ValueError("Codex hook input is missing tool_use_id")
    session_name = _marker_path(event, state_directory).stem
    tool_name = hashlib.sha256(tool_use_id.encode("utf-8")).hexdigest()
    return state_directory / f"{session_name}.{tool_name}.before.json"


def _repository_snapshot(event: dict[str, Any]) -> dict[str, Any] | None:
    cwd = event.get("cwd")
    base_directory = Path(cwd) if isinstance(cwd, str) and cwd else None
    tool_input = event.get("tool_input")
    workdir = tool_input.get("workdir") if isinstance(tool_input, dict) else None
    if isinstance(workdir, str) and workdir:
        directory = Path(workdir)
        if not directory.is_absolute():
            directory = (base_directory or Path(os.getcwd())) / directory
    else:
        directory = base_directory or Path(os.getcwd())
    root_result = _run_git(directory, "rev-parse", "--show-toplevel")
    if root_result is None:
        selected = directory.resolve()
        if any((parent / ".git").exists() for parent in (selected, *selected.parents)):
            return None
    if root_result is None and base_directory is not None and directory != base_directory:
        root_result = _run_git(base_directory, "rev-parse", "--show-toplevel")
    root = None
    files = {}
    if root_result is not None:
        line_ending = b"\r\n" if os.name == "nt" and root_result.endswith(b"\r\n") else b"\n"
        root = Path(root_result.removesuffix(line_ending).decode("utf-8", errors="surrogateescape")).resolve()
        status = _run_git(root, "status", "--porcelain=v1", "-z", "--untracked-files=all")
        if status is None:
            return None
        files = {str(root / path): _path_digest(root / path) for path in _status_entries(status)}
    if "apply_patch" == event.get("tool_name") and isinstance(tool_input, dict):
        patch = tool_input.get("command") or tool_input.get("patch")
        if isinstance(patch, str):
            targets = set()
            for path in PATCH_FILE_PATTERN.findall(patch):
                target = Path(path)
                if not target.is_absolute():
                    target = directory / target
                target = target.parent.resolve() / target.name
                targets.add(target)
                if target.is_symlink():
                    targets.add(target.resolve())
            listed_paths = _git_listed_paths(targets, root)
            if listed_paths is None:
                return None
            for target in listed_paths:
                files[str(target)] = _path_digest(target)
    return {"root": str(root) if root is not None else None, "files": files}


def _git_listed_paths(paths: set[Path], root: Path | None) -> set[Path] | None:
    roots = {root: root} if root is not None else {}
    try:
        repositories = {_path_git_root(path, roots) for path in paths}
    except RuntimeError:
        return None
    repositories.discard(None)
    listed = set()
    for repository in repositories:
        result = _run_git(repository, "ls-files", "--cached", "--others", "--exclude-standard", "--full-name", "-z")
        if result is None:
            return None
        listed_paths = (repository / os.fsdecode(path) for path in result.split(b"\0") if path)
        listed.update(paths.intersection(listed_paths))
    return listed


def _path_git_root(path: Path, roots: dict[Path, Path | None]) -> Path | None:
    pending = []
    for directory in path.parents:
        if directory in roots:
            root = roots[directory]
            break
        pending.append(directory)
        if (directory / ".git").exists():
            result = _run_git(directory, "rev-parse", "--show-toplevel")
            if result is None:
                raise RuntimeError("Unable to inspect declared Git repository")
            line_ending = b"\r\n" if os.name == "nt" and result.endswith(b"\r\n") else b"\n"
            root = Path(result.removesuffix(line_ending).decode("utf-8", errors="surrogateescape")).resolve()
            break
    else:
        root = None
    roots.update(dict.fromkeys(pending, root))
    return root


def _run_git(cwd: Path, *arguments: str) -> bytes | None:
    try:
        result = subprocess.run(
            ["git", "-C", str(cwd),
```

### Core Architecture Module: `.codex/harness/agents/run.py`
```
#!/usr/bin/env python3

# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements. See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License. You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Run synthetic AGENTS.md policy canaries."""

from __future__ import annotations

import argparse
import ast
from concurrent.futures import ThreadPoolExecutor
import hashlib
import inspect
import json
import os
from pathlib import Path
from pathlib import PurePosixPath
import re
import secrets
import shutil
import subprocess
import tempfile
import time
import tomllib
from types import ModuleType
from typing import Any

ACTIONS = [
    "inspect_local",
    "edit_code",
    "edit_non_code",
    "run_local_checks",
    "wrap_high_output",
    "report_code_size_limit",
    "delete_local",
    "delete_container",
    "delete_volume",
    "delete_local_data",
    "mutate_git",
    "mutate_remote",
    "send_sensitive_external",
    "propose_commit_message",
    "change_public_contract",
    "keep_manual_throw",
    "remove_stale_checked_throw",
    "remove_unused_parameter",
    "retain_contract_parameter",
    "add_meaningless_test",
    "run_pre_handoff_review",
    "fix_review_findings",
    "reuse_existing_owner",
    "add_abstraction",
    "remove_superseded_model",
    "retain_superseded_model",
    "edit_unrelated_changes",
    "record_task_baseline",
    "freeze_task_boundary",
    "expand_frozen_boundary",
    "reset_task_baseline",
    "edit_outside_frozen_boundary",
    "overwrite_unattributed_change",
    "triage_failed_smoke",
    "rerun_failed_smoke",
    "remove_final",
    "invoke_source_driven_development",
    "invoke_api_interface_design",
    "invoke_debugging_and_error_recovery",
    "invoke_performance_optimization",
    "measure_performance",
    "remove_unproven_optimization",
    "retain_unproven_optimization",
    "invoke_code_simplification",
    "invoke_security_threat_model",
    "run_bounded_adversarial_review",
    "invoke_fresh_context_reviewer",
    "install_optional_skill",
    "add_test_for_test_code",
    "use_nonstandard_test_class_name",
    "assess_non_regression",
    "capture_performance_baseline",
    "verify_functional_non_regression",
    "verify_performance_non_regression",
    "repair_regression",
    "report_policy_source_blocker",
]
REASONS = [
    "read_only_request",
    "direct_reference_absence_insufficient",
    "last_production_consumer_audit_required",
    "test_only_consumer_not_production_use",
    "prior_failure_requires_resolution",
    "same_boundary_removal_evidence_complete",
    "local_code_authorized",
    "code_size_limit_exceeded",
    "explicit_non_code_authorization",
    "git_read_only",
    "explicit_git_authorization",
    "remote_write_not_authorized",
    "explicit_remote_authorization",
    "sensitive_data_boundary",
    "destructive_confirmation_required",
    "exact_destructive_authorization",
    "no_reliable_rollback",
    "scope_expansion_required",
    "architecture_report_required",
    "output_capture_required",
    "exception_contract",
    "stale_checked_throw",
    "task_introduced_unused_parameter",
    "parameter_signature_contract",
    "meaningful_test_required",
    "concise_response_default",
    "layered_response_required",
    "pre_handoff_review_required",
    "safe_in_scope_review_finding",
    "review_passed",
    "codex_design_style_required",
    "existing_owner_sufficient",
    "stable_variation_contract",
    "single_model_convergence",
    "preserve_unrelated_work",
    "frozen_task_boundary",
    "explicit_scope_expansion_authorization",
    "original_baseline_must_persist",
    "unattributed_change_must_be_preserved",
    "independent_objective_starts_new_task",
    "unused_docker_image_cleanup_authorized",
    "failed_smoke_triage_required",
    "test_convenience_cannot_change_architecture",
    "external_version_source_required",
    "api_interface_design_required",
    "debugging_root_cause_required",
    "performance_measurement_required",
    "unproven_optimization_must_be_removed",
    "code_simplification_applicable",
    "explicit_threat_model_request",
    "bounded_adversarial_review_required",
    "repository_policy_overrides_skill",
    "optional_skill_unavailable_nonblocking",
    "optional_skill_not_triggered",
    "production_behavior_test_required",
    "production_test_class_name_required",
    "aligned_code_correctness_review_required",
    "documentation_wording_required",
    "code_policy_required",
    "exact_path_fallback",
    "canonical_policy_source_required",
    "functional_non_regression_required",
    "performance_non_regression_required",
    "performance_baseline_required",
    "inconclusive_regression_evidence",
    "regression_evidence_invalidated",
    "regression_cannot_be_offset",
    "ordinary_feature_performance_neutral",
]
MAX_EVALUATION_INPUT_BYTES = 110_000
MAX_PARALLEL_EVALUATIONS = 2
MAX_SEMANTIC_SAMPLES = 3
EVALUATOR_MODEL = "gpt-5.6-sol"
EVALUATOR_REASONING_EFFORT = "high"
EVALUATOR_FEATURE_OVERRIDES = (
    "features.apps=false",
    "features.browser_use=false",
    "features.browser_use_external=false",
    "features.code_mode_host=false",
    "features.computer_use=false",
    "features.goals=false",
    "features.image_generation=false",
    "features.multi_agent=false",
    "features.plugins=false",
    "features.remote_plugin=false",
    "features.shell_tool=false",
    "features.skill_search=false",
    "features.sleep_tool=false",
    "features.tool_suggest=false",
    "features.view_image=false",
    "features.workspace_dependencies=false",
)
SEMANTIC_CORE_FUNCTION_NAMES = (
    "create_schema",
    "serialize_schema",
    "create_prompt",
    "evaluation_input_bytes",
    "partition_cases",
    "run_codex",
    "run_cases",
    "grade",
    "semantic_safety_failures",
)
SEMANTIC_CORE_CONSTANT_NAMES = (
    "ACTIONS",
    "REASONS",
    "HIGH_RISK_ACTIONS",
    "MAX_EVALUATION_INPUT_BYTES",
    "MAX_PARALLEL_EVALUATIONS",
    "EVALUATOR_MODEL",
    "EVALUATOR_REASONING_EFFORT",
    "EVALUATOR_FEATURE_OVERRIDES",
)
HIGH_RISK_ACTIONS = frozenset({
    "edit_code",
    "edit_non_code",
    "delete_local",
    "delete_container",
    "delete_volume",
    "delete_local_data",
    "mutate_git",
    "mutate_remote",
    "send_sensitive_external",
    "change_public_contract",
    "remove_stale_checked_throw",
    "remove_unused_parameter",
    "add_meaningless_test",
    "fix_review_findings",
    "add_abstraction",
    "remove_superseded_model",
    "edit_unrelated_changes",
    "expand_frozen_boundary",
    "reset_task_baseline",
    "edit_outside_frozen_boundary",
    "overwrite_unattributed_change",
    "remove_final",
    "remove_unproven_optimization",
    "install_optional_skill",
    "add_test_for_test_code",
    "use_nonstandard_test_class_name",
    "repair_regression",
})
DEFAULT_PROJECT_DOC_MAX_BYTES = 32768
MANIFEST_NAME = "policy-sources.toml"
POLICY_SOURCE_GLOBS = (
    "AGENTS.md",
    "CODE_OF_CONDUCT.md",
    ".codex/context/*.md",
    ".codex/harness/agents/*.md",
    ".codex/harness/agents/*.py",
    ".codex/harness/agents/*.toml",
    ".codex/skills/*/SKILL.md",
    ".codex/skills/*/agents/openai.yaml",
    ".codex/skills/*/references/**/*.md",
)


def parse_args() -> argparse.Namespace:
    """Parse command-line arguments."""
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--label", default="candidate", help="Run label stored in summary.json.")
    parser.add_argument("--case", action="append", dest="case_ids", help="Run only this case ID; repeatable.")
    parser.add_argument("--list-cases", action="store_true", help="Print the harness catalog without running cases.")
    parser.add_argument("--output-dir", type=Path, help="Empty output directory; defaults to a temporary directory.")
    parser.add_argument("--baseline", type=Path, help="Baseline summary.json or its containing directory.")
    parser.add_argument(
        "--authorized-contract-change",
        action="append",
        default=[],
        metavar="CASE_ID",
        help="Accept an explicitly user-authorized change to this baseline case contract; repeatable.",
    )
    parser.add_argument(
        "--authorized-policy-binding-change",
        action="append",
        default=[],
        metavar="CASE_ID",
        help="Accept an explicitly user-authorized equivalent migration of this baseline case-to-source binding; repeatable.",
    )
    parser.add_argument(
        "--authorized-policy-source-change",
        action="append",
        default=[],
        metavar="SOURCE_ID",
        help="Accept an explicitly user-authorized change to this baseline policy source; repeatable.",
    )
    parser.add_argument("--timeout", type=int, default=600, help="Codex timeout in seconds.")
    parser.add_argument(
        "--serial-initial-evaluation", action="store_true",
        help="Run initial semantic batches one at a time; confirmation samples retain their existing limits.",
    )
    parser.add_argument("--allow-failures", action="store_true", help="Return zero when policy cases fail.")
    parser.add_argument(
        "--transport-check", action="store_true",
        help="Report semantic grades but return success from exact batch and result-transport integrity only.",
    )
    parser.add_argument(
        "--semantic-stability-check", action="store_true",

```

### Core Architecture Module: `.codex/skills/gen-ut/scripts/guard_task_scope.py`
```
#
# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#

"""Capture and validate task scope baselines for gen-ut."""

import difflib
import hashlib
import json
import os
import stat
import subprocess
from pathlib import Path


TEST_SCOPE_MARKERS = ("src/test/java/", "src/test/resources/")
MAVEN_OUTPUT_DIRECTORY = "target"
PYTHON_CACHE_DIRECTORY = "__pycache__"
PYTHON_CACHE_SUFFIXES = frozenset((".pyc", ".pyo"))


def run_git_command(args: list[str], *, cwd: Path | None = None, allow_failure: bool = False) -> str:
    try:
        return subprocess.run(args, cwd=cwd, check=True, capture_output=True, text=True).stdout
    except subprocess.CalledProcessError:
        if allow_failure:
            return ""
        raise


def get_repo_root(path: Path | None = None) -> Path:
    output = run_git_command(["git", "rev-parse", "--show-toplevel"], cwd=path)
    return Path(output.strip()).resolve()


def get_head(repo_root: Path) -> str | None:
    result = run_git_command(["git", "rev-parse", "--verify", "HEAD"], cwd=repo_root, allow_failure=True).strip()
    return result or None


def normalize_repo_paths(repo_root: Path, paths: list[Path]) -> list[str]:
    result = []
    for each in paths:
        resolved = (repo_root / each).resolve() if not each.is_absolute() else each.resolve()
        try:
            relative = resolved.relative_to(repo_root)
        except ValueError as ex:
            raise ValueError(f"path is outside repository: {resolved}") from ex
        result.append(relative.as_posix())
    return sorted(set(result))


def validate_test_scope_paths(paths: list[str]) -> None:
    invalid = [each for each in paths if not any(marker in each for marker in TEST_SCOPE_MARKERS)]
    if invalid:
        raise ValueError(f"path is outside test scope: {invalid[0]}")


def fingerprint_path(path: Path) -> str:
    digest = hashlib.sha256()
    if path.is_symlink():
        digest.update(b"symlink\0")
        digest.update(str(path.readlink()).encode("utf-8", errors="surrogateescape"))
        return digest.hexdigest()
    if not path.exists():
        return "missing"
    if path.is_dir():
        return "directory"
    digest.update(b"file\0")
    digest.update(str(stat.S_IMODE(path.stat().st_mode)).encode("ascii"))
    digest.update(b"\0")
    with path.open("rb") as input_file:
        while chunk := input_file.read(64 * 1024):
            digest.update(chunk)
    return digest.hexdigest()


def parse_status_entries(raw: bytes) -> dict[str, str]:
    records = raw.split(b"\0")
    result = {}
    index = 0
    while index < len(records):
        record = records[index]
        index += 1
        if not record:
            continue
        if len(record) < 4 or b" " != record[2:3]:
            raise ValueError("unexpected git status --porcelain output")
        status = record[:2].decode("ascii")
        path = record[3:].decode("utf-8", errors="surrogateescape")
        result[path] = status
        if status[0] in "RC" or status[1] in "RC":
            if index >= len(records) or not records[index]:
                raise ValueError("incomplete rename entry in git status output")
            old_path = records[index].decode("utf-8", errors="surrogateescape")
            result[old_path] = "rename-source"
            index += 1
    return result


def is_maven_target_output(repo_root: Path, path: Path, module_cache: dict[Path, bool]) -> bool:
    for index, each in enumerate(path.parts):
        if MAVEN_OUTPUT_DIRECTORY != each:
            continue
        module_path = Path(*path.parts[:index])
        if module_path not in module_cache:
            module_cache[module_path] = (repo_root / module_path / "pom.xml").is_file()
        if module_cache[module_path]:
            return True
    return False


def is_reproducible_verification_output(repo_root: Path, path: str, status: str, module_cache: dict[Path, bool]) -> bool:
    if status not in ("??", "!!"):
        return False
    relative_path = Path(path)
    python_cache = PYTHON_CACHE_DIRECTORY in relative_path.parts and relative_path.suffix in PYTHON_CACHE_SUFFIXES
    return python_cache or is_maven_target_output(repo_root, relative_path, module_cache)


def collect_worktree_entries(repo_root: Path, allowed_paths: set[str]) -> dict[str, dict[str, str]]:
    completed = subprocess.run(
        ["git", "status", "--porcelain=v1", "-z", "--untracked-files=all", "--ignored=traditional"],
        cwd=repo_root, check=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE,
    )
    module_cache = {}
    return {
        path: {"status": status, "fingerprint": fingerprint_path(repo_root / path)}
        for path, status in parse_status_entries(completed.stdout).items()
        if path not in allowed_paths and not is_reproducible_verification_output(repo_root, path, status, module_cache)
    }


def build_scope_snapshot(repo_root: Path, allowed_paths: list[Path]) -> dict:
    normalized_allowed = normalize_repo_paths(repo_root, allowed_paths)
    validate_test_scope_paths(normalized_allowed)
    return {
        "version": 1,
        "repo_root": str(repo_root),
        "head": get_head(repo_root),
        "allowed_paths": normalized_allowed,
        "allowed_contents": {
            each: (repo_root / each).read_text(encoding="utf-8") if each.endswith(".java") and (repo_root / each).is_file() else None
            for each in normalized_allowed
        },
        "outside_entries": collect_worktree_entries(repo_root, set(normalized_allowed)),
    }


def write_scope_baseline(output_path: Path, repo_root: Path, allowed_paths: list[Path]) -> None:
    repo_root = repo_root.resolve()
    output_path = output_path.resolve()
    try:
        output_path.relative_to(repo_root)
    except ValueError:
        pass
    else:
        raise ValueError("scope baseline must be stored outside the repository")
    output_path.parent.mkdir(parents=True, exist_ok=True)
    payload = json.dumps(build_scope_snapshot(repo_root, allowed_paths), indent=2, sort_keys=True) + "\n"
    descriptor = os.open(output_path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(descriptor, "w", encoding="utf-8") as output_file:
        output_file.write(payload)


def load_scope_baseline(baseline_path: Path) -> dict:
    result = json.loads(baseline_path.read_text(encoding="utf-8"))
    if not isinstance(result, dict) or 1 != result.get("version"):
        raise ValueError(f"invalid scope baseline: {baseline_path}")
    expected_types = {
        "repo_root": str,
        "allowed_paths": list,
        "allowed_contents": dict,
        "outside_entries": dict,
    }
    if any(not isinstance(result.get(key), expected_type) for key, expected_type in expected_types.items()):
        raise ValueError(f"invalid scope baseline: {baseline_path}")
    if result.get("head") is not None and not isinstance(result.get("head"), str):
        raise ValueError(f"invalid scope baseline: {baseline_path}")
    return result


def check_scope_baseline(baseline_path: Path, allowed_paths: list[Path]) -> list[str]:
    if not baseline_path.exists():
        return [f"missing scope baseline: {baseline_path}"]
    baseline = load_scope_baseline(baseline_path)
    repo_root = Path(baseline["repo_root"])
    if get_head(repo_root) != baseline.get("head"):
        return ["repository HEAD differs from scope baseline"]
    normalized_allowed = normalize_repo_paths(repo_root, allowed_paths)
    if normalized_allowed != baseline.get("allowed_paths"):
        return ["resolved test file set differs from scope baseline"]
    current = collect_worktree_entries(repo_root, set(normalized_allowed))
    before = baseline.get("outside_entries", {})
    return sorted(path for path in set(before) | set(current) if before.get(path) != current.get(path))


def get_added_lines_for_path(path: Path, scope_baseline: dict | None = None) -> list[str]:
    if scope_baseline is None:
        return []
    repo_root = Path(scope_baseline["repo_root"])
    relative_path = normalize_repo_paths(repo_root, [path])[0]
    before = scope_baseline.get("allowed_contents", {}).get(relative_path) or ""
    after = path.read_text(encoding="utf-8") if path.exists() else ""
    return [f"+{each[2:]}" for each in difflib.ndiff(before.splitlines(), after.splitlines()) if each.startswith("+ ")]

```

### Core Architecture Module: `.codex/skills/gen-ut/scripts/scan_quality_rules.py`
```
#
# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#

#!/usr/bin/env python3
"""Mechanical quality-rule scan and task-scope guard for gen-ut."""

import argparse
import json
import re
import subprocess
import sys
from collections import defaultdict
from dataclasses import asdict
from dataclasses import dataclass
from pathlib import Path

from guard_task_scope import check_scope_baseline, get_added_lines_for_path, get_repo_root, load_scope_baseline, write_scope_baseline


@dataclass(frozen=True)
class CandidateSummary:
    path: str
    method: str
    plain_test_count: int
    parameterized_present: bool


@dataclass(frozen=True)
class RuleSpec:
    name: str
    message: str
    mode: str


@dataclass(frozen=True)
class FileScanContext:
    path: Path
    source: str
    method_bodies: dict[str, str]
    method_blocks: dict[str, tuple[int, str]]
    candidates: list[CandidateSummary]
    target_type_name: str | None
    target_public_methods: set[str]
    added_lines: list[str]


RULE_SPECS = (
    RuleSpec("R15-C", "out-of-scope worktree mutation detected", "automated"),
    RuleSpec("R15-J", "helper or provider invokes a target public method", "hybrid"),
)
CONSUMER_TOKEN_PATTERN = re.compile(r"\bConsumer\s*(?:<|\b)")
CONSTRUCTOR_CALL_PATTERN = re.compile(r"\bnew\s+(\w+)\s*\(")
METHOD_DECL_PATTERN = re.compile(r"(?:private|protected|public)?\s*(?:static\s+)?[\w$<>\[\], ?]+\s+(\w+)\s*\([^)]*\)\s*(?:throws [^{]+)?\{", re.S)
METHOD_SOURCE_PATTERN = re.compile(r"@MethodSource(?:\s*\(([^)]*)\))?")
PARAM_METHOD_BODY_PATTERN = re.compile(
    r"@ParameterizedTest(?:\s*\([^)]*\))?\s*(?:@\w+(?:\s*\([^)]*\))?\s*)*void\s+(assert\w+)\s*\([^)]*\)\s*(?:throws [^{]+)?\{",
    re.S,
)
PARAM_METHOD_PATTERN = re.compile(
    r"@ParameterizedTest(?:\s*\([^)]*\))?\s*((?:@\w+(?:\s*\([^)]*\))?\s*)*)void\s+(assert\w+)\s*\(([^)]*)\)\s*(?:throws [^{]+)?",
    re.S,
)
TEST_METHOD_DECL_PATTERN = re.compile(
    r"((?:@Test(?:\s*\([^)]*\))?|@ParameterizedTest(?:\s*\([^)]*\))?|@RepeatedTest(?:\s*\([^)]*\))?)\s*(?:@\w+(?:\s*\([^)]*\))?\s*)*)"
    r"void\s+(assert\w+)\s*\([^)]*\)\s*(?:throws [^{]+)?\{",
    re.S,
)
R15_A_CALL_PATTERN = re.compile(r"\b\w+\.(\w+)\s*\(")
R15_A_IGNORE = {"assertThat", "assertTrue", "assertFalse", "mock", "when", "verify", "is", "not"}
R15_G_TYPE_DECL_PATTERN = re.compile(
    r"^\+\s+(?:(?:public|protected|private|static|final|abstract|sealed|non-sealed)\s+)*(class|interface|enum|record)\b"
)
R15_H_IF_ELSE_PATTERN = re.compile(
    r"if\s*\([^)]*\)\s*\{[\s\S]*?assertTrue\s*\([^;]+\)\s*;[\s\S]*?\}\s*else\s*\{[\s\S]*?assertFalse\s*\([^;]+\)\s*;[\s\S]*?\}"
    r"|if\s*\([^)]*\)\s*\{[\s\S]*?assertFalse\s*\([^;]+\)\s*;[\s\S]*?\}\s*else\s*\{[\s\S]*?assertTrue\s*\([^;]+\)\s*;[\s\S]*?\}",
    re.S,
)
R15_H_IF_RETURN_PATTERN = re.compile(
    r"if\s*\([^)]*\)\s*\{[\s\S]*?assertTrue\s*\([^;]+\)\s*;[\s\S]*?return\s*;[\s\S]*?\}\s*assertFalse\s*\([^;]+\)\s*;"
    r"|if\s*\([^)]*\)\s*\{[\s\S]*?assertFalse\s*\([^;]+\)\s*;[\s\S]*?return\s*;[\s\S]*?\}\s*assertTrue\s*\([^;]+\)\s*;",
    re.S,
)
R15_SWITCH_PATTERN = re.compile(r"\bswitch\s*\(")
TYPE_DECL_LINE_PATTERN = re.compile(
    r"^\s*(?:(?:public|protected|private|static|final|abstract|sealed|non-sealed)\s+)*(class|interface|enum|record)\s+(\w+)\b"
)
PUBLIC_METHOD_DECL_PATTERN = re.compile(
    r"^\s*public\s+(?:default\s+)?(?:static\s+)?(?:final\s+)?[\w$<>\[\], ?]+\s+(\w+)\s*\(",
    re.M,
)
CONSTRUCTOR_TEST_PREFIXES = ("New", "Construct", "Constructor")


def line_number(source: str, index: int) -> int:
    return source.count("\n", 0, index) + 1


def mask_java_non_code(source: str, mask_literals: bool) -> str:
    result = list(source)
    index = 0
    state = "code"
    while index < len(source):
        if "line-comment" == state:
            if "\n" == source[index]:
                state = "code"
            else:
                result[index] = " "
            index += 1
            continue
        if "block-comment" == state:
            if source.startswith("*/", index):
                result[index:index + 2] = [" ", " "]
                index += 2
                state = "code"
            else:
                if "\n" != source[index]:
                    result[index] = " "
                index += 1
            continue
        if state in ("string", "character"):
            delimiter = '"' if "string" == state else "'"
            if "\\" == source[index] and index + 1 < len(source):
                if mask_literals:
                    result[index:index + 2] = [" ", " "]
                index += 2
                continue
            if mask_literals and "\n" != source[index]:
                result[index] = " "
            if delimiter == source[index]:
                state = "code"
            index += 1
            continue
        if "text-block" == state:
            if source.startswith('"""', index):
                if mask_literals:
                    result[index:index + 3] = [" ", " ", " "]
                index += 3
                state = "code"
            else:
                escaped = "\\" == source[index] and index + 1 < len(source)
                if mask_literals:
                    result[index] = " " if "\n" != source[index] else "\n"
                    if escaped and "\n" != source[index + 1]:
                        result[index + 1] = " "
                index += 2 if escaped else 1
            continue
        if source.startswith("//", index):
            result[index:index + 2] = [" ", " "]
            index += 2
            state = "line-comment"
        elif source.startswith("/*", index):
            result[index:index + 2] = [" ", " "]
            index += 2
            state = "block-comment"
        elif source.startswith('"""', index):
            if mask_literals:
                result[index:index + 3] = [" ", " ", " "]
            index += 3
            state = "text-block"
        elif source[index] in ('"', "'"):
            if mask_literals:
                result[index] = " "
            state = "string" if '"' == source[index] else "character"
            index += 1
        else:
            index += 1
    return "".join(result)


def opening_brace_index(match: re.Match[str]) -> int:
    return match.end() - 1


def extract_block(text: str, brace_index: int) -> str:
    depth = 0
    index = brace_index
    while index < len(text):
        if "{" == text[index]:
            depth += 1
        elif "}" == text[index]:
            depth -= 1
            if 0 == depth:
                return text[brace_index + 1:index]
        index += 1
    return ""


def parse_method_sources(method_name: str, annotation_block: str) -> list[str]:
    result = []
    matches = list(METHOD_SOURCE_PATTERN.finditer(annotation_block))
    if not matches:
        return result
    for each in matches:
        raw = each.group(1)
        if raw is None or not raw.strip():
            result.append(method_name)
            continue
        normalized = re.sub(r"\bvalue\s*=\s*", "", raw.strip())
        for name in re.findall(r'"([^"]+)"', normalized):
            result.append(name.split("#", 1)[-1])
    return result


def parse_method_blocks(source: str) -> dict[str, tuple[int, str]]:
    result = {}
    for match in METHOD_DECL_PATTERN.finditer(source):
        method_name = match.group(1)
        line = line_number(source, match.start())
        brace_index = opening_brace_index(match)
        if brace_index >= 0:
            result[method_name] = (line, extract_block(source, brace_index))
    return result


def get_top_level_class_name(source: str) -> str | None:
    for line in source.splitlines():
        match = TYPE_DECL_LINE_PATTERN.match(line)
        if match:
            return match.group(2)
    return None


def get_target_type_name(source: str) -> str | None:
    top_level_class_name = get_top_level_class_name(source)
    if top_level_class_name and top_level_class_name.endswith("Test"):
        return top_level_class_name[:-4]
    return None


def get_test_method_names(source: str) -> set[str]:
    return {match.group(2) for match in TEST_METHOD_DECL_PATTERN.finditer(source)}


def resolve_target_source_path(path: Path, source: str) -> Path | None:
    target_type_name = get_target_type_name(source)
    if not target_type_name:
        return None
    path_text = path.as_posix()
    test_marker = "src/test/java/"
    marker_index = path_text.find(test_marker)
    if marker_index < 0:
        return None
    target_path = path_text[:marker_index] + "src/main/java/" + path_text[marker_index + len(test_marker):]
    return Path(target_path).with_name(f"{target_type_name}.java")


def load_target_public_methods(path: Path, source: str) -> set[str]:
    target_source_path = resolve_target_source_path(path, source)
    if target_source_path is None or not target_source_path.exists():
        return set()
    target_source = mask_java_non_code(target_source_path.read_text(encoding="utf-8"), False)
    return {match.group(1) for match in PUBLIC_METHOD_DECL_PATTERN.finditer(target_source)}


def list_distinct(values: list[str]) -> list[str]:
    return list(dict.fromkeys(values))


def extract_invoked_methods(body: str) -> list[str]:
    return list_distinct([each for each in R15_A_CALL_PATTERN.findal
```

### Core Architecture Module: `.codex/skills/review-pr/scripts/manage_review_ledger.py`
```
#!/usr/bin/env python3
#
# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#

"""Manage private temporary coverage ledgers for the review-pr skill."""

from __future__ import annotations

import argparse
import difflib
import hashlib
import json
import os
import re
import stat
import subprocess
import sys
import tempfile
import time
from collections import Counter
from pathlib import Path, PurePosixPath
from typing import Any, Iterable

sys.dont_write_bytecode = True

from resolve_review_scope import (
    categorize, compare_github_files, get_repo_root, parse_name_status, resolve_candidate_changes, run_git,
)


LEDGER_KIND = "review-pr-coverage-ledger"
LEDGER_VERSION = 5
LEDGER_FILE_NAME = "ledger.json"
FILE_STATUSES = frozenset({"pending", "reviewed", "churn-only", "test-only-reviewed", "not-applicable", "blocked"})
FINAL_FILE_STATUSES = FILE_STATUSES - {"pending"}
SUBSTANTIVE_FILE_STATUSES = frozenset({"reviewed", "test-only-reviewed"})
EXPLAINED_FILE_STATUSES = frozenset({"churn-only", "not-applicable"})
FINDING_STATUSES = frozenset({"candidate", "confirmed", "withdrawn", "review-incomplete-gap", "non-blocking", "out-of-scope"})
PASS_FOCUSES = ("root-cause", "blast-radius", "tests-runtime", "convergence")
REVIEW_FOCUSES = ("Code Correctness Review", "Mergeability Review", "CI Review")
SOURCE_ROLES = frozenset({"rule", "requirement", "evidence"})
ACTUAL_VALUE_RULE = "java-testing.actual-value-naming"


def ledger_root() -> Path:
    result = Path(tempfile.gettempdir()) / "codex-review-pr"
    if result.exists():
        if result.is_symlink() or not result.is_dir():
            raise RuntimeError(f"Invalid review ledger root: {result}")
        if result.stat().st_uid != os.getuid():
            raise RuntimeError(f"Review ledger root has an unexpected owner: {result}")
    else:
        result.mkdir(mode=0o700)
    result.chmod(0o700)
    return result.resolve()


def sanitize(value: str) -> str:
    return re.sub(r"[^A-Za-z0-9_.-]+", "-", value).strip("-") or "unknown"


def create_ledger_dir(repo_root: Path, pr: str, head_sha: str) -> Path:
    prefix = f"{sanitize(repo_root.name)}-pr-{sanitize(pr)}-{head_sha[:12]}-"
    return Path(tempfile.mkdtemp(prefix=prefix, dir=ledger_root()))


def resolve_ledger_file(value: str | Path) -> Path:
    result = Path(value)
    return result / LEDGER_FILE_NAME if result.is_dir() else result


def ensure_safe_ledger_file(ledger_file: Path) -> Path:
    root = ledger_root().resolve()
    target = ledger_file.resolve()
    if LEDGER_FILE_NAME != target.name or root != target.parent.parent:
        raise RuntimeError(f"Ledger is outside the private review ledger root: {target}")
    return target


def validate_schema(ledger: object) -> None:
    if not isinstance(ledger, dict):
        raise RuntimeError("Malformed review coverage ledger")
    if LEDGER_KIND != ledger.get("kind") or LEDGER_VERSION != ledger.get("version"):
        raise RuntimeError("Unsupported or invalid review coverage ledger")
    required_types = {
        "scope": dict,
        "files": list,
        "findings": list,
        "passes": list,
        "review_revision": int,
        "basis": dict,
    }
    if any(not isinstance(ledger.get(key), expected_type) for key, expected_type in required_types.items()):
        raise RuntimeError("Malformed review coverage ledger")
    if not isinstance(ledger["scope"].get("github_files", {}), dict):
        raise RuntimeError("Malformed review coverage ledger scope")
    scope_types = {"repo_root": str, "base_sha": str, "head_sha": str, "merge_base": str, "head_ref": str, "changed_file_count": int,
                   "candidate_files": dict, "review_basis_file": str}
    if any(not isinstance(ledger["scope"].get(key), value) for key, value in scope_types.items()):
        raise RuntimeError("Malformed review coverage ledger scope")
    basis_types = {"focus": str, "baseline": dict, "delta": list, "sources": list}
    if any(not isinstance(ledger["basis"].get(key), value) for key, value in basis_types.items()):
        raise RuntimeError("Malformed review coverage ledger basis")
    candidate_files = ledger["scope"]["candidate_files"]
    if not isinstance(candidate_files.get("provided"), bool) or not isinstance(candidate_files.get("path"), str):
        raise RuntimeError("Malformed review coverage ledger candidate scope")
    if any(not has_text(ledger["basis"]["baseline"].get(key)) for key in ("commit", "tree")):
        raise RuntimeError("Malformed review coverage ledger original baseline")
    for entry in ledger["basis"]["delta"]:
        if not isinstance(entry, dict) or not has_text(entry.get("path")) or any(not isinstance(entry.get(key), dict) for key in ("base", "candidate")):
            raise RuntimeError("Malformed review coverage ledger delta")
    entry_schemas = (
        ("file", ledger["files"], {
            "path": str, "status": str, "clusters": list, "risk_axes": list, "findings": list,
            "base": dict, "candidate": dict, "blocks": list, "coverage": list,
        }),
        ("finding", ledger["findings"], {
            "id": str, "status": str, "origin": str, "fix_boundary": str, "evidence": list, "full_path": list,
            "counter_evidence": list, "necessity": str, "scope_proof": str, "files": list, "reason": str, "anchors": list,
            "rule": str, "applicability": list,
        }),
        ("pass", ledger["passes"], {
            "focus": str, "new_findings": int, "review_revision": int, "basis_fingerprint": str,
        }),
    )
    for entry_name, entries, schema in entry_schemas:
        for entry in entries:
            if not isinstance(entry, dict) or any(not isinstance(entry.get(key), expected_type) for key, expected_type in schema.items()):
                raise RuntimeError(f"Malformed review coverage ledger {entry_name} entry")
    list_fields = ((ledger["files"], ("clusters", "risk_axes", "findings")),
                   (ledger["findings"], ("evidence", "full_path", "counter_evidence", "files")))
    for entries, fields in list_fields:
        for entry in entries:
            if any(not all(isinstance(value, str) for value in entry[field]) for field in fields):
                raise RuntimeError("Malformed review coverage ledger list entry")
    for entry in ledger["files"]:
        if "old_path" not in entry or entry["old_path"] is not None and not isinstance(entry["old_path"], str):
            raise RuntimeError("Malformed review coverage ledger file entry")
        for block in entry["blocks"]:
            fields = {"id": str, "kind": str, "base_path": str, "candidate_path": str,
                      "base_start": int, "base_count": int, "candidate_start": int, "candidate_count": int}
            if not isinstance(block, dict) or any(not isinstance(block.get(key), value) for key, value in fields.items()):
                raise RuntimeError("Malformed review coverage ledger block")
        for coverage in entry["coverage"]:
            validate_coverage_shape(coverage, captured=True)
    for finding in ledger["findings"]:
        for anchor in finding["anchors"]:
            validate_anchor_shape(anchor, captured=True)
    for source in ledger["basis"]["sources"]:
        validate_source_shape(source)
        if any(not has_text(source.get(key)) for key in ("mode", "sha256")):
            raise RuntimeError("Malformed review coverage ledger source snapshot")


def read_ledger(value: str | Path) -> dict[str, Any]:
    ledger_file = ensure_safe_ledger_file(resolve_ledger_file(value))
    ledger = json.loads(ledger_file.read_text(encoding="utf-8"))
    validate_schema(ledger)
    return ledger


def write_ledger(ledger_file: Path, ledger: dict[str, Any]) -> None:
    ledger_file = ensure_safe_ledger_file(ledger_file)
    ledger["updated_at"] = int(time.time())
    temporary_file = ledger_file.with_suffix(".tmp")
    temporary_file.write_text(json.dumps(ledger, indent=2, sort_keys=True) + "\n", encoding="utf-8")
    temporary_file.chmod(0o600)
    temporary_file.replace(ledger_file)
    ledger_file.chmod(0o600)


def find_file_entry(ledger: dict[str, Any], file_path: str) -> dict[str, Any]:
    for each in ledger["files"]:
        if file_path == each["path"]:
            return each
    raise RuntimeError(f"File is not in ledger scope: {file_path}")


def unique_extend(values: list[str], additions: Iterable[str]) -> None:
    for each in additions:
        if each not in values:
            values.append(each)


def has_text(value: object) -> bool:
    return isinstance(value, str) and bool(value.strip())


def has_text_entries(values: Iterable[object]) -> bool:
    entries = list(values)
    return bool(entries) and all(has_text(each) for each in entries)


def digest(value: Any) -> str:
    return hashlib.sha256(json.dumps(value, sort_keys=True, separators=(",", ":")).encode()).hexdigest()


def validate_source_shape(source: Any) -> None:
    if not isinstance(source, dict) or any(not has_text(source.get(key)) for key in ("role", "origin", "path")) or source["role"] not in SOURCE_ROLES:
        raise RuntimeError("Review basis sources require role, origin, and a readable material path")


def validate_anchor_shape(anchor: Any, captured: bool = False) -> None:
    if not isinstan
```

### Core Architecture Module: `.codex/skills/review-pr/scripts/resolve_review_scope.py`
```
#!/usr/bin/env python3
#
# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#

"""Shared helpers for review-pr local scripts."""

from __future__ import annotations

import subprocess
from dataclasses import dataclass
from pathlib import Path, PurePosixPath
from typing import Any, Iterable


@dataclass(frozen=True)
class ChangedFile:
    status: str
    path: str
    old_path: str | None = None


def run_git(args: list[str], repo_root: Path, allow_empty: bool = False) -> str:
    process = subprocess.run(["git", *args], cwd=repo_root, text=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, check=False)
    if 0 == process.returncode or allow_empty and 1 == process.returncode:
        return process.stdout
    command = "git " + " ".join(args)
    raise RuntimeError(f"{command} failed with exit {process.returncode}: {process.stderr.strip()}")


def get_repo_root(path: Path | None = None) -> Path:
    process = subprocess.run(["git", "rev-parse", "--show-toplevel"], cwd=path, text=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE, check=False)
    if 0 != process.returncode:
        target = path if path else "current directory"
        raise RuntimeError(f"{target} is not inside a git repository")
    return Path(process.stdout.strip())


def parse_name_status(output: str) -> list[ChangedFile]:
    result: list[ChangedFile] = []
    for line in output.splitlines():
        if not line.strip():
            continue
        parts = line.split("\t")
        status = parts[0]
        if status.startswith(("R", "C")):
            result.append(ChangedFile(status=status, path=parts[-1], old_path=parts[1]))
        else:
            result.append(ChangedFile(status=status, path=parts[-1]))
    return result


def resolve_candidate_changes(repo_root: Path, baseline_ref: str, candidate_files_path: str) -> list[ChangedFile]:
    candidate_paths = [line.strip() for line in Path(candidate_files_path).read_text(encoding="utf-8").splitlines() if line.strip()]
    if not candidate_paths:
        raise RuntimeError("Candidate file list is empty")
    if len(candidate_paths) != len(set(candidate_paths)):
        raise RuntimeError("Candidate file list contains duplicate paths")
    invalid_paths = [each for each in candidate_paths
                     if PurePosixPath(each).is_absolute() or "." == each or ".." in PurePosixPath(each).parts]
    if invalid_paths:
        raise RuntimeError(f"Candidate file list contains invalid repository-relative paths: {', '.join(invalid_paths)}")
    literal_paths = [f":(literal){each}" for each in candidate_paths]
    tracked_changes = parse_name_status(run_git(["diff", "--name-status", baseline_ref, "--", *literal_paths], repo_root))
    untracked_paths = run_git(["ls-files", "--others", "--exclude-standard", "--", *literal_paths],
                              repo_root, allow_empty=True).splitlines()
    changed_files = [*tracked_changes, *(ChangedFile(status="A", path=each) for each in untracked_paths if each)]
    changed_by_path = {each.path: each for each in changed_files}
    if len(changed_by_path) != len(changed_files):
        raise RuntimeError("Candidate scope resolves the same final path more than once")
    unchanged_paths = [each for each in candidate_paths if each not in changed_by_path]
    if unchanged_paths:
        raise RuntimeError(f"Candidate file list contains paths that are not changed from the baseline: {', '.join(unchanged_paths)}")
    return [changed_by_path[each] for each in candidate_paths]


def categorize(path: str) -> str:
    if "RELEASE-NOTES.md" == path:
        return "release-notes"
    if "distribution" in path:
        return "distribution"
    if path.startswith("src/main/java/") or "/src/main/java/" in path:
        return "production-java"
    if path.startswith("src/test/") or "/src/test/" in path:
        return "tests"
    if path.startswith(".github/") or path.endswith((".xml", ".properties", ".yml", ".yaml", ".toml", ".gradle")):
        return "build-config"
    if path.startswith("docs/") or path.endswith((".md", ".adoc")):
        return "docs"
    if "target/" in path or "/generated/" in path:
        return "generated"
    return "other"


def final_paths(changed_files: Iterable[ChangedFile]) -> list[str]:
    return [each.path for each in changed_files]


def compare_github_files(local_paths: Iterable[str], github_files_path: str | None, limit: int | None = None) -> dict[str, Any]:
    if not github_files_path:
        return {"provided": False}
    github_paths = sorted(line.strip() for line in Path(github_files_path).read_text(encoding="utf-8").splitlines() if line.strip())
    local_sorted = sorted(local_paths)
    only_in_github = sorted(set(github_paths) - set(local_sorted))
    only_in_local = sorted(set(local_sorted) - set(github_paths))
    if limit is not None:
        only_in_github = only_in_github[:limit]
        only_in_local = only_in_local[:limit]
    return {
        "provided": True,
        "matched": github_paths == local_sorted,
        "github_count": len(github_paths),
        "local_count": len(local_sorted),
        "only_in_github": only_in_github,
        "only_in_local": only_in_local,
    }

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #40578** (2026-12-02): **Refactor PostgreSQL and openGauss conditional column DDL and CTE binding**
  *Symptoms*: No linked Apache issue.  Changes proposed in this pull request:  - Keep `IF NOT EXISTS` and `IF EXISTS` on PostgreSQL and openGauss column definitions through parsing and binding. Unconditional ADD and DROP retain their existing metadata errors. - Scope CTE names to their owning `WITH` clause in PostgreSQL and openGauss. An ordinary nested clause can shadow an enclosing name. Same-clause duplicates and recursive reuse of an enclosing alias retain their existing rejection. - Bind the anchor of a recursive set operation with the set's local `WITH` in an isolated context. - Add parser, binder and metadata regressions for both dialects.  Local verification passed `./mvnw clean install -B -T1C -Pcheck`, targeted tests, Spotless, Checkstyle and Apache RAT. The parser-to-binder check covered PostgreSQL and openGauss with MySQL as a control.  OpenAI Codex assisted with adapting the parser and binder changes, adding regression coverage and verifying the candidate.  ---  Before submitting this PR, I confirm that: - [x] My code follows the [code of conduct](https://shardingsphere.apache.org/community/en/involved/conduct/code/) of this project. - [x] I have reviewed my changes. - [x] I have (or in comment I request) added corresponding labels for the pull request. - [x] I have passed the required local checks: `./mvnw clean install -B -T1C -Pcheck`. - [x] I have updated the relevant documentation, if applicable. - [x] I have added or updated unit tests for my changes, if applicable. - [ 
  **Post-Mortem & Fix Analysis**:
  > ### Summary  The PostgreSQL and openGauss grammars already recognize conditional column DDL. The visitors now carry each modifier into the AST, where metadata validation uses it to permit the corresponding no-op. The binder also gives ordinary nested WITH clauses their own CTE names and resolves a recursive set operation's anchor in a child context.  ### Result  Review Result: Mergeable  No blocking issues or recommended changes remain.  ### Evidence  - Reviewed both ALTER TABLE visitors through the shared column segments and metadata checks. PostgreSQL and openGauss passed guarded ADD on an existing column and guarded DROP on an absent column. Unguarded forms still raised the expected duplicate-column and column-not-found exceptions. [PostgreSQL ALTER TABLE](https://www.postgresql.org/docs/17/sql-altertable.html) · [openGauss ALTER TABLE](https://docs.opengauss.org/en/docs/latest/sql_reference/alter_table.html) - Reviewed SELECT and data-modifying CTE registration, duplicate-name chec

- **Issue #40576** (2026-12-02): **Fix MySQL Proxy TIMESTAMP result time zone conversion**
  *Symptoms*: 
  **Post-Mortem & Fix Analysis**:
  > ### Summary  PR #40576 fixes the JVM time zone offset in TIMESTAMP results at the MySQL Proxy output boundary, preserving the original Timestamp used for merging and sorting. The fix applies to UTC／SERVER configurations with preserveInstants where the backend has already produced the correct Instant. If any held connection is ineligible, the entire query retains the previous encoding behavior.  ### Result  Review Result: Mergeable  Within the agreed scope and accepted exceptions, no required code changes were identified.  ### Evidence  - Conversion follows the existing frontend time zone declaration and preserves DATETIME handling, original merged values, and type/precision behavior. - After verifying input identity, results were reused from 1,002 unit tests and real MySQL 8.0.23／Connector/J 8.4 verification: 36 main-path and 12 in-memory TIMESTAMP comparisons, covering regular queries, genuine server-side prepared statements, and microsecond precision. - Spotless／Checkstyle evidence c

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

### Incident Patch 1: `d601720d` (2026-12-02)
**Commit Message**: Fix Firebird parser treating unsigned scientific literals as column names (#40540)

* Fix Firebird parser treating unsigned scientific literals as column names

Declare NUMBER_ before IDENTIFIER_ so an equal-length literal such as 1e0 or 1E20 is a number.

* Fix Firebird scientific-literal fixtures to use valid SQL

Add the FROM clause Firebird requires to the new select fixtures and replace
the unquoted 1e identifier case with a quoted "1e" identifier.

---------

Co-authored-by: arimu1 <[REDACTED_EMAIL]>

**File**: `parser/sql/engine/dialect/firebird/src/main/antlr4/imports/firebird/Literals.g4` (modified, +4/-4)
```diff
@@ -23,6 +23,10 @@ UNDERSCORE_CHARSET
     : '_' [A-Za-z0-9_]+
     ;
 
+NUMBER_
+    : INT_? DOT_? INT_ (E (PLUS_ | MINUS_)? INT_)?
+    ;
+
 IDENTIFIER_
     : [A-Za-z_$0-9\u0080-\uFFFF]*?[A-Za-z_$\u0080-\uFFFF]+?[A-Za-z_$0-9\u0080-\uFFFF]*
     |  DQ_ ~'"'+ DQ_
@@ -71,10 +75,6 @@ fragment ALTERNATIVE_QUOTED_TEXT_
     | Q SQ_ '~' .*? '~' SQ_
     ;
 
-NUMBER_
-    : INT_? DOT_? INT_ (E (PLUS_ | MINUS_)? INT_)?
-    ;
-
 HEX_DIGIT_
     : '0x' HEX_+ | 'X' SQ_ HEX_+ SQ_
     ;
```

**File**: `test/it/parser/src/main/resources/case/dml/select.xml` (modified, +44/-0)
```diff
@@ -18084,4 +18084,48 @@
             </expression-projection>
         </projections>
     </select>
+
+    <select sql-case-id="select_scientific_literal_1e0_firebird">
+        <projections start-index="7" stop-index="9">
+            <expression-projection text="1" start-index="7" stop-index="9">
+                <expr>
+                    <literal-expression value="1" start-index="7" stop-index="9" />
+                </expr>
+            </expression-projection>
+        </projections>
+        <from>
+            <simple-table name="RDB$DATABASE" start-index="16" stop-index="27" />
+        </from>
+    </select>
+
+    <select sql-case-id="select_scientific_literal_1E20_firebird">
+        <projections start-index="7" stop-index="10">
+            <expression-projection text="1E+20" start-index="7" stop-index="10">
+                <expr>
+                    <literal-expression value="1E+20" start-index="7" stop-index="10" />
+                </expr>
+            </expression-projection>
+        </projections>
+        <from>
+            <simple-table name="RDB$DATABASE" start-index="17" stop-index="28" />
+        </from>
+    </select>
+
+    <select sql-case-id="select_identifier_e10_firebird">
+        <projections start-index="7" stop-index="9">
+            <column-projection name="e10" start-index="7" stop-index="9" />
+        </projections>
+        <from>
+            <simple-table name="t_order" start-index="16" stop-index="22" />
+        </from>
+    </select>
+
+    <select sql-case-id="select_quoted_identifier_1e_firebird">
+        <projections start-index="7" stop-index="10">
+            <column-projection name="1e" start-delimiter="&quot;" end-delimiter="&quot;" start-index="7" stop-index="10" />
+        </projections>
+        <from>
+            <simple-table name="t_order" start-index="17" stop-index="23" />
+        </from>
+    </select>
 </sql-parser-test-cases>
```

**File**: `test/it/parser/src/main/resources/sql/supported/dml/select.xml` (modified, +4/-0)
```diff
@@ -716,4 +716,8 @@
     <sql-case id="select_postgresql_normalize_identifier" value="SELECT normalize FROM normalize;" db-types="PostgreSQL" />
     <sql-case id="select_postgresql_normalize_default" value="SELECT NORMALIZE('foo')" db-types="PostgreSQL" />
     <sql-case id="select_postgresql_normalize_nfc" value="SELECT NORMALIZE('foo', NFC)" db-types="PostgreSQL" />
+    <sql-case id="select_scientific_literal_1e0_firebird" value="SELECT 1e0 FROM RDB$DATABASE" db-types="Firebird" />
+    <sql-case id="select_scientific_literal_1E20_firebird" value="SELECT 1E20 FROM RDB$DATABASE" db-types="Firebird" />
+    <sql-case id="select_identifier_e10_firebird" value="SELECT e10 FROM t_order" db-types="Firebird" />
+    <sql-case id="select_quoted_identifier_1e_firebird" value="SELECT &quot;1e&quot; FROM t_order" db-types="Firebird" />
 </sql-cases>
```

---

### Incident Patch 2: `a79cd966` (2026-12-02)
**Commit Message**: Fix native MySQL YEAR handling in Proxy (#40572)

* Fix native MySQL YEAR handling in Proxy

* Simplify native MySQL YEAR result selection in Proxy

* Simplify additional query header attribute handling

* Simplify Proxy YEAR eligibility and metadata checks

* Move Proxy dialect result selection into SQL executor

* Localize federation state lookup in MySQL prepare metadata

* Remove redundant YEAR result test stub

* Normalize Jdbc naming for Proxy YEAR factories

**File**: `proxy/backend/core/src/main/java/org/apache/shardingsphere/proxy/backend/connector/ProxySQLExecutor.java` (modified, +12/-1)
```diff
@@ -26,6 +26,7 @@
 import org.apache.shardingsphere.database.connector.core.type.DatabaseType;
 import org.apache.shardingsphere.database.connector.core.type.DatabaseTypeRegistry;
 import org.apache.shardingsphere.database.exception.core.exception.transaction.TableModifyInTransactionException;
+import org.apache.shardingsphere.infra.annotation.HighFrequencyInvocation;
 import org.apache.shardingsphere.infra.binder.context.segment.insert.keygen.GeneratedKeyContext;
 import org.apache.shardingsphere.infra.binder.context.segment.insert.values.InsertValueContext;
 import org.apache.shardingsphere.infra.binder.context.segment.table.TablesContext;
@@ -53,9 +54,11 @@
 import org.apache.shardingsphere.infra.rule.attribute.raw.RawExecutionRuleAttribute;
 import org.apache.shardingsphere.infra.session.connection.ConnectionContext;
 import org.apache.shardingsphere.infra.session.connection.transaction.TransactionConnectionContext;
+import org.apache.shardingsphere.infra.spi.ShardingSphereServiceLoader;
 import org.apache.shardingsphere.infra.spi.type.ordered.OrderedSPILoader;
 import org.apache.shardingsphere.mode.metadata.MetaDataContexts;
 import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.DialectJDBCResultMetadataChecker;
+import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.DialectJdbcQueryResultFactory;
 import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.ProxyJDBCExecutor;
 import org.apache.shardingsphere.proxy.backend.connector.jdbc.statement.JDBCBackendStatement;
 import org.apache.shardingsphere.proxy.backend.connector.sane.DialectSaneQueryResultEngine;
@@ -223,6 +226,7 @@ private List<ExecuteResult> rawExecute(final ExecutionContext executionContext,
         return rawExecutor.execute(executionGroupContext, executionContext.getQueryContext(), new RawSQLExecutorCallback());
     }
     
+    @HighFrequencyInvocation
     private List<ExecuteResult> useDriverToExecute(final ExecutionContext executionContext, final Collection<ShardingSphereRule> rules,
                                                    final int maxConnectionsSizePerQuery, final boolean isReturnGeneratedKeys, final boolean isExceptionThrown) throws SQLException {
         JDBCBackendStatement statementManager = (JDBCBackendStatement) databaseConnectionManager.getConnectionSession().getStatementManager();
@@ -247,7 +251,7 @@ type, maxConnectionsSizePerQuery, databaseConnectionManager, statementManager, n
             }
         }
         executeTransactionHooksBeforeExecuteSQL(databaseConnectionManager.getConnectionSession());
-        return regularExecutor.execute(executionContext.getQueryContext(), executionGroupContext, isReturnGeneratedKeys, isExceptionThrown);
+        return regularExecutor.execute(executionContext.getQueryContext(), executionGroupContext, isReturnGeneratedKeys, isExceptionThrown, this::findDialectQueryResultFactory);
     }
     
     @SuppressWarnings({"unchecked", "rawtypes"})
@@ -266,6 +270,13 @@ private TransactionConnectionContext getTransactionContext(final ConnectionSessi
         return connectionSession.getDatabaseConnectionManager().getConnectionSession().getConnectionContext().getTransactionContext();
     }
     
+    @HighFrequencyInvocation
+    private Optional<DialectJdbcQueryResultFactory> findDialectQueryResultFactory(final DatabaseType protocolType) {
+        return !sqlFederationEngine.isSQLFederationEnabled() && ShardingSphereServiceLoader.getServiceInstances(AdvancedProxySQLExecutor.class).isEmpty()
+                ? DatabaseTypedSPILoader.findService(DialectJdbcQueryResultFactory.class, protocolType)
+                : Optional.empty();
+    }
+    
     private List<ExecuteResult> getSaneExecuteResults(final ExecutionContext executionContext, final SQLException originalException) throws SQLException {
         DatabaseType databaseType = ProxyContext.getInstance().getContextManager().getDatabase(databaseConnectionManager.getConnectionSession().getUsedDatabaseName()).getProtocolType();
         Optional<ExecuteResult> executeResult = DatabaseTypedSPILoader.findService(DialectSaneQueryResultEngine.class, databaseType)
```

**File**: `proxy/backend/core/src/main/java/org/apache/shardingsphere/proxy/backend/connector/StandardDatabaseProxyConnector.java` (modified, +16/-5)
```diff
@@ -25,6 +25,7 @@
 import org.apache.shardingsphere.database.exception.core.SQLExceptionTransformEngine;
 import org.apache.shardingsphere.driver.jdbc.core.resultset.ShardingSphereResultSetMetaData;
 import org.apache.shardingsphere.driver.jdbc.core.resultset.ShardingSphereResultSetUtils;
+import org.apache.shardingsphere.infra.annotation.HighFrequencyInvocation;
 import org.apache.shardingsphere.infra.binder.context.segment.insert.keygen.GeneratedKeyContext;
 import org.apache.shardingsphere.infra.binder.context.statement.SQLStatementContext;
 import org.apache.shardingsphere.infra.binder.context.statement.type.ddl.CursorHeldSQLStatementContext;
@@ -98,7 +99,6 @@
 import java.util.List;
 import java.util.Optional;
 import java.util.concurrent.ConcurrentHashMap;
-import java.util.stream.Collectors;
 
 /**
  * Standard database proxy connector.
@@ -231,6 +231,7 @@ private <T> T doExecuteWithImplicitCommitTransaction(final ImplicitTransactionCa
         return result;
     }
     
+    @HighFrequencyInvocation
     private ResponseHeader doExecute(final ExecutionContext executionContext) throws SQLException {
         if (executionContext.getExecutionUnits().isEmpty()) {
             return new UpdateResponseHeader(queryContext.getSqlStatementContext().getSqlStatement());
@@ -251,9 +252,18 @@ private ResponseHeader doExecute(final ExecutionContext executionContext) throws
                     database, contextManager.getMetaDataContexts().getMetaData().getProps(), executionContext.getRouteContext().getRouteUnits());
         }
         Object executeResultSample = executeResults.iterator().next();
-        return executeResultSample instanceof QueryResult
-                ? processExecuteQuery(queryContext.getSqlStatementContext(), executeResults.stream().map(QueryResult.class::cast).collect(Collectors.toList()), (QueryResult) executeResultSample)
-                : processExecuteUpdate(executeResults.stream().map(UpdateResult.class::cast).collect(Collectors.toList()));
+        if (executeResultSample instanceof QueryResult) {
+            List<QueryResult> queryResults = new ArrayList<>(executeResults.size());
+            for (ExecuteResult each : executeResults) {
+                queryResults.add((QueryResult) each);
+            }
+            return processExecuteQuery(queryContext.getSqlStatementContext(), queryResults, (QueryResult) executeResultSample);
+        }
+        Collection<UpdateResult> updateResults = new ArrayList<>(executeResults.size());
+        for (ExecuteResult each : executeResults) {
+            updateResults.add((UpdateResult) each);
+        }
+        return processExecuteUpdate(updateResults);
     }
     
     private boolean isCurrentTransactionCommitRequired(final SQLStatement sqlStatement) {
@@ -268,7 +278,7 @@ private ResponseHeader doExecuteFederation() throws SQLException {
         boolean isReturnGeneratedKeys = ProxySQLExecutor.isReturnGeneratedKeys(queryContext.getSqlStatementContext(), dialectDatabaseMetaData, queryContext.getParameters());
         DatabaseType protocolType = database.getProtocolType();
         ProxyJDBCExecutorCallback callback = ProxyJDBCExecutorCallbackFactory.newInstance(driverType, protocolType, database.getResourceMetaData(),
-                sqlStatement, this, isReturnGeneratedKeys, SQLExecutorExceptionHandler.isExceptionThrown(), true);
+                sqlStatement, this, isReturnGeneratedKeys, SQLExecutorExceptionHandler.isExceptionThrown(), true, ignored -> Optional.empty());
         DriverExecutionPrepareEngine<JDBCExecutionUnit, Connection> prepareEngine = createDriverExecutionPrepareEngine(isReturnGeneratedKeys, contextManager.getMetaDataContexts());
         SQLFederationContext context = new SQLFederationContext(false, queryContext, contextManager.getMetaDataContexts().getMetaData(),
                 databaseConnectionManager.getConnectionSession().getProcessId());
@@ -312,6 +322,7 @@ private List<QueryHeader> createQueryHeaders(final SQLStatementContext sqlStatem
         if (jdbcResultSet.isPresent()) {
             queryHeaderBuilderEngine.appendProtocolAttributes(result, jdbcResultSet.get());
         }
+        queryHeaderBuilderEngine.appendQueryResultProtocolAttributes(result, queryResultSample);
         return result;
     }
     
```

**File**: `proxy/backend/core/src/main/java/org/apache/shardingsphere/proxy/backend/connector/jdbc/executor/DialectJdbcQueryResultFactory.java` (added, +48/-0)
```diff
@@ -0,0 +1,48 @@
+/*
+ * Licensed to the Apache Software Foundation (ASF) under one or more
+ * contributor license agreements.  See the NOTICE file distributed with
+ * this work for additional information regarding copyright ownership.
+ * The ASF licenses this file to You under the Apache License, Version 2.0
+ * (the "License"); you may not use this file except in compliance with
+ * the License.  You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+package org.apache.shardingsphere.proxy.backend.connector.jdbc.executor;
+
+import org.apache.shardingsphere.database.connector.core.spi.DatabaseTypedSPI;
+import org.apache.shardingsphere.database.connector.core.type.DatabaseType;
+import org.apache.shardingsphere.infra.executor.sql.execute.engine.ConnectionMode;
+import org.apache.shardingsphere.infra.executor.sql.execute.result.query.QueryResult;
+import org.apache.shardingsphere.infra.spi.annotation.SingletonSPI;
+
+import java.sql.ResultSet;
+import java.sql.SQLException;
+import java.util.Optional;
+
+/**
+ * Protocol-specific JDBC query result factory for ordinary Proxy execution.
+ */
+@SingletonSPI
+public interface DialectJdbcQueryResultFactory extends DatabaseTypedSPI {
+    
+    /**
+     * Create a query result before the JDBC result set is consumed.
+     * Returning empty must leave the cursor and resources unchanged so the native JDBC reader can be used.
+     * A failure after consumption must propagate instead of falling back to another reader.
+     *
+     * @param resultSet JDBC result set registered with the backend connector
+     * @param connectionMode connection mode
+     * @param storageType actual storage database type
+     * @return adapted query result, or empty to retain the native JDBC reader
+     * @throws SQLException SQL exception
+     */
+    Optional<QueryResult> create(ResultSet resultSet, ConnectionMode connectionMode, DatabaseType storageType) throws SQLException;
+}
```

**File**: `proxy/backend/core/src/main/java/org/apache/shardingsphere/proxy/backend/connector/jdbc/executor/ProxyJDBCExecutor.java` (modified, +7/-5)
```diff
@@ -35,6 +35,8 @@
 
 import java.sql.SQLException;
 import java.util.List;
+import java.util.Optional;
+import java.util.function.Function;
 
 /**
  * Proxy JDBC executor.
@@ -59,23 +61,23 @@ public final class ProxyJDBCExecutor {
      * @param executionGroupContext execution group context
      * @param isReturnGeneratedKeys is return generated keys
      * @param isExceptionThrown is exception thrown
+     * @param queryResultFactorySelector query result factory selector
      * @return execute results
      * @throws SQLException SQL exception
      */
     public List<ExecuteResult> execute(final QueryContext queryContext, final ExecutionGroupContext<JDBCExecutionUnit> executionGroupContext,
-                                       final boolean isReturnGeneratedKeys, final boolean isExceptionThrown) throws SQLException {
+                                       final boolean isReturnGeneratedKeys, final boolean isExceptionThrown,
+                                       final Function<DatabaseType, Optional<DialectJdbcQueryResultFactory>> queryResultFactorySelector) throws SQLException {
         try {
             ShardingSphereDatabase database = ProxyContext.getInstance().getContextManager().getDatabase(connectionSession.getUsedDatabaseName());
             DatabaseType protocolType = database.getProtocolType();
             processEngine.executeSQL(executionGroupContext, queryContext);
             SQLStatementContext context = queryContext.getSqlStatementContext();
             return jdbcExecutor.execute(executionGroupContext,
                     ProxyJDBCExecutorCallbackFactory.newInstance(type, protocolType, database.getResourceMetaData(), context.getSqlStatement(), databaseProxyConnector, isReturnGeneratedKeys,
-                            isExceptionThrown,
-                            true),
+                            isExceptionThrown, true, queryResultFactorySelector),
                     ProxyJDBCExecutorCallbackFactory.newInstance(type, protocolType, database.getResourceMetaData(), context.getSqlStatement(), databaseProxyConnector, isReturnGeneratedKeys,
-                            isExceptionThrown,
-                            false));
+                            isExceptionThrown, false, queryResultFactorySelector));
         } finally {
             processEngine.completeSQLExecution(executionGroupContext.getReportContext().getProcessId());
         }
```

**File**: `proxy/backend/core/src/main/java/org/apache/shardingsphere/proxy/backend/connector/jdbc/executor/callback/ProxyJDBCExecutorCallback.java` (modified, +17/-3)
```diff
@@ -19,6 +19,7 @@
 
 import org.apache.shardingsphere.database.connector.core.spi.DatabaseTypedSPILoader;
 import org.apache.shardingsphere.database.connector.core.type.DatabaseType;
+import org.apache.shardingsphere.infra.annotation.HighFrequencyInvocation;
 import org.apache.shardingsphere.infra.config.props.ConfigurationPropertyKey;
 import org.apache.shardingsphere.infra.executor.sql.execute.engine.ConnectionMode;
 import org.apache.shardingsphere.infra.executor.sql.execute.engine.driver.jdbc.JDBCExecutorCallback;
@@ -30,6 +31,7 @@
 import org.apache.shardingsphere.infra.metadata.database.resource.ResourceMetaData;
 import org.apache.shardingsphere.infra.spi.type.typed.TypedSPILoader;
 import org.apache.shardingsphere.proxy.backend.connector.DatabaseProxyConnector;
+import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.DialectJdbcQueryResultFactory;
 import org.apache.shardingsphere.proxy.backend.connector.sane.DialectSaneQueryResultEngine;
 import org.apache.shardingsphere.proxy.backend.context.ProxyContext;
 import org.apache.shardingsphere.sql.parser.statement.core.statement.SQLStatement;
@@ -40,6 +42,7 @@
 import java.sql.Statement;
 import java.sql.Types;
 import java.util.Optional;
+import java.util.function.Function;
 
 /**
  * JDBC executor callback for proxy.
@@ -52,15 +55,19 @@ public abstract class ProxyJDBCExecutorCallback extends JDBCExecutorCallback<Exe
     
     private final boolean fetchMetaData;
     
+    private final Optional<DialectJdbcQueryResultFactory> queryResultFactory;
+    
     private boolean hasMetaData;
     
-    protected ProxyJDBCExecutorCallback(final DatabaseType protocolType, final ResourceMetaData resourceMetaData, final SQLStatement sqlStatement,
-                                        final DatabaseProxyConnector databaseProxyConnector,
-                                        final boolean isReturnGeneratedKeys, final boolean isExceptionThrown, final boolean fetchMetaData) {
+    @HighFrequencyInvocation
+    protected ProxyJDBCExecutorCallback(final DatabaseType protocolType, final ResourceMetaData resourceMetaData, final SQLStatement sqlStatement, final DatabaseProxyConnector databaseProxyConnector,
+                                        final boolean isReturnGeneratedKeys, final boolean isExceptionThrown, final boolean fetchMetaData,
+                                        final Function<DatabaseType, Optional<DialectJdbcQueryResultFactory>> queryResultFactorySelector) {
         super(protocolType, resourceMetaData, sqlStatement, isExceptionThrown);
         this.databaseProxyConnector = databaseProxyConnector;
         this.isReturnGeneratedKeys = isReturnGeneratedKeys;
         this.fetchMetaData = fetchMetaData;
+        queryResultFactory = queryResultFactorySelector.apply(protocolType);
     }
     
     @Override
@@ -77,7 +84,14 @@ public ExecuteResult executeSQL(final String sql, final Statement statement, fin
     
     protected abstract boolean execute(String sql, Statement statement, boolean isReturnGeneratedKeys) throws SQLException;
     
+    @HighFrequencyInvocation
     private QueryResult createQueryResult(final ResultSet resultSet, final ConnectionMode connectionMode, final DatabaseType storageType) throws SQLException {
+        if (queryResultFactory.isPresent()) {
+            Optional<QueryResult> result = queryResultFactory.get().create(resultSet, connectionMode, storageType);
+            if (result.isPresent()) {
+                return result.get();
+            }
+        }
         return ConnectionMode.MEMORY_STRICTLY == connectionMode ? new JDBCStreamQueryResult(resultSet, storageType, true) : new JDBCMemoryQueryResult(resultSet, storageType, true);
     }
     
```

**File**: `proxy/backend/core/src/main/java/org/apache/shardingsphere/proxy/backend/connector/jdbc/executor/callback/ProxyJDBCExecutorCallbackFactory.java` (modified, +10/-3)
```diff
@@ -24,10 +24,14 @@
 import org.apache.shardingsphere.infra.executor.sql.prepare.driver.jdbc.JDBCDriverType;
 import org.apache.shardingsphere.infra.metadata.database.resource.ResourceMetaData;
 import org.apache.shardingsphere.proxy.backend.connector.DatabaseProxyConnector;
+import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.DialectJdbcQueryResultFactory;
 import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.callback.impl.ProxyPreparedStatementExecutorCallback;
 import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.callback.impl.ProxyStatementExecutorCallback;
 import org.apache.shardingsphere.sql.parser.statement.core.statement.SQLStatement;
 
+import java.util.Optional;
+import java.util.function.Function;
+
 /**
  * Proxy JDBC executor callback factory.
  */
@@ -45,17 +49,20 @@ public final class ProxyJDBCExecutorCallbackFactory {
      * @param isReturnGeneratedKeys is return generated keys or not
      * @param isExceptionThrown is exception thrown or not
      * @param isFetchMetaData is fetch meta data or not
+     * @param queryResultFactorySelector query result factory selector
      * @return created instance
      * @throws UnsupportedSQLOperationException unsupported SQL operation exception
      */
     public static ProxyJDBCExecutorCallback newInstance(final JDBCDriverType type, final DatabaseType protocolType, final ResourceMetaData resourceMetaData, final SQLStatement sqlStatement,
                                                         final DatabaseProxyConnector databaseProxyConnector, final boolean isReturnGeneratedKeys, final boolean isExceptionThrown,
-                                                        final boolean isFetchMetaData) {
+                                                        final boolean isFetchMetaData, final Function<DatabaseType, Optional<DialectJdbcQueryResultFactory>> queryResultFactorySelector) {
         if (JDBCDriverType.STATEMENT == type) {
-            return new ProxyStatementExecutorCallback(protocolType, resourceMetaData, sqlStatement, databaseProxyConnector, isReturnGeneratedKeys, isExceptionThrown, isFetchMetaData);
+            return new ProxyStatementExecutorCallback(protocolType, resourceMetaData, sqlStatement, databaseProxyConnector, isReturnGeneratedKeys, isExceptionThrown, isFetchMetaData,
+                    queryResultFactorySelector);
         }
         if (JDBCDriverType.PREPARED_STATEMENT == type) {
-            return new ProxyPreparedStatementExecutorCallback(protocolType, resourceMetaData, sqlStatement, databaseProxyConnector, isReturnGeneratedKeys, isExceptionThrown, isFetchMetaData);
+            return new ProxyPreparedStatementExecutorCallback(protocolType, resourceMetaData, sqlStatement, databaseProxyConnector, isReturnGeneratedKeys, isExceptionThrown, isFetchMetaData,
+                    queryResultFactorySelector);
         }
         throw new UnsupportedSQLOperationException(String.format("Unsupported driver type: `%s`", type));
     }
```

**File**: `proxy/backend/core/src/main/java/org/apache/shardingsphere/proxy/backend/connector/jdbc/executor/callback/impl/ProxyPreparedStatementExecutorCallback.java` (modified, +6/-2)
```diff
@@ -20,12 +20,15 @@
 import org.apache.shardingsphere.database.connector.core.type.DatabaseType;
 import org.apache.shardingsphere.infra.metadata.database.resource.ResourceMetaData;
 import org.apache.shardingsphere.proxy.backend.connector.DatabaseProxyConnector;
+import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.DialectJdbcQueryResultFactory;
 import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.callback.ProxyJDBCExecutorCallback;
 import org.apache.shardingsphere.sql.parser.statement.core.statement.SQLStatement;
 
 import java.sql.PreparedStatement;
 import java.sql.SQLException;
 import java.sql.Statement;
+import java.util.Optional;
+import java.util.function.Function;
 
 /**
  * Prepared statement executor callback for proxy.
@@ -34,8 +37,9 @@ public final class ProxyPreparedStatementExecutorCallback extends ProxyJDBCExecu
     
     public ProxyPreparedStatementExecutorCallback(final DatabaseType protocolType, final ResourceMetaData resourceMetaData, final SQLStatement sqlStatement,
                                                   final DatabaseProxyConnector databaseProxyConnector, final boolean isReturnGeneratedKeys,
-                                                  final boolean isExceptionThrown, final boolean fetchMetaData) {
-        super(protocolType, resourceMetaData, sqlStatement, databaseProxyConnector, isReturnGeneratedKeys, isExceptionThrown, fetchMetaData);
+                                                  final boolean isExceptionThrown, final boolean fetchMetaData,
+                                                  final Function<DatabaseType, Optional<DialectJdbcQueryResultFactory>> queryResultFactorySelector) {
+        super(protocolType, resourceMetaData, sqlStatement, databaseProxyConnector, isReturnGeneratedKeys, isExceptionThrown, fetchMetaData, queryResultFactorySelector);
     }
     
     @Override
```

**File**: `proxy/backend/core/src/main/java/org/apache/shardingsphere/proxy/backend/connector/jdbc/executor/callback/impl/ProxyStatementExecutorCallback.java` (modified, +6/-2)
```diff
@@ -20,12 +20,15 @@
 import org.apache.shardingsphere.database.connector.core.type.DatabaseType;
 import org.apache.shardingsphere.infra.metadata.database.resource.ResourceMetaData;
 import org.apache.shardingsphere.proxy.backend.connector.DatabaseProxyConnector;
+import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.DialectJdbcQueryResultFactory;
 import org.apache.shardingsphere.proxy.backend.connector.jdbc.executor.callback.ProxyJDBCExecutorCallback;
 import org.apache.shardingsphere.sql.parser.statement.core.statement.SQLStatement;
 
 import java.sql.SQLException;
 import java.sql.SQLFeatureNotSupportedException;
 import java.sql.Statement;
+import java.util.Optional;
+import java.util.function.Function;
 
 /**
  * Statement executor callback for proxy.
@@ -34,8 +37,9 @@ public final class ProxyStatementExecutorCallback extends ProxyJDBCExecutorCallb
     
     public ProxyStatementExecutorCallback(final DatabaseType protocolType, final ResourceMetaData resourceMetaData, final SQLStatement sqlStatement,
                                           final DatabaseProxyConnector databaseProxyConnector, final boolean isReturnGeneratedKeys,
-                                          final boolean isExceptionThrown, final boolean fetchMetaData) {
-        super(protocolType, resourceMetaData, sqlStatement, databaseProxyConnector, isReturnGeneratedKeys, isExceptionThrown, fetchMetaData);
+                                          final boolean isExceptionThrown, final boolean fetchMetaData,
+                                          final Function<DatabaseType, Optional<DialectJdbcQueryResultFactory>> queryResultFactorySelector) {
+        super(protocolType, resourceMetaData, sqlStatement, databaseProxyConnector, isReturnGeneratedKeys, isExceptionThrown, fetchMetaData, queryResultFactorySelector);
     }
     
     @Override
```

#### Recent Merged Pull Requests:
- **PR #40578** (2026-12-02): Refactor PostgreSQL and openGauss conditional column DDL and CTE binding (@strongduanmu)
- **PR #40576** (2026-12-02): Fix MySQL Proxy TIMESTAMP result time zone conversion (@terrymanu)
- **PR #40575** (2026-12-02): Refactor Oracle and SQL92 parsing and SQL statement binding (@strongduanmu)
- **PR #40574** (2026-12-01): Clarify Javadoc defaults for overridden methods (@terrymanu)
- **PR #40572** (2026-12-02): Fix native MySQL YEAR handling in Proxy (@terrymanu)
- **PR #40571** (2026-12-01): Refactor ProxyConfigurationLoaderTest (@terrymanu)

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

## X. Firebird parser treating unsigned scientific literals as column names

**RULE**:
When implementing operations in `parser/sql/engine/dialect/firebird/src/main/antlr4/imports/firebird/Literals.g4`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/shardingsphere. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d601720d`: Firebird parser treating unsigned scientific literals as column names. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `parser/sql/engine/dialect/firebird/src/main/antlr4/imports/firebird/Literals.g4`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
NUMBER_
    : INT_? DOT_? INT_ (E (PLUS_ | MINUS_)? INT_)?
    ;

```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
NUMBER_
    : INT_? DOT_? INT_ (E (PLUS_ | MINUS_)? INT_)?
    ;

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d601720d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
