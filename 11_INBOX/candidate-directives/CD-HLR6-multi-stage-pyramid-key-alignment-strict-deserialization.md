# Candidate Directive: [CD-HLR6] Multi-Stage Pyramid Key-Alignment & Strict Deserialization

<!-- PROVENANCE_START
{
  "source_repository": "hf-psrben-visionhope-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T16:09:43.881Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-psrben-visionhope-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-psrben-visionhope-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T16:09:43.881Z`  
> **Learning ID**: `LEARN-EVO-hf-psrben-visionhope-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When deserializing multi-stage PyTorch model checkpoints targeting heterogeneous downstream frameworks (e.g., Hugging Face, TorchHub, MMDetection, MMSegmentation), deserializers MUST execute a three-phase validation sequence: (1) Namespace/prefix sanitation (stripping `backbone.`, `module.`, or `model.`), (2) Tensor shape dimensional assertion against the target architectural manifest before mutation, and (3) Explicit detection and rejection of unmapped keys with zero silent parameter swallowing. Deserialization MUST NOT invoke `torch.load` without explicitly setting `weights_only=True`.

**WHY**:
Unchecked checkpoint deserialization creates two fatal failure modes: Remote Code Execution (RCE) via Python `pickle` deserialization gadgets, and silent structural corruption where keys prefixed by distributed wrappers (`module.`) or detection wrappers (`backbone.`) fail to bind into the raw model instance while `strict=False` suppresses the missing keys error, rendering the network randomly initialized at inference.

**WHEN TO APPLY**:
Apply in any computer vision or multimodal inference pipeline, model checkpoint loader, model hub serialization interface, or deployment engine bridging PyTorch checkpoints to task-specific heads (MMDet Mask R-CNN, MMSeg UPerNet).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, Any, Set
import torch
import torch.nn as nn

def safe_load_backbone_state_dict(
    model: nn.Module,
    checkpoint_path: str,
    allowed_prefixes: tuple[str, ...] = ("backbone.", "module.", "model.")
) -> dict[str, Any]:
    """
    Safely loads weights into a multi-stage vision backbone, handling upstream framework
    prefix mangling and validating layer-by-layer tensor dimensions against runtime allocations.
    """
    # Invariant 1: Prevent arbitrary pickle deserialization exploits
    state_dict = torch.load(checkpoint_path, map_location="cpu", weights_only=True)
    
    # Handle state_dict wrapped in secondary metadata envelopes
    if "state_dict" in state_dict:
        raw_dict = state_dict["state_dict"]
    elif "model" in state_dict:
        raw_dict = state_dict["model"]
    else:
        raw_dict = state_dict

    # Invariant 2: Deterministic prefix stripping
    cleaned_dict: dict[str, torch.Tensor] = {}
    for k, v in raw_dict.items():
        curr_key = k
        for prefix in allowed_prefixes:
            if curr_key.startswith(prefix):
                curr_key = curr_key[len(prefix):]
                break
        cleaned_dict[curr_key] = v

    model_state = model.state_dict()
    matched_keys: set[str] = set()
    mismatched_keys: list[str] = []

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T16:09:44.030Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797178184030",
    "title": "Multi-Stage Pyramid Key-Alignment & Strict Deserialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-psrben-visionhope-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1e41817dcfe511fa3b1eb896935cc38bdac80a3e9b5c3e7cb58593e05fb180ed"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-13T16:09:44.031Z"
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
  "auth_token": "b9e6f2b373084fa74d066c14e2df99ecb798e054d8af6d1585d88955001df0ed"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
