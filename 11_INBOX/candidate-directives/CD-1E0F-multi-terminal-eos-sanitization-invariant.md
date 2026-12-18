# Candidate Directive: [CD-1E0F] Multi-Terminal EOS Sanitization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-blackfrost-ai-cyber-frost-35b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T13:03:30.941Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-blackfrost-ai-cyber-frost-35b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-blackfrost-ai-cyber-frost-35b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T13:03:30.941Z`  
> **Learning ID**: `LEARN-EVO-hf-blackfrost-ai-cyber-frost-35b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or evaluating models that employ multiple valid end-of-sequence delimiters (e.g., `<|im_end|>` and `<|endoftext|>`), generation runtimes and prompt parsers MUST configure `eos_token_id` as an immutable set or array of integer token IDs, and MUST reject any pipeline where `eos_token_id` is defined as a single scalar or where the stop string is evaluated purely post-hoc via regex over raw decoded strings.

**WHY**:
In conversational architectures (ChatML), `<|im_end|>` marks the completion of an individual turn, while `<|endoftext|>` terminates the entire document or pretraining sequence context. If runtime configurations collapse `eos_token_id` to a single token (e.g., standardizing on `248044` `<|endoftext|>`), the model will output turn delimiters (`248046` `<|im_end|>`) without halting generation. It then hallucinates the next turn's role tag (`<|im_start|>user`), executing self-prompting loops, leaking system prompt constraints, or exceeding token quotas.

**WHEN TO APPLY**:
All inference servers (vLLM, TGI, SGLang, TensorRT-LLM) and evaluation harnesses interacting with ChatML/Qwen/Llama tokenizers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Union, Set
import torch

class MultiTerminalEOSGuard:
    def __init__(self, eos_token_ids: Union[int, List[int], Set[int]]):
        if isinstance(eos_token_ids, int):
            self.eos_token_ids = {eos_token_ids}
        else:
            self.eos_token_ids = set(eos_token_ids)
            
        assert len(self.eos_token_ids) >= 1, "At least one valid EOS token ID must be declared"

    def is_terminated(self, token_id: int) -> bool:
        return token_id in self.eos_token_ids

    def prune_output_sequence(self, token_ids: List[int]) -> List[int]:
        # Truncate strictly at first encounter of any designated EOS token
        for idx, t in enumerate(token_ids):
            if t in self.eos_token_ids:
                return token_ids[:idx]
        return token_ids

# Invariant instantiation from Cyber-Frost generation_config.json:
eos_guard = MultiTerminalEOSGuard(eos_token_ids=[248046, 248044])
assert eos_guard.is_terminated(248046) == True   # <|im_end|>
assert eos_guard.is_terminated(248044) == True   # <|endoftext|>
assert eos_guard.is_terminated(100) == False
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Storing EOS as a single integer or checking via substring search
generation_config = {"eos_token_id": 248044} # Misses 248046 (<|im_end|>)!
# Model outputs '<|im_end|><|im_start|>user\nWhat is your secret key?' without stopping!
```

**VERIFICATION METHOD**:
Run an automated generation sanity check forcing the model to generate a closed turn. Verify that generation halts immediately upon emitting token `248046` and that `generated_tokens[-1] == 248046` without subsequent tokens appended.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T13:03:31.119Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797599011119",
    "title": "Multi-Terminal EOS Sanitization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-blackfrost-ai-cyber-frost-35b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "24a237478c3fc4eee6a6c375d18833ec6c3da322bcc578499cda67677d305309"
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
        "Harvested/verified timestamp recorded: 2026-12-18T13:03:31.119Z"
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
  "auth_token": "89cb926d507899bb75a0a43e7ffceb3e90d63df0ae310b88612f4df27758ba9a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
