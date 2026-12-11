# Candidate Directive: [CD-MV6I] Transport Write Return Value Invariant & Buffer Poisoning Defense

<!-- PROVENANCE_START
{
  "source_repository": "rustls-rustls-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:42:35.058Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rustls-rustls-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustls-rustls-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:42:35.058Z`  
> **Learning ID**: `LEARN-EVO-rustls-rustls-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When interacting with any lower-level stream or socket `write` routine returning the count of bytes written ($N$), the caller MUST verify that $N \le \text{buffer.len()}$. If $N > \text{buffer.len()}$, the caller MUST treat the state as irrevocably corrupt, immediately clear/drain the entire output buffer to prevent duplicate re-transmission, and return a fatal error.

**WHY**:
Broken or adversarial `Write` trait implementations (or faulty kernel drivers / mock shims) may return a positive byte count greater than the slice passed to them. If the consumer naively executes `output.drain(..n)` without bounds assertion, it causes an immediate panic in safe Rust (`slice index out of bounds`), or worse, if unchecked pointer math were used, severe memory out-of-bounds corruption. Furthermore, partial/over-written state leaves buffers in an indeterminate state where duplicate chunks could leak over the wire.

**WHEN TO APPLY**:
All byte-stream pumps, custom virtual sockets, non-blocking I/O loop managers, and network abstraction layers interacting with arbitrary third-party `std::io::Write` implementations.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::io::{self, Write};

pub fn write_and_drain_hardened(
    io: &mut dyn Write,
    output: &mut Vec<u8>,
) -> io::Result<usize> {
    if output.is_empty() {
        return Ok(0);
    }
    let n = io.write(output)?;
    if n > output.len() {
        // Critical invariant violated: driver reported writing more bytes than were provided.
        // The transport state is corrupt. Drain entire buffer to avoid leaking sensitive plaintext/secrets.
        let available = output.len();
        output.clear();
        return Err(io::Error::other(format!(
            "illegal write() return value: reported {n} bytes written, but only {available} available"
        )));
    }
    output.drain(..n);
    Ok(n)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Naively trusting the return value of io.write()
pub fn write_and_drain_vulnerable(io: &mut dyn Write, output: &mut Vec<u8>) -> io::Result<usize> {
    let n = io.write(output)?; // Can return usize::MAX or any n > output.len() on bugged socket
    output.drain(..n); // PANIC: Range out of bounds! Crashes process or poisons thread lock.
    Ok(n)
}
```

**VERIFICATION METHOD**:
Unit testing with an adversarial `MockBrokenWriter` that intentionally returns $N = \text{len} + 1$:
```rust
struct BuggyWriter;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:42:35.225Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796978555225",
    "title": "Transport Write Return Value Invariant & Buffer Poisoning Defense",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustls-rustls-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6bb0caa32c6c673798f7c2a9b126a4c74d4cf2cc628cccc5227702f98c358de7"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:42:35.225Z"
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
  "auth_token": "56dfd50934e625a7059c463cac0bc7276e4d1c4ebe1083176431cc235fc3e4e0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
