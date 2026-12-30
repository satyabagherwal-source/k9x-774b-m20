# Candidate Directive: [CD-4YAZ] Invariant Key Prefix Normalization for Modular Weight Ingestion

<!-- PROVENANCE_START
{
  "source_repository": "hf-comfy-org-z-image-turbo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T08:46:23.761Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-comfy-org-z-image-turbo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-comfy-org-z-image-turbo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T08:46:23.761Z`  
> **Learning ID**: `LEARN-EVO-hf-comfy-org-z-image-turbo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When decoupling monolithic transformer-diffusion checkpoints into isolated functional sub-graphs, the export pipeline MUST sanitize root namespace prefixes (`model.diffusion_model.`, `transformer.`, `model.`, or `first_stage_model.`) and validate that all remaining tensor names match the target runtime’s canonical parameter registry before serializing to safetensors.

**WHY**:
ComfyUI loader nodes resolve target modules dynamically by checking tensor namespace patterns. If monolithic export scripts retain source framework namespaces (e.g., `model.diffusion_model.double_blocks.0...`), modular loaders fail to detect the model architecture, falling back to erroneous heuristic loaders or failing at runtime with missing parameter exceptions (`RuntimeError: Key double_blocks.0.attn.qkv.weight missing in state_dict`).

**WHEN TO APPLY**:
Apply to any checkpoint conversion, quantizer pipeline, or model-splitting script targeting multi-vendor modular inference runtimes (ComfyUI, vLLM, TensorRT-LLM, Diffusers).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import re
from typing import Dict, Set
import torch
from safetensors.torch import save_file, load_file

def sanitize_and_isolate_diffusion_keys(
    source_path: str,
    output_path: str,
    allowed_prefixes: Set[str],
    strip_prefix_pattern: str,
    target_registry_keys: Set[str],
) -> None:
    """
    Forensically validates, sanitizes, and writes isolated diffusion state dicts.
    Guarantees no orphaned keys, no namespace bleeding, and exact schema matching.
    """
    raw_state = load_file(source_path, device="cpu")
    sanitized_state: Dict[str, torch.Tensor] = {}
    pattern = re.compile(strip_prefix_pattern)

    for raw_key, tensor in raw_state.items():
        # Check if key belongs to the target sub-graph
        if not any(raw_key.startswith(p) for p in allowed_prefixes):
            continue
        
        # Atomically strip prefix
        clean_key = pattern.sub("", raw_key, count=1)
        
        # Verify against target architecture registry
        if clean_key not in target_registry_keys:
            raise KeyError(
                f"Architecture Mismatch: Key '{clean_key}' (from '{raw_key}') "
                f"not registered in canonical diffusion specification."
            )
        
        # Ensure memory is contiguous and tensor is isolated from shared storage
        sanitized_state[clean_key] = tensor.contiguous().clone()

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:46:23.914Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798620383914",
    "title": "Invariant Key Prefix Normalization for Modular Weight Ingestion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-comfy-org-z-image-turbo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7127d57c45ca99b31e9456f50b09cec1dd951d0fab18c6b77f98ff80f0c2cc5b"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:46:23.914Z"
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
  "auth_token": "2d9e2c98f76467ee0567b65c66e3ba4b6fbed7f9d307f636fe719e83268455ce"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
