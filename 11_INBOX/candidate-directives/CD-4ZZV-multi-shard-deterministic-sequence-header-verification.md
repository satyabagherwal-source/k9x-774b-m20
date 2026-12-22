# Candidate Directive: [CD-4ZZV] Multi-Shard Deterministic Sequence & Header Verification

<!-- PROVENANCE_START
{
  "source_repository": "hf-atomicchat-deepseek-v4.1-flash-1214-uncensored-gsq-rco-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T03:53:07.969Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-atomicchat-deepseek-v4.1-flash-1214-uncensored-gsq-rco-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-atomicchat-deepseek-v4.1-flash-1214-uncensored-gsq-rco-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T03:53:07.969Z`  
> **Learning ID**: `LEARN-EVO-hf-atomicchat-deepseek-v4.1-flash-1214-uncensored-gsq-rco-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or loading multi-shard split GGUF models (`*-00001-of-0000N.gguf`), the loader MUST verify the integrity and presence of all $N$ physical shards before resolving any tensor pointer, MUST initialize tensor mappings exclusively from shard index `00001`, and MUST NOT permit out-of-order partial initialization or dangling mmap references.

**WHY**:
In split GGUFs, global header metadata and the unified tensor description directory reside exclusively in shard `00001`. Attempting to load an intermediate shard (e.g., shard `00004`) directly causes an invalid magic header exception or miscalculates tensor byte offsets. Incomplete shard downloads cause segmentation faults during asynchronous page-in via memory-mapped IO (`mmap`).

**WHEN TO APPLY**:
Any deployment script, automated model fetcher, or C++/Python inference harness handling chunked model artifacts exceeding FAT32/OS single-file system constraints or Hugging Face upload limits (e.g., >50GB).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# shard_validator.py - Multi-shard physical pre-flight validator
import os
import re
from pathlib import Path

SHARD_PATTERN = re.compile(r"^(?P<prefix>.+)-(?P<index>\d{5})-of-(?P<total>\d{5})\.gguf$")

def validate_shard_sequence(first_shard_path: str | Path) -> list[Path]:
    """
    Validates that the provided path is shard 1 and that all subsequent
    shards exist, are contiguous, and have matching non-zero file sizes.
    """
    shard_1 = Path(first_shard_path).resolve()
    match = SHARD_PATTERN.match(shard_1.name)
    
    if not match:
        raise ValueError(f"Path does not match canonical shard naming: {shard_1.name}")
        
    prefix = match.group("prefix")
    index = int(match.group("index"))
    total = int(match.group("total"))
    
    if index != 1:
        raise ValueError(
            f"Initialization MUST point to shard 1 (00001), but received index {index} ({shard_1.name})."
        )
        
    resolved_shards: list[Path] = [shard_1]
    parent_dir = shard_1.parent
    
    for i in range(2, total + 1):
        expected_shard_name = f"{prefix}-{i:05d}-of-{total:05d}.gguf"
        expected_path = parent_dir / expected_shard_name
        
        if not expected_path.exists():
            raise FileNotFoundError(
                f"Missing required shard {i}/{total}: Missing file '{expected_path}'."
            )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T03:53:08.155Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797911588155",
    "title": "Multi-Shard Deterministic Sequence & Header Verification",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-atomicchat-deepseek-v4.1-flash-1214-uncensored-gsq-rco-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3c91d0d0b3a070fa24f433e2ba74e976d13a527e1f598b1deb244566b3438183"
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
        "Harvested/verified timestamp recorded: 2026-12-22T03:53:08.155Z"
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
  "auth_token": "c82ff40a200e71f3720a675b74e4edf5decac13ea95228240a081e9113adad14"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
