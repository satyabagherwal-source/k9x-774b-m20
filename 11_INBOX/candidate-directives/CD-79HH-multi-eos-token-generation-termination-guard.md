# Candidate Directive: [CD-79HH] Multi-EOS Token Generation Termination Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-jev-27b-vl-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:02:27.479Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-jev-27b-vl-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-jev-27b-vl-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:02:27.479Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-jev-27b-vl-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When generating autoregressive completions using tokenizers with multiple End-Of-Sequence tokens (e.g., both `<|im_end|>` (248046) and `<|endoftext|>` (248044)), the decoding loop MUST treat the EOS parameter strictly as an invariant set (`Set[int]`) and verify termination at every decoding step against the entire set. The decider MUST NOT collapse `eos_token_id` to a scalar integer (`int(eos_token_id)`).

**WHY**:
In chat and vision-language instruction formats, `<|im_end|>` delimits turn-level completion, while `<|endoftext|>` delimits the entire multimodal sample boundary. If the generation runtime only watches for scalar `eos_token_id: 248044`, generation will run past `<|im_end|>`, emitting hallucinated next-turn prompt injections, leaking internal decision masks, and exhausting max token budgets.

**WHEN TO APPLY**:
All inference loops, vLLM worker schedulers, and token streaming proxies interfacing with models with compound termination configs (`eos_token_id: [248046, 248044]`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Union, List, Set
import torch

class SafeEOSLoopController:
    """
    Enforces termination invariance against compound EOS token definitions.
    Prevents token runaways and prompt injection bleed-through.
    """
    def __init__(self, eos_token_id: Union[int, List[int], Set[int]]):
        if isinstance(eos_token_id, int):
            self.eos_token_ids: Set[int] = {eos_token_id}
        elif isinstance(eos_token_id, (list, tuple, set)):
            self.eos_token_ids: Set[int] = set(eos_token_id)
        else:
            raise TypeError(f"Invalid type for eos_token_id: {type(eos_token_id)}")

    def is_terminated(self, next_tokens: torch.Tensor) -> torch.Tensor:
        """
        Evaluates batch termination.
        next_tokens shape: [batch_size, 1] or [batch_size]
        Returns: Boolean Tensor of shape [batch_size]
        """
        tokens_flat = next_tokens.view(-1)
        # Create a boolean mask initialized to False
        termination_mask = torch.zeros(
            tokens_flat.shape, dtype=torch.bool, device=tokens_flat.device
        )
        for eos_id in self.eos_token_ids:
            termination_mask = termination_mask | (tokens_flat == eos_id)
        return termination_mask
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Unsafe scalar casting of composite EOS tokens
def generate_step(logits, eos_token_id):
    next_token = torch.argmax(logits, dim=-1)
    # FATAL BUG: If eos_token_id is a list [248046, 248044],

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:02:27.653Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796976147653",
    "title": "Multi-EOS Token Generation Termination Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-jev-27b-vl-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9b93a1338964d25f5e3317fc7ed2581435f7e605c5944a0c53df0b9014b1361d"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:02:27.653Z"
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
  "auth_token": "0ffdc405798f81ddbfecb2acd2838ac9355c3e067f0dccf44bec506e8e94c91d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
