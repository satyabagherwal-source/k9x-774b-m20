# Candidate Directive: [CD-JM5C] keep collection config intact during snapshot vector schema reconci

<!-- PROVENANCE_START
{
  "source_repository": "qdrant/qdrant",
  "source_url": "https://github.com/qdrant/qdrant",
  "source_version": "59dc45d1",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T02:12:31.584Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-qdrant-qdrant",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [qdrant/qdrant](https://github.com/qdrant/qdrant) (Revision: `59dc45d1`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T02:12:31.584Z`  
> **Learning ID**: `learn-github-qdrant-qdrant`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `lib/collection/src/collection/state_management.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in qdrant/qdrant. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2bbc1677`: collection): keep collection config intact during snapshot vector schema reconciliation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `lib/collection/src/collection/state_management.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
#[cfg(test)]
mod tests;

use crate::shards::shard_trait::WaitUntil;
        // Apply config first so that any replica created by apply_shard_info uses the target schema.
        if to_delete.is_empty() && to_create.is_empty() {
            return Ok(());
        // The collection config already contains the target schema. Apply the changes only to
        // shards, deleting old storages before creating replacements for the same names.
        let update_result = async {
            for vector_name in to_delete {
                self.delete_named_vector_on_shards(vector_name, WaitUntil::Segment)
                    .await?;
            }

            for (vector_name, config) in to_create {
                self.create_named_vector_on_shards(vector_name, config, WaitUntil::Segment)
                    .unmeasured(reason("Raft snapshot vector schema reconciliation"))
                    .await?;
            }

            Ok(())
        .await;
        // Refresh optimizers after segment updates, including when only some shards succeeded.
        self.recreate_optimizers_background();
        update_result
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        // Apply config first — this updates the collection-level vector definitions
        // Delete first (includes changed vectors), then create
        for vector_name in to_delete {
            self.delete_named_vector(vector_name).await?;
        for (vector_name, config) in to_create {
            self.create_named_vector(vector_name, config)
                .unmeasured(reason("Internal operation"))
                .await?;
        Ok(())
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2bbc1677` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T02:12:31.582Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797905551582",
    "title": "keep collection config intact during snapshot vector schema reconci",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "qdrant/qdrant",
    "source_uri": "https://github.com/qdrant/qdrant",
    "source_version": "HEAD",
    "content_hash": "a9d631944fc7b62a4d8434f6c6d2a595955fddf61bd7fd4d5802d74f43a06f23"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Harvested/verified timestamp recorded: 2026-12-22T02:12:31.582Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "d696c4a4af3792433e4c3302cbbd15cd811149c482a0511ce8ad13b8474954cf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
