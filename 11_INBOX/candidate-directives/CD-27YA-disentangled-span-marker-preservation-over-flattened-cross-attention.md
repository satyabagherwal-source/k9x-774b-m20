# Candidate Directive: [CD-27YA] Disentangled Span Marker Preservation Over Flattened Cross-Attention

<!-- PROVENANCE_START
{
  "source_repository": "hf-fastino-gliner2.5-decide-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T09:40:29.337Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-fastino-gliner2.5-decide-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-fastino-gliner2.5-decide-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T09:40:29.337Z`  
> **Learning ID**: `LEARN-EVO-hf-fastino-gliner2.5-decide-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When fine-tuning or loading DeBERTa-v2/v3 architectures using dynamic span markers (`markerV0`) and shared attention keys (`share_att_key: true`), sub-token pooling MUST anchor to the initial constituent token (`token_pooling: "first"`), and special marker tokens MUST be assigned dedicated, immutable index slots outside the standard BPE/WordPiece vocabulary range.

**WHY**:
DeBERTa-v3 utilizes disentangled position-to-content (`p2c`) and content-to-position (`c2p`) matrices calculated on relative distance buckets. When labels are injected dynamically into the context stream:
1. Mean or max pooling causes boundary smearing across sub-tokens, polluting the span marker embedding with semantic noise from subsequent word pieces.
2. In-vocabulary replacement or naive tokenization of structural delimiters (`[SEP_STRUCT]`, `[P]`) causes the relative position encoder to treat delimiters as standard semantic tokens, degrading span edge resolution.

**WHEN TO APPLY**:
Applies to any model architecture implementing span-level metric learning, entity recognition, or dynamic schema classification over DeBERTa-v2, DeBERTa-v3, or custom relative-position transformer backbones.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def extract_first_subtoken_representations(
    hidden_states: torch.Tensor,
    subtoken_mask: torch.Tensor,
    span_indices: torch.Tensor
) -> torch.Tensor:
    """
    Extracts isolated span embeddings using 'first' token pooling invariant.
    
    hidden_states: (Batch, Seq_Len, Hidden_Dim)
    subtoken_mask: (Batch, Seq_Len) - 1 for first subtoken, 0 for continuation subwords
    span_indices: (Batch, Num_Spans, 2) - [start, end] positions
    """
    # Enforce sub-token masking invariant: ignore continuation wordpieces
    masked_states = hidden_states * subtoken_mask.unsqueeze(-1)
    
    batch_size, num_spans, _ = span_indices.shape
    hidden_dim = hidden_states.size(-1)
    
    span_starts = span_indices[:, :, 0] # (Batch, Num_Spans)
    
    # Gather first token representation directly
    gather_idx = span_starts.unsqueeze(-1).expand(batch_size, num_spans, hidden_dim)
    first_token_reps = torch.gather(masked_states, 1, gather_idx)
    
    return first_token_reps
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Mean pooling across sub-tokens with arbitrary boundary averaging
def bad_span_pooling(hidden_states: torch.Tensor, start_idx: int, end_idx: int) -> torch.Tensor:
    # Violates boundary isolation: sub-tokens smear the structural delimiter representations
    # into downstream decision heads, causing severe cross-attention leakage.
    return torch.mean(hidden_states[:, start_idx:end_idx, :], dim=1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:40:29.505Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796463629505",
    "title": "Disentangled Span Marker Preservation Over Flattened Cross-Attention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-fastino-gliner2.5-decide-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c3ab17e870ee7eaf57c5fd84429f04680ed4765a02c38cad3428a3a101a26ab7"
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
        "Harvested/verified timestamp recorded: 2026-12-05T09:40:29.505Z"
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
  "auth_token": "3a1ec5e4e407aea7defd19789c721b9ca6cae0617be2834f3c89b2f0c834fe75"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
