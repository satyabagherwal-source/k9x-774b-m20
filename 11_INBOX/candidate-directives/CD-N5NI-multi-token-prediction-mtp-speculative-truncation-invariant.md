# Candidate Directive: [CD-N5NI] Multi-Token Prediction (MTP) Speculative Truncation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-venastine-research-xing4.0-29b-a4b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T15:56:04.598Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-venastine-research-xing4.0-29b-a4b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-venastine-research-xing4.0-29b-a4b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T15:56:04.598Z`  
> **Learning ID**: `LEARN-EVO-hf-venastine-research-xing4.0-29b-a4b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Systems serving models with auxiliary multi-token prediction layers (`num_nextn_predict_layers >= 1`) MUST explicitly decouple the main trunk causal loss and KV cache state from the auxiliary prediction heads during autoregressive generation. An inference runtime MUST NOT append unverified future speculative predictions ($t+n$) to the authoritative KV cache until they are verified by the primary causal trunk.

**WHY**:
Multi-token prediction heads predict speculative futures ($t+1, t+2$). If an inference engine's KV-cache allocator allocates slots based on speculative head batch lengths without checking validation masks, cache corruption occurs. Unverified tokens leak into the attention context of subsequent sequences, inducing immediate hallucination cascades and corrupting attention masks.

**WHEN TO APPLY**:
Inference engines (vLLM, SGLang, llama.cpp, custom PyTorch inference servers) integrating DeepSeek-V3/Xing4.0 style MTP layers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, List, Tuple
import torch

class SpeculativeMTPController:
    def __init__(self, num_nextn: int = 1):
        self.num_nextn = num_nextn

    def step_generation(
        self,
        trunk_logits: torch.Tensor,       # [B, 1, Vocab]
        mtp_logits: torch.Tensor,         # [B, num_nextn, Vocab]
        kv_cache: Dict[str, torch.Tensor],
        committed_tokens: List[int]
    ) -> Tuple[int, List[int]]:
        """
        Safely steps autoregressive generation ensuring unverified speculative 
        tokens are strictly isolated from the authoritative KV cache.
        """
        # 1. Authoritative primary token generation
        primary_token_id = int(torch.argmax(trunk_logits[:, -1, :], dim=-1).item())
        committed_tokens.append(primary_token_id)
        
        # 2. Speculative draft generation (Candidate for next step verification)
        speculative_candidates = []
        for i in range(self.num_nextn):
            candidate_id = int(torch.argmax(mtp_logits[:, i, :], dim=-1).item())
            speculative_candidates.append(candidate_id)
            
        # KV-Cache MUST ONLY commit confirmed primary tokens
        # NEVER append speculative_candidates to primary kv_cache here.
        return primary_token_id, speculative_candidates
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Committing speculative tokens directly to KV cache before validation
def unsafe_speculate(model, input_ids, kv_cache):
    trunk_out, mtp_out = model(input_ids, kv_cache=kv_cache) # Writes directly to cache!

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T15:56:04.829Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797695764829",
    "title": "Multi-Token Prediction (MTP) Speculative Truncation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-venastine-research-xing4.0-29b-a4b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "361a31c24511642e1906bf464dcd40c2b7cb0b45f7a54adf07f1a47616766523"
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
        "Harvested/verified timestamp recorded: 2026-12-19T15:56:04.830Z"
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
  "auth_token": "39aa7ebf9cf1d739d20b4e49da1ae88fee743e4a0219eebb9ae2771f20f43b3e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
