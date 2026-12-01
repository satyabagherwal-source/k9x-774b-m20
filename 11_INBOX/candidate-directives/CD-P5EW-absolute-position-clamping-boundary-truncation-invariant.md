# Candidate Directive: [CD-P5EW] Absolute Position Clamping & Boundary Truncation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-baai-bge-small-en-v1.5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T11:43:36.720Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-baai-bge-small-en-v1.5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-baai-bge-small-en-v1.5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T11:43:36.720Z`  
> **Learning ID**: `LEARN-EVO-hf-baai-bge-small-en-v1.5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When tokenizing input texts for BERT-based small bi-encoders, the tokenization subsystem MUST enforce hard truncation at $N \le 512$ (`max_position_embeddings`) before tensor generation, and consumers MUST assert `input_ids.shape[1] <= 512` before execution.

**WHY**:
`BertModel` utilizes absolute learned positional embeddings indexed over $[0, 511]$ (`config.json: "max_position_embeddings": 512`). Forwarding a sequence of length $513$ causes a CUDA assertion or an `IndexError: index out of range in self` within PyTorch's `nn.Embedding(512, 384)` table lookup, aborting worker threads and crashing inference microservice containers.

**WHEN TO APPLY**:
All tokenizer wrapping services, inference batchers, and ONNX Runtime preprocessing graph stages.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def tokenize_bounded(texts: list[str], tokenizer, max_allowed: int = 512) -> dict[str, torch.Tensor]:
    # Defensive clamp: guarantee max_length cannot exceed architecture limit
    target_length = min(max_allowed, 512)
    
    tokens = tokenizer(
        texts,
        padding=True,
        truncation=True,
        max_length=target_length,
        return_tensors="pt"
    )
    
    # Boundary Invariant Assertion
    seq_len = tokens["input_ids"].shape[1]
    assert seq_len <= 512, f"Boundary violation: sequence length {seq_len} exceeds max_position_embeddings (512)"
    return tokens
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Tokenization without explicit truncation parameter
def unsafe_tokenize(texts: list[str], tokenizer):
    # VIOLATION: Defaults to None or unbounded tokenization.
    # An input document with 600 words will produce > 512 tokens.
    tokens = tokenizer(texts, padding=True, return_tensors="pt")
    # CRASH: Model forward will throw CUDA / C++ runtime IndexOutOfBounds exception
    return model(**tokens)
```

**VERIFICATION METHOD**:
Test with synthetic inputs exceeding 512 tokens:
```python
def test_boundary_truncation_enforcement():
    synthetic_overflow = "word " * 1000
    tokens = tokenize_bounded([synthetic_overflow], tokenizer, max_allowed=512)
    assert tokens["input_ids"].shape[1] == 512
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T11:43:36.872Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796125416872",
    "title": "Absolute Position Clamping & Boundary Truncation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-baai-bge-small-en-v1.5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c71ee3641f67c94153fd4b4569f846e820e36734f14629059f29be7f265277f0"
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
        "Harvested/verified timestamp recorded: 2026-12-01T11:43:36.872Z"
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
  "auth_token": "02d9ac266f9c955d2fcfe993480dd876bf2fb230bd3d4956230d5a7a9023758b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
