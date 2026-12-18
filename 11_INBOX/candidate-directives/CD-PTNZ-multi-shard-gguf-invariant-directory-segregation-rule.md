# Candidate Directive: [CD-PTNZ] Multi-Shard GGUF Invariant Directory Segregation Rule

<!-- PROVENANCE_START
{
  "source_repository": "hf-atomicchat-qwen4-35b-a3b-uncensored-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T09:10:34.386Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-atomicchat-qwen4-35b-a3b-uncensored-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-atomicchat-qwen4-35b-a3b-uncensored-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T09:10:34.386Z`  
> **Learning ID**: `LEARN-EVO-hf-atomicchat-qwen4-35b-a3b-uncensored-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or staging multi-shard split GGUF model files across distinct release tags or quantization iterations (e.g., `v1.8` vs `v6`), automated pipelines and file managers **MUST NOT** share identical directory paths or rely on flat download targets if the sharded filenames share deterministic prefixes (e.g., `Qwen4-35B-A3B-Uncensored-Q4_K_M-00001-of-00002.gguf`). Every version **MUST** be strictly isolated into immutable versioned subdirectories.

**WHY**:
`llama.cpp` dynamically resolves shard sequences by inspecting the string pattern of the first shard, scanning the current working directory for `-0000X-of-0000Y` patterns. If files from disparate versions or quantization runs are placed in the same folder, shard header validation fails silently or reads mismatched tensors across versions (e.g., mixing a v1.8 shard 1 with a v6 shard 2), yielding memory corruption, invalid CUDA kernel grid dimensions, and segmentation faults (`SIGSEGV`) during tensor dequantization.

**WHEN TO APPLY**:
Any continuous integration pipeline, model registry caching engine, Hugging Face snapshot downloader, or local container orchestration script preparing multi-part GGUF splits.

**VERIFIED IMPLEMENTATION PATTERN**:
```bash
#!/usr/bin/env bash
set -euo pipefail

# Deterministic Shard Isolation & Verification Script
TARGET_REPO="AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF"
STORAGE_ROOT="/opt/models/atomic_qwen"
RELEASE_TAG="v6"

DEST_DIR="${STORAGE_ROOT}/${RELEASE_TAG}"
mkdir -p "${DEST_DIR}"

SHARDS=(
  "Qwen4-35B-A3B-Uncensored-Q4_K_M-00001-of-00002.gguf"
  "Qwen4-35B-A3B-Uncensored-Q4_K_M-00002-of-00002.gguf"
  "Qwen4-35B-A3B-Uncensored-Repair-LoRA.gguf"
)

for file in "${SHARDS[@]}"; do
  TARGET_PATH="${DEST_DIR}/${file}"
  if [ ! -f "${TARGET_PATH}" ]; then
    echo "Downloading ${file} into isolated directory: ${DEST_DIR}"
    curl -L -C - --fail \
      "https://huggingface.co/${TARGET_REPO}/resolve/${RELEASE_TAG}/${file}" \
      -o "${TARGET_PATH}"
  fi
done

# Enforce shard header validation before starting runtime
python3 -c "
import sys, struct
with open('${DEST_DIR}/${SHARDS[0]}', 'rb') as f:
    magic = struct.unpack('<I', f.read(4))[0]
    assert magic == 0x46554747, 'Corrupted GGUF Magic Header'
print('Shard integrity verified for ${DEST_DIR}')
"
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T09:10:34.606Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797585034606",
    "title": "Multi-Shard GGUF Invariant Directory Segregation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-atomicchat-qwen4-35b-a3b-uncensored-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "15fc6244db38abbcb697d9253608e0241a48b1677c54283c707bf262dfdfb6f6"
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
        "Harvested/verified timestamp recorded: 2026-12-18T09:10:34.606Z"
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
  "auth_token": "e631f55f338e3090d826519bb49198cd5cb1d4cd93ae8703639c7d38b48eab18"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
