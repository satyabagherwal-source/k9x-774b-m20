# Candidate Directive: [CD-ODX4] I/O Stream Buffering Invariant for Granular Bitstream Serializers

<!-- PROVENANCE_START
{
  "source_repository": "apache/pinot",
  "source_url": "https://github.com/apache/pinot",
  "source_version": "145a597d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-29T09:41:49.817Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-pinot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/pinot](https://github.com/apache/pinot) (Revision: `145a597d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-29T09:41:49.817Z`  
> **Learning ID**: `learn-github-apache-pinot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When serializing complex bit-level, compressed, or granular binary structures (e.g., `RoaringBitmap`, Protocol Buffers, FlatBuffers, or discrete binary streams) to a physical disk file, you **MUST NEVER** attach a raw binary writer (`DataOutputStream` / `OutputStreamWriter`) directly to a bare `FileOutputStream` without an intermediary `BufferedOutputStream`.

**WHY**:
Bitset libraries write compact serialized representations via high-frequency, fine-grained invocations of single-byte (`writeByte`), 16-bit short (`writeShort`), and 32-bit int (`writeInt`) operations. Directly targeting a bare `FileOutputStream` turns every single token emission into an unbuffered Java Native Interface (JNI) call and an OS system call (`sys_write`), causing kernel context switches, block-device write thrashing, and orders-of-magnitude degradation in segment creation performance.

**WHEN TO APPLY**:
Apply across any data pipeline, segment builder, storage engine, or serialization layer in Java, C++, Rust, or Go where serialized data structures write small fields in tight iteration loops.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Buffer small granular writes before physical block flush
if (_hasNulls) {
    try (DataOutputStream outputStream = new DataOutputStream(
            new BufferedOutputStream(new FileOutputStream(_nullValueVectorFile), 65536))) {
        getNullBitmap().serialize(outputStream);
        outputStream.flush();
    }
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Direct coupling of granular serializer to OS file stream
// Generates hundreds of thousands of micro-syscalls for dense bitmaps
if (_hasNulls) {
    try (DataOutputStream outputStream = new DataOutputStream(new FileOutputStream(_nullValueVectorFile))) {
        getNullBitmap().serialize(outputStream); // Massive context-switch penalty
    }
}
```

**VERIFICATION METHOD**:
Enforce via ArchUnit test or custom Checkstyle / ErrorProne check checking that any instantiation of `new DataOutputStream(new FileOutputStream(...))` is prohibited unless wrapped in `BufferedOutputStream`. Verify performance via write-throughput microbenchmarks asserting sub-second write times on bitmaps spanning $>200,000$ scattered document IDs.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T09:41:49.815Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798537309815",
    "title": "I/O Stream Buffering Invariant for Granular Bitstream Serializers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/pinot",
    "source_uri": "https://github.com/apache/pinot",
    "source_version": "HEAD",
    "content_hash": "df8dae3b8c01028b451c41a5d1d1ffe3519cf44fa5be7f44a4b325fe7190821c"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-29T09:41:49.815Z"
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
  "auth_token": "a44d1ef8fd87390d8d4a9f5239f2de2c4bbd353a9eb84bd15d9ef2f507256dcd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
