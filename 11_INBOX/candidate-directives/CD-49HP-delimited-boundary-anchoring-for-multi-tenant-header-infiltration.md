# Candidate Directive: [CD-49HP] Delimited Boundary Anchoring for Multi-Tenant Header Infiltration

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co/mirrord",
  "source_url": "https://github.com/metalbear-co/mirrord",
  "source_version": "03e8ae34",
  "license": "MIT",
  "timestamp": "2026-12-16T11:38:25.933Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-metalbear-co-mirrord",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co/mirrord](https://github.com/metalbear-co/mirrord) (Revision: `03e8ae34`).  
> **License**: MIT | **Timestamp**: `2026-12-16T11:38:25.933Z`  
> **Learning ID**: `learn-github-metalbear-co-mirrord`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When splitting, routing, or stealing Layer 7 network traffic using session keys or tenant tokens embedded inside shared RFC-standard HTTP headers (e.g., W3C `baggage` or `cookie`), routing filters **MUST NOT** use naive substring or prefix matching. The filter regex **MUST** strictly require that the key-value pair is preceded by the start of the header string or a delimiter (comma/semicolon/space) AND followed immediately by a delimiter or the end of the string.

**WHY**:
In shared staging environments, multiple automated CI jobs, AI agents, or developers inject session headers into shared HTTP requests. If a header filter matches `baggage: mirrord-session={{ key }}`, a session key of `alice` will accidentally match `other-mirrord-session=alice` or match requests intended for `alice-e2e2` if `alice` is a prefix. Furthermore, allowing arbitrary regex metacharacters in keys allows session identifiers containing `+`, `.` or `*` to alter regex evaluation semantics, causing cross-tenant traffic leakage or ReDoS vulnerabilities in edge filter agents.

**WHEN TO APPLY**:
Apply to any HTTP reverse proxy, Kubernetes sidecar, Envoy filter, or traffic stealer extracting session tokens from compound headers (`Cookie`, `Baggage`, `Forwarded`).

**VERIFIED IMPLEMENTATION PATTERN**:
```yaml
# Strict delimited regex validation pattern
services:
  payment-service:
    target:
      path: deployment/payment
      namespace: staging
    http_filter:
      header_filter: '^baggage: (?:.*, *)?mirrord-session={{ key }}(?:[,; ]|$)'
```

```rust
pub fn validate_and_compile_filter(session_key: &str) -> Result<regex::Regex, &'static str> {
    // 1. Strict character whitelist to prevent regex injection
    let is_valid_char = |c: char| c.is_ascii_lowercase() || c.is_ascii_digit() || c == '-' || c == '_';
    if !session_key.chars().all(is_valid_char) || session_key.is_empty() {
        return Err("Invalid session key: must match [a-z0-9-_]+");
    }

    // 2. Exact boundary containment regex
    let pattern = format!(
        r"(?i)^baggage:\s*(?:.*,\s*)?mirrord-session={}(?:[,;\s]|$)",
        regex::escape(session_key)
    );
    
    regex::Regex::new(&pattern).map_err(|_| "Failed to compile regex")
}
```

**NEGATIVE CONSTRAINT**:
```yaml
# NEVER write loose header filters
http_filter:
  # SECURITY BUG: Matches 'x-mirrord-session=alice-dev', 'mirrord-session=alice-test',
  # and allows ReDoS if session key contains unescaped regex tokens
  header_filter: 'baggage: .*mirrord-session={{ key }}'
```

**VERIFICATION METHOD**:
Implement property tests verifying false-positive resistance:
```rust
#[test]
fn test_baggage_header_boundary_isolation() {
    let key = "alice-e2e";
    let regex = validate_and_compile_filter(key).unwrap();

    // Must match
    assert!(regex.is_match("baggage: mirrord-session=alice-e2e"));
    assert!(regex.is_match("baggage: vendor=test, mirrord-session=alice-e2e"));
    assert!(regex.is_match("baggage: mirrord-session=alice-e2e;state=active"));
    assert!(regex.is_match("baggage: other=val,mirrord-session=alice-e2e,next=val"));

    // MUST NOT match (collisions and prefixes)
    assert!(!regex.is_match("baggage: other-mirrord-session=alice-e2e"));
    assert!(!regex.is_match("baggage: mirrord-session=alice-e2e-extended"));
    assert!(!regex.is_match("baggage: mirrord-session=alice-e2e2"));
    assert!(!regex.is_match("baggage: prefix-mirrord-session=alice-e2e"));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T11:38:25.933Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797421105933",
    "title": "Delimited Boundary Anchoring for Multi-Tenant Header Infiltration",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "metalbear-co/mirrord",
    "source_uri": "https://github.com/metalbear-co/mirrord",
    "source_version": "HEAD",
    "content_hash": "b3d95f8a6d27101a3280863491a712caec565a1d16c2f3db5566b3ab4582da3f"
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
        "Harvested/verified timestamp recorded: 2026-12-16T11:38:25.933Z"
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
  "auth_token": "97e1ae5f97958255da9882b29e2151e0e01492ef5dc331ae00d39e78cdeb1322"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
