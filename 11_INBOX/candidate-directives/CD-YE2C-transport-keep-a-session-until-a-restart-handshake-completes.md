# Candidate Directive: [CD-YE2C] transport): keep a session until a restart handshake completes

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T03:55:56.562Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T03:55:56.562Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.claude/rules/transport.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `014ac202`: transport): keep a session until a restart handshake completes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/transport.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
→ Do NOT disconnect (could be transient), however many fail
→ Do NOT refresh the idle timer: only an authenticated packet is evidence
  the remote is alive; the idle timeout ends a session that has none
- Gateway intros from unknown addresses (`connection_handler.rs`, `GW_*` constants): shorter than a real intro dropped free; a global decrypt bucket (400/s, burst 100) before any X25519; a group (IPv4 address, IPv6 /64; test builds count a loopback or unspecified sender per socket address, as `punch::Destination` does, so a simulation is not one group) that has caused 32 decrypts in 10 s is demoted: it takes a decrypt token only while the bucket is at least half full (and below that one per second), so demotion never stops a group entirely; demotion does not touch the restart ramp, where an intro arriving once the window's slots are taken is refused before any token or group charge, and every group takes at most half of each window (at least one slot), so the ramp can refuse a group for the rest of a window; at most 1024 pending handshakes, where the limit evicts the oldest rather than refusing the new one (an answered restart handshake is skipped, and only if every pending one is s
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
→ Do NOT disconnect (could be transient)
- Gateway intros from unknown addresses (`connection_handler.rs`, `GW_*` constants): shorter than a real intro dropped free; a global decrypt bucket (400/s, burst 100) before any X25519; a group (IPv4 address, IPv6 /64; test builds count a loopback or unspecified sender per socket address, as `punch::Destination` does, so a simulation is not one group) that has caused 32 decrypts in 10 s is demoted: it takes a decrypt token only while the bucket is at least half full (and below that one per second), so demotion never stops a group entirely; demotion does not touch the restart ramp, where an intro arriving once the window's slots are taken is refused before any token or group charge, and every group takes at most half of each window (at least one slot), so the ramp can refuse a group for the rest of a window; at most 1024 pending handshakes, where the limit evicts the oldest rather than refusing the new one (no per-group pending limit: a per-group eviction lands after the ack went out). A refused intro uses no ramp slot; a handshake result is matched to its handshake by `seq`. Restart intros on a gateway, and intros from an address recently r
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `014ac202` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T03:55:56.720Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796874956720",
    "title": "transport): keep a session until a restart handshake completes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet-freenet-core-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "42ff24703e4f17d834228b83c0f10f161c613b5b5ea22d762c1760cb214bc704"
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
        "Harvested/verified timestamp recorded: 2026-12-10T03:55:56.721Z"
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
  "auth_token": "f450b66afdfc1136a1d585fc66c678288bdacaf50d9182fdcaabdbee281fa745"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
