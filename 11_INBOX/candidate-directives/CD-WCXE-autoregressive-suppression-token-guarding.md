# Candidate Directive: [CD-WCXE] Autoregressive Suppression Token Guarding

<!-- PROVENANCE_START
{
  "source_repository": "hf-openai-whisper-large-v3-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:35:20.106Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-openai-whisper-large-v3-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-openai-whisper-large-v3-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:35:20.106Z`  
> **Learning ID**: `LEARN-EVO-hf-openai-whisper-large-v3-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Autoregressive sequence-to-sequence decoders that utilize forced prefix tokens and beginning suppression MUST execute token suppression strictly on the first generated decoding position ($t = \text{decoder\_start\_token\_len}$), and MUST NOT enforce `begin_suppress_tokens` on downstream steps, nor suppress token IDs that serve dual semantic roles (such as prepended whitespace).

**WHY**:
In Whisper-large-v3, `begin_suppress_tokens` contains `[220, 50257]`. Token 220 is `" "` (single space). If a naive generation loop applies `begin_suppress_tokens` globally across all generation steps rather than index 0 of the generated text, all spaces are stripped, causing joined-word degenerate sequences (e.g., `"Thequickbrownfox"`). Conversely, if token 220 is NOT suppressed at step 0, the model tends to output a leading stray space or hallucinate empty silence tokens, breaking downstream dynamic time warping and word-level alignment offsets.

**WHEN TO APPLY**:
Any text generation loop, custom Beam Search / Greedy Search runtime, or vLLM/TensorRT-LLM plugin interfacing with Whisper tokenizers where whitespace prefixing is tokenized into isolated ASCII tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

class PositionalSuppressionLogitsProcessor:
    """
    Enforces token suppression strictly at generation step 0,
    preventing both initial whitespace hallucination and downstream whitespace starvation.
    """
    def __init__(self, suppress_tokens: list[int], decoder_start_length: int):
        self.suppress_tokens = torch.tensor(suppress_tokens, dtype=torch.long)
        self.decoder_start_length = decoder_start_length

    def __call__(self, input_ids: torch.Tensor, scores: torch.Tensor) -> torch.Tensor:
        current_seq_len = input_ids.shape[1]
        
        # Invariant: Suppress strictly on the first token step after prefix
        if current_seq_len == self.decoder_start_length:
            scores[:, self.suppress_tokens] = -float("inf")
            
        return scores
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Global masking of suppress_tokens regardless of decoding step
def bad_generate_step(logits, suppress_tokens):
    # This strips token 220 (space) permanently from all generation steps!
    for token in suppress_tokens:
        logits[:, token] = -float("inf")
    return torch.argmax(logits, dim=-1)
```

**VERIFICATION METHOD**:
Validate via property-based assertion in decoding integration tests:
```python
def test_space_token_availability_post_step_zero():
    processor = PositionalSuppressionLogitsProcessor(suppress_tokens=[220, 50257], decoder_start_length=4)
    prefix_ids = torch.tensor([[50258, 50259, 50359, 50364]]) # SOT, EN, TRANSCRIBE, NO_TIMESTAMPS
    scores = torch.zeros((1, 51866))

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:35:20.306Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797669320306",
    "title": "Autoregressive Suppression Token Guarding",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openai-whisper-large-v3-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "20ceea6e9bc12943266ed14ca53014021adf7612c71e34030bd701a9a72ac69b"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:35:20.306Z"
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
  "auth_token": "88f945e3600b5ba9c0dba4f6e516a653ff381642e52a28a769b20bb0f862dbd8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
