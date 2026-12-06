# Candidate Directive: [CD-7BTH] Dynamic Payload Key Discrimination Rule

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh-zeron-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T10:00:07.670Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zeronsh-zeron-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh-zeron-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T10:00:07.670Z`  
> **Learning ID**: `LEARN-EVO-zeronsh-zeron-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**: When protocol mutations support alternative endpoints (such as public APIs vs. custom enterprise base URLs), the serializer MUST dynamically mutate key discriminators rather than emitting null/empty dual fields, preventing downstream schema validation rejects or proxy credential leakage.

**WHY**: Downstream backend gateways reject payloads containing both `key` and `endpointKey` with schema violations, or worse, fallback to defaulting internal environment credentials. Emitting an explicit single discriminatory key ensures wire-level exclusivity.

**WHEN TO APPLY**: Any client-side API adaptation layer where an optional override (`baseUrl`) alters the trust boundary or authentication semantics of an upstream provider.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified from apps/zgx/src/agents.rs
let mut params = json!({
    "harness": id,
    "provider": provider,
    "name": name,
    "baseUrl": base_url,
});

// Mutually exclusive parameter key assignment
params[if base_url.is_some() { "endpointKey" } else { "key" }] = json!(key);

match engine.call("AddAgentApiKey", params).await {
    Ok(snapshot) => self.take_accounts(&snapshot),
    Err(err) => return Err(format!("Engine error: {err}")),
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Emitting both fields with Option::None / null values
let params = json!({
    "harness": id,
    "provider": provider,
    "key": if base_url.is_none() { Some(key.clone()) } else { None },
    "endpointKey": if base_url.is_some() { Some(key) } else { None },
    "baseUrl": base_url,
}); // Will serialize into {"key": null, "endpointKey": "..."} causing JSON schema rejections
```

**VERIFICATION METHOD**:
```rust
#[tokio::test]
async fn verify_exclusive_key_serialization() {
    let base_url = Some("https://proxy.internal".to_string());
    let mut params = json!({ "baseUrl": base_url });
    params[if base_url.is_some() { "endpointKey" } else { "key" }] = json!("sk-test");
    assert!(params.get("key").is_none());
    assert_eq!(params["endpointKey"], "sk-test");
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:00:07.825Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796551207825",
    "title": "Dynamic Payload Key Discrimination Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zeronsh-zeron-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7af91d1c5446cfd1a2c4968b553610d1da86a53f53fa12876c34509bc7580c94"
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:00:07.826Z"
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
  "auth_token": "70b953bbf983cbfd87864ed8bd5d52280d43db280765b5395b30040126e3b42c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
