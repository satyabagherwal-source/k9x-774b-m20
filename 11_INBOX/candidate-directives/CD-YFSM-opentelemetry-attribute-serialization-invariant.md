# Candidate Directive: [CD-YFSM] OpenTelemetry Attribute Serialization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "linkerd/linkerd2",
  "source_url": "https://github.com/linkerd/linkerd2",
  "source_version": "c29a954c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T11:59:35.542Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-linkerd-linkerd2",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkerd/linkerd2](https://github.com/linkerd/linkerd2) (Revision: `c29a954c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T11:59:35.542Z`  
> **Learning ID**: `learn-github-linkerd-linkerd2`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Parsers consuming OpenTelemetry specification environment variables (specifically `OTEL_RESOURCE_ATTRIBUTES`) MUST parse key-value pairs strictly separated by commas (`,`) and decode URL-encoded values per the OpenTelemetry Resource specification. Parsers MUST NOT treat `OTEL_RESOURCE_ATTRIBUTES` as newline-delimited (`\n`) or space-delimited text without a delimiter-detection fallback.

**WHY**:
Treating comma-delimited pairs as newline-delimited causes the entire configuration string after the first equal sign (including subsequent commas and keys) to be consumed as the value of the first key. Subsequent configuration attributes are dropped without errors, breaking distributed tracing correlation, multi-tenant isolation, and cluster topology metrics silently.

**WHEN TO APPLY**:
Any proxy, agent, CLI, or observability forwarder that reads OpenTelemetry configuration specifications from environment variables.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::collections::HashMap;

/// Parses OTEL_RESOURCE_ATTRIBUTES per OpenTelemetry specification:
/// key1=val1,key2=val2
pub fn parse_otel_resource_attributes(raw: &str) -> HashMap<String, String> {
    let mut attributes = HashMap::new();
    if raw.trim().is_empty() {
        return attributes;
    }

    // Spec defines delimiter as comma
    for pair in raw.split(',') {
        let pair = pair.trim();
        if pair.is_empty() {
            continue;
        }

        if let Some((k, v)) = pair.split_once('=') {
            let key = k.trim();
            let value = v.trim();
            if !key.is_empty() {
                // OpenTelemetry values may be percent-encoded
                let decoded_val = percent_encoding::percent_decode_str(value)
                    .decode_utf8_lossy()
                    .into_owned();
                attributes.insert(key.to_string(), decoded_val);
            }
        }
    }
    attributes
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Reusing a line-based configuration reader for comma-separated specs
pub fn parse_attributes_broken(raw: &str) -> HashMap<String, String> {
    let mut map = HashMap::new();
    // FAILS: lines() will see "k1=v1,k2=v2" as a single entry!
    for line in raw.lines() {
        if let Some((k, v)) = line.split_once('=') {
            map.insert(k.to_string(), v.to_string());
        }
    }
    map
}
```

**VERIFICATION METHOD**:
Assert multiple comma-separated entries are accurately extracted into distinct keys:
```rust
#[test]
fn test_parse_otel_resource_attributes() {
    let input = "service.namespace=shop,deployment.environment=prod,region=us-east-1";
    let attrs = parse_otel_resource_attributes(input);
    assert_eq!(attrs.len(), 3);
    assert_eq!(attrs.get("service.namespace").unwrap(), "shop");
    assert_eq!(attrs.get("deployment.environment").unwrap(), "prod");
    assert_eq!(attrs.get("region").unwrap(), "us-east-1");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T11:59:35.541Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0.51,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 51%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=FAIL.",
  "item": {
    "id": "cand-1798027175541",
    "title": "OpenTelemetry Attribute Serialization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkerd/linkerd2",
    "source_uri": "https://github.com/linkerd/linkerd2",
    "source_version": "HEAD",
    "content_hash": "fa38bcc629f95fdf29c6bfa9f50770f7910834f74d3478bd07b53f177791b361"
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
      "status": "FAIL",
      "score": 0.4,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": true,
      "opposing_rule": "RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
      "unsupported_assumptions": [],
      "findings": [
        "DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse')"
      ],
      "details": [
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
        "Harvested/verified timestamp recorded: 2026-12-23T11:59:35.541Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "FAIL",
      "score": 0.4,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": true,
      "conflicting_rule": "RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
      "findings": [
        "CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)"
      ],
      "details": []
    }
  },
  "detected_contradictions": [
    "Canonical opposition: Clashes with RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
    "Conflict with RULE-CANON-001 (Untrusted External Input Boundary Invariant)"
  ],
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
  "auth_token": "5a7485969a138dfb22236d912b17f7d12fb90dd3ff2dc5106fa8e076dbde5723"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
