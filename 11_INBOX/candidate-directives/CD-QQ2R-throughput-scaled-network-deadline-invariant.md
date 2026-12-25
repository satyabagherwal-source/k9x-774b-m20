# Candidate Directive: [CD-QQ2R] Throughput-Scaled Network Deadline Invariant

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang/jcode",
  "source_url": "https://github.com/1jehuang/jcode",
  "source_version": "4d44b6df",
  "license": "MIT",
  "timestamp": "2026-12-25T23:36:46.467Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-1jehuang-jcode",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang/jcode](https://github.com/1jehuang/jcode) (Revision: `4d44b6df`).  
> **License**: MIT | **Timestamp**: `2026-12-25T23:36:46.467Z`  
> **Learning ID**: `learn-github-1jehuang-jcode`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Network I/O read/write deadlines on variable-length payloads MUST NOT be bounded by a single fixed static timeout. Systems processing variable bodies MUST scale deadlines as a function of the declared `Content-Length`, bounded by:
$$\text{Timeout} = T_{\text{base}} + \left\lfloor\frac{\text{Bytes}}{\text{MinSustainedRate}}\right\rfloor$$
where $T_{\text{base}}$ accounts for network round-trip handshake time, and $\text{MinSustainedRate}$ guarantees immunity against slowloris starvation while preventing drops on high-latency mobile or congested links.

**WHY**:
Applying a static deadline (e.g., 15 seconds) across arbitrary body sizes causes catastrophic teardown of valid sessions when multi-megabyte payloads (such as LLM conversation histories with embedded images or rich diffs) are uploaded over slow mobile cellular networks. Conversely, setting an unbounded or excessively large static timeout exposes the gateway connection pool to slowloris denial-of-service exhaustion.

**WHEN TO APPLY**:
Every HTTP/TCP reverse proxy, gateway listener, agent IPC socket, or streaming endpoint that reads structured payloads whose size varies dynamically up to a maximum allocation boundary.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::time::Duration;

pub const MAX_BODY_BYTES: usize = 32 * 1024 * 1024; // 32 MiB
const REQUEST_BASE_TIMEOUT: Duration = Duration::from_secs(15);
const MIN_BODY_BYTES_PER_SEC: u64 = 64 * 1024; // 64 KiB/s sustained floor

/// Computes an adaptive read deadline strictly proportional to payload size.
#[inline]
pub fn calculate_body_read_timeout(content_length: usize) -> Duration {
    REQUEST_BASE_TIMEOUT + Duration::from_secs(content_length as u64 / MIN_BODY_BYTES_PER_SEC)
}

pub async fn read_bounded_body<R>(
    reader: &mut R,
    content_length: usize,
) -> Result<Vec<u8>, std::io::Error>
where
    R: tokio::io::AsyncReadExt + Unpin,
{
    if content_length > MAX_BODY_BYTES {
        return Err(std::io::Error::new(
            std::io::ErrorKind::InvalidData,
            "Declared Content-Length exceeds security envelope limit",
        ));
    }
    let mut buffer = vec![0u8; content_length];
    if content_length > 0 {
        let deadline = calculate_body_read_timeout(content_length);
        tokio::time::timeout(deadline, reader.read_exact(&mut buffer))
            .await
            .map_err(|_| std::io::Error::new(
                std::io::ErrorKind::TimedOut,
                format!("Body read breached scaled rate limit of {MIN_BODY_BYTES_PER_SEC} B/s"),
            ))??;
    }
    Ok(buffer)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Fixed deadline regardless of body size.
// Multi-megabyte transcripts on mobile drops with ETIMEDOUT; small bodies hold slots for 60s.
const STATIC_TIMEOUT: Duration = Duration::from_secs(15);

let mut body = vec![0u8; content_length];
tokio::time::timeout(STATIC_TIMEOUT, reader.read_exact(&mut body)).await??;
```

**VERIFICATION METHOD**:
Enforce via unit tests validating edge cases ($0$ bytes, $4\text{ MiB}$, and $\text{MAX\_BODY\_BYTES}$) and property-based boundary testing:
```rust
#[test]
fn verify_body_read_timeout_invariants() {
    assert_eq!(calculate_body_read_timeout(0), Duration::from_secs(15));
    assert!(calculate_body_read_timeout(4 * 1024 * 1024) >= Duration::from_secs(75));
    assert!(calculate_body_read_timeout(MAX_BODY_BYTES) <= Duration::from_secs(600));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T23:36:46.465Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798241806465",
    "title": "Throughput-Scaled Network Deadline Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang/jcode",
    "source_uri": "https://github.com/1jehuang/jcode",
    "source_version": "HEAD",
    "content_hash": "ed0febe6340356d191c804bc7370bb73a07490c82e73c6928053ecc09fa182b6"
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
        "Harvested/verified timestamp recorded: 2026-12-25T23:36:46.465Z"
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
  "auth_token": "b633abcb90186f4eb6308db3e8af81789660836c030b5c732e06ed49d827fc55"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
