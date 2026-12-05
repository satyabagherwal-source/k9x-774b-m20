# Candidate Directive: [CD-M3VK] Padded Activation Volume Ceiling Rule

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org-xerj-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:31:58.350Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xerj-org-xerj-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org-xerj-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:31:58.350Z`  
> **Learning ID**: `LEARN-EVO-xerj-org-xerj-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching variable-length batches to deep learning inference engines or tensor matrix multipliers on CPU/GPU, batch partitioning MUST NOT bound only the row count (`batch_size`). It MUST enforce a hard ceiling on the **activation volume** defined as:
$$\text{Cost} = N_{\text{rows}} \times \max_{i}(L_i)$$
where $L_i$ is the padded sequence length of element $i$ in that sub-batch.

**WHY**:
Attention matrices and activation memory scale as $O(N \times L^2)$ or $O(N \times L)$. If an ingest path mixes 63 short lines (32 tokens) with 1 long payload (512 tokens), a simple limit of $N \le 64$ forces all 64 sequences to pad to 512 tokens. This results in $64 \times 512 = 32{,}768$ token activations instead of $63 \times 32 + 512 = 2{,}528$ activations—an allocation explosion of $12.9\times$ which causes allocator fragmentation and CPU micro-architectural thrashing.

**WHEN TO APPLY**:
Batch embedding generators, transformer cross-encoders, NLI classifier heads, or sequence-to-sequence inference pipelines processing mixed-length streams.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub fn group_by_padded_cost(
    lengths: &[usize],
    max_batch_rows: usize,
    max_padded_token_budget: usize,
) -> Vec<std::ops::Range<usize>> {
    let mut groups = Vec::new();
    let mut start = 0;

    while start < lengths.len() {
        let mut end = start;
        let mut current_max_len = 0;

        while end < lengths.len() && (end - start) < max_batch_rows {
            let next_len = lengths[end];
            let prospective_max_len = current_max_len.max(next_len);
            let prospective_rows = (end - start) + 1;
            let prospective_cost = prospective_rows * prospective_max_len;

            if prospective_cost > max_padded_token_budget && end > start {
                break;
            }

            current_max_len = prospective_max_len;
            end += 1;
        }

        groups.push(start..end);
        start = end;
    }
    groups
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Fixed chunking by row count alone.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:31:58.496Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459518496",
    "title": "Padded Activation Volume Ceiling Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xerj-org-xerj-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "aee58ee2099bb2b889ac1677bb4f4a10aa92349882befcc6843921eddb3eedbc"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:31:58.496Z"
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
  "auth_token": "b0f506708393c4f0552acec6944bf569a13ffb377ac49f289acb1c33295af545"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
