# Candidate Directive: [CD-A6UW] Invariant Calibration Distribution for Low-Bit IMATRIX Quantization

<!-- PROVENANCE_START
{
  "source_repository": "hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T11:50:59.233Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T11:50:59.233Z`  
> **Learning ID**: `LEARN-EVO-hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When generating an importance matrix (`imatrix.dat`) for mixed-quantization architectures (GGUF/GGML), the calibration dataset MUST include structured syntax tokens (JSON, Python AST, Markdown, regex), reasoning tokens (`<think>` blocks), and multi-lingual sequences. It MUST NOT use purely unstructured conversational text or simple Wikipedia dumps.

**WHY**:
Unstructured text calibration fails to activate edge-case attention heads responsible for syntactic closure (e.g., closing delimiters `}`, `]`, reasoning tags). When quantized below 5 bits without activated importance matrices on these heads, the scale parameters underestimate their significance. This triggers generation lock-ups, invalid JSON/AST production, and infinite loops in reasoning streams.

**WHEN TO APPLY**:
Apply in any post-training pipeline converting PyTorch floating-point tensors (FP16/BF16) into block-quantized formats (GGUF, EXL2, AWQ) via calibrated weight-reduction engines (`llama-imatrix`, `AutoAWQ`, `vLLM`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# imatrix_calibration_builder.py
import json
from pathlib import Path
from typing import Generator, List

class ImatrixCorpusValidator:
    REQUIRED_TAXONOMIES = {"code_ast", "reasoning_trace", "multilingual", "unstructured"}
    MIN_TOTAL_CHUNKS = 100
    CHUNK_BYTE_LIMIT = 4096

    @staticmethod
    def validate_and_compile_corpus(
        taxonomies: dict[str, List[str]], output_path: Path
    ) -> Path:
        missing = ImatrixCorpusValidator.REQUIRED_TAXONOMIES - set(taxonomies.keys())
        if missing:
            raise ValueError(f"CRITICAL: Missing essential calibration taxonomy: {missing}")

        collected_chunks = 0
        with output_path.open("w", encoding="utf-8") as out_fp:
            for category, samples in taxonomies.items():
                for sample in samples:
                    cleaned_sample = sample.strip()
                    if not cleaned_sample:
                        continue
                    # Ensure explicit delimiter separation to avoid sequence boundary bleed
                    chunk_payload = {
                        "category": category,
                        "text": cleaned_sample
                    }
                    out_fp.write(json.dumps(chunk_payload) + "\n")
                    collected_chunks += 1

        if collected_chunks < ImatrixCorpusValidator.MIN_TOTAL_CHUNKS:
            raise AssertionError(
                f"Insufficient calibration mass: {collected_chunks} < "
                f"{ImatrixCorpusValidator.MIN_TOTAL_CHUNKS}"
            )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T11:50:59.380Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796385059380",
    "title": "Invariant Calibration Distribution for Low-Bit IMATRIX Quantization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "27e028895aec63342edfd8cf82c32d0f0721c0b91797e9ee660f7b1da6e62c76"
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
        "Harvested/verified timestamp recorded: 2026-12-04T11:50:59.381Z"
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
  "auth_token": "426ad24cf5c1b6b9833c7e73ada75bb65d875d9e9bd87974a1fe6d68df629a35"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
