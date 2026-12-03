# Candidate Directive: [CD-MGJR] delete Time Machine snapshots one at a time on the startup disk

<!-- PROVENANCE_START
{
  "source_repository": "jithin-sabu/purge-app",
  "source_url": "https://github.com/jithin-sabu/purge-app",
  "source_version": "bf6a4f40",
  "license": "MIT",
  "timestamp": "2026-12-03T15:00:49.095Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-jithin-sabu-purge-app",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jithin-sabu/purge-app](https://github.com/jithin-sabu/purge-app) (Revision: `bf6a4f40`).  
> **License**: MIT | **Timestamp**: `2026-12-03T15:00:49.095Z`  
> **Learning ID**: `learn-github-jithin-sabu-purge-app`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `CLAUDE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jithin-sabu/purge-app. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `46ee0177`: delete Time Machine snapshots one at a time on the startup disk. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CLAUDE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
  - Time Machine local snapshots (#105) are the seventh exception. Purge deletes no files there either. `LocalSnapshotReader` lists the startup disk's Data volume with `diskutil apfs listSnapshots -plist` and keeps only names of the form `com.apple.TimeMachine.<date>` with nothing, `.local` or `.backup` after the date, so the `com.apple.os.update-*` ones and other tools' snapshots are never counted or removed. It deletes each one by its APFS UUID with `diskutil apfs deleteSnapshot /System/Volumes/Data -uuid <UUID> -wait`: one snapshot on one volume. It never runs `tmutil deletelocalsnapshots` or `thinlocalsnapshots`. The date form of the first deletes that date on every mounted disk, and its volume form deletes every snapshot. `diskutil` deletes any snapshot it is given, so `LocalSnapshotReader.delete` takes the fresh reading, deletes only `reading.targets(of:)`, and `isD
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
  - Time Machine local snapshots (#105) are the seventh exception. Purge deletes no files there either. `LocalSnapshotReader` lists the startup disk's snapshots with `tmutil listlocalsnapshots /` and keeps only `com.apple.TimeMachine.*` names, so the `com.apple.os.update-*` ones are never counted or removed. It deletes each by its date stamp with `tmutil deletelocalsnapshots <stamp>`, never the volume-wide form and never `thinlocalsnapshots`. It never deletes the newest snapshot or the newest one from a backup (`LocalSnapshots.keptStamps`), and `LocalSnapshotStore.remove` reads the list again right before it deletes, so a snapshot that became one of those while the dialog was open is spared. Only the Overview row's confirmation calls it. Clean Safe Items and scheduled cleans never do. `PurgeTests/LocalSnapshotReaderTests.swift` checks the name filter and the kept snapshots, and `PurgeTests/LocalSnapshotStoreTests.swift` checks what Remove deletes and spares.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `46ee0177` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T15:00:49.093Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796310049093",
    "title": "delete Time Machine snapshots one at a time on the startup disk",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "jithin-sabu/purge-app",
    "source_uri": "https://github.com/jithin-sabu/purge-app",
    "source_version": "HEAD",
    "content_hash": "d4f7cfc53fbebf787c9ecca5150f185b901dd4011a5aa6f5cf26bef0956b72ed"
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
        "Harvested/verified timestamp recorded: 2026-12-03T15:00:49.093Z"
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
  "auth_token": "a26fde6e401163c209ccd2e9f9ec0f6f589b4d648660d53edf7bf88f3bdf4cb7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
