# Candidate Directive: [CD-HC6Z] Multi-Terminal Generation Halting Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-qwen-qwen3-14b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T08:28:01.937Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-qwen-qwen3-14b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-qwen-qwen3-14b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T08:28:01.937Z`  
> **Learning ID**: `LEARN-EVO-hf-qwen-qwen3-14b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When autoregressive models use distinct structural end-of-turn delimiters (e.g., `<|im_end|>`) alongside generic stream terminal delimiters (e.g., `<|endoftext|>`), runtime generation configurations MUST define `eos_token_id` as an immutable array/set of all terminating IDs, and generation loops MUST terminate on ANY element match.

**WHY**:
If `eos_token_id` is defined as a single scalar (e.g., `151645`), emission of base sequence terminator tokens (`151643`) by the model will fail to halt decoding. The generation loop will continue appending gibberish or hallucinated user-assistant turns until hitting `max_new_tokens`, inducing GPU starvation, budget drain, and output corruption.

**WHEN TO APPLY**:
Autoregressive token generation engines (vLLM, HuggingFace `generate`, TensorRT-LLM, TGI, SGLang) processing chat templates with distinct special tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from typing import Set

class SafeAutoregressiveGenerator:
    def __init__(self, model, eos_token_ids: Set[int], pad_token_id: int):
        self.model = model
        self.eos_token_ids = set(eos_token_ids)
        self.pad_token_id = pad_token_id
        assert len(self.eos_token_ids) > 0, "Must specify at least one EOS token ID"

    def step_is_complete(self, next_tokens: torch.Tensor, finished_mask: torch.Tensor) -> torch.Tensor:
        """
        next_tokens: [BatchSize]
        finished_mask: [BatchSize] (bool tensor)
        """
        # Vectorized check across all configured EOS token IDs
        is_eos = torch.zeros_like(finished_mask, dtype=torch.bool)
        for eos_id in self.eos_token_ids:
            is_eos = is_eos | (next_tokens == eos_id)
            
        return finished_mask | is_eos
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Hardcoding a single scalar EOS token check or using truthy checks on multi-value configs
def unsafe_step(next_token: int, config: dict):
    # If config["eos_token_id"] is [151645, 151643], next_token == config["eos_token_id"] evaluates to False!
    if next_token == config["eos_token_id"]:
        return True
    return False
```

**VERIFICATION METHOD**:
Unit test verifying both scalar-to-list normalization and early termination when any configured token ID is encountered:
```python
def test_eos_multi_token_termination():
    eos_set = {151645, 151643}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:28:02.170Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798619282170",
    "title": "Multi-Terminal Generation Halting Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-qwen-qwen3-14b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f9f5a128cdaac89820ec8ca9c565cffa839f3c352213a6800bf2816128f44c29"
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:28:02.170Z"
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
  "auth_token": "03a0d32caf37d06936afa98aa05fc456e1ff54606b10ffe6d81e4953c1f971f9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
