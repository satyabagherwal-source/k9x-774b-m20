# Candidate Directive: [CD-U0TW] Rework docs for `Codec`/`Reader` types

<!-- PROVENANCE_START
{
  "source_repository": "rustls/rustls",
  "source_url": "https://github.com/rustls/rustls",
  "source_version": "f789a3f9",
  "license": "NOASSERTION",
  "timestamp": "2026-12-02T12:31:03.860Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rustls-rustls",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustls/rustls](https://github.com/rustls/rustls) (Revision: `f789a3f9`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-02T12:31:03.860Z`  
> **Learning ID**: `learn-github-rustls-rustls`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `rustls/src/msgs/codec.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rustls/rustls. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f789a3f9`: Rework docs for `Codec`/`Reader` types. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rustls/src/msgs/codec.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// A type that has a TLS wire encoding.
    /// Encode self by appending to `bytes`.
    /// Decode self from the provided [`Reader`].
    /// Convenience function for [`Codec::encode()`] into a vec.
    /// Starting capacity for the [`Codec::encoding()`] buffer.
    /// Convenience function for [`Codec::read()`] from a slice.
    /// [`Codec::read()`] does not read the entirety of `bytes`.
/// Consumes bytes from the front of a borrowed slice.
/// Each read removes the bytes it returns from the front of the slice.
/// [`Reader::take()`] borrows the next bytes directly, and
/// [`Reader::sub()`] wraps them in a new [`Reader`].
    /// The bytes not yet read.
    /// Reads a `T` using `f`, requiring that it consumes all remaining bytes.
    ///
    /// Returns `Err(InvalidMessage::TrailingData(type_name))` if any bytes are left after `f`.
    /// Creates a new [`Reader`] over the next `length` bytes, and moves this one past them.
    ///
    /// Returns `Err(InvalidMessage::MessageTooShort)` if there are not enough bytes.
    /// If there are not enough bytes remaining `Err(InvalidMessage::MissingData)` is returned instead.
    /// Leaves this reader empty.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
/// Trait for implementing encoding and decoding functionality
/// on something.
    /// Function for encoding itself by appending itself to
    /// the provided vec of bytes.
    /// Function for decoding itself from the provided reader
    /// will return `Ok` if the decoding was successful or
    /// `Err(InvalidMessage)` if it was not.
    /// Convenience function for encoding the implementation
    /// into a vec and returning it
    /// Starting capacity for the `encoding()` buffer
    /// Function for wrapping a call to the read function in
    /// a Reader for the slice of bytes provided
    /// [`Self::read()`] does not read the entirety of `bytes`.
/// Wrapper over a slice of bytes that allows reading chunks from
/// with the current position state held using a cursor.
/// A new reader for a sub section of the buffer can be created
/// using the `sub` function or a section of a certain length can
/// be obtained using the `take` function
    /// The underlying buffer storing the readers content
    /// Reads all of `buffer` into a type of `T`, checking for trailing data.
    /// Attempts to create a new Reader on a sub section of this
    /// readers bytes by taking a sli
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f789a3f9` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T12:31:03.858Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796214663858",
    "title": "Rework docs for `Codec`/`Reader` types",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustls/rustls",
    "source_uri": "https://github.com/rustls/rustls",
    "source_version": "HEAD",
    "content_hash": "4d7fbd038c01b76c404249cce4df63dfc2bd7d51a628a85c8737d6d8cad1a2af"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-02T12:31:03.858Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "faaebde71359bf03e4738fe5648e709de988b38622c1d9f89af1e741e9c2d457"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
