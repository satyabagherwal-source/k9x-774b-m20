# Candidate Directive: [CD-X0HZ] Static Allocation Cap for 64K Dynamic KV-Caches on Edge Devices

<!-- PROVENANCE_START
{
  "source_repository": "hf-nvidia-nvidia-nemotron-3.5-bolt-e4b-4gb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T08:54:51.131Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nvidia-nvidia-nemotron-3.5-bolt-e4b-4gb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nvidia-nvidia-nemotron-3.5-bolt-e4b-4gb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T08:54:51.131Z`  
> **Learning ID**: `LEARN-EVO-hf-nvidia-nvidia-nemotron-3.5-bolt-e4b-4gb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Edge execution engines running 64K-context SLMs on memory-constrained systems ($\le 16\text{ GB}$ system RAM / VRAM) **MUST NOT** allocate KV-cache pages on demand via unbound heap allocations. The runtime **MUST** enforce a hard physical ceiling with unified block management (e.g., PagedAttention block size = 16/32 tokens) and calculate the Maximum Context Headroom ($MCH$) prior to model initialization:
$$MCH = \left\lfloor \frac{VRAM_{\text{available}} - \text{Footprint}_{\text{weights}} - \text{Scratchpad}_{\text{workspace}}}{2 \times N_{\text{layers}} \times N_{\text{kv\_heads}} \times D_{\text{head}} \times \text{BytesPerElement}} \right\rfloor$$

**WHY**:
At 64K tokens, even with Gemma-4-E4B's efficient multi-query or grouped-query attention, dynamic KV allocations without fixed upper boundaries trigger Linux OOM Killer invocations mid-inference or cause severe page swapping across LPDDR memory, degrading token generation from 80 tok/s to < 0.5 tok/s.

**WHEN TO APPLY**:
Deployments of `Nemotron-3.5-Bolt-E4B-4GB` in embedded robotics (e.g., Reachy), edge compute boxes, Jetson Orin Nano/AGX, and desktop environments where unified VRAM is shared between model weights, OS window servers, and audio/vision pipelines.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub struct KVCacheBudgetGuard {
    pub max_tokens_allowed: usize,
    pub block_size: usize,
    pub allocated_blocks: usize,
    pub total_blocks: usize,
}

impl KVCacheBudgetGuard {
    pub fn calculate_and_lock(
        total_vram_bytes: usize,
        weight_footprint_bytes: usize,
        workspace_scratch_bytes: usize,
        num_layers: usize,
        num_kv_heads: usize,
        head_dim: usize,
        element_size_bytes: usize, // e.g., 2 for FP16, 1 for FP8
        block_size: usize,         // typically 16 or 32
    ) -> Result<Self, &'static str> {
        let fixed_overhead = weight_footprint_bytes + workspace_scratch_bytes;
        if total_vram_bytes <= fixed_overhead {
            return Err("Insufficient memory to load weights and scratch space.");
        }

        let kv_pool_bytes = total_vram_bytes - fixed_overhead;
        // Bytes required per token for both Key and Value across all layers
        let bytes_per_token = 2 * num_layers * num_kv_heads * head_dim * element_size_bytes;
        let bytes_per_block = bytes_per_token * block_size;

        let total_blocks = kv_pool_bytes / bytes_per_block;
        let max_tokens_allowed = total_blocks * block_size;

        if max_tokens_allowed < 2048 {
            return Err("KV Cache headroom is critically low (< 2048 tokens context). Aborting.");
        }

        Ok(Self {
            max_tokens_allowed,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T08:54:51.335Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797929691335",
    "title": "Static Allocation Cap for 64K Dynamic KV-Caches on Edge Devices",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nvidia-nvidia-nemotron-3.5-bolt-e4b-4gb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "eefe55acf40fa66b005706a5d3f07c037ee9ec63ec9d629eec1586bbc9e6bd5e"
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
        "Harvested/verified timestamp recorded: 2026-12-22T08:54:51.335Z"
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
  "auth_token": "b38bd37401431ac888972e2d4145644334ca0e7e3d1afc052ced35b8d2a2b7ec"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
