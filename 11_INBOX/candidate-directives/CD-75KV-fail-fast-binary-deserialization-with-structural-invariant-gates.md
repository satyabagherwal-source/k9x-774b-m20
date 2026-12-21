# Candidate Directive: [CD-75KV] Fail-Fast Binary Deserialization with Structural Invariant Gates

<!-- PROVENANCE_START
{
  "source_repository": "FalkorDB/FalkorDB",
  "source_url": "https://github.com/FalkorDB/FalkorDB",
  "source_version": "83b23318",
  "license": "NOASSERTION",
  "timestamp": "2026-12-21T12:31:01.375Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-falkordb-falkordb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB) (Revision: `83b23318`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-21T12:31:01.375Z`  
> **Learning ID**: `learn-github-falkordb-falkordb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Binary deserialization routines parsing serialized database states, replication streams, or network buffers MUST NOT rely on implicit length termination or unvalidated element counts. Every deserialized string MUST enforce exact termination invariants (e.g., mandatory NUL delimiter), sequence indices MUST validate strict monotonic ordering against current buffer capacity, and unrecoverable I/O errors MUST signal failure to the host framework (`REDISMODULE_OPTIONS_HANDLE_IO_ERRORS`) rather than unwinding via `panic!`.

**WHY**:
When reading truncated snapshots (e.g., broken network pipe during Redis replica sync or cut-off `RESTORE` payload), naïve deserializers panic on unexpected EOF or read garbage bytes into the heap. Furthermore, if the parser accepts non-terminated strings or unordered matrix IDs, silent memory corruption or graph state desynchronization occurs between replicas, leading to divergent query answers and silent index corruption.

**WHEN TO APPLY**:
- Network protocol decoders, disk-based state restorers, database storage engines.
- FFI boundaries processing raw byte buffers from external host runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub trait Reader {
    fn read_buffer(&mut self) -> Result<Vec<u8>, String>;
    fn read_unsigned(&mut self) -> Result<u64, String>;
}

/// Reads a strict C-style NUL-terminated byte buffer
pub fn read_cstring_bytes(r: &mut dyn Reader) -> Result<Vec<u8>, String> {
    let mut buf = r.read_buffer()?;
    // Reject empty buffer or missing NUL terminator
    if buf.last() != Some(&0) {
        return Err(format!(
            "string of {} bytes is not NUL-terminated (corrupted payload)",
            buf.len()
        ));
    }
    buf.pop(); // Remove trailing NUL
    Ok(buf)
}

/// Decodes an indexed array of matrices enforcing monotonic positional order
pub fn decode_label_matrices<T, D>(
    r: &mut dyn Reader,
    count: usize,
    decode_item: D,
) -> Result<Vec<T>, String> 
where 
    D: Fn(&mut dyn Reader) -> Result<T, String>,
{
    let mut out = Vec::with_capacity(count);
    for _ in 0..count {
        let id = r.read_unsigned()? as usize;
        // Invariant: Matrix ID must strictly match its positional index in the array
        if id != out.len() {
            return Err(format!(
                "Corrupted payload: label matrix id {id} out of order, expected {}",
                out.len()
            ));
        }
        out.push(decode_item(r)?);
    }
    Ok(out)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Forgiving decoder that accepts unterminated or truncated strings
pub fn decode_string_sloppy(r: &mut dyn Reader) -> Result<String, String> {
    let buf = r.read_buffer()?;
    // BUG: Silently accepts unterminated buffer, causing divergence between engines
    let s = if buf.last() == Some(&0) {
        String::from_utf8_lossy(&buf[..buf.len() - 1]).to_string()
    } else {
        String::from_utf8_lossy(&buf).to_string() // Swallows corruption!
    };
    Ok(s)
}
```

**VERIFICATION METHOD**:
Property-based / fuzz test validating that truncated and non-NUL byte sequences return `Err` without panicking:
```rust
#[test]
fn test_deserializer_rejects_corrupted_payloads() {
    let test_cases: &[(&[u8], &str)] = &[
        (b"unterminated", "not NUL-terminated"),
        (b"", "not NUL-terminated"),
    ];
    for (bytes, expected_err) in test_cases {
        let mut tape = Tape::from_slice(bytes);
        let result = read_cstring_bytes(&mut tape);
        assert!(result.is_err());
        assert!(result.unwrap_err().contains(expected_err));
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T12:31:01.374Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797856261374",
    "title": "Fail-Fast Binary Deserialization with Structural Invariant Gates",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "FalkorDB/FalkorDB",
    "source_uri": "https://github.com/FalkorDB/FalkorDB",
    "source_version": "HEAD",
    "content_hash": "5689f40db4e22e1a43380219736c062bb7e2a1e356c07eb4732efc5f5985b69c"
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
        "Harvested/verified timestamp recorded: 2026-12-21T12:31:01.374Z"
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
  "auth_token": "f7dfc9d93301d22893407fddc0bcdb0f325eac1db5ff1506094f9c9680a22ab0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
