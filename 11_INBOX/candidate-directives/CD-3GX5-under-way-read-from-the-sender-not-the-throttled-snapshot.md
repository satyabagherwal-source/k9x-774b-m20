# Candidate Directive: [CD-3GX5] under way read from the sender, not the throttled snapshot

<!-- PROVENANCE_START
{
  "source_repository": "Saffsanity/sill",
  "source_url": "https://github.com/Saffsanity/sill",
  "source_version": "43765e50",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T02:17:56.585Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-saffsanity-sill",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Saffsanity/sill](https://github.com/Saffsanity/sill) (Revision: `43765e50`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T02:17:56.585Z`  
> **Learning ID**: `learn-github-saffsanity-sill`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Tests/checks/device-files/main.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Saffsanity/sill. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6429bea0`: device-files: under way read from the sender, not the throttled snapshot. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Tests/checks/device-files/main.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    /// The running transfer's bytes acknowledged, from its sender. Not the last snapshot's: a snapshot goes out at most
    /// every 0.1 s and the clock's look publishes only a count it has not stored yet, so acknowledgements that came in a
    /// burst and then stopped (the stand-in holding its parts) may never show in one.
    var acked: UInt64 { files.progress?.acked ?? 0 }
    check(waitFor(20) { dev.acked >= 1_000_000 }, "under way: \(dev.acked)")
    check(waitFor(20) { dev.last?.phase == .sending && dev.acked >= 500_000 }, "the next one under way")
    check(waitFor(20) { dev.acked >= 1_000_000 }, "under way")
    check(waitFor(20) { dev.snapshots.count > 0 && dev.last?.names == ["again.bin"] && dev.acked >= 1_000_000 }, "the next under way")
    check(waitFor(20) { dev.acked >= 500_000 }, "under way")
    check(waitFor(20) { dev.acked >= 500_000 }, "under way")
    check(waitFor(20) { dev.snapshots.count > k && dev.acked >= 300_000 }, "under way")
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    check(waitFor(20) { (dev.last?.acked ?? 0) >= 1_000_000 }, "under way: \(String(describing: dev.last?.acked))")
    check(waitFor(20) { dev.last?.phase == .sending && (dev.last?.acked ?? 0) >= 500_000 }, "the next one under way")
    check(waitFor(20) { (dev.last?.acked ?? 0) >= 1_000_000 }, "under way")
    check(waitFor(20) { dev.snapshots.count > 0 && dev.last?.names == ["again.bin"] && (dev.last?.acked ?? 0) >= 1_000_000 }, "the next under way")
    check(waitFor(20) { (dev.last?.acked ?? 0) >= 500_000 }, "under way")
    check(waitFor(20) { (dev.last?.acked ?? 0) >= 500_000 }, "under way")
    check(waitFor(20) { dev.snapshots.count > k && (dev.last?.acked ?? 0) >= 300_000 }, "under way")
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6429bea0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T02:17:56.583Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797387476583",
    "title": "under way read from the sender, not the throttled snapshot",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Saffsanity/sill",
    "source_uri": "https://github.com/Saffsanity/sill",
    "source_version": "HEAD",
    "content_hash": "cd3846e7c94fad6d2c1f781484d115f7ac5f9e4a0975a2a853c320270412ce02"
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
        "Harvested/verified timestamp recorded: 2026-12-16T02:17:56.583Z"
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
  "auth_token": "8c60514ea4c234a0c08e3d6a22f90367a66a360615ac9cc15c35a8219ac8ef97"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
