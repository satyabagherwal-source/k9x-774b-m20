# Candidate Directive: [CD-5TOU] Dynamic Payload Key Discrimination Rule

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh/zeron",
  "source_url": "https://github.com/zeronsh/zeron",
  "source_version": "7447166b",
  "license": "MIT",
  "timestamp": "2026-12-06T09:58:57.678Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zeronsh-zeron",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh/zeron](https://github.com/zeronsh/zeron) (Revision: `7447166b`).  
> **License**: MIT | **Timestamp**: `2026-12-06T09:58:57.678Z`  
> **Learning ID**: `learn-github-zeronsh-zeron`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:58:57.676Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796551137676",
    "title": "Dynamic Payload Key Discrimination Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zeronsh/zeron",
    "source_uri": "https://github.com/zeronsh/zeron",
    "source_version": "HEAD",
    "content_hash": "3472fab6c4de5dbdb6fd6784226a64f9f16b6ee04098ce1f4598cb53bafd41bc"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:58:57.676Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c22caa60c3d36727c08f03bca5a04c2b23c8f078081981f261557e749b6f2c4d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
