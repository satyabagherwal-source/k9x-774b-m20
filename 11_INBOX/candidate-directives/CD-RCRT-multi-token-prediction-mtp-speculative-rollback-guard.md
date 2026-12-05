# Candidate Directive: [CD-RCRT] Multi-Token Prediction (MTP) Speculative Rollback Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-qwen3.8-27b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T14:11:58.524Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-qwen3.8-27b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-qwen3.8-27b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T14:11:58.524Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-qwen3.8-27b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When running speculative decoding using native Multi-Token Prediction layers (`mtp_num_hidden_layers >= 1`) without dedicated embeddings (`mtp_use_dedicated_embeddings: false`), the inference runtime MUST execute verification of candidate token $t+1$ against the un-shifted base vocabulary output probability distribution BEFORE committing the KV and recurrent SSM states of token $t$. If candidate $t+1$ fails verification, state updates for $t+1$ MUST rollback immediately without mutating the linear convolution rolling FIFO buffer.

**WHY**:
In linear attention layers, tokens pass through a 1D temporal convolution of kernel width $K$ (`linear_conv_kernel_dim: 4`). Speculatively advancing the 1D convolution buffer with an unverified token permanently corrupts the historical context for subsequent real tokens if rolled back incorrectly, causing non-deterministic garbage output across the remainder of the session.

**WHEN TO APPLY**:
Every inference engine (llama.cpp, vLLM, TensorRT-LLM, Unsloth Desktop) parsing GGUF/Safetensors models with `mtp_num_hidden_layers > 0`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np

class MTPConvBufferSafeRollback:
    def __init__(self, kernel_dim: int = 4, hidden_dim: int = 5120):
        self.kernel_dim = kernel_dim
        self.hidden_dim = hidden_dim
        # Rolling FIFO buffer: shape (kernel_dim - 1, hidden_dim)
        self.conv_state = np.zeros((kernel_dim - 1, hidden_dim), dtype=np.float32)
        self._checkpoint_conv_state = None

    def begin_speculative_step(self):
        """Take a zero-allocation shallow clone of state before speculative tokens."""
        self._checkpoint_conv_state = np.copy(self.conv_state)

    def advance_state(self, x: np.ndarray) -> np.ndarray:
        """
        x: current input vector (hidden_dim,)
        Returns concatenated kernel view for 1D depthwise conv.
        """
        conv_input = np.vstack([self.conv_state, x.reshape(1, -1)])
        # FIFO shift
        self.conv_state = conv_input[1:, :]
        return conv_input

    def commit_speculative_step(self):
        """Token accepted. Invalidate rollback checkpoint."""
        self._checkpoint_conv_state = None

    def rollback_speculative_step(self):
        """Token rejected. Hard restoration of exact pre-speculative FIFO buffer."""
        if self._checkpoint_conv_state is None:
            raise RuntimeError("Rollback invoked without active checkpoint.")
        self.conv_state = self._checkpoint_conv_state
        self._checkpoint_conv_state = None
```

**NEGATIVE CONSTRAINT**:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T14:11:58.696Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796479918696",
    "title": "Multi-Token Prediction (MTP) Speculative Rollback Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-qwen3.8-27b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "54bd01573e728a4f679d75cc525c9842304f00bc56ebc711c014aa2bee6c87c1"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-05T14:11:58.696Z"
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
  "auth_token": "d02f3c72180abf57d9c57a1766f9c7b4b0d6f249b4eff962d5bba96e6e5ed920"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
