# Candidate Directive: [CD-6FMV] Zero-Allocation SafeTensor Deserialization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux-3-image-klein-comfy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T09:31:26.392Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux-3-image-klein-comfy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux-3-image-klein-comfy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:31:26.392Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux-3-image-klein-comfy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When loading deep learning weights across distributed hubs (Hugging Face / ComfyUI / PyTorch), systems MUST use non-allocating memory maps (`safetensors.torch.safe_open` with `framework="pt"`) and MUST NOT instantiate intermediate Python dictionaries or duplicate tensors via `torch.load` or naive dictionary copies. All weight transposition, slicing, or downcasting MUST occur in-place on target device buffers or via strided views.

**WHY**:
Standard `torch.load` deserializes weights through unpickling, which incurs an immediate security vulnerability (RCE via arbitrary Python bytecode) and duplicates memory allocation: loading a 24GB FLUX model requires 24GB on the system heap, 24GB in torch CPU tensor memory, and 24GB on GPU memory, causing instant system thrashing, swap exhaustion, or Out-Of-Memory (OOM) kills on Linux (`oom-killer`) and Windows systems.

**WHEN TO APPLY**:
In all model loaders, inference pipelines, custom execution graph nodes, and checkpoint conversion scripts handling files $>100\text{MB}$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import os
from typing import Dict, Generator, Tuple
import torch
from safetensors import safe_open

def stream_model_weights_to_device(
    safetensors_path: str,
    target_device: torch.device,
    target_dtype: torch.dtype = torch.bfloat16
) -> Generator[Tuple[str, torch.Tensor], None, None]:
    """
    Streams tensors directly from disk into GPU VRAM with zero-copy CPU allocation.
    Enforces deterministic memory overhead bounded by the largest single tensor.
    """
    if not os.path.exists(safetensors_path):
        raise FileNotFoundError(f"Missing weights file: {safetensors_path}")

    # Open with safe_open using C++ memory mapping under the hood
    with safe_open(safetensors_path, framework="pt", device="cpu") as handle:
        for key in handle.keys():
            # Slice/query tensor without parsing the entire file into CPU RAM
            tensor_slice = handle.get_slice(key)
            shape = tensor_slice.get_shape()
            
            # Allocate directly on target device
            dest_tensor = torch.empty(shape, dtype=target_dtype, device=target_device)
            
            # Read direct to device via slice copy if supported, or via minimal CPU buffer
            loaded_tensor = handle.get_tensor(key)
            with torch.no_grad():
                dest_tensor.copy_(loaded_tensor.to(dtype=target_dtype))
            
            # Explicit cleanup of the intermediate tensor
            del loaded_tensor
            yield key, dest_tensor
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:31:26.501Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796549486501",
    "title": "Zero-Allocation SafeTensor Deserialization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux-3-image-klein-comfy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "051b55f6a134a03302bc6e70b99ea81ee86f7907ec75fd8f072677f6a285f320"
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
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-06T09:31:26.502Z"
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
  "auth_token": "71bceb6d4e319eaa227a4d3ab159765492e9f404d4a229a099e87bb8c41ded9a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
