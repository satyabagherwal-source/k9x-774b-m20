# Candidate Directive: [CD-46Z7] RoPE Base Frequency Invariance Under Context Extension

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-meta-llama-3-8b-instruct-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T11:29:23.367Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-meta-llama-3-8b-instruct-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-meta-llama-3-8b-instruct-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T11:29:23.367Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-meta-llama-3-8b-instruct-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When initializing positional embeddings for Llama 3 8B, the inverse frequency computation MUST initialize $\theta = 500,000.0$ as a single-precision floating point scalar and compute frequencies using double precision (`float64`) prior to downcasting to the target execution dtype (`bfloat16`/`float16`). Runtime code MUST NOT use the legacy default $\theta = 10,000.0$.

**WHY**:
Because $\theta = 500,000$, the dynamic range of rotation angles across the 128-dimensional head is drastically wider than in Llama 1/2. Computing inverse frequencies in half-precision or single-precision introduces cumulative rounding errors at the higher head dimensions ($d \in [64, 128]$). This numerical drift de-synchronizes the phase angles for sequences exceeding 2,048 tokens, resulting in attention score degradation and gibberish token generation.

**WHEN TO APPLY**:
All custom implementations of Rotary Embedding layers, model conversion scripts (e.g., Torch to ONNX/TensorRT/GGUF), and dynamic context scaling layers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def compute_llama3_rope_frequencies(
    dim: int = 128,
    theta: float = 500000.0,
    device: torch.device = torch.device("cpu")
) -> torch.Tensor:
    """
    Computes RoPE frequencies with high-precision intermediate math
    to preserve rotational angles for context windows up to 8192 tokens.
    """
    # Force float64 for intermediate calculation to avoid exponent truncation
    dim_range = torch.arange(0, dim, 2, dtype=torch.float64, device=device)
    inv_freq = 1.0 / (theta ** (dim_range / dim))
    return inv_freq.to(torch.float32)
```

**NEGATIVE CONSTRAINT**:
```python
# FAILS: Catastrophic precision loss at theta=500000.0
def bad_rope_frequencies(dim=128):
    # BUG: Hardcoded default theta=10000 and direct bfloat16 math destroys high-frequency components
    theta = 10000.0
    inv_freq = 1.0 / (theta ** (torch.arange(0, dim, 2).bfloat16() / dim))
    return inv_freq
```

**VERIFICATION METHOD**:
Verify that the relative numerical error between the computed inverse frequencies and analytical double-precision ground truth does not exceed $1 \times 10^{-6}$:
```python
def test_rope_numerical_drift():
    ref_inv_freq = compute_llama3_rope_frequencies(dim=128, theta=500000.0)
    assert torch.isclose(ref_inv_freq[0], torch.tensor(1.0, dtype=torch.float32))
    # Check lowest frequency bound matches expected analytical value
    expected_last = 1.0 / (500000.0 ** (126.0 / 128.0))
    assert abs(ref_inv_freq[-1].item() - expected_last) < 1e-7
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T11:29:23.538Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797679763538",
    "title": "RoPE Base Frequency Invariance Under Context Extension",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-meta-llama-3-8b-instruct-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "10e94a14d9849755e09395cd4958b5b618368bd82d68a1b8f8284689eceb598f"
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
        "Harvested/verified timestamp recorded: 2026-12-19T11:29:23.538Z"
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
  "auth_token": "2b8e9ef48aa74a36ef07a39fc7d0599dec9c4ef42cdf80ffec236f845525947c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
