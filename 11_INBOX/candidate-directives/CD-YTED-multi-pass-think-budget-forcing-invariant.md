# Candidate Directive: [CD-YTED] Multi-Pass Think-Budget Forcing Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-sliderforthewin-looped-qwen4-35b-a3b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T11:09:32.477Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-sliderforthewin-looped-qwen4-35b-a3b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-sliderforthewin-looped-qwen4-35b-a3b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T11:09:32.477Z`  
> **Learning ID**: `LEARN-EVO-hf-sliderforthewin-looped-qwen4-35b-a3b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When benchmarking recurrent or looped reasoning models against sequential test-time compute (e.g., chain-of-thought `<think>` generation), evaluations MUST enforce an absolute token budget ceiling across ALL arms, including dedicated answer reservations. Unforced early stopping or unequal token caps across arms MUST NOT be used to claim algorithmic compute-efficiency gains.

**WHY**:
Looped transformer iterations compress latent reasoning into depth passes, shortening output token length. If evaluated unforced against baseline models that run until an unconstrained `</think>` delimiter, apparent accuracy deltas are confounded by baseline truncation against context windows or variance in output length caps, yielding false positive breakthroughs (such as the refuted $+18.3\text{ pp}$ single-seed gain in v1.0).

**WHEN TO APPLY**:
Benchmarking speculative decoders, recurrent transformers, early-exit architectures, and variable-depth reasoning agents in any LLM evaluation harness (vLLM, MLX, Hugging Face).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def execute_controlled_rollout(
    model, 
    tokenizer, 
    prompt: str, 
    total_budget: int = 32768, 
    answer_reserve: int = 4096
) -> dict:
    think_budget = total_budget - answer_reserve
    assert think_budget > 0, "Invalid budget allocation: no space for think phase"
    
    # Phase 1: Forced thinking phase with hard cap
    inputs = tokenizer(prompt, return_tensors="pt")
    prompt_len = inputs.input_ids.shape[-1]
    
    generation_kwargs = {
        "max_new_tokens": think_budget,
        "stop_strings": ["</think>"],
        "tokenizer": tokenizer,
    }
    
    # Generate thought phase
    think_output = model.generate(**inputs, **generation_kwargs)
    think_tokens_used = think_output.shape[-1] - prompt_len
    
    # Phase 2: Guarantee minimum answer reserve regardless of think length
    remaining_tokens = total_budget - think_tokens_used
    assert remaining_tokens >= answer_reserve, "Answer reserve compromised"
    
    final_output = model.generate(
        think_output, 
        max_new_tokens=remaining_tokens,
        pad_token_id=tokenizer.eos_token_id
    )
    
    return {
        "full_tokens": final_output,
        "think_tokens_used": think_tokens_used,
        "remaining_reserve": remaining_tokens

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T11:09:32.629Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797592172629",
    "title": "Multi-Pass Think-Budget Forcing Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-sliderforthewin-looped-qwen4-35b-a3b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7bfdf832c0b9e592cb6d83d82c63e6daa2b2fe37f93e3ba96ab504d9a13472e9"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-18T11:09:32.629Z"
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
  "auth_token": "73b8b1f23e807962baa58d232ca388ce27f37df8959a9b8760050d3e3f30fa40"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
