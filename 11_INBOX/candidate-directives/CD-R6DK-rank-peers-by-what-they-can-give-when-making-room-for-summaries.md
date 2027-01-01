# Candidate Directive: [CD-R6DK] rank peers by what they can give when making room for summaries

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "75cb88f9",
  "license": "NOASSERTION",
  "timestamp": "2027-01-01T04:27:05.096Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `75cb88f9`).  
> **License**: NOASSERTION | **Timestamp**: `2027-01-01T04:27:05.096Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/core/src/node.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c573285d`: ring): rank peers by what they can give when making room for summaries. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/node.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                // It is worth doing because `added` is peer-supplied and long.
                // The costly part of an entry, a `summary_if_hosted_or_in_use`
                // round trip that re-enters WASM on a memo miss, is limited per
                // peer by `take_change_summary_token` below, which leaves out
                // summaries, never interests. Without dedup, copies of one hash
                // would use up that allowance, and the other contracts in the
                // message would go without their summaries.
        /// One `ChangeInterests` naming many contracts after the allowance is
        /// used up: the summaries are left out, but every interest is recorded,
        /// not only those before the first summary left out.
        #[tokio::test]
        async fn change_interests_records_every_interest_after_the_allowance_is_used_up() {
            use crate::ring::interest::CHANGE_SUMMARIES_REFILL_INTERVAL;
            let h = build_harness("hf-change-many", 17965, vec![9u8; 64]).await;
            let keys = host_many(&h, 20);
            let added = distinct_hashes(&keys);
            let pk = h.peer_key_of(h.new_peer);
            let interests = &h
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                // It is worth doing because bounding the other four loops makes
                // THIS the cheapest amplification path in the family: `added`
                // is peer-supplied and long, and every entry costs one
                // `summary_if_hosted_or_in_use` round trip that re-enters WASM
                // on a memo miss, sequentially on the handler. Leaving it would
                // repeat #5155's mistake one level up — bound the paths you
                // measured and leave the equivalent one you did not.
                //
                // Dedup works by DISTINCT hash within one message.
                // `take_change_summary_token` below limits summaries per
                // peer. It leaves out summaries, never interests.
        /// by a bounded number of heartbeats. That leaves it as the cheapest
        /// amplification path in the family once the other four are bounded:
        /// `added` is peer-supplied and long, and every entry costs a
        /// `summary_if_hosted_or_in_use` round trip.
        /// on REPETITION only — a peer naming many genuinely distinct new
        /// interests still pays per interest, by design.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c573285d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T04:27:05.093Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798777625093",
    "title": "rank peers by what they can give when making room for summaries",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "f9111492f3959556c91b8156af8019028974fe3964114bdd09eb376ff927a42c"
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
        "Harvested/verified timestamp recorded: 2027-01-01T04:27:05.093Z"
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
  "auth_token": "001a0de141c56c9a1fe9720526fb8ef46bd592d0f83eeb8acbca5605601dda4e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
