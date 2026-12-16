# Candidate Directive: [CD-AYU5] In-Place Binary Metadata Rewriting for Multi-Gigabyte Shards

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When migrating tensor namespaces, keys, or non-data metadata in large binary artifacts (GGUF, Safetensors, Parquet), systems MUST perform in-situ offset-adjusted header rewriting or copy-on-write sparse re-indexing. Systems MUST NOT ingest, dequantize, or re-serialize tensor payloads when payload byte layouts remain invariant.

**WHY**:
Re-encoding or full-file copying a 763B parameter model (~150GB to 300GB of quantized payload) causes severe disk I/O thrashing, risks running out of disk space, degrades flash storage write endurance, and incurs high latency. In-place patching re-writes only the GGUF header/metadata structures (typically < 100 KB), completing in milliseconds while preserving cryptographic payload blocks.

**WHEN TO APPLY**:
Apply to model distribution, quantization pipelines, storage engines, and ML artifact management tools whenever tensor names, hyperparameter tags, or structural layouts change upstream without altering the underlying weight tensor layout.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import os
import struct
from typing import Dict, BinaryIO

GGUF_MAGIC = 0x46554747  # "GGUF" in little-endian

def rewrite_gguf_tensor_names_inplace(filepath: str, name_mapping: Dict[str, str]) -> None:
    """
    Rewrites tensor names within a GGUF file if the new names have length <= old names.
    Pads surplus bytes with null bytes, avoiding whole-file rewrites.
    """
    with open(filepath, "r+b") as fp:
        magic, version, tensor_count, metadata_kv_count = struct.unpack("<IIQQ", fp.read(24))
        if magic != GGUF_MAGIC:
            raise ValueError(f"Invalid GGUF magic: {hex(magic)}")
        
        # Fast-forward past KV metadata to Tensor Info Table
        # (Assuming parser reaches tensor metadata block)
        fp.seek(0, os.SEEK_SET)
        header_buffer = bytearray(fp.read(1024 * 1024)) # Read initial header block
        
        for old_name, new_name in name_mapping.items():
            old_bytes = old_name.encode("utf-8")
            new_bytes = new_name.encode("utf-8")
            
            if len(new_bytes) > len(old_bytes):
                raise ValueError(
                    f"New name '{new_name}' ({len(new_bytes)}B) exceeds old name "
                    f"'{old_name}' ({len(old_bytes)}B). In-place overwrite impossible."
                )
            
            idx = header_buffer.find(old_bytes)
            if idx != -1:
                # Overwrite length prefix if GGUF string format specifies length
                # Format: [uint64 length][string utf-8]
                len_offset = idx - 8
                struct.pack_into("<Q", header_buffer, len_offset, len(new_bytes))
                header_buffer[idx : idx + len(new_bytes)] = new_bytes

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T09:51:40.252Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797414700252",
    "title": "In-Place Binary Metadata Rewriting for Multi-Gigabyte Shards",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ista-daslab-deepseek-v4.1-flash-1017-gsq-rco-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "87f1b323ab3f03c9a2d424fac67dcec6acd4e4d2b65ba3ffdf61ee09779aa673"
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
        "Harvested/verified timestamp recorded: 2026-12-16T09:51:40.252Z"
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
  "auth_token": "f9fb231dd29bcd9d6dd37cf2601b23b2ed236513b2e00ace2f5dbd0f3caeecc4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
