# Candidate Directive: [CD-ON58] Zero-Copy Self-Contained SafeTensors Metadata Serialization

<!-- PROVENANCE_START
{
  "source_repository": "hf-thejagstudio-tessera-small-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:40:37.545Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-thejagstudio-tessera-small-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-thejagstudio-tessera-small-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:40:37.545Z`  
> **Learning ID**: `LEARN-EVO-hf-thejagstudio-tessera-small-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Model distribution artifacts intended for web or cross-language deployment (ONNX, PyTorch, WebGPU, Rust) MUST pack all hyper-parameters, palette matrices, configuration schemas, and tokenizer specifications directly within the 8-byte aligned JSON metadata header of a `.safetensors` binary container. Models MUST NOT rely on secondary external JSON sidecar files or arbitrary Python pickle streams (`.pt`, `.bin`) for architecture reconstitution.

**WHY**:
External config files (`config.json`, `palette.json`) introduce state desynchronization, network round-trip overhead in browser runtime environments, and file-not-found vulnerabilities. Pickled PyTorch checkpoints (`.pt`) allow arbitrary remote code execution (RCE) via `__reduce__` exploit payloads and fail to execute natively in WebGPU/Wasm runtimes. Packing metadata into SafeTensors headers guarantees atomic, zero-overhead, tamper-resistant deserialization.

**WHEN TO APPLY**:
Any deep learning model deployment pipeline across Hugging Face Hub, embedded hardware, or client-side WebAssembly/WebGPU runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import json
import numpy as np
from safetensors.numpy import save_file, load_file
from safetensors import safe_open

def export_self_contained_model(
    output_path: str,
    tensors: dict[str, np.ndarray],
    model_config: dict,
    palette_rgb: np.ndarray, # [512, 3] uint8
    step: int
):
    """
    Saves weights and all structural metadata in a single binary container.
    """
    # Enforce metadata values are strictly string-encoded
    metadata = {
        "model_config": json.dumps(model_config, separators=(',', ':')),
        "step": str(step),
        "palette_shape": json.dumps(list(palette_rgb.shape)),
        "palette_data": json.dumps(palette_rgb.tolist(), separators=(',', ':')),
        "format": "tessera-safetensors-v1"
    }
    
    save_file(tensors, output_path, metadata=metadata)

def import_self_contained_model(model_path: str):
    with safe_open(model_path, framework="pt", device="cpu") as f:
        meta = f.metadata()
        if not meta or "model_config" not in meta:
            raise ValueError(f"Corrupt checkpoint: Missing required metadata in {model_path}")
        
        config = json.loads(meta["model_config"])
        palette = np.array(json.loads(meta["palette_data"]), dtype=np.uint8)
        step = int(meta["step"])
        
        # Load tensors directly from open context
        tensors = {k: f.get_tensor(k) for k in f.keys()}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:40:37.675Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805637675",
    "title": "Zero-Copy Self-Contained SafeTensors Metadata Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-thejagstudio-tessera-small-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "368d0357ca1f3956657dfc0d5a54a58c6a998a2d7c89ed77c723219a8c5712f0"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:40:37.675Z"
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
  "auth_token": "6d8c749c21dbd2f98afa3e80a9623d1d31b8aeaf3e099cdd452c867b40c5f502"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
