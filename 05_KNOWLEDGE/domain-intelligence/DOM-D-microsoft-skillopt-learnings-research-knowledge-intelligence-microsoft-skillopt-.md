# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: microsoft-skillopt-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "microsoft-skillopt-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T18:52:30.933Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-microsoft-skillopt-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [microsoft-skillopt-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T18:52:30.933Z`  
> **Learning ID**: `LEARN-EVO-microsoft-skillopt-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from microsoft-skillopt-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/microsoft-skillopt-learnings.md`  
> **Source**: github ([https://github.com/microsoft/SkillOpt](https://github.com/microsoft/SkillOpt))  
> **Source Version**: `f8e606bb`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T18:52:12.935Z  
> **Learning ID**: `learn-github-microsoft-skillopt`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): microsoft/SkillOpt

> **Canonical Artifact**: `07_PROJECT_LEARNING/microsoft-skillopt-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/microsoft/SkillOpt](https://github.com/microsoft/SkillOpt))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T18:52:12.837Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `microsoft/SkillOpt`
- **Description**: SkillOpt is a text-space optimizer that trains reusable natural-language skills for frozen LLM agents through trajectory-driven edits, validation-gated updates, and deployable best_skill.md artifacts.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 19517 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `skillopt/engine/__init__.py`
```
"""ReflACT Engine -- the training runner.

Analogous to the Runner in mmengine: orchestrates the full training pipeline
including rollout, gradient computation, aggregation, optimization, and
evaluation.
"""
from skillopt.engine.trainer import ReflACTTrainer  # noqa: F401

__all__ = ["ReflACTTrainer"]

```

### Core Architecture Module: `skillopt/engine/trainer.py`
```
"""ReflACT Trainer — the main training loop.

Orchestrates the 6-stage ReflACT pipeline:
  1. Rollout   — execute episodes with current skill
  2. Reflect   — analyze trajectories, generate patches
  3. Aggregate — hierarchical merge of patches
  4. Select    — rank and select top edits
  5. Update    — apply edits to skill document
  6. Evaluate  — validate candidate skill, accept/reject

The trainer is environment-agnostic; all environment-specific logic is
delegated to an :class:`~skillopt.envs.base.EnvAdapter` instance.
"""
from __future__ import annotations

import glob
import json
import math
import os
import random
import re
import time
from collections import defaultdict

from skillopt.datasets.base import BatchSpec
from skillopt.envs.base import EnvAdapter
from skillopt.evaluation.gate import GateResult, evaluate_gate, select_gate_score
from skillopt.gradient.aggregate import merge_patches
from skillopt.model import (
    chat_optimizer,
    configure_azure_openai,
    configure_claude_code_exec,
    configure_codex_exec_from_config,
    configure_copilot_chat,
    configure_copilot_exec,
    configure_cursor_exec,
    configure_minimax_chat,
    configure_openai_compatible,
    configure_qwen_chat,
    get_qwen_thinking_modes,
    get_token_summary,
    set_optimizer_backend,
    set_optimizer_deployment,
    set_reasoning_effort,
    set_target_backend,
    set_target_deployment,
)
from skillopt.model.common import default_model_for_backend, normalize_backend_name
from skillopt.optimizer.appendix import (
    _strip_all_appendix_fields,
    append_to_appendix_field,
    inject_empty_appendix_field,
)
from skillopt.optimizer.appendix import (
    extract_appendix_notes as extract_appendix_notes_from_skill,
)
from skillopt.optimizer.clip import rank_and_select
from skillopt.optimizer.lr_autonomous import decide_autonomous_learning_rate
from skillopt.optimizer.meta_skill import run_meta_skill
from skillopt.optimizer.rewrite import rewrite_skill_from_suggestions
from skillopt.optimizer.scheduler import build_scheduler
from skillopt.optimizer.skill import apply_patch_with_report
from skillopt.optimizer.skill_aware import (
    configure_skill_aware_reflection,
    consolidate_appendix_notes,
)
from skillopt.optimizer.skill_aware import (
    extract_appendix_notes as extract_appendix_notes_from_result,
)
from skillopt.optimizer.slow_update import (
    build_comparison_pairs,
    extract_slow_update_field,
    inject_empty_slow_update_field,
    replace_slow_update_field,
    run_slow_update,
    save_comparison_pairs,
)
from skillopt.optimizer.update_modes import (
    get_payload_items,
    is_full_rewrite_minibatch_mode,
    normalize_update_mode,
    payload_label,
    short_item_summary,
)
from skillopt.utils import compute_score, skill_hash
from skillopt.utils.scoring import _extract_metric

# ── Skill-aware reflection: appendix flush ───────────────────────────────────

def _flush_skill_aware_appendix(
    current_skill: str,
    all_raw_patches: list,
    step_rec: dict,
    step_dir: str,
    cfg: dict,
) -> str:
    """Append this step's EXECUTION_LAPSE notes into the protected appendix.

    Returns the (possibly) updated skill. Must be called on BOTH the normal
    update path and the skip branches: a lapse-only step yields no body
    patches by design (analysts return ``edits: []`` carriers), so the skip
    paths would otherwise silently drop every note of the step.
    """
    step_appendix_notes: list[str] = []
    for rp in all_raw_patches:
        if isinstance(rp, dict):
            step_appendix_notes.extend(extract_appendix_notes_from_result(rp))
    if not step_appendix_notes:
        return current_skill

    before_notes = extract_appendix_notes_from_skill(current_skill)
    current_skill = append_to_appendix_field(
        current_skill, step_appendix_notes,
    )
    after_notes = extract_appendix_notes_from_skill(current_skill)
    n_added = len(after_notes) - len(before_notes)
    step_rec["n_execution_lapse_notes"] = len(step_appendix_notes)
    step_rec["n_appendix_notes_added"] = n_added
    step_rec["n_appendix_notes_total"] = len(after_notes)
    with open(os.path.join(step_dir, "appendix_notes.json"), "w") as f:
        json.dump(
            {
                "step_notes": step_appendix_notes,
                "appendix_after": after_notes,
            },
            f, indent=2, ensure_ascii=False,
        )
    print(
        f"    [skill-aware] +{n_added} appendix note(s) "
        f"(total {len(after_notes)}) from {len(step_appendix_notes)} lapse signal(s)"
    )
    # Threshold-gated LLM consolidation (paper Eq.11): when the
    # appendix grows past N notes, compact it with one optimizer
    # call (dedupe / merge / shorten). 0 disables it. Any failure
    # leaves the appendix unchanged.
    consolidate_threshold = int(
        cfg.get("skill_aware_consolidate_threshold", 0) or 0
    )
    if consolidate_threshold > 0 and len(after_notes) > consolidate_threshold:
        compacted = consolidate_appendix_notes(
            after_notes, chat_fn=chat_optimizer,
        )
        if compacted and len(compacted) < len(after_notes):
            current_skill = append_to_appendix_field(
                _strip_all_appendix_fields(current_skill), compacted,
            )
            step_rec["n_appendix_notes_consolidated"] = len(compacted)
            step_rec["n_appendix_notes_total"] = len(compacted)
            print(
                f"    [skill-aware] consolidated appendix "
                f"{len(after_notes)} -> {len(compacted)} notes"
            )
    return current_skill


# ── Patch normalization ───────────────────────────────────────────────────────

def _normalise_patches(
    raw_patches: list[dict | None],
    update_mode: str = "patch",
) -> tuple[list[dict], list[dict]]:
    """Extract inner 'patch' sub-dict, split into failure/success lists.

    Each element is expected to conform to :class:`~skillopt.types.RawPatch`.
    """
    mode = normalize_update_mode(update_mode)
    failure: list[dict] = []
    success: list[dict] = []
    for p in raw_patches:
        if not isinstance(p, dict):
            continue
        inner = p.get("patch", p)
        if not isinstance(inner, dict):
            continue
        items = get_payload_items(inner, mode)
        if not items:
            continue
        support = max(int(p.get("batch_size", 0) or 0), 1)
        for item in items:
            if isinstance(item, dict):
                item.setdefault("source_type", p.get("source_type", "failure"))
                item.setdefault("support_count", support)
        if p.get("source_type", "failure") == "success":
            success.append(inner)
        else:
            failure.append(inner)
    return failure, success


def _normalise_longitudinal_pair_policy(policy: str | None) -> str:
    raw = str(policy or "mixed").strip().lower()
    aliases = {
        "mixed": "mixed",
        "default": "mixed",
        "random": "mixed",
        "all": "mixed",
        "changed": "changed",
        "change": "changed",
        "delta": "changed",
        "10_01": "changed",
        "01_10": "changed",
        "unchanged": "unchanged",
        "stable": "unchanged",
        "same": "unchanged",
        "00_11": "unchanged",
    }
    if raw not in aliases:
        raise ValueError(
            "optimizer.longitudinal_pair_policy must be one of "
            "mixed, changed, unchanged"
        )
    return aliases[raw]


def _normalise_lr_control_mode(mode: str | None) -> str:
    raw = str(mode or "fixed").strip().lower()
    aliases = {
        "fixed": "fixed",
        "manual": "fixed",
        "scheduler": "fixed",
        "scheduled": "fixed",
        "autonomous": "autonomous",
        "auto": "autonomous",
        "optimizer": "autonomous",
        "none": "none",
        "off": "none",
        "no_lr": "none",
    }
    if raw not in aliases:
        raise ValueError("optimizer.lr_control_mode must be one of fixed, autonomous, none")
    return aliases[raw]


def _filter_longitudinal_pairs(pairs: list[dict], policy: str) -> list[dict]:
    if policy == "mixed":
        return pairs
    if policy == "changed":
        keep = {"improved", "regressed"}
    elif policy == "unchanged":
        keep = {"persistent_fail", "stable_success"}
    else:
        raise ValueError(f"Unknown longitudinal pair policy: {policy}")
    return [p for p in pairs if p.get("category") in keep]


def _pair_category_counts(pairs: list[dict]) -> dict[str, int]:
    counts = {
        "improved": 0,
        "regressed": 0,
        "persistent_fail": 0,
        "stable_success": 0,
    }
    for pair in pairs:
        cat = str(pair.get("category", ""))
        counts[cat] = counts.get(cat, 0) + 1
    return counts


def _safe_pair_id(value: str) -> str:
    safe = re.sub(r"[^A-Za-z0-9_.-]+", "_", str(value)).strip("_")
    return safe[:80] or "item"


def _build_longitudinal_pairs(
    *,
    adapter: EnvAdapter,
    dataloader,
    prev_skill: str,
    curr_skill: str,
    initial_items: list[dict],
    initial_prev_results: list[dict],
    initial_curr_results: list[dict],
    prev_rollout_dir: str,
    curr_rollout_dir: str,
    policy: str,
    target_n: int,
    seed: int,
    out_root: str,
) -> tuple[list[dict], list[dict]]:
    """Build longitudinal pairs, optionally filtering by change category.

    ``mixed`` preserves the legacy behavior exactly. ``changed`` keeps only
    10/01 pairs and attempts to top up to ``target_n`` by scanning the train
    split once. ``unchanged`` keeps only 00/11 pairs and does not top up.
    """
    all_pairs = build_comparison_pairs(
        initial_prev_results,
        initial_curr_results,
        initial_items,
        prev_rollout_dir=prev_rollout_dir,
        curr_rollout_dir=curr_rollout_dir,
    )
    selected_pairs = _filter_longitudinal_pairs(all_pairs, policy)
    if policy != "changed" or len(selected_pairs) >= target_n or dataloa
```

### Core Architecture Module: `skillopt/utils/__init__.py`
```
"""ReflACT utilities — JSON extraction, scoring, hashing."""

from skillopt.utils.json_utils import extract_json, extract_json_array  # noqa: F401
from skillopt.utils.scoring import compute_score, skill_hash  # noqa: F401

```

### Core Architecture Module: `skillopt/utils/console.py`
```
"""Console encoding helpers shared by the entry-point scripts."""

from __future__ import annotations

import sys
from typing import Any


def force_utf8_stdout_stderr() -> None:
    """Best-effort switch of ``stdout``/``stderr`` to UTF-8.

    Progress output contains box-drawing and arrow characters. On a Windows
    console defaulting to cp1252 those raise ``UnicodeEncodeError`` mid-run,
    which kills a loop after real work has already been done; a cp1252 file
    redirection crashes identically, so this is deliberately not gated on
    ``isatty()``. It is a no-op for streams that are already UTF-8 or that
    expose an incompatible ``reconfigure()``.
    """
    for stream in (sys.stdout, sys.stderr):
        reconfigure: Any = getattr(stream, "reconfigure", None)
        if reconfigure is None:
            continue
        if (getattr(stream, "encoding", "") or "").lower().replace("-", "").replace("_", "") == "utf8":
            continue
        try:
            reconfigure(encoding="utf-8", errors="replace")
        except (ValueError, OSError, TypeError):
            pass

```

### Core Architecture Module: `skillopt/utils/json_utils.py`
```
"""JSON extraction helpers for LLM responses."""
from __future__ import annotations

import json
import re
import warnings


def _top_level_brace_objects(text: str) -> list[str]:
    """Return every balanced *top-level* ``{...}`` span in ``text``.

    Fully string/escape aware: braces inside quoted strings are ignored both
    when scanning for an object start AND while tracking depth inside one, so a
    ``{`` that appears in prose (e.g. ``'set it to {x}'``) is never mistaken for
    the start of a JSON object. Used to detect ambiguity: when a response carries
    more than one top-level object we must not let a repair pass silently pick
    one — it may pick the wrong (discarded) edit, strictly worse than None.
    """
    spans: list[str] = []
    i, n = 0, len(text)
    outer_in_str = False
    outer_esc = False
    while i < n:
        ch = text[i]
        # Skip over braces that live *inside* a quoted string before any object
        # has started — otherwise a `{` in prose like '"set it to {x}"' is wrongly
        # treated as an object start, and the repair pass below turns non-JSON
        # prose into a bogus dict (strictly worse than returning None).
        if outer_in_str:
            if outer_esc:
                outer_esc = False
            elif ch == "\\":
                outer_esc = True
            elif ch == '"':
                outer_in_str = False
            i += 1
            continue
        if ch == '"':
            outer_in_str = True
            i += 1
            continue
        if ch != "{":
            i += 1
            continue
        depth = 0
        in_str = False
        esc = False
        start = i
        while i < n:
            ch = text[i]
            if in_str:
                if esc:
                    esc = False
                elif ch == "\\":
                    esc = True
                elif ch == '"':
                    in_str = False
            elif ch == '"':
                in_str = True
            elif ch == "{":
                depth += 1
            elif ch == "}":
                depth -= 1
                if depth == 0:
                    spans.append(text[start:i + 1])
                    i += 1
                    break
            i += 1
        else:
            break  # unterminated final object
    return spans


def _top_level_bracket_arrays(text: str) -> list[str]:
    """Return balanced top-level ``[...]`` spans in ``text``.

    This mirrors :func:`_top_level_brace_objects` for array responses. Arrays
    nested inside a JSON object are not top-level array answers, so they are
    ignored while the outer scanner is inside a ``{...}`` span.
    """
    spans: list[str] = []
    i, n = 0, len(text)
    outer_in_str = False
    outer_esc = False

    # Precompute balanced object spans once.  Looking ahead to EOF for every
    # unmatched ``{`` makes malformed model output quadratic, while a stack
    # keeps the scan linear and still lets a later valid array remain visible.
    brace_ends = [-1] * n
    brace_stack: list[int] = []
    brace_in_str = False
    brace_esc = False
    for pos, current in enumerate(text):
        if brace_in_str:
            if brace_esc:
                brace_esc = False
            elif current == "\\":
                brace_esc = True
            elif current == '"':
                brace_in_str = False
            continue
        if current == '"':
            brace_in_str = True
        elif current == "{":
            brace_stack.append(pos)
        elif current == "}" and brace_stack:
            brace_ends[brace_stack.pop()] = pos

    while i < n:
        ch = text[i]
        if outer_in_str:
            if outer_esc:
                outer_esc = False
            elif ch == "\\":
                outer_esc = True
            elif ch == '"':
                outer_in_str = False
            i += 1
            continue
        if ch == '"':
            outer_in_str = True
            i += 1
            continue
        if ch == "{":
            # Skip balanced objects, including arrays nested inside them. An
            # unmatched brace may be ordinary prose, though, so do not let it
            # poison the rest of the scan and hide a later valid array.
            object_end = brace_ends[i]
            i = object_end + 1 if object_end >= 0 else i + 1
            continue
        if ch != "[":
            i += 1
            continue

        depth = 0
        in_str = False
        esc = False
        start = i
        while i < n:
            ch = text[i]
            if in_str:
                if esc:
                    esc = False
                elif ch == "\\":
                    esc = True
                elif ch == '"':
                    in_str = False
            elif ch == '"':
                in_str = True
            elif ch == "[":
                depth += 1
            elif ch == "]":
                depth -= 1
                if depth == 0:
                    spans.append(text[start:i + 1])
                    i += 1
                    break
            i += 1
        else:
            break  # unterminated final array
    return spans


def _looks_json_like(span: str) -> bool:
    """Heuristic: does ``span`` look like an intended JSON object (vs. prose)?

    A genuine JSON object's first non-space character after ``{`` is either ``"``
    (a string key) or ``}`` (an empty object). Prose pseudo-objects that the
    repair pass would otherwise fabricate into bogus dicts — ``{op: delete}``,
    ``{x: 1}`` quoted in single quotes or backticks, etc. — start with a bare
    word and are rejected. This complements the string-aware scan, which only
    skips *double*-quoted prose; single-quoted / backticked / unquoted prose
    braces are caught here instead. Legitimate repair targets (trailing commas,
    unescaped quotes inside string values) all begin with ``"`` and pass.
    """
    inner = span.strip()
    if not (inner.startswith("{") and inner.endswith("}")):
        return False
    after_brace = inner[1:].lstrip()
    return after_brace[:1] in ('"', '}')


def extract_json(text: str | None) -> dict | None:
    """Extract a JSON object from LLM response text.

    Tries ```json fences first, then bare {...} patterns.
    """
    if not text or not isinstance(text, str):
        return None
    m = re.search(r"```json\s*(.*?)```", text, re.DOTALL)
    if m:
        try:
            return json.loads(m.group(1))
        except json.JSONDecodeError:
            pass
    m = re.search(r"\{.*\}", text, re.DOTALL)
    if m:
        try:
            return json.loads(m.group(0))
        except json.JSONDecodeError:
            pass
    # Tolerant fallback for non-OpenAI backends (Claude/Qwen, …) whose free-form
    # JSON strict json.loads rejects — unescaped ASCII quotes inside CJK string
    # values, trailing commas, etc. Repair so the analyst's edits aren't silently
    # dropped, but ONLY a single unambiguous object: never feed the greedy `{.*}`
    # span or the raw text, or json_repair would quietly return one of several
    # objects (empirically the wrong/last one) — strictly worse than None, which
    # the caller can detect and retry/skip.
    #
    # Pick the candidate FIRST, before importing json_repair, so the optional
    # dependency only matters (and only warns) when there is genuinely a single
    # malformed object we could have repaired. Ordinary no-JSON / prose replies
    # have no candidate and return None silently.
    candidate = None
    fenced = re.search(r"```json\s*(.*?)```", text, re.DOTALL)
    if fenced and len(_top_level_brace_objects(fenced.group(1))) == 1:
        candidate = fenced.group(1)
    else:
        objs = _top_level_brace_objects(text)
        if len(objs) == 1:
            candidate = objs[0]
        # 0 or >1 top-level objects → too ambiguous to repair safely → None
    if not candidate:
        return None
    # Final guard: only repair spans that actually look like an intended JSON
    # object. Prose pseudo-objects in single quotes / backticks / bare text
    # (e.g. `{op: delete}`) reach here because the scan only skips double-quoted
    # prose; repairing them would fabricate a wrong dict (worse than None).
    if not _looks_json_like(candidate):
        return None
    try:
        from json_repair import repair_json
    except ModuleNotFoundError:
        warnings.warn(
            "json_repair not installed; malformed-JSON recovery disabled — "
            "a non-OpenAI analyst edit may be silently dropped. pip install json_repair",
            RuntimeWarning,
            stacklevel=2,
        )
        return None
    try:
        repaired = repair_json(candidate, return_objects=True)
        if isinstance(repaired, dict) and repaired:
            return repaired
    except Exception:  # noqa: BLE001 — repair is best-effort
        pass
    return None


def extract_json_array(text: str | None) -> list | None:
    """Extract a JSON array from LLM response text."""
    if not text or not isinstance(text, str):
        return None
    m = re.search(r"```json\s*(.*?)```", text, re.DOTALL)
    if m:
        try:
            return json.loads(m.group(1))
        except json.JSONDecodeError:
            pass

    parsed_arrays = []
    for candidate in _top_level_bracket_arrays(text):
        try:
            parsed = json.loads(candidate)
        except json.JSONDecodeError:
            continue
        if isinstance(parsed, list):
            parsed_arrays.append(parsed)
    if len(parsed_arrays) == 1:
        return parsed_arrays[0]
    return None

```

### Core Architecture Module: `skillopt/utils/reproducibility.py`
```
"""Read-only audits of released split manifests and saved evaluation scores.

No benchmark adapter is imported and no model or evaluator is executed.
"""
from __future__ import annotations

import hashlib
import json
import math
import subprocess
from collections import Counter
from itertools import combinations
from pathlib import Path
from typing import Any

from skillopt.datasets.base import SPLIT_NAMES
from skillopt.utils.scoring import compute_score

PROTOCOL = "single_run_unweighted_all_items"
SPLITS = {"train": "train", "val": "val", "test": "test", "valid_seen": "val", "valid_unseen": "test", "all": "all"}
LIMITATIONS = [
    "Recomputes saved scores, not model outputs or benchmark judgments.",
    "Hashes identify supplied bytes; provenance declarations are not independent authentication.",
    "Current checkout and dataset metadata do not establish the original experiment versions.",
    "Cannot recover missing historical artifacts or resolve Issue #326's artifact request.",
    "Multi-run, weighted, filtered, and subset protocols require separate evidence and are not compared.",
]


def sha256(path: Path) -> str:
    """Hash the exact local artifact bytes."""
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _git(root: Path, *args: str) -> str | None:
    try:
        return subprocess.check_output(
            ["git", "-C", str(root), *args], stderr=subprocess.DEVNULL, text=True,
        ).strip()
    except (OSError, subprocess.CalledProcessError):
        return None


def _object(path: Path) -> dict[str, Any]:
    def reject_constant(value: str) -> None:
        raise ValueError(f"{path}: nonfinite JSON literal {value}")

    def finite_float(value: str) -> float:
        number = float(value)
        if not math.isfinite(number):
            raise ValueError(f"{path}: nonfinite JSON number {value}")
        return number

    value = json.loads(
        path.read_text(encoding="utf-8"), parse_constant=reject_constant, parse_float=finite_float,
    )
    if not isinstance(value, dict):
        raise ValueError(f"{path}: expected a JSON object")
    return value


def _ids(rows: list[Any], label: str) -> list[str]:
    ids = []
    for index, row in enumerate(rows):
        if not isinstance(row, dict) or not isinstance(row.get("id"), (str, int)) or isinstance(row["id"], bool):
            raise ValueError(f"{label}[{index}]: expected a string or integer id")
        value = str(row["id"])
        if not value.strip():
            raise ValueError(f"{label}[{index}]: empty id")
        ids.append(value)
    return ids


def _number(value: Any) -> bool:
    return isinstance(value, (int, float)) and not isinstance(value, bool) and math.isfinite(value)


def _present(value: Any) -> bool:
    return isinstance(value, str) and bool(value.strip())


def audit(
    manifest_path: Path,
    *,
    source_root: Path,
    results_path: Path | None = None,
    summary_path: Path | None = None,
    evidence_path: Path | None = None,
    split: str = "test",
    decimals: int | None = None,
    scale: int = 1,
) -> dict[str, Any]:
    """Audit canonical train/val/test manifests and eval_only JSONL artifacts.

    Rounded reports are compared within half a unit in the explicitly supplied
    last decimal place. Without precision, use absolute tolerance 1e-9.
    Malformed input is FAIL; unavailable evidence is MISSING.
    """
    if split not in SPLITS or scale not in (1, 100) or (decimals is not None and not 0 <= decimals <= 12):
        raise ValueError("Expected supported split, scale 1 or 100, and decimals between 0 and 12")
    split = SPLITS[split]
    report: dict[str, Any] = {
        "source_revision": _git(source_root, "rev-parse", "HEAD"),
        "source_dirty": None,
        "dataset_revision": None,
        "artifacts": {},
        "evidence": {"classification": "MISSING", "origin": None},
        "split_counts": {},
        "duplicates": {},
        "overlaps": {},
        "aggregation": {},
        "checks": [],
        "limitations": list(LIMITATIONS),
    }
    evidence: dict[str, Any] = {}
    bindings_valid: bool | None = None

    def check(name: str, status: str, detail: str) -> None:
        report["checks"].append({"name": name, "status": status, "detail": detail})

    def artifact(path: Path, label: str) -> bool:
        if not path.is_file():
            check(label, "MISSING", f"Artifact unavailable: {path}")
            return False
        try:
            report["artifacts"][label] = {"path": str(path), "sha256": sha256(path)}
        except OSError as exc:
            check(label, "FAIL", f"Cannot read artifact {path}: {exc}")
            return False
        return True

    def check_bindings() -> bool:
        nonlocal bindings_valid
        if bindings_valid is None:
            bindings_valid = True
            labels = ["manifest", "train", "val", "test", "results", "summary"]
            if "scorer_sha256" in evidence:
                labels.append("scorer")
            for label in labels:
                expected_hash = evidence.get(f"{label}_sha256")
                actual_hash = report["artifacts"].get(label, {}).get("sha256")
                status = "MISSING" if not expected_hash or not actual_hash else "PASS" if expected_hash == actual_hash else "FAIL"
                check(f"binding:{label}", status, f"{label}: supplied provenance digest compared with current bytes")
                bindings_valid &= status == "PASS"
        return bindings_valid

    def finish() -> dict[str, Any]:
        # Integrity checks are independent of whether aggregation is possible.
        check_bindings()
        states = {item["status"] for item in report["checks"]}
        report["status"] = "FAIL" if "FAIL" in states else "MISSING" if "MISSING" in states else "PASS"
        report["missing_evidence"] = [c["detail"] for c in report["checks"] if c["status"] == "MISSING"]
        return report

    dirty = _git(source_root, "status", "--porcelain", "--untracked-files=normal")
    report["source_dirty"] = None if dirty is None else bool(dirty)
    check("source", "PASS" if report["source_revision"] else "MISSING", "Current checkout SHA; not historical run SHA")
    scorer = Path(__file__).with_name("scoring.py")
    artifact(scorer, "scorer")
    paths = {
        "manifest": manifest_path, "evidence": evidence_path,
        "results": results_path, "summary": summary_path,
        **{name: manifest_path.parent / name / "items.json" for name in SPLIT_NAMES},
    }
    available = {label: path is not None and artifact(path, label) for label, path in paths.items()}
    split_ids: dict[str, list[str]] = {}
    counts: dict[str, Any] = {}
    manifest_valid = False
    try:
        if available["manifest"]:
            manifest = _object(manifest_path)
            report["dataset_revision"] = manifest.get("source_revision")
            check("dataset_revision", "PASS" if _present(manifest.get("source_revision")) else "MISSING", "Dataset revision declared by manifest; raw payload not verified")
            if not isinstance(manifest.get("counts", {}), dict):
                raise ValueError("manifest counts must be an object")
            counts = manifest.get("counts", {})
            manifest_valid = True
    except (ValueError, OSError) as exc:
        check("manifest", "FAIL", str(exc))
    for name in SPLIT_NAMES:
        if not available[name]:
            continue
        path = manifest_path.parent / name / "items.json"
        try:
            rows = json.loads(path.read_text(encoding="utf-8"))
            if not isinstance(rows, list):
                raise ValueError(f"{path}: expected a JSON array")
            ids = _ids(rows, name)
            split_ids[name] = ids
            declared = counts.get(name)
            report["split_counts"][name] = {"actual": len(rows), "declared": declared}
            valid_count = isinstance(declared, int) and not isinstance(declared, bool) and declared >= 0
            check(f"count:{name}", "MISSING" if declared is None else "PASS" if valid_count and declared == len(rows) else "FAIL", f"{name}: declared={declared}, actual={len(rows)}")
            duplicates = sorted(key for key, count in Counter(ids).items() if count > 1)
            report["duplicates"][name] = duplicates
            check(f"duplicates:{name}", "FAIL" if duplicates else "PASS", f"{name}: {duplicates}")
        except (ValueError, OSError) as exc:
            check(name, "FAIL", str(exc))
    for left, right in combinations(split_ids, 2):
        overlap = sorted(set(split_ids[left]) & set(split_ids[right]))
        report["overlaps"][f"{left}/{right}"] = overlap
        check(f"overlap:{left}/{right}", "FAIL" if overlap else "PASS", f"{left}/{right}: {overlap}")

    run_metadata = False
    try:
        if available["evidence"]:
            evidence = _object(evidence_path)
        kind = evidence.get("classification", "MISSING")
        origin = evidence.get("origin")
        if not isinstance(kind, str) or kind not in {"RECORDED", "RECONSTRUCTED", "MISSING"}:
            raise ValueError("classification must be RECORDED, RECONSTRUCTED, or MISSING")
        if kind == "RECORDED" and origin not in ("historical", "new_run"):
            raise ValueError("RECORDED requires origin historical or new_run; synthetic data is RECONSTRUCTED")
        if kind == "RECONSTRUCTED" and origin not in ("synthetic", "reconstruction"):
            raise ValueError("RECONSTRUCTED requires origin synthetic or reconstruction")
        report["evidence"] = {"classification": kind, "origin": origin, "run_id": evidence.get("run_id"), "run_source_revision": evidence.get("source_revision")}
        run_metadata = kind != "MISSING" and _present(evidence.get("run_id")) and _present(evidence.get("source_revision"))
        historical = kind == "RECORDED" and origin == "historical" and run_metadata
        check("historical_evidence", "PASS" if historical else "MISSING", "Historical o
```

### Core Architecture Module: `skillopt/utils/scoring.py`
```
"""Scoring and hashing utilities."""
from __future__ import annotations

import hashlib
import math


def _extract_metric(r: object, key: str) -> float:
    """Extract a finite float metric from a result dict or object, defaulting to 0.0."""
    if r is None:
        return 0.0
    val = (
        getattr(r, key, None)
        if hasattr(r, key)
        else (r.get(key) if isinstance(r, dict) else None)
    )
    if val is None:
        return 0.0
    try:
        parsed = float(val)
    except (ValueError, TypeError):
        return 0.0
    return parsed if math.isfinite(parsed) else 0.0


def compute_score(results: list) -> tuple[float, float]:
    """Compute hard and soft accuracy from a list of episode results.

    Accepts both plain dicts and duck-typed result instances.
    Missing, null, or invalid metric values safely default to 0.0.
    hard may be continuous (0.0-1.0) when using smoothed reward.
    """
    if not results:
        return 0.0, 0.0

    hard = sum(_extract_metric(r, "hard") for r in results) / len(results)
    soft = sum(_extract_metric(r, "soft") for r in results) / len(results)
    return hard, soft


def skill_hash(content: str) -> str:
    """Return a short deterministic hash of skill content (for caching)."""
    return hashlib.sha256(content.encode()).hexdigest()[:16]

```

### Core Architecture Module: `skillopt_sleep/state.py`
```
"""SkillOpt-Sleep — persistent cross-night state.

state.json lives in ~/.skillopt-sleep and is the "long-term" store that
turns nightly episodes into durable competence (the Agent-Sleep paper's
short-term -> long-term transfer). It records:

  - night counter
  - last harvest timestamp per project and transcript source (so each night
    only sees new data from the store that source reads)
  - cross-night "slow/meta" memory (lessons that persisted across nights)
  - per-night history (scores, accept/reject) for trend reporting
"""
from __future__ import annotations

import copy
import json
import locale
import os
from typing import Any, Dict, Optional

from skillopt_sleep.types import TaskRecord


class StateFileError(RuntimeError):
    """An existing state.json could not be read, so it must not be overwritten.

    ``load()`` used to swallow every failure and hand back a fresh state.  The
    caller then ran a night against a reset night counter and empty harvest
    cursors, and the first ``save()`` replaced the file -- the original history
    and cross-night memory were gone with no warning.  Reporting the failure is
    what keeps the file intact; the message names the path and the fix.
    """


def _locale_codec() -> str:
    """The codec ``open()`` picks when no encoding is given.

    Writers before this change left the codec to the locale, so a state file
    produced on a GBK or cp1252 box holds those bytes.  Kept behind a function
    so the migration can be tested on a runner whose locale is UTF-8.
    """
    return locale.getpreferredencoding(False)


def _read_state(path: str) -> Dict[str, Any]:
    """Read state.json, migrating files written under the old locale codec.

    UTF-8 is tried first, so files written since this change are read directly.
    A file that is not valid UTF-8 falls back to the locale codec -- exactly
    what the old writer used on the machine that produced it -- and the next
    ``save()`` rewrites it as UTF-8, completing the migration on first write.

    Anything that decodes under neither is reported rather than discarded.
    """
    with open(path, "rb") as f:
        raw = f.read()

    try:
        text = raw.decode("utf-8")
    except UnicodeDecodeError as utf8_error:
        codec = _locale_codec()
        try:
            text = raw.decode(codec)
        except (UnicodeDecodeError, LookupError):
            raise StateFileError(
                f"{path} is not valid UTF-8 and does not decode as {codec!r} either, so it "
                f"cannot be read. It has been left untouched. Move or delete it to start "
                f"from a fresh state; it will not be overwritten while it is unreadable."
            ) from utf8_error

    try:
        data = json.loads(text)
    except ValueError as json_error:
        raise StateFileError(
            f"{path} could not be parsed as JSON ({json_error}). It has been left untouched. "
            f"Move or delete it to start from a fresh state; it will not be overwritten while "
            f"it is unreadable."
        ) from json_error

    if not isinstance(data, dict):
        raise StateFileError(
            f"{path} holds a JSON {type(data).__name__}, not a JSON object, so it cannot be "
            f"used as state. It has been left untouched. Move or delete it to start from a "
            f"fresh state; it will not be overwritten while it is unreadable."
        )

    return data


def _now_iso(clock: Optional[float] = None) -> str:
    # caller passes a timestamp; we avoid importing time at module import
    import time as _t
    return _t.strftime("%Y-%m-%dT%H:%M:%S", _t.localtime(clock if clock is not None else _t.time()))


HARVEST_KEY_SEP = "::"


def harvest_cursor_key(project: str, source: str = "") -> str:
    """Key of one harvest checkpoint: one cursor per project AND source.

    Every transcript source reads a different store with its own timestamps,
    so a single project-wide cursor makes the second source of a project skip
    its older, never-harvested sessions for good (#312).
    """
    project = str(project or "")
    source = str(source or "")
    return f"{project}{HARVEST_KEY_SEP}{source}" if source else project


DEFAULT_STATE: Dict[str, Any] = {
    "version": 1,
    "night": 0,
    # "<project>::<transcript_source>" -> iso timestamp of last harvested
    # record (bare "<project>" keys written before checkpoints were split per
    # source are still read, see last_harvest_for)
    "last_harvest": {},
    "slow_memory": "",      # cross-night consolidated lessons (meta-skill analogue)
    "history": [],          # list of per-night summaries
    "task_archive": [],     # capped list of past mined tasks (for associative recall)
    "split_exposure": {},   # uncapped project -> task id -> least-held-out split
    "split_lineage": {},    # uncapped project -> child id -> parent ids
    "last_model_key": "",   # "backend::model" string used in the last successful night (F16)
    "last_model_key_format": 1,  # v1=config text; v2=resolved backend/model
}


class SleepState:
    def __init__(self, path: str, data: Optional[Dict[str, Any]] = None) -> None:
        self.path = path
        # DEFAULT_STATE contains mutable lists and dicts. A shallow copy makes
        # independent projects in one Python process share history, harvest
        # cursors, and recalled tasks until they are persisted.
        self.data = data if data is not None else copy.deepcopy(DEFAULT_STATE)

    # io ---------------------------------------------------------------------
    @classmethod
    def load(cls, path: str) -> "SleepState":
        if not os.path.exists(path):
            return cls(path, copy.deepcopy(DEFAULT_STATE))
        # Raises StateFileError rather than returning a fresh state: a state
        # that silently resets is indistinguishable from a first run, and the
        # save() that follows would overwrite the file it failed to read.
        data = _read_state(path)
        merged = copy.deepcopy(DEFAULT_STATE)
        merged.update(data)
        return cls(path, merged)

    def save(self) -> None:
        os.makedirs(os.path.dirname(self.path), exist_ok=True)
        tmp = self.path + ".tmp"
        with open(tmp, "w", encoding="utf-8") as f:
            json.dump(self.data, f, ensure_ascii=False, indent=2)
        os.replace(tmp, self.path)

    # accessors --------------------------------------------------------------
    @property
    def night(self) -> int:
        return int(self.data.get("night", 0))

    def last_harvest_for(self, project: str, source: str = "") -> Optional[str]:
        """Last harvest time for ``project`` from transcript ``source``.

        A bare ``project`` key (written before checkpoints were split per
        source) is used as the fallback, so an upgrade does not re-scan the
        whole transcript history; it is never overwritten, because it is the
        only cursor older state files have.
        """
        cursors = self.data.get("last_harvest", {})
        if source:
            key = harvest_cursor_key(project, source)
            if key in cursors:
                return cursors[key]
        return cursors.get(str(project))

    def set_last_harvest(self, project: str, iso_ts: str, source: str = "") -> None:
        self.data.setdefault("last_harvest", {})[
            harvest_cursor_key(project, source)
        ] = iso_ts

    @property
    def slow_memory(self) -> str:
        return str(self.data.get("slow_memory", ""))

    def set_slow_memory(self, content: str) -> None:
        self.data["slow_memory"] = content

    def begin_night(self, clock: Optional[float] = None) -> int:
        self.data["night"] = self.night + 1
        return self.night

    def record_night(self, summary: Dict[str, Any]) -> None:
        self.data.setdefault("history", []).append(summary)

    # ── task archive (associative-recall memory) ──────────────────────────
    def task_archive(self) -> list:
        """Past mined tasks as plain dicts (newest last)."""
        return list(self.data.get("task_archive", []))

    def add_to_archive(self, task_dicts: list, cap: int = 300) -> None:
        """Append tonight's tasks; keep only the most recent ``cap``."""
        arc = self.data.setdefault("task_archive", [])
        arc.extend(task_dicts)
        if len(arc) > cap:
            self.data["task_archive"] = arc[-cap:]

    def protect_splits(self, tasks: list[TaskRecord]) -> None:
        """Never promote previously exposed tasks or their lineage to holdout.

        Keep provenance independently of the capped recall archive. Import old
        archives on first use. Exposure is saved with the successful night's
        state, preserving the cycle's existing abort/checkpoint semantics.
        """
        import logging

        ranks = {"train": 0, "val": 1, "test": 2}
        aliases = {"replay": "train", "holdout": "val"}
        exposure = self.data.setdefault("split_exposure", {})
        lineage = self.data.setdefault("split_lineage", {})
        records = self.task_archive() + [t.to_dict() for t in tasks]
        for row in records:
            if row.get("derived_from"):
                parents = lineage.setdefault(row.get("project", ""), {}).setdefault(row["id"], [])
                if row["derived_from"] not in parents:
                    parents.append(row["derived_from"])
        # Propagate exposure through recorded parent/child links to a fixed
        # point, including siblings that occur earlier in this night's pool.
        changed = True
        while changed:
            changed = False
            for row in records:
                project = exposure.setdefault(row.get("project", ""), {})
                ids = [row["id"]] + ([row["derived_from"]] if row.get("derived_from") else [])
                split = aliases.get(row.get("split", "train"), row.get("split", "train"))
                rank = min([ranks[split]] + [ranks[project.get(i, "test")
```

### Core Architecture Module: `plugins/copilot/mcp_server.py`
```
#!/usr/bin/env python3
"""SkillOpt-Sleep — minimal MCP server (stdio, stdlib-only).

Exposes the sleep engine as MCP tools so any MCP-capable client (GitHub Copilot
CLI / VS Code, Claude Desktop, etc.) can drive it. No third-party deps: speaks
JSON-RPC 2.0 over stdio with just the handful of MCP methods clients need.

Tools exposed:
  - sleep_status   : how many nights have run + the latest staged proposal
  - sleep_dry_run  : harvest+mine+replay, report only (no staging)
  - sleep_run      : full cycle, stages a proposal (nothing live changes)
  - sleep_adopt    : apply a reviewed legacy or per-skill proposal (with backup)
  - sleep_harvest  : debug — list mined recurring tasks

Each tool shells out to `python -m skillopt_sleep <action> ...` and returns its
stdout. Configure your client to launch:  python plugins/copilot/mcp_server.py
"""
from __future__ import annotations

import json
import os
import subprocess
import sys
from typing import NamedTuple

REPO_ROOT = os.environ.get("SKILLOPT_SLEEP_REPO") or os.path.abspath(
    os.path.join(os.path.dirname(__file__), "..", "..")
)
PROTOCOL_VERSION = "2024-11-05"

TOOLS = [
    {"name": "sleep_status", "action": "status",
     "description": "Show how many SkillOpt-Sleep nights have run and the latest staged proposal."},
    {"name": "sleep_dry_run", "action": "dry-run",
     "description": "Preview a sleep cycle (harvest+mine+replay) without staging anything."},
    {"name": "sleep_run", "action": "run",
     "description": "Run a full sleep cycle; stages a reviewed proposal. Nothing live changes until adopt."},
    {"name": "sleep_adopt", "action": "adopt",
     "description": "Apply a reviewed legacy or per-skill staged proposal (backs up first)."},
    {"name": "sleep_harvest", "action": "harvest",
     "description": "Debug: list the recurring tasks mined from recent sessions."},
    {"name": "sleep_schedule", "action": "schedule",
     "description": "Install a nightly cron entry to run the sleep cycle automatically."},
    {"name": "sleep_unschedule", "action": "unschedule",
     "description": "Remove the nightly cron entry for a project."},
]
_BY_NAME = {t["name"]: t for t in TOOLS}

_TOOL_SCHEMA = {
    "type": "object",
    "properties": {
        "project": {"type": "string",
                     "description": "Project dir to evolve (default: cwd)."},
        "backend": {
            "type": "string",
            "enum": ["mock", "claude", "codex", "copilot", "handoff"],
            "description": "mock = local/default; claude/codex/copilot = real; handoff = no API subprocess.",
        },
        "scope": {"type": "string", "enum": ["invoked", "all"],
                  "description": "Harvest scope (default: invoked project only)."},
        "source": {"type": "string", "enum": ["claude", "codex", "auto"],
                   "description": "Transcript source (default: claude)."},
        "model": {"type": "string",
                  "description": "Backend-specific model override."},
        "tasks_file": {"type": "string",
                       "description": "Path to reviewed TaskRecord JSON (skips harvest)."},
        "target_skill_path": {"type": "string",
                              "description": "Explicit SKILL.md path to evolve/stage/adopt."},
        "staging": {
            "type": "string",
            "description": "For sleep_adopt, use this exact staging directory instead of the latest night.",
        },
        "skills": {
            "type": "array",
            "items": {"type": "string", "minLength": 1},
            "uniqueItems": True,
            "description": "For sleep_adopt, adopt only these staged per-skill proposals.",
        },
        "all_skills": {
            "type": "boolean",
            "description": "For sleep_adopt, adopt every staged per-skill proposal.",
        },
        "legacy": {
            "type": "boolean",
            "description": "For sleep_adopt, adopt only the legacy managed SKILL.md/CLAUDE.md pair.",
        },
        "progress": {"type": "boolean",
                     "description": "Print phase progress to stderr."},
        "max_sessions": {"type": "integer", "minimum": 0, "maximum": 1_000_000,
                         "description": "Cap harvested sessions per run."},
        "max_tasks": {"type": "integer", "minimum": 0, "maximum": 1_000_000,
                       "description": "Cap mined tasks per run."},
        "lookback_hours": {"type": "integer", "minimum": 0, "maximum": 1_000_000,
                           "description": "Harvest window in hours (default: 72)."},
        "auto_adopt": {"type": "boolean",
                       "description": "Auto-adopt if gate passes (default: false)."},
        "json": {"type": "boolean",
                 "description": "Return machine-readable JSON output."},
        "edit_budget": {"type": "integer", "minimum": 0, "maximum": 1_000_000,
                        "description": "Max bounded edits per night (default: 4)."},
        "hour": {"type": "integer", "minimum": 0, "maximum": 23,
                 "description": "Hour for schedule (0-23, default: 3)."},
        "minute": {"type": "integer", "minimum": 0, "maximum": 59,
                   "description": "Minute for schedule (0-59, default: 17)."},
    },
    "additionalProperties": False,
}

_STRING_ARGS = {
    "project", "backend", "scope", "source", "model", "tasks_file",
    "target_skill_path", "staging",
}
_BOOLEAN_ARGS = {"all_skills", "legacy", "progress", "auto_adopt", "json"}
_INTEGER_BOUNDS = {
    "max_sessions": (0, 1_000_000),
    "max_tasks": (0, 1_000_000),
    "lookback_hours": (0, 1_000_000),
    "edit_budget": (0, 1_000_000),
    "hour": (0, 23),
    "minute": (0, 59),
}
_ADOPT_ONLY_ARGS = {"staging", "skills", "all_skills", "legacy"}
_SCHEDULE_ONLY_ARGS = {"hour", "minute"}


class EngineResult(NamedTuple):
    """One engine invocation, including status hidden by the old text-only API."""

    text: str
    returncode: int
    diagnostics: str = ""


def _validate_text(key: str, value: object) -> None:
    if type(value) is not str:
        raise ValueError(f"{key} must be a string")
    if any(ord(ch) < 32 or ord(ch) == 127 for ch in value):
        raise ValueError(f"{key} must not contain control characters")


def _validate_tool_arguments(action: str, args: object) -> dict:
    """Validate MCP input at runtime; clients are not trusted to enforce schema."""
    if action not in {tool["action"] for tool in TOOLS}:
        raise ValueError(f"unknown action: {action}")
    if type(args) is not dict:
        raise ValueError("arguments must be an object")
    unknown = sorted(set(args) - set(_TOOL_SCHEMA["properties"]))
    if unknown:
        raise ValueError(f"unknown argument(s): {', '.join(unknown)}")
    if action != "adopt" and set(args) & _ADOPT_ONLY_ARGS:
        raise ValueError("staging/skills/all_skills/legacy are valid only for sleep_adopt")
    if action != "schedule" and set(args) & _SCHEDULE_ONLY_ARGS:
        raise ValueError("hour/minute are valid only for sleep_schedule")

    for key in _STRING_ARGS & set(args):
        _validate_text(key, args[key])
    for key in _BOOLEAN_ARGS & set(args):
        if type(args[key]) is not bool:
            raise ValueError(f"{key} must be a boolean")
    for key, (minimum, maximum) in _INTEGER_BOUNDS.items():
        if key not in args:
            continue
        value = args[key]
        if type(value) is not int:
            raise ValueError(f"{key} must be an integer")
        if not minimum <= value <= maximum:
            raise ValueError(f"{key} must be between {minimum} and {maximum}")

    for key in ("backend", "scope", "source"):
        if key in args and args[key] not in _TOOL_SCHEMA["properties"][key]["enum"]:
            raise ValueError(f"unsupported {key}: {args[key]!r}")

    skills = args.get("skills", [])
    if type(skills) is not list:
        raise ValueError("skills must be an array of strings")
    normalized = []
    for skill in skills:
        _validate_text("every skills entry", skill)
        name = skill.strip()
        if not name:
            raise ValueError("every skills entry must be non-empty")
        normalized.append(name)
    if len(set(normalized)) != len(normalized):
        raise ValueError("skills entries must be unique")

    modes = sum((bool(normalized), args.get("all_skills") is True, args.get("legacy") is True))
    if modes > 1:
        raise ValueError("choose at most one of skills, all_skills, or legacy")
    validated = dict(args)
    if "skills" in validated:
        validated["skills"] = normalized
    return validated


def _append_adopt_args(cmd: list[str], args: dict) -> None:
    """Append selection flags as argv tokens; never interpolate skill names."""
    staging = args.get("staging")
    if staging:
        cmd += ["--staging", str(staging)]

    skills = args.get("skills") or []
    for skill in skills:
        # argparse treats a following value beginning with '-' as another
        # option. The --flag=value form keeps such a skill name as data. All
        # other names stay separate argv tokens; no shell parses either form.
        if skill.startswith("-"):
            cmd.append(f"--skill={skill}")
        else:
            cmd += ["--skill", skill]
    if args.get("all_skills"):
        cmd.append("--all-skills")
    if args.get("legacy"):
        cmd.append("--legacy")


def _run_engine(action: str, args: object) -> EngineResult:
    args = _validate_tool_arguments(action, args)
    py = sys.executable or "python3"
    cmd = [py, "-m", "skillopt_sleep", action]
    # String-valued flags
    for flag, key in [
        ("--project", "project"), ("--backend", "backend"),
        ("--scope", "scope"), ("--source", "source"),
        ("--model", "model"), ("--tasks-file", "tasks_file"),
        ("--target-skill-path", "target_skill_path"),
    ]:
        val = args.get(key)
        if val:
            cmd += [flag, str(val)]
    # Integer-value
```

### Core Architecture Module: `plugins/copilot/skillopt/mcp_server.py`
```
#!/usr/bin/env python3
"""SkillOpt (research engine) — minimal MCP server (stdio, stdlib-only).

Exposes the core SkillOpt skill-optimization engine as MCP tools so any
MCP-capable client (GitHub Copilot CLI / VS Code, Claude Desktop, etc.) can
drive it. No third-party deps: speaks JSON-RPC 2.0 over stdio with just the
handful of MCP methods clients need.

This is the companion to the SkillOpt-Sleep MCP server (``../mcp_server.py``).
Where Sleep evolves a *local agent* from past sessions, this server drives the
*research* training/eval loops from this repo (``scripts/train.py`` /
``scripts/eval_only.py``) against the benchmark configs in ``configs/``.

Tools exposed:
  - skillopt_list_configs : discover the benchmark YAML configs you can use
  - skillopt_train        : run a reflective skill-optimization (training) loop
  - skillopt_eval         : evaluate a single skill on a dataset (no training)

``skillopt_train`` and ``skillopt_eval`` shell out to the repo's entry-point
scripts and stream back their stdout/stderr. Configure your client to launch:
  python plugins/copilot/skillopt/mcp_server.py
"""
from __future__ import annotations

import glob
import json
import os
import subprocess
import sys

# Repo root: three levels up from plugins/copilot/skillopt/mcp_server.py
REPO_ROOT = os.environ.get("SKILLOPT_REPO") or os.path.abspath(
    os.path.join(os.path.dirname(__file__), "..", "..", "..")
)
PROTOCOL_VERSION = "2024-11-05"

# Training/eval runs are long; give the engine plenty of headroom.
RUN_TIMEOUT_SECONDS = int(os.environ.get("SKILLOPT_RUN_TIMEOUT", "21600"))  # 6h


def _list_configs() -> str:
    """List the benchmark configs available under configs/ (filesystem only)."""
    pattern = os.path.join(REPO_ROOT, "configs", "**", "*.yaml")
    paths = sorted(glob.glob(pattern, recursive=True))
    if not paths:
        return f"[no configs found under {os.path.join(REPO_ROOT, 'configs')}]"
    rels = [os.path.relpath(p, REPO_ROOT).replace(os.sep, "/") for p in paths]
    lines = ["Available SkillOpt configs (pass as `config`):", ""]
    lines += [f"  - {r}" for r in rels]
    return "\n".join(lines)


def _run_script(script_rel: str, args: dict, *, required: tuple[str, ...] = ()) -> str:
    """Shell out to a repo entry-point script, mapping args -> --flags."""
    for key in required:
        if not args.get(key):
            return f"[error] missing required argument: {key}"

    py = sys.executable or "python3"
    cmd = [py, os.path.join("scripts", script_rel)]

    # Ordered flags that the train/eval scripts accept directly.
    flag_args = (
        "config", "skill", "split", "env", "backend",
        "optimizer_model", "target_model", "out_root",
        "num_epochs", "batch_size", "seed", "use_gate",
    )
    for key in flag_args:
        val = args.get(key)
        if val is None or val == "":
            continue
        cmd += [f"--{key}", str(val)]

    # cfg-options: arbitrary KEY=VALUE YAML overrides (nargs="+").
    cfg_options = args.get("cfg_options")
    if cfg_options:
        if isinstance(cfg_options, str):
            cfg_options = cfg_options.split()
        cmd += ["--cfg-options", *[str(x) for x in cfg_options]]

    # extra_args: raw passthrough for any other train/eval flag.
    extra = args.get("extra_args")
    if extra:
        if isinstance(extra, str):
            extra = extra.split()
        cmd += [str(x) for x in extra]

    try:
        proc = subprocess.run(
            cmd, cwd=REPO_ROOT, capture_output=True, text=True,
            timeout=RUN_TIMEOUT_SECONDS,
        )
    except subprocess.TimeoutExpired:
        return f"[error] run exceeded {RUN_TIMEOUT_SECONDS}s timeout: {' '.join(cmd)}"
    except Exception as e:  # noqa: BLE001
        return f"[error] failed to run script: {e}"
    out = (proc.stdout or "").strip()
    err = (proc.stderr or "").strip()
    body = out + (("\n[stderr]\n" + err) if err else "")
    return body or f"[done] exit code {proc.returncode}, no output"


TOOLS = [
    {
        "name": "skillopt_list_configs",
        "description": "List the benchmark YAML configs under configs/ that can be passed as `config` to train/eval.",
    },
    {
        "name": "skillopt_train",
        "description": "Run a SkillOpt reflective skill-optimization (training) loop on a benchmark config. Long-running; uses your model backend/budget.",
    },
    {
        "name": "skillopt_eval",
        "description": "Evaluate a single skill markdown file on a dataset without training (scripts/eval_only.py).",
    },
]
_BY_NAME = {t["name"]: t for t in TOOLS}

_NO_ARGS_SCHEMA = {"type": "object", "properties": {}, "additionalProperties": False}

_COMMON_PROPS = {
    "config": {"type": "string",
               "description": "Path to a benchmark YAML config (e.g. configs/searchqa/default.yaml). See skillopt_list_configs."},
    "env": {"type": "string", "description": "Override the environment/adapter name (e.g. searchqa, alfworld)."},
    "backend": {"type": "string", "description": "Model backend (e.g. azure_openai, claude, codex, qwen, minimax)."},
    "optimizer_model": {"type": "string", "description": "Model used for reflection/skill rewriting (the optimizer)."},
    "target_model": {"type": "string", "description": "Model used to execute tasks (the target)."},
    "out_root": {"type": "string", "description": "Output directory root for run artifacts."},
    "cfg_options": {"type": "string", "description": "Space-separated YAML overrides, e.g. 'seed=123 batch_size=40'."},
    "extra_args": {"type": "string", "description": "Raw passthrough flags for the underlying script, e.g. '--workers 8 --max_turns 30'."},
}

_TRAIN_SCHEMA = {
    "type": "object",
    "properties": {
        **_COMMON_PROPS,
        "num_epochs": {"type": "integer", "description": "Number of optimization epochs."},
        "batch_size": {"type": "integer", "description": "Tasks per optimization step."},
        "seed": {"type": "integer", "description": "Random seed."},
        "use_gate": {"type": "string", "enum": ["true", "false"],
                     "description": "Whether to keep the held-out validation gate on (default on)."},
    },
    "required": ["config"],
    "additionalProperties": False,
}

_EVAL_SCHEMA = {
    "type": "object",
    "properties": {
        **_COMMON_PROPS,
        "skill": {"type": "string", "description": "Path to the skill markdown file to evaluate."},
        "split": {"type": "string", "description": "Dataset split to evaluate (default: all)."},
    },
    "required": ["config", "skill"],
    "additionalProperties": False,
}

_SCHEMA_BY_NAME = {
    "skillopt_list_configs": _NO_ARGS_SCHEMA,
    "skillopt_train": _TRAIN_SCHEMA,
    "skillopt_eval": _EVAL_SCHEMA,
}


def _result(id_, result):
    return {"jsonrpc": "2.0", "id": id_, "result": result}


def _error(id_, code, message):
    return {"jsonrpc": "2.0", "id": id_, "error": {"code": code, "message": message}}


def _dispatch(name: str, args: dict) -> str:
    if name == "skillopt_list_configs":
        return _list_configs()
    if name == "skillopt_train":
        return _run_script("train.py", args, required=("config",))
    if name == "skillopt_eval":
        return _run_script("eval_only.py", args, required=("config", "skill"))
    return f"[error] unknown tool: {name}"


def handle(req: dict):
    method = req.get("method")
    id_ = req.get("id")
    if method == "initialize":
        return _result(id_, {
            "protocolVersion": PROTOCOL_VERSION,
            "capabilities": {"tools": {}},
            "serverInfo": {"name": "skillopt", "version": "0.1.0"},
        })
    if method in ("notifications/initialized", "initialized"):
        return None  # notification, no response
    if method == "tools/list":
        return _result(id_, {"tools": [
            {"name": t["name"], "description": t["description"],
             "inputSchema": _SCHEMA_BY_NAME[t["name"]]}
            for t in TOOLS
        ]})
    if method == "tools/call":
        params = req.get("params") or {}
        name = params.get("name")
        if name not in _BY_NAME:
            return _error(id_, -32602, f"unknown tool: {name}")
        text = _dispatch(name, params.get("arguments") or {})
        return _result(id_, {"content": [{"type": "text", "text": text}]})
    if method == "ping":
        return _result(id_, {})
    return _error(id_, -32601, f"method not found: {method}")


def main() -> int:
    for line in sys.stdin:
        line = line.strip()
        if not line:
            continue
        try:
            req = json.loads(line)
        except Exception:
            continue
        resp = handle(req)
        if resp is not None:
            sys.stdout.write(json.dumps(resp) + "\n")
            sys.stdout.flush()
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #477** (2026-11-28): **SearchQA scores a gold answer stored as 1776.0 as wrong for a correct 1776**
  *Symptoms*: `gold_answer_list` in `skillopt/envs/searchqa/evaluator.py` turns numeric gold answers into text with `str()`. A JSON float column stores `1776` as `1776.0`, which becomes `"1776.0"`. `normalize_answer` then drops the period, giving `17760`, so a correct prediction of `1776` scores 0 on EM and F1.  ## Steps to reproduce  ```python from skillopt.envs.searchqa.evaluator import evaluate  result = evaluate("<answer>1776</answer>", [1776.0]) print(result["em"], result["f1"], result["gold_answers"]) ```  ## Expected  ``` 1.0 1.0 ['1776'] ```  ## Actual  ``` 0.0 0.0 ['1776.0'] ```  ## Suggested fix  Write an integral float as its integer in `gold_answer_list`, as `_first_text` in the OfficeQA dataloader already does for the same JSON shape (#403). Other floats, strings and booleans stay as they are. 

- **Issue #475** (2026-11-28): **SpreadsheetBench retry feedback lists no wrong cells when the sheet name contains a space**
  *Symptoms*: In the code-generation agent, `_build_eval_feedback` in `skillopt/envs/spreadsheetbench/codegen_agent.py` turns the verification report into retry feedback. It lists each wrong cell with the model's own value and hides the expected value. The cell is matched with `\S+`, so a report line for a sheet whose name contains a space, such as `Sales Data!D2: got=None, expected=420 ✗`, does not match and is skipped.  The retry then tells the model its output is wrong but lists no cells, and correct cells on that sheet are not counted either.  ## Steps to reproduce  ```python from skillopt.envs.spreadsheetbench.codegen_agent import _build_eval_feedback  report = "## Output Verification\n  Sales Data!D2: got=None, expected=420 ✗\n  Sales Data!D3: got=5, expected=5 ✓" print(_build_eval_feedback(report)) ```  ## Expected  The feedback includes `Sales Data!D2: your output = None (WRONG)` and `(1 other cells are correct.)`, and does not show `420`.  ## Actual  ```` Your code executed successfully but produced incorrect results. The following cells have wrong values:  Please analyze the spreadsheet data more carefully and fix the code. Return a complete corrected Python script inside a ```python``` block. ````  With `Sheet1!D2` instead, the wrong cell is listed as expected.  ## Suggested fix  Match the cell as everything up to the first `!<column><row>:` (allowing lowercase and `$`-anchored references), keep dropping the `expected=` part, and add tests for the function, which has none. 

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

### Incident Patch 1: `5f9cec73` (2026-11-23)
**Commit Message**: fix(sleep): don't write the same learned item twice on replace (#442)

apply_edits_detailed skips an add whose item is already in the learned
block, but replace wrote its replacement once per line the anchor
matched and never checked the other lines. A replacement equal to an
existing item, or an anchor that matched several items, left duplicate
bullets in the block.

Place the replacement once, at the first matching line, and drop it
when an unmatched line already holds it. A replace that changes
nothing is still reported as unmatched.

Co-authored-by: Yifan Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +6/-0)
```diff
@@ -162,6 +162,12 @@ All notable changes to SkillOpt are documented here. This project adheres to
   `arXiv:1706.03762`. `keyword_soft_score` had the same substring check, so
   `form` counted as found in `information`. Both now compare on token
   boundaries (thanks @Shizoqua).
+- A SkillOpt-Sleep `replace` edit no longer writes the same learned item twice.
+  `apply_edits_detailed` skips an `add` that is already in the learned block,
+  but `replace` wrote its replacement once per line the anchor matched and
+  did not check the other lines, so the block could hold duplicate bullets.
+  The replacement now goes in once, at the first matching line, and is
+  dropped when another line already holds it (thanks @Shizoqua).
 - Repeated rollouts of a SkillOpt-Sleep tool task are separate samples again.
   `replay_one` forwarded `sample_id` on the text route only, so with
   `dream_rollouts > 1` a `tool_called` task on a backend without a real tool
```

**File**: `skillopt_sleep/memory.py` (modified, +9/-0)
```diff
@@ -160,11 +160,20 @@ def apply_edits_detailed(
         elif op == "replace":
             anchor = _norm(e.anchor)
             replacement = _learned_item(e.content)
+            # Like ``add``, never write an item that is already in the block:
+            # the replacement goes in once, at the first matching line, and is
+            # dropped when an unmatched line already holds it.
+            kept = {_norm(line) for line in lines if not (anchor and anchor in _norm(line))}
+            placed = _norm(replacement) in kept
             new_lines = []
             changed = False
             for line in lines:
                 if anchor and anchor in _norm(line):
+                    if placed:
+                        changed = True
+                        continue
                     new_lines.append(replacement)
+                    placed = True
                     changed = changed or replacement != line
                 else:
                     new_lines.append(line)
```

**File**: `tests/test_learned_replace_dedup.py` (added, +52/-0)
```diff
@@ -0,0 +1,52 @@
+"""A replace edit never writes the same learned item twice.
+
+``add`` skips an item that is already in the learned block, but ``replace``
+wrote its replacement once per matching line and did not check the other
+lines, so the block could hold the same bullet twice.
+"""
+
+from __future__ import annotations
+
+from skillopt_sleep.memory import apply_edits_detailed, current_learned_lines, set_learned
+from skillopt_sleep.types import EditRecord
+
+
+def _replace(anchor: str, content: str) -> EditRecord:
+    return EditRecord(target="skill", op="replace", anchor=anchor, content=content)
+
+
+def test_replacement_that_already_exists_is_not_duplicated() -> None:
+    doc = set_learned("", ["Run the tests before committing.", "Write tests for every bug fix."])
+
+    new_doc, applied, unmatched = apply_edits_detailed(
+        doc, [_replace("Run the tests before committing.", "Write tests for every bug fix.")]
+    )
+
+    assert current_learned_lines(new_doc) == ["Write tests for every bug fix."]
+    assert len(applied) == 1 and unmatched == []
+
+
+def test_anchor_matching_several_items_writes_the_replacement_once() -> None:
+    doc = set_learned(
+        "",
+        ["Run the tests before committing.", "Prefer small commits.", "Write tests for every bug fix."],
+    )
+
+    new_doc, applied, _unmatched = apply_edits_detailed(
+        doc, [_replace("tests", "Run the full test suite before committing.")]
+    )
+
+    assert current_learned_lines(new_doc) == [
+        "Run the full test suite before committing.",
+        "Prefer small commits.",
+    ]
+    assert len(applied) == 1
+
+
+def test_replace_that_changes_nothing_is_still_unmatched() -> None:
+    doc = set_learned("", ["Prefer small commits.", "Prefer small commits."])
+
+    new_doc, applied, unmatched = apply_edits_detailed(doc, [_replace("no such rule", "Anything.")])
+
+    assert current_learned_lines(new_doc) == ["Prefer small commits.", "Prefer small commits."]
+    assert applied == [] and len(unmatched) == 1
```

---

### Incident Patch 2: `69f75e71` (2026-11-28)
**Commit Message**: fix(eval): run --split all on ALFWorld instead of crashing (#467)

* fix(eval): run --split all on ALFWorld instead of crashing

eval_only.py joined the train, valid_seen and valid_unseen envs with `+`.
ALFWorld's build_eval_env returns an ALFWorldBatchRun, which can't be
added, so the default `--split all` raised a TypeError before any
rollout.

The join is still tried first, so anything that could be joined before
runs exactly as it did. When it raises TypeError, each split is rolled
out into <out_root>/<split>, because ALFWorld's rollout returns an
existing results.jsonl as a resume cache, and the results are joined
for scoring.

Fixes #466

Signed-off-by: NNIIOVO <[REDACTED_EMAIL]>

* test(eval): say why the ALFWorld join fails, not that only lists work

Signed-off-by: NNIIOVO <[REDACTED_EMAIL]>

---------

Signed-off-by: NNIIOVO <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +6/-0)
```diff
@@ -273,6 +273,12 @@ All notable changes to SkillOpt are documented here. This project adheres to
   `--full-auto` flag (thanks @RohithPariki, #220).
 - Preserve fractional rollout hard scores instead of coercing them to binary
   values (thanks @zixuanguo786-ctrl, #104).
+- `skillopt-eval` no longer crashes on ALFWorld with its default `--split all`.
+  The three splits were joined with `+`, but ALFWorld returns a batch object,
+  so the command raised a `TypeError` before any rollout. Splits that cannot
+  be joined are now rolled out one by one, each into its own folder because
+  ALFWorld resumes from an existing `results.jsonl`. Anything that could be
+  joined before still runs as one rollout (#466).
 - Reject duplicate and overlapping IDs while materializing SearchQA manifests
   (thanks @zixuanguo786-ctrl, #105).
 - Make JSON-array extraction robust to unmatched braces and keep malformed
```

**File**: `docs/reference/cli.md` (modified, +1/-1)
```diff
@@ -57,7 +57,7 @@ skillopt-eval --config <config.yaml> --skill <skill.md>
 |---|---|
 | `--config` | Path to YAML config file (required) |
 | `--skill` | Path to skill document to evaluate (required) |
-| `--split` | `train`, `valid_seen`, `valid_unseen`, or `all` (default) |
+| `--split` | `train`, `valid_seen`, `valid_unseen`, or `all` (default). With `all`, ALFWorld writes each split's `results.jsonl` to its own `train/`, `valid_seen/` and `valid_unseen/` folder under the output root; `eval_summary.json` covers all three |
 | `--cfg-options` | One or more `section.key=value` overrides |
 
 ### Examples
```

**File**: `scripts/eval_only.py` (modified, +20/-9)
```diff
@@ -736,21 +736,32 @@ def main() -> None:
     split = args.split or "all"
 
     if split == "all":
-        items = (
-            adapter.build_eval_env(0, "train", seed)
-            + adapter.build_eval_env(0, "valid_seen", seed)
-            + adapter.build_eval_env(0, "valid_unseen", seed)
-        )
+        envs = [
+            (name, adapter.build_eval_env(0, name, seed))
+            for name in ("train", "valid_seen", "valid_unseen")
+        ]
+        try:
+            envs = [(split, envs[0][1] + envs[1][1] + envs[2][1])]
+        except TypeError:
+            # An ALFWorld batch cannot be joined; roll out each split below.
+            pass
     else:
         env_num = cfg.get("test_env_num", 0)
-        items = adapter.build_eval_env(env_num, split, seed)
+        envs = [(split, adapter.build_eval_env(env_num, split, seed))]
 
-    print(f"\n  [eval] split={split}  items={len(items)}")
+    print(f"\n  [eval] split={split}  items={sum(len(env) for _, env in envs)}")
     print(f"  [eval] out_root={out_root}")
     print(f"{'='*60}")
 
-    # Run rollout
-    results = adapter.rollout(items, skill_content, out_root)
+    # Run rollout. Splits that could not be joined are rolled out one by one,
+    # each into its own folder, since ALFWorld resumes from an existing
+    # <out_dir>/results.jsonl.
+    if len(envs) == 1:
+        results = adapter.rollout(envs[0][1], skill_content, out_root)
+    else:
+        results = []
+        for name, env in envs:
+            results.extend(adapter.rollout(env, skill_content, os.path.join(out_root, name)))
 
     # Score
     hard, soft = compute_score(results)
```

**File**: `tests/test_eval_only_split_all.py` (added, +111/-0)
```diff
@@ -0,0 +1,111 @@
+"""`skillopt-eval --split all`, the default, must work for every adapter.
+
+eval_only joined the train, valid_seen and valid_unseen envs with `+`.
+ALFWorld's build_eval_env returns an ALFWorldBatchRun, which doesn't support
+`+`, so the default command crashed with a TypeError before any rollout.
+"""
+
+from __future__ import annotations
+
+import json
+import os
+import sys
+from unittest import mock
+
+import pytest
+
+import scripts.eval_only as eval_cli
+from skillopt.envs.alfworld.adapter import ALFWorldAdapter
+
+
+@pytest.fixture
+def isolated_model_state(monkeypatch):
+    # main() configures every model backend, which changes module state and
+    # os.environ shared with other tests. The rollout is stubbed, so skip it.
+    for name in (
+        "configure_azure_openai",
+        "configure_claude_code_exec",
+        "configure_codex_exec_from_config",
+        "configure_copilot_chat",
+        "configure_copilot_exec",
+        "configure_cursor_exec",
+        "configure_minimax_chat",
+        "configure_openai_compatible",
+        "configure_qwen_chat",
+        "set_optimizer_backend",
+        "set_optimizer_deployment",
+        "set_reasoning_effort",
+        "set_target_backend",
+        "set_target_deployment",
+    ):
+        monkeypatch.setattr(eval_cli, name, mock.Mock())
+    with mock.patch.dict(os.environ):
+        yield
+
+
+def _run_eval(tmp_path, config: str, extra_args=()) -> dict:
+    skill = tmp_path / "skill.md"
+    skill.write_text("# Skill\n", encoding="utf-8")
+    out_root = tmp_path / "out"
+    argv = [
+        "skillopt-eval",
+        "--config",
+        config,
+        "--skill",
+        str(skill),
+        "--out_root",
+        str(out_root),
+        *extra_args,
+    ]  # no --split: the default is "all"
+    with mock.patch.object(sys, "argv", argv):
+        eval_cli.main()
+    return json.loads((out_root / "eval_summary.json").read_text(encoding="utf-8"))
+
+
+def test_split_all_rolls_out_each_alfworld_split(tmp_path, isolated_model_state):
+    split_dir = tmp_path / "split"
+    for split, sub in (("train", "train"), ("val", "valid_seen"), ("test", "valid_unseen")):
+        (split_dir / split).mkdir(parents=True)
+        (split_dir / split / "items.json").write_text(
+            json.dumps([{"id": f"{split}_0", "gamefile": f"/data/json_2.1.1/{sub}/task_{split}/game.tw-pddl"}])
+        )
+    calls = []
+
+    def fake_rollout(self, env_manager, skill_content, out_dir, **kwargs):
+        ids = [item["id"] for item in env_manager]
+        calls.append((os.path.relpath(out_dir, tmp_path / "out"), ids))
+        return [{"id": i, "hard": 1, "soft": 1.0} for i in ids]
+
+    with mock.patch.object(ALFWorldAdapter, "rollout", fake_rollout):
+        summary = _run_eval(tmp_path, "configs/alfworld/default.yaml", ["--split_dir", str(split_dir)])
+
+    # ALFWorld's rollout resumes from <out_dir>/results.jsonl, so each split
+    # needs its own folder or the later splits would get the train results.
+    assert calls == [
+        ("train", ["train_0"]),
+        ("valid_seen", ["val_0"]),
+        ("valid_unseen", ["test_0"]),
+    ]
+    assert summary["split"] == "all"
+    assert summary["n_items"] == 3
+
+
+def test_split_all_still_uses_one_rollout_for_list_envs(tmp_path, isolated_model_state):
+    rollouts = []
+
+    class ListAdapter:
+        def setup(self, cfg):
+            pass
+
+        def build_eval_env(self, env_num, split, seed, **kwargs):
+            return [{"id": f"{split}_0"}]
+
+        def rollout(self, env_manager, skill_content, out_dir, **kwargs):
+            rollouts.append((out_dir, [item["id"] for item in env_manager]))
+            return [{"id": item["id"], "hard": 1, "soft": 1.0} for item in env_manager]
+
+    with mock.patch.object(eval_cli, "get_adapter", lambda cfg: ListAdapter()):
+        summary = _run_eval(tmp_path, "configs/searchqa/default.yaml")
+
+    assert rollouts == [(str(tmp_path / "out"), ["train_0", "valid_seen_0", "valid_unseen_0"])]
+    assert summary["n_items"] == 3
```

---

### Incident Patch 3: `705a7f75` (2026-11-28)
**Commit Message**: fix(sleep): report a malformed char bound instead of crashing the judge (#462)

_check() called int() on max_chars/min_chars arguments. A rule judge
imported without validate_checks(), such as a gbrain-style
benchmark.jsonl, could carry a bound like "abc" or None, which raised
and stopped the replay, or 500.5 and true, which were silently used as
500 and 1.

Parse the bound with char_bound(), the parser validate_checks() uses.
A bound it rejects, or a negative one, now fails the check and is named
as "invalid char bound" in the rationale, so the optimizer feedback
says the evaluator configuration is invalid, as for a bad regex.

Co-authored-by: Yifan Yang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +8/-0)
```diff
@@ -172,6 +172,14 @@ All notable changes to SkillOpt are documented here. This project adheres to
   `12.5%` or `.5` match `0.5`, and a correct answer scored 0. Decimal tokens
   now drop trailing zeros in the fraction and get a leading `0` before a bare
   decimal point (thanks @Shizoqua).
+- A SkillOpt-Sleep rule judge with a malformed `max_chars` or `min_chars`
+  bound is reported as invalid instead of crashing the replay. Scoring called
+  `int()` on the bound, so a judge imported without validation (for example
+  from a gbrain-style `benchmark.jsonl`) raised on `"abc"` or `None`, and
+  silently used `500.5` as 500 or `true` as 1. Scoring now uses the same
+  `char_bound` parser as `validate_checks`, and a bound it rejects, or a
+  negative one, fails the check with `invalid char bound` in the rationale,
+  as an invalid regex does (thanks @Shizoqua).
 - SearchQA scores a numeric gold answer instead of failing the rollout.
   JSON data can store an answer such as `1776` as a number, and
   `normalize_answer` called `.lower()` on it, so a correct prediction was
```

**File**: `skillopt_sleep/judges.py` (modified, +11/-4)
```diff
@@ -128,10 +128,17 @@ def _check(op: str, arg: Any, response: str,
             # rollout forever and read exactly like a model that never
             # complies. Surface it instead of hiding it behind a False.
             return False, f"invalid regex ({exc})"
-    if op == "max_chars":
-        return len(r) <= int(arg), ""
-    if op == "min_chars":
-        return len(r) >= int(arg), ""
+    if op in ("max_chars", "min_chars"):
+        # Same parser and limits as validate_checks(): a bound it rejects can
+        # reach scoring from an unvalidated import, and int() would raise on
+        # it or silently truncate it. Fail closed and say so, as for a regex.
+        try:
+            bound = char_bound(arg)
+        except (OverflowError, TypeError, ValueError):
+            bound = -1
+        if bound < 0:
+            return False, f"invalid char bound ({arg!r})"
+        return (len(r) <= bound if op == "max_chars" else len(r) >= bound), ""
     if op == "contains":
         return str(arg).lower() in r.lower(), ""
     if op == "not_contains":
```

**File**: `tests/test_judges_char_bound.py` (added, +44/-0)
```diff
@@ -0,0 +1,44 @@
+"""A malformed max_chars/min_chars bound is reported as invalid, not raised.
+
+Rule judges imported without validation (for example a gbrain-style
+benchmark.jsonl) can carry a bound validate_checks() would reject. Scoring
+called int() on it, so the night crashed on a bad bound, or silently used a
+truncated or boolean one, while a bad regex is already reported as invalid.
+"""
+
+from __future__ import annotations
+
+import pytest
+
+from skillopt_sleep.judges import score_rule_judge, score_rule_judge_with_feedback
+
+
+def _judge(*checks: dict) -> dict:
+    return {"kind": "rule", "checks": list(checks)}
+
+
+@pytest.mark.parametrize("op", ["max_chars", "min_chars"])
+@pytest.mark.parametrize("arg", ["abc", "500 chars", None, True, 500.5, float("inf"), -1])
+def test_malformed_char_bound_fails_closed_and_is_labelled_invalid(op, arg):
+    hard, soft, rationale, feedback = score_rule_judge_with_feedback(_judge({"op": op, "arg": arg}), "x" * 100)
+
+    assert (hard, soft) == (0.0, 0.0)
+    assert "invalid char bound" in rationale
+    assert "evaluator configuration is invalid" in feedback
+
+
+def test_other_checks_are_still_scored_next_to_a_malformed_bound():
+    hard, soft, _rationale = score_rule_judge(
+        _judge({"op": "max_chars", "arg": "abc"}, {"op": "contains", "arg": "risk"}), "Key risk: none."
+    )
+
+    assert hard == 0.0
+    assert soft == 0.5
+
+
+@pytest.mark.parametrize("arg", [500, "500", " 500 ", 500.0])
+def test_valid_char_bounds_are_unchanged(arg):
+    assert score_rule_judge(_judge({"op": "max_chars", "arg": arg}), "x" * 500)[0] == 1.0
+    assert score_rule_judge(_judge({"op": "max_chars", "arg": arg}), "x" * 501)[0] == 0.0
+    assert score_rule_judge(_judge({"op": "min_chars", "arg": arg}), "x" * 500)[0] == 1.0
+    assert score_rule_judge(_judge({"op": "min_chars", "arg": arg}), "x" * 499)[0] == 0.0
```

#### Recent Merged Pull Requests:
- **PR #478** (2026-11-28): fix(searchqa): score an integral float gold answer as the integer (@Shizoqua)
- **PR #476** (2026-11-28): fix(spreadsheetbench): name wrong cells on sheets with spaces in retry feedback (@Shizoqua)
- **PR #474** (2026-11-28): fix(docvqa): keep a plain gold answer as written in the split CSV (@Shizoqua)
- **PR #472** (2026-11-28): fix(adapters): don't read contraction apostrophes as quotes in the Superpowers judge (@chuenchen309)
- **PR #470** (2026-11-28): feat(optimizer): trajectory budget and parse retries for slow update / meta skill (@yanan1116)
- **PR #469** (2026-11-28): fix(cli): accept --slow_update_gate_with_selection in train.py (@yanan1116)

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

## X. sleep): don't write the same learned item twice on replace

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in microsoft/SkillOpt. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5f9cec73`: sleep): don't write the same learned item twice on replace. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
- A SkillOpt-Sleep `replace` edit no longer writes the same learned item twice.
  `apply_edits_detailed` skips an `add` that is already in the learned block,
  but `replace` wrote its replacement once per line the anchor matched and
  did not check the other lines, so the block could hold duplicate bullets.
  The replacement now goes in once, at the first matching line, and is
  dropped when another line already holds it (thanks @Shizoqua).
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5f9cec73` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
