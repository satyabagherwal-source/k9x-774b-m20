# Candidate Directive: [CD-KGUB] Padded Activation Volume Ceiling Rule

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org/xerj",
  "source_url": "https://github.com/xerj-org/xerj",
  "source_version": "6dc137b1",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T08:30:41.987Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xerj-org-xerj",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org/xerj](https://github.com/xerj-org/xerj) (Revision: `6dc137b1`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T08:30:41.987Z`  
> **Learning ID**: `learn-github-xerj-org-xerj`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
// Exposes the runtime to OOM crashes when a 512-token document is scheduled alongside
// 63 small chunks inside a single forward pass.
for batch in items.chunks(64) {
    let max_len = batch.iter().map(|x| x.len()).max().unwrap(); // Evaluates to 512
    let tensor = allocate_tensor(batch.len(), max_len); // Allocates massive memory waste!
    model.forward(tensor)?;
}
```

**VERIFICATION METHOD**:
Property test enforcing that no partition breaches `PADDED_TOKEN_BUDGET`:
```rust
#[test]
fn test_padded_cost_never_exceeds_budget() {
    let lengths = vec![10, 512, 12, 14, 512, 10, 8, 512];
    let budget = 1024;
    let groups = group_by_padded_cost(&lengths, 64, budget);
    for range in groups {
        let sub = &lengths[range];
        let max_l = *sub.iter().max().unwrap();
        let cost = sub.len() * max_l;
        assert!(cost <= budget || sub.len() == 1, "Cost {cost} exceeded budget {budget}");
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:30:41.987Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459441987",
    "title": "Padded Activation Volume Ceiling Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xerj-org/xerj",
    "source_uri": "https://github.com/xerj-org/xerj",
    "source_version": "HEAD",
    "content_hash": "ce9512ea2201b13c8d82ac05209e0e1873ab3a10bca8db432ab83407fc9ad3d7"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/1)",
        "Evidence-to-claim lexical alignment: 0%"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:30:41.987Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "926f4b0d731a578b95b9634d97aa99cef684253088467b9da4b7c63fec6e73cc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
