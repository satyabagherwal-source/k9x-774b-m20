# Candidate Directive: [CD-SRES] Dual-Type EOS Token Invariant in Generation Configs

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-autotrust-decider-pro-vision-27b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T13:57:24.140Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-autotrust-decider-pro-vision-27b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-autotrust-decider-pro-vision-27b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T13:57:24.140Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-autotrust-decider-pro-vision-27b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When configuring Hugging Face generation parameters, `eos_token_id` MUST be typed and handled as `Union[int, List[int], Set[int]]` in all tokenizer interfaces, inference runtimes, and engine parsers. Serialization code MUST NOT assume scalar integers for termination tokens, and termination checks MUST use set-membership operations rather than identity/equality comparisons.

**WHY**:
Modern multimodal chat and decision models employ split termination semantics: `248044` (`<|endoftext|>`) for document termination and `248046` (`<|im_end|>`) for conversational turn boundaries. If downstream inference engines (or custom runtime loops) perform `next_token == generation_config.eos_token_id` assuming an integer, passing a list `[248046, 248044]` yields `False` on every iteration, triggering runaway token generation up to `max_length`, saturating KV-caches, and causing OOM panics.

**WHEN TO APPLY**:
Apply in any generative model inference harness, streaming token loop, vLLM worker wrapper, TensorRT-LLM orchestrator, or Python/Rust serving layer interacting with contemporary chat architectures (Qwen, Llama 3, Mistral).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Set, Union, Sequence, Optional

class TokenTerminationGuard:
    def __init__(self, eos_token_id: Optional[Union[int, Sequence[int]]]):
        if eos_token_id is None:
            self._eos_set: Set[int] = set()
        elif isinstance(eos_token_id, int):
            self._eos_set: Set[int] = {eos_token_id}
        elif isinstance(eos_token_id, (list, tuple, set)):
            self._eos_set: Set[int] = set(int(t) for t in eos_token_id)
        else:
            raise TypeError(f"Unsupported eos_token_id type: {type(eos_token_id)}")

    def is_terminated(self, token_id: int) -> bool:
        # Micro-optimized O(1) set membership check
        return token_id in self._eos_set

    @property
    def canonical_eos(self) -> int:
        """Returns the primary EOS for padding fallback."""
        if not self._eos_set:
            raise ValueError("No EOS token configured")
        return next(iter(self._eos_set))
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Fails fatally when eos_token_id is [248046, 248044]
def check_should_stop(token: int, config) -> bool:
    # BUG: int == list evaluates to False permanently -> Infinite generation loop!
    return token == config.eos_token_id
```

**VERIFICATION METHOD**:
```python
import pytest

def test_eos_termination_guard():

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T13:57:24.288Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796392644288",
    "title": "Dual-Type EOS Token Invariant in Generation Configs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-autotrust-decider-pro-vision-27b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e690ace11fd4e8d3b90a2b6bd6c6d1a4b9e3828557034cf57a3cf4543c39366e"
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
        "Harvested/verified timestamp recorded: 2026-12-04T13:57:24.289Z"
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
  "auth_token": "f1530702c20e50b8e342ce23db38adc86095f26528d0a3d130c309caeee9e85e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
