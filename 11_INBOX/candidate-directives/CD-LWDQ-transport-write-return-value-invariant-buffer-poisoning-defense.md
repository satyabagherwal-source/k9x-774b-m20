# Candidate Directive: [CD-LWDQ] Transport Write Return Value Invariant & Buffer Poisoning Defense

<!-- PROVENANCE_START
{
  "source_repository": "rustls/rustls",
  "source_url": "https://github.com/rustls/rustls",
  "source_version": "2b48cc06",
  "license": "NOASSERTION",
  "timestamp": "2026-12-11T08:41:50.126Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rustls-rustls",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustls/rustls](https://github.com/rustls/rustls) (Revision: `2b48cc06`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-11T08:41:50.126Z`  
> **Learning ID**: `learn-github-rustls-rustls`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
impl Write for BuggyWriter {
    fn write(&mut self, buf: &[u8]) -> io::Result<usize> {
        Ok(buf.len() + 10)
    }
    fn flush(&mut self) -> io::Result<()> { Ok(()) }
}

#[test]
fn test_write_return_boundary_trap() {
    let mut writer = BuggyWriter;
    let mut buf = vec![1, 2, 3, 4];
    let res = write_and_drain_hardened(&mut writer, &mut buf);
    assert!(res.is_err());
    assert!(buf.is_empty(), "Buffer must be purged on boundary corruption");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:41:50.125Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796978510125",
    "title": "Transport Write Return Value Invariant & Buffer Poisoning Defense",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustls/rustls",
    "source_uri": "https://github.com/rustls/rustls",
    "source_version": "HEAD",
    "content_hash": "0fd60c5930387ac2fbec8c065166134c25997f57d23fae1c7cf02c768f640755"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:41:50.125Z"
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
  "auth_token": "1e10fec57f595ad050b066a0e930f62809c5053f104f6281ef54616ec003d6a6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
