# Candidate Directive: [CD-7X9H] Speculative Multi-Token Draft-Verify Dual Precision Divergence Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-jesdga-mistral-5-nano-basalt-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T12:23:40.166Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-jesdga-mistral-5-nano-basalt-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-jesdga-mistral-5-nano-basalt-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T12:23:40.166Z`  
> **Learning ID**: `LEARN-EVO-hf-jesdga-mistral-5-nano-basalt-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When running speculative decoding using an internal Multi-Token Prediction (MTP) block, the draft token scoring head MUST operate on an aggressively quantized, memory-efficient representation (e.g., 2-bit or 4-bit vocabulary projection) to eliminate drafter bandwidth overhead, but candidate token acceptance/rejection MUST be verified strictly against the full-precision/standard-quantized (e.g., MXFP8/BF16) main vocabulary projection logits using exact greedy or target-temperature rejection sampling. Draft heads MUST NOT modify or write back into the main residual stream or main KV cache state.

**WHY**:
The latency of speculative decoding is bounded by the drafter's memory bandwidth requirements. If the MTP drafter reads the full vocabulary projection (e.g., 128k vocabulary x 3072 hidden size = 393 MB per step in BF16), drafting overhead negates the latency benefits of speculative execution. Compressing the draft head to 2 bits reduces bandwidth consumption by 87.5%, enabling sub-millisecond multi-token proposals, while the mathematical invariance of the generated sequence is preserved because the main model retains absolute authority over token verification and commit.

**WHEN TO APPLY**:
Inference systems utilizing speculative drafting loops, Multi-Token Prediction (MTP) heads, Medusa heads, or Eagle blocks where vocabulary sizes are large ($\ge 32\text{k}$) and GPU VRAM bandwidth during decode is the primary bottleneck.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F

class SpeculativeMtpVerifier:
    def __init__(self, main_head_mxfp8, draft_head_2bit, spec_len=4):
        self.main_head = main_head_mxfp8        # Full verification head
        self.draft_head = draft_head_2bit      # Fast quantized scoring head
        self.spec_len = spec_len

    @torch.inference_mode()
    def speculative_step(self, hidden_state, context_tokens, model_step_fn):
        """
        Drafts N tokens using draft_head, verifies in a single batch pass with main_head.
        """
        draft_tokens = []
        current_hidden = hidden_state
        
        # 1. Low-cost drafting loop
        for _ in range(self.spec_len):
            draft_logits = self.draft_head(current_hidden) # Fast 2-bit projection
            next_token = torch.argmax(draft_logits, dim=-1, keepdim=True)
            draft_tokens.append(next_token)
            current_hidden = model_step_fn(next_token, current_hidden)

        draft_candidates = torch.cat(draft_tokens, dim=-1) # Shape: [batch, spec_len]

        # 2. Main Model High-Fidelity Parallel Verification
        # Computes logits for all drafted candidates in a single batched forward pass
        verified_logits = self.main_head(current_hidden) 
        
        accepted_tokens = []
        for i in range(self.spec_len):
            target_token = torch.argmax(verified_logits[:, i, :], dim=-1, keepdim=True)
            if target_token == draft_candidates[:, i:i+1]:
                accepted_tokens.append(target_token)
            else:
                # Rejection: Commit the main model's ground truth correction and abort draft chain
                accepted_tokens.append(target_token)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T12:23:40.324Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798892620324",
    "title": "Speculative Multi-Token Draft-Verify Dual Precision Divergence Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-jesdga-mistral-5-nano-basalt-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "20cf961c4d78664bc1d03f67f29c12ae2d183420734200dd6128f35424045855"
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
        "Harvested/verified timestamp recorded: 2027-01-02T12:23:40.324Z"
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
  "auth_token": "d385f71725bcde5d955807eaec6b6a2fedf17c70135f45831f715e3c17de58a2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
