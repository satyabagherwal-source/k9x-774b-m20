# Candidate Directive: [CD-I1CE] Multi-EOS Array Tokenizer Stop-Condition Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-taichuai-zdtaichu5.0-9b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T10:48:46.512Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-taichuai-zdtaichu5.0-9b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-taichuai-zdtaichu5.0-9b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T10:48:46.512Z`  
> **Learning ID**: `LEARN-EVO-hf-taichuai-zdtaichu5.0-9b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving LLMs whose `generation_config.json` specifies an array of stop tokens for `eos_token_id` (e.g., `[248044, 248040, 248046]`), inference generators and agent tool-calling loops **MUST** treat termination evaluation as an exact membership set operation over all configured token IDs, and **MUST NOT** cast `eos_token_id` to a single primitive scalar integer or read exclusively from `tokenizer.eos_token_id`.

**WHY**:
In `ZDTaichu5.0-9B`, `eos_token_id` is compound: `248044` (`<|endoftext|>`), `248040` (`<|im_end|>`), and `248046` (model config default). If an agent runtime reads `tokenizer.eos_token_id` (which resolves to `248040` / `<|im_end|>`), emissions of `<|endoftext|>` (`248044`) will bypass the generator break condition, continuing autoregressive generation until reaching `max_new_tokens` (262,144 limit), causing infinite generation loops, GPU compute exhaustion, context overflow, and corrupted multi-turn chat framing.

**WHEN TO APPLY**:
Every inference pipeline, streaming server, chat completion wrapper, or agent execution harness consuming multi-token vocabulary checkpoints.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Union, List, Set, Iterable
import torch

class GenerationTerminationContract:
    def __init__(self, eos_token_id: Union[int, List[int], Set[int], None]):
        if eos_token_id is None:
            self.eos_token_ids: Set[int] = set()
        elif isinstance(eos_token_id, int):
            self.eos_token_ids = {eos_token_id}
        elif isinstance(eos_token_id, Iterable):
            self.eos_token_ids = set(eos_token_id)
        else:
            raise TypeError(f"Invalid eos_token_id type: {type(eos_token_id)}")

    def should_terminate(self, next_tokens: torch.Tensor) -> torch.Tensor:
        """Determines which sequences in the batch have hit ANY valid EOS condition.
        
        Args:
            next_tokens: Tensor of shape (batch_size,) or (batch_size, 1)
        Returns:
            torch.BoolTensor of shape (batch_size,)
        """
        flat_tokens = next_tokens.view(-1)
        is_eos = torch.zeros_like(flat_tokens, dtype=torch.bool)
        for eos_id in self.eos_token_ids:
            is_eos |= (flat_tokens == eos_id)
        return is_eos
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL BUG: Collapsing EOS list into first item or relying on single tokenizer.eos_token_id
def unsafe_generate_loop(model, input_ids, config):
    # BUG: If config.eos_token_id is [248044, 248040, 248046], config.eos_token_id[0] misses the others!
    eos_id = config.eos_token_id if isinstance(config.eos_token_id, int) else config.eos_token_id[0]
    
    for _ in range(1024):
        logits = model(input_ids)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T10:48:46.669Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796467726669",
    "title": "Multi-EOS Array Tokenizer Stop-Condition Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-taichuai-zdtaichu5.0-9b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5d1dd3efccfecb74b43d6b8c0b6910b3957840f506fd06d51f35b827c13f7978"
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
        "Harvested/verified timestamp recorded: 2026-12-05T10:48:46.669Z"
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
  "auth_token": "28a54d4494e2b3d8ded2a2297d985f4f7a245623481a8446d0cc8eb3d4b61328"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
