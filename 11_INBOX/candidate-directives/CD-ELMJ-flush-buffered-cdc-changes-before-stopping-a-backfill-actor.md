# Candidate Directive: [CD-ELMJ] flush buffered CDC changes before stopping a backfill actor

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs/risingwave",
  "source_url": "https://github.com/risingwavelabs/risingwave",
  "source_version": "137abbed",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T00:41:18.332Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-risingwavelabs-risingwave",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave) (Revision: `137abbed`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T00:41:18.332Z`  
> **Learning ID**: `learn-github-risingwavelabs-risingwave`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/stream/src/executor/backfill/cdc/cdc_backfill.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in risingwavelabs/risingwave. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `137abbed`: stream): flush buffered CDC changes before stopping a backfill actor. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/stream/src/executor/backfill/cdc/cdc_backfill.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                                    // On reschedule, the source checkpoints the preceding changes. Flush
                                    // changes for the scanned prefix and persist the cursor before stopping.
                                    // The replacement actor will snapshot the remaining keys.
                                    let stopping = barrier.is_stop(self.actor_ctx.id);
                                    if !stopping && (needs_rebuild_snapshot || needs_reader_rebuild)
                                    {
                                        if stopping {
                                            break 'backfill_loop;
                                        }
        ActorContext, Barrier, CdcBackfillExecutor, ExternalStorageTable, Message, Mutation,
        StopMutation,
        Box::pin(check_buffered_offset_on_barrier(false, 10)).await;
    }

    #[tokio::test]
    async fn test_cdc_backfill_drains_buffer_before_actor_stop() {
        Box::pin(check_buffered_offset_on_barrier(true, 10)).await;
    }

    #[tokio::test]
    async fn test_cdc_backfill_skips_snapshot_rebuild_on_actor_stop() {
        Box::pin(check_buffered_offset_on_barrier(true, 1)
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                                            mutation if mutation.is_stop(self.actor_ctx.id) => {
                                                // the actor has been dropped, exit the backfill loop
                                                tracing::info!(
                                                    %table_id,
                                                    upstream_table_name,
                                                    "CdcBackfill has been dropped due to config change"
                                                );
                                                state_impl.commit_state(barrier.epoch).await?;
                                                yield Message::Barrier(barrier);
                                                break 'backfill_loop;
                                            }
                                    // when processing a barrier, check whether can start a new snapshot
                                    // if the number of barriers reaches the snapshot interval
                                    if needs_rebuild_snapshot || needs_reader_rebuild {
                                        // emit barrier and contin
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `137abbed` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T00:41:18.329Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797727278329",
    "title": "flush buffered CDC changes before stopping a backfill actor",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "risingwavelabs/risingwave",
    "source_uri": "https://github.com/risingwavelabs/risingwave",
    "source_version": "HEAD",
    "content_hash": "01c1183f875cf1623ea24b2ac5be4f54748d0ed6c3b3cf2d91dc9ca40bc62354"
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
        "Harvested/verified timestamp recorded: 2026-12-20T00:41:18.329Z"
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
  "auth_token": "61c2b3eec57155674703952e868a7df315c83255adf352e55f087ebaaa9f8cf7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
