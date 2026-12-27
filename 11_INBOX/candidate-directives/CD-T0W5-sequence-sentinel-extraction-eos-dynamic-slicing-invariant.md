# Candidate Directive: [CD-T0W5] Sequence Sentinel Extraction (EOS Dynamic Slicing Invariant)

<!-- PROVENANCE_START
{
  "source_repository": "hf-openai-clip-vit-base-patch32-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T10:10:05.168Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-openai-clip-vit-base-patch32-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-openai-clip-vit-base-patch32-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T10:10:05.168Z`  
> **Learning ID**: `LEARN-EVO-hf-openai-clip-vit-base-patch32-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When extracting sentence-level representations from autoregressive or causally masked text encoders, the representation MUST be gathered from the exact index of the terminal End-of-Sequence (`<|endoftext|>`) token for each distinct batch element, and MUST NOT default to index `0` (`[CLS]`) or fixed index `-1` unless verified right-padded without trailing delimiters.

**WHY**:
In causally masked transformers, tokens can only attend to prior tokens ($j \le i$). The `bos_token` at index 0 contains zero contextual information regarding subsequent tokens. Fixed indexing at index `-1` fails catastrophically when sequences are padded to `max_length` (e.g., 77), extracting the representation of arbitrary padding tokens instead of the contextual sentence summary.

**WHEN TO APPLY**:
Any text transformer utilizing causal masks (CLIP, GPT-based models) where pooled representation is aggregated at the terminal delimiter token.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def extract_causal_eos_representation(
    hidden_states: torch.Tensor, 
    input_ids: torch.Tensor, 
    eos_token_id: int
) -> torch.Tensor:
    """
    hidden_states: [Batch, Sequence_Len, Hidden_Dim]
    input_ids:     [Batch, Sequence_Len]
    """
    # Verify shape consistency
    batch_size, seq_len, hidden_dim = hidden_states.shape
    assert input_ids.shape == (batch_size, seq_len), "Mismatched hidden states and input_ids"

    # Identify dynamic EOS positions: takes the first occurrence of eos_token_id
    # In CLIP, argmax over equality condition pinpoints exact EOS index
    eos_mask = (input_ids == eos_token_id)
    if not eos_mask.any(dim=-1).all():
        raise ValueError("Malformed batch: one or more sequences lack an explicit EOS token.")

    eos_indices = eos_mask.int().argmax(dim=-1) # Shape: [Batch]

    # Gather hidden states at EOS coordinates: [Batch, 1, Hidden_Dim]
    expanded_indices = eos_indices.view(batch_size, 1, 1).expand(-1, 1, hidden_dim)
    pooled_output = torch.gather(hidden_states, 1, expanded_indices).squeeze(1)
    
    return pooled_output
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Static slice assuming final index or CLS index for causal representation
def broken_extract(hidden_states, input_ids):
    # ERROR: CLS token (index 0) has causal attention mask preventing it from seeing any other token!
    return hidden_states[:, 0, :]

def broken_padded_extract(hidden_states):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T10:10:05.381Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798366205381",
    "title": "Sequence Sentinel Extraction (EOS Dynamic Slicing Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openai-clip-vit-base-patch32-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "cdd9080c8415ad8ae73c7028bcd951dd56a80f275e58efedae45abcdb1c13bb6"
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
        "Harvested/verified timestamp recorded: 2026-12-27T10:10:05.381Z"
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
  "auth_token": "414c16fc378f4298bfaf9ddc1e573a5310a8e92f6c55a79aa5ddad8876938cfa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
