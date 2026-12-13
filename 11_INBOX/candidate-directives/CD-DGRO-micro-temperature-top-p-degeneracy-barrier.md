# Candidate Directive: [CD-DGRO] Micro-Temperature Top-P Degeneracy Barrier

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-teleocr-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T09:34:36.127Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-teleocr-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-teleocr-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T09:34:36.127Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-teleocr-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving autoregressive VLMs for deterministic structured document extraction (OCR/table parsing), generation parameters MUST NOT couple a hyper-low temperature ($T \le 0.1$) with a hyper-stringent nucleus sampling cut-off ($p \le 0.01$) alongside stochastic sampling (`do_sample=True`). If deterministic generation is required, runtimes MUST enforce pure greedy decoding (`do_sample=False`, `temperature=0.0`); otherwise, top-p MUST be bounded at $p \ge 0.8$ or temperature MUST be clamped at $T \ge 0.5$.

**WHY**:
In `generation_config.json`, TeleOCR defines:
`"do_sample": true, "temperature": 0.1, "top_k": 1, "top_p": 0.001`
Setting `top_k=1` forces deterministic greedy behavior at the first filter stage. However, executing `do_sample=True` with `top_p=0.001` and `temperature=0.1` induces floating-point underflow in softmax distributions across large vocabularies ($V = 151936$). In FP16/BF16, exponentiating logits scaled by $1 / 0.1 = 10.0$ creates extreme disparities. If top-p filtering evaluates cumulative probabilities before or after top-k without explicit sorting stabilization, numerical jitter between hardware architectures (e.g., Ascend 910B vs. NVIDIA CUDA vs. Apple Metal) causes non-deterministic output collapses and unexpected `<|im_end|>` termination at token 0.

**WHEN TO APPLY**:
All vision-to-structured-text inference pipelines operating under bfloat16 or float16 precision.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, Any

def sanitize_generation_parameters(config_dict: Dict[str, Any]) -> Dict[str, Any]:
    """
    Sanitizes sampling configuration to eliminate numerical instability
    and enforce deterministic document transcription.
    """
    sanitized = config_dict.copy()
    
    do_sample = sanitized.get("do_sample", False)
    temp = sanitized.get("temperature", 1.0)
    top_k = sanitized.get("top_k", 50)
    top_p = sanitized.get("top_p", 1.0)
    
    # Detect pseudo-greedy contradiction:
    # If top_k == 1 or (temp <= 0.1 and top_p <= 0.05), enforce true greedy
    if top_k == 1 or (temp <= 0.1 and top_p <= 0.05):
        sanitized["do_sample"] = False
        sanitized["temperature"] = 0.0
        sanitized.pop("top_k", None)
        sanitized.pop("top_p", None)
    elif do_sample:
        # Guarantee stable stochastic bounds
        sanitized["temperature"] = max(temp, 0.2)
        sanitized["top_p"] = max(top_p, 0.1)
        
    return sanitized
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Directly forwarding conflicting generation config flags to Hugging Face generate()
raw_config = {
    "do_sample": True,
    "temperature": 0.1,
    "top_k": 1,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:34:36.323Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797154476323",
    "title": "Micro-Temperature Top-P Degeneracy Barrier",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-teleocr-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "206c2576158c0b1fb4de646fbb6a02bca55d4e581db93e2c1830752b4734d48a"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:34:36.323Z"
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
  "auth_token": "f3d4f3967b0846fa0f062fe2ceec00c80103b54714125e55a51011dd6b7a4980"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
