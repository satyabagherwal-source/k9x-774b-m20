# Candidate Directive: [CD-3HR6] Dual-Config Multi-Model Manifest Decoupling Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-supersoniclabs-julia-1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T09:13:29.072Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-supersoniclabs-julia-1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-supersoniclabs-julia-1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T09:13:29.072Z`  
> **Learning ID**: `LEARN-EVO-hf-supersoniclabs-julia-1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When publishing or loading compound transformer models consisting of an underlying feature representation trunk and an external task-specific decision head, the manifest configuration MUST NOT merge disparate architecture schemas into a single flat `config.json`. The root `config.json` MUST act as an orchestrator pointer defining explicit child configurations (`encoder_config_file`, `head_config_file`, `weights_file`, `tokenizer_directory`), and the runtime loader MUST enforce strict schema isolation between trunk hyperparameters and head hyperparameters.

**WHY**:
Flat configuration merging causes key collisions (e.g., `hidden_size`, `num_attention_heads`, `vocab_size` vs head projection `hidden_dim`, `dropout`, `pooling_mode`). In multi-stage systems, modifying encoder hyper-parameters inadvertently corrupts decision head initialization, breaking checkpoint reproducibility and generating silent dimensional mismatches during dynamic layer instantiation.

**WHEN TO APPLY**:
Any modular neural architecture where an encoder, decoder, or backbone (e.g., RoBERTa, DeBERTa, ModernBERT) is wrapped inside a custom compound wrapper (e.g., `JuliaDecisionModel`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
"""
Composite Architecture Loader enforcing strict Manifest Decoupling.
"""
from dataclasses import dataclass
import json
import os
from pathlib import Path
from typing import Optional, Dict, Any
from safetensors.torch import load_file
import torch
import torch.nn as nn

@dataclass(frozen=True)
class CompoundManifest:
    format_version: int
    architecture: str
    julia_config_file: str
    encoder_config_file: str
    weights_file: str
    tokenizer_directory: str

    @classmethod
    def load(cls, root_dir: Path) -> "CompoundManifest":
        root_config = root_dir / "config.json"
        if not root_config.is_file():
            raise FileNotFoundError(f"Missing root manifest: {root_config}")
        
        with open(root_config, "r", encoding="utf-8") as f:
            data = json.load(f)
            
        required_fields = {
            "format_version", "architecture", "julia_config_file",
            "encoder_config_file", "weights_file", "tokenizer_directory"
        }
        missing = required_fields - set(data.keys())
        if missing:
            raise KeyError(f"Root manifest violated. Missing keys: {missing}")

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:13:29.250Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796462009250",
    "title": "Dual-Config Multi-Model Manifest Decoupling Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-supersoniclabs-julia-1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c7473a90e08f05803b209b562df7222087a607f941c282861230cad666c5ac93"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (4 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-05T09:13:29.250Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "4267d849ba5e19f6c23a9135e347e7fe8a4e90bb0dde0dbb818900c3a1e537b4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
