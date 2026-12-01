# Candidate Directive: [CD-IHW0] apply the gateway restart join ramp to native joins

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "cff37854",
  "license": "NOASSERTION",
  "timestamp": "2026-12-01T22:22:17.616Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `cff37854`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-01T22:22:17.616Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.claude/rules/transport.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cff37854`: transport): apply the gateway restart join ramp to native joins. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/transport.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Intro rate limit 1 packet/second per source IP; gateway ramp-up 5/s for 30s, 20/s for 2min, unlimited after, per path (native admission has its own ramp, see the native admission rules below).
- Order in `EndpointCore::accept_attempt` and `admit`: an attempt with an active `QuicPeerPermit` routes to `Allowed`, while any other source (including allow-set entries without an active `QuicPeerPermit`, such as rejoins, overlapping join dials, outbound peers, or established server connections whose `QuicPeerPermit` already dropped) falls through to `admit` when admission is on; inside `admit`: Retry, per-address, global bucket, native restart ramp, THEN cap charge, THEN allow-set; a refusal drops the ticket and charge (`with_admission_off_no_joiner_is_charged`).
- Gateway restart join ramp (`transport::ramp`, 5/s for 30 s, 20/s to 2 min, then none): in `admit` the native ramp is checked after the global bucket and the bucket is charged only once it accepts (`the_ramp_is_checked_after_the_bucket`); the UDP path and native admission each have their OWN `RestartRamp`, not a shared budget, because UDP intros are not validated when they take a slot and would starve validated native joins. UD
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- Intro rate limit 1 packet/second per source IP; gateway ramp-up 5/s for 30s, 20/s for 2min, unlimited after.
- Order in `EndpointCore::accept_attempt` and `admit`: an attempt with an active `QuicPeerPermit` routes to `Allowed`, while any other source (including allow-set entries without an active `QuicPeerPermit`, such as rejoins, overlapping join dials, outbound peers, or established server connections whose `QuicPeerPermit` already dropped) falls through to `admit` when admission is on; inside `admit`: Retry, per-address, global, THEN cap charge, THEN allow-set; a refusal drops the ticket and charge (`with_admission_off_no_joiner_is_charged`).
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cff37854` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T22:22:17.614Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796163737614",
    "title": "apply the gateway restart join ramp to native joins",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "f624a092059d47b16a15f9514bc68fbd9c5d138b54897f5f163fed47ab08252d"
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
        "Harvested/verified timestamp recorded: 2026-12-01T22:22:17.614Z"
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
  "auth_token": "e1a219cbcd7afbcfe3448460581529735f7df4960db4acf77acd6f5f74343113"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
