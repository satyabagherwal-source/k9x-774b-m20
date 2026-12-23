# Candidate Directive: [CD-M288] Safetensors Header Sanitization & Allocation Bound

<!-- PROVENANCE_START
{
  "source_repository": "hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T04:22:04.004Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T04:22:04.004Z`  
> **Learning ID**: `LEARN-EVO-hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing serialized transformer checkpoints, the loader MUST strictly validate that the safetensors header size does not exceed an absolute ceiling (e.g., $100\,\text{MB}$), that the JSON header parses without duplicate keys, and that all tensor offsets $[\text{start}, \text{end})$ are monotonically increasing and strictly contained within the file byte boundary.

**WHY**:
Unchecked header sizes allow denial-of-service (DoS) memory exhaustion attacks where an attacker creates a malicious model file with an apparent header size of several gigabytes, forcing the server to allocate unbounded heap space prior to validating payload magic bytes. Furthermore, overlapping or out-of-bounds byte offsets allow arbitrary host memory out-of-bounds reads during memory mapping.

**WHEN TO APPLY**:
Any autonomous system loading untrusted or third-party checkpoints from public model registries (such as Hugging Face Hub) into local GPU/CPU memory.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import struct
import json
import os
from typing import Dict, Tuple

MAX_SAFE_HEADER_SIZE_BYTES = 100 * 1024 * 1024  # 100 MB hard limit

class MalformedSafetensorsError(ValueError):
    """Raised when a safetensors binary violates memory safety bounds."""
    pass

def validate_safetensors_file_integrity(file_path: str) -> Dict[str, Tuple[int, int]]:
    """
    Parses and verifies safetensors header without allocating unverified buffers.
    Returns mapping of tensor name to verified (start_offset, end_offset).
    """
    file_size = os.path.getsize(file_path)
    if file_size < 8:
        raise MalformedSafetensorsError(f"File {file_path} is smaller than minimum header prefix (8 bytes).")

    with open(file_path, "rb") as f:
        # Step 1: Read 8-byte unsigned integer (little-endian unsigned 64-bit int)
        header_len_bytes = f.read(8)
        header_len = struct.unpack("<Q", header_len_bytes)[0]

        if header_len <= 0:
            raise MalformedSafetensorsError(f"Invalid negative or zero header length: {header_len}")
        if header_len > MAX_SAFE_HEADER_SIZE_BYTES:
            raise MalformedSafetensorsError(
                f"Header length {header_len} exceeds maximum allowed ceiling of {MAX_SAFE_HEADER_SIZE_BYTES} bytes."
            )

        if 8 + header_len > file_size:
            raise MalformedSafetensorsError(
                f"Header length {header_len} exceeds total file size {file_size}."
            )

        # Step 2: Read header bytes and parse JSON

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T04:22:04.232Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797999724231",
    "title": "Safetensors Header Sanitization & Allocation Bound",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "00eded05cea6f1eacdc765a9cdd398f0a63a043a2205f5567ff7a244e1d48b66"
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
        "Harvested/verified timestamp recorded: 2026-12-23T04:22:04.232Z"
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
  "auth_token": "f12a813d674517f4a8b53d9d7ff7b37443501656675fd384db693e70ef828e22"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
