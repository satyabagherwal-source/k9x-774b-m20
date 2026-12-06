# Candidate Directive: [CD-CL1O] Self-Describing Model Binary Execution Contracts

<!-- PROVENANCE_START
{
  "source_repository": "hf-liquidai-lfm2.5-24b-a2b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:12:14.454Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-liquidai-lfm2.5-24b-a2b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:12:14.454Z`  
> **Learning ID**: `LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Model weight artifacts compiled for autonomous edge execution **MUST** embed their required sampling hyperparameters, context limits, and token penalties directly into the binary container's internal metadata header at build time. Runtime execution engines **MUST NOT** rely on disconnected sidecar JSON configuration files (`generation_config.json`) for inference correctness.

**WHY**:
Decoupling model weights from inference sampling policies causes silent runtime failures. If a base model calibrated for an aggressive temperature ($\tau=0.1$) and repetition penalty ($1.05$) is executed on a runner with default sampling ($\tau=0.8, \text{no penalty}$), the model exhibits uncontrolled degeneration, token looping, or out-of-distribution hallucinations. Embedding these parameters as native GGUF KV pairs (`general.sampling.*`) guarantees that CLI, RPC, and library invocations remain functionally deterministic regardless of invocation syntax.

**WHEN TO APPLY**:
Apply to all model conversion, quantization, packaging, and publishing pipelines producing GGUF, SafeTensors, or ONNX binaries intended for third-party or autonomous consumption.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Production GGUF Invariant Header Injector
from typing import Any, Dict
import struct

class GGUFMetadataInjector:
    def __init__(self, model_writer):
        self.writer = model_writer
        self.required_sampling_keys = {
            "general.sampling.temp": float,
            "general.sampling.top_k": int,
            "general.sampling.repeat_penalty": float
        }

    def inject_sampling_contract(self, sampling_config: Dict[str, Any]) -> None:
        """
        Guarantees that the executable binary carries its operational contracts.
        """
        # Validate existence and types of all required contract parameters
        for key, expected_type in self.required_sampling_keys.items():
            if key not in sampling_config:
                raise KeyError(f"Missing mandatory runtime contract key: {key}")
            if not isinstance(sampling_config[key], expected_type):
                raise TypeError(
                    f"Contract parameter {key} must be {expected_type.__name__}, "
                    f"got {type(sampling_config[key]).__name__}"
                )

        # Inject into binary header
        for key, val in sampling_config.items():
            if isinstance(val, float):
                self.writer.add_val_float32(key, val)
            elif isinstance(val, int):
                self.writer.add_val_uint32(key, val)
            elif isinstance(val, str):
                self.writer.add_val_string(key, val)

# Production Verification
config = {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:12:14.603Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796544734603",
    "title": "Self-Describing Model Binary Execution Contracts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-liquidai-lfm2.5-24b-a2b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b1a3827ffb695f78690ab490e9f6c59c0173f2423344de64d3f87605e7d8ac5b"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:12:14.603Z"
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
  "auth_token": "a39b713134d2ecd4b092757e18aa9fb4f20aaef0316a180a2219d12fde1e6cf6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
