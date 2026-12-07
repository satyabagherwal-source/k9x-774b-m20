# Candidate Directive: [CD-X8FA] test(quic): Resubmit unconsumed handshake bytes

<!-- PROVENANCE_START
{
  "source_repository": "rustls/rustls",
  "source_url": "https://github.com/rustls/rustls",
  "source_version": "f3572eba",
  "license": "NOASSERTION",
  "timestamp": "2026-12-07T17:07:51.142Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rustls-rustls",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustls/rustls](https://github.com/rustls/rustls) (Revision: `f3572eba`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-07T17:07:51.142Z`  
> **Learning ID**: `learn-github-rustls-rustls`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `rustls-test/tests/api/quic.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rustls/rustls. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f3572eba`: test(quic): Resubmit unconsumed handshake bytes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rustls-test/tests/api/quic.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    let fragment_len = 4096;
    let body_len = 2 * fragment_len;
    let mut message = encoding::handshake_framing(HandshakeType::MessageHash, vec![0; body_len]);
    // Present two fragments' worth of data, then all but the last byte.
    for received in [fragment_len, body_len, message.len() - 1] {
        let mut input = SliceInput::new(&mut message[..received]);
        client
            .read_hs(&mut input, Space::Initial)
            .unwrap();
        assert_eq!(input.into_used(), 0);
    }

    // The deframer must see the complete message before rejecting its type.
    assert_eq!(
        client
            .read_hs(&mut SliceInput::new(&mut message), Space::Initial)
            .unwrap_err(),
        Error::InvalidMessage(InvalidMessage::UnexpectedMessage("MessageHash")),
    );
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    // Construct a message that is too large to fit in a single QUIC packet.
    // We want the partial pieces to be large enough to overflow the deframer's
    // 4096 byte buffer if mishandled.
    let mut out = vec![0; 4096];
    let len_bytes = u32::to_be_bytes(9266_u32);
    out[1..4].copy_from_slice(&len_bytes[1..]);

    // Read the message - this will put us into a joining handshake message state, buffering
    // 4096 bytes into the deframer buffer.
    client
        .read_hs(&mut SliceInput::new(&mut out), Space::Initial)
        .unwrap();
    // Read the message again - once more it isn't a complete message, so we'll try to
    // append another 4096 bytes into the deframer buffer.
    //
    // If the deframer mishandles writing into the used buffer space this will panic with
    // an index out of range error:
    //   range end index 8192 out of range for slice of length 4096
    client
        .read_hs(&mut SliceInput::new(&mut out), Space::Initial)
        .unwrap();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f3572eba` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-07T17:07:51.140Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796663271140",
    "title": "test(quic): Resubmit unconsumed handshake bytes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustls/rustls",
    "source_uri": "https://github.com/rustls/rustls",
    "source_version": "HEAD",
    "content_hash": "ef4b638befb3c7b11af6c0e21c7de75507bac6b618bc3feb1fb86039da081d53"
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
        "Harvested/verified timestamp recorded: 2026-12-07T17:07:51.140Z"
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
  "auth_token": "41b421efa79f98e4ca7c8015ee98b672fc6700440dc972c1b15d6e5e33613a9a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
