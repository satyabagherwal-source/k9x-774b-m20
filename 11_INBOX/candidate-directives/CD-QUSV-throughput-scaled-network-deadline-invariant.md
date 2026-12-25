# Candidate Directive: [CD-QUSV] Throughput-Scaled Network Deadline Invariant

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T23:36:52.406Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T23:36:52.406Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T23:36:52.587Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798241812586",
    "title": "Throughput-Scaled Network Deadline Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang-jcode-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "89a596881a9e83545b471cee429301addb73fc79905be9341549d6922fa30b4c"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-25T23:36:52.587Z"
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
  "auth_token": "27a3173f04ac5455d5934da75352326ca1041e170977dded5c77c5317ab98c22"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
