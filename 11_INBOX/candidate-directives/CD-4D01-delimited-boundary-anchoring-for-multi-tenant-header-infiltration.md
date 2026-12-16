# Candidate Directive: [CD-4D01] Delimited Boundary Anchoring for Multi-Tenant Header Infiltration

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co-mirrord-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T11:38:30.332Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-metalbear-co-mirrord-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co-mirrord-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T11:38:30.332Z`  
> **Learning ID**: `LEARN-EVO-metalbear-co-mirrord-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T11:38:30.481Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797421110481",
    "title": "Delimited Boundary Anchoring for Multi-Tenant Header Infiltration",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "metalbear-co-mirrord-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a01e0234b7b190fe504921ee0ad679da494d3b0077324d20b60cf5600bbbe4a9"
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
        "Harvested/verified timestamp recorded: 2026-12-16T11:38:30.481Z"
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
  "auth_token": "cb5e1fa22c89563f6f75ce3078bd4f4fc3181f2aaea34cf0997d1851dd244a9a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
