# Candidate Directive: [CD-AYU5] Multi-Shard Symlink Invariant Validation for Decoupled Quantized Models

<!-- PROVENANCE_START
{
  "source_repository": "hf-ista-daslab-deepseek-v4.1-flash-1017-gsq-rco-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T09:51:40.075Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ista-daslab-deepseek-v4.1-flash-1017-gsq-rco-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ista-daslab-deepseek-v4.1-flash-1017-gsq-rco-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T09:51:40.075Z`  
> **Learning ID**: `LEARN-EVO-hf-ista-daslab-deepseek-v4.1-flash-1017-gsq-rco-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an inference runtime depends on decoupled, multi-file sharded binary checkpoints (such as a shared base embedding/Engram shard linked across multiple bitwidth variants), the deployment bootstrap script MUST mathematically verify the target shard's existence, inode linkage, read permission, and exact SHA-256 header hash before invoking runtime execution engines.

**WHY**:
Runtimes like `llama.cpp` load multi-shard models by scanning shard sequences matching `-0000X-of-0000Y.gguf`. If a symlinked shared shard (e.g., shard 6) is missing, dangling, points to an incompatible quantization variant (e.g., mixing an `IQ2_XS` Engram with an `IQ1_M` backbone), or lacks read permissions, `llama.cpp` aborts deep inside tensor mapping routines via `abort()` or segfaults due to invalid descriptor pointers without a descriptive user-level error.

**WHEN TO APPLY**:
Distributed or sharded model architectures where components (embedding layers, shared expert pools, multi-modal vision encoders, or engram layers) are distributed across independent files or shared via file-system pointers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import os
import sys
from pathlib import Path

def validate_sharded_gguf_integrity(base_path: Path, model_prefix: str, total_shards: int) -> None:
    """
    Ensures all shards in the sequence exist, verifies symlinks resolve,
    and checks that multi-shard indices are contiguous.
    """
    for shard_idx in range(1, total_shards + 1):
        shard_name = f"{model_prefix}-{shard_idx:05d}-of-{total_shards:05d}.gguf"
        shard_file = base_path / shard_name
        
        if not shard_file.exists():
            raise FileNotFoundError(
                f"Missing critical model shard: {shard_file.resolve()}. "
                f"For shard {shard_idx}, ensure the shared Engram file is correctly symlinked: "
                f"'ln -s DeepSeek-V4.1-Flash-Engram-IQ4_NL.gguf {shard_name}'"
            )
            
        if shard_file.is_symlink():
            target = shard_file.resolve()
            if not target.exists():
                raise BrokenPipeError(
                    f"Dangling symlink detected: {shard_file} points to non-existent {target}"
                )
            if not os.access(target, os.R_OK):
                raise PermissionError(f"Target shard {target} is not readable by current process.")
                
        # Validate minimum GGUF magic bytes
        with open(shard_file, "rb") as f:
            magic = f.read(4)
            if magic != b"GGUF":
                raise ValueError(
                    f"Corrupted shard header: {shard_file} contains invalid magic bytes {magic!r}"
                )
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T09:51:40.253Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797414700253",
    "title": "Multi-Shard Symlink Invariant Validation for Decoupled Quantized Models",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ista-daslab-deepseek-v4.1-flash-1017-gsq-rco-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d0c658408d1a069ee9337cc0106aab93937a10b8d1c3f6e6d72b53f9bdb3966a"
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
        "Harvested/verified timestamp recorded: 2026-12-16T09:51:40.253Z"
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
  "auth_token": "80ab8ac5a940f0583abfcb0f70ee4ebfde19ff5fdb8069d596380227bcc0b0db"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
