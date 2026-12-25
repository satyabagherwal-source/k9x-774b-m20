# Candidate Directive: [CD-LQ3Z] Backward-Compatible Config Serialization for Multi-Host Migrations

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "139b2394",
  "license": "NOASSERTION",
  "timestamp": "2026-12-25T10:29:03.983Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `139b2394`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-25T10:29:03.983Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When expanding a configuration parameter from a single scalar value to an ordered collection, the serialized field MUST retain its original scalar wire/file representation (e.g., using a comma-delimited string rather than a native YAML/TOML/JSON sequence), unless an explicit dual-stage schema migration is implemented.

**WHY**:
In decentralized and hosted node infrastructure, older binary builds frequently read configuration files generated or modified by newer binaries (e.g., during rollbacks, blue/green deployments, or canary runs). Switching a field from `identity-handoff-source = "https://try.example.org"` to `identity-handoff-source = ["https://web.example.org", "https://try.example.org"]` causes `serde` deserialization in older nodes to fail with a fatal syntax/schema error (`invalid type: sequence, expected a string`), immediately terminating node boot.

**WHEN TO APPLY**:
- CLI and file configuration options in long-running services.
- Distributed nodes undergoing rolling version upgrades.
- Any persistent state accessed by multiple binary revisions.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/core/src/config.rs
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct WebsocketApiConfig {
    /// The origin whose stored access keys may be handed to
    /// `identity_handoff_origins`. `None` means handoff is off.
    /// Kept a comma-separated string rather than a list (Vec<String>) so that
    /// an older build can still read a config file this one wrote.
    #[serde(
        default,
        rename = "identity-handoff-source",
        skip_serializing_if = "Option::is_none"
    )]
    pub identity_handoff_source: Option<String>,
}

impl WebsocketApiConfig {
    /// Safely extracts normalized, deduplicated origins maintaining priority order
    pub fn parse_handoff_sources(&self) -> Vec<String> {
        self.identity_handoff_source
            .as_deref()
            .map(|s| {
                s.split(',')
                    .map(str::trim)
                    .filter(|entry| !entry.is_empty())
                    .map(ToOwned::to_owned)
                    .fold(Vec::new(), |mut acc, item| {
                        if !acc.contains(&item) {
                            acc.push(item);
                        }
                        acc
                    })
            })
            .unwrap_or_default()
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Breaks backward compatibility with older node builds
#[derive(Deserialize)]
pub struct WebsocketApiConfig {
    #[serde(rename = "identity-handoff-source")]
    // Older nodes will panic: "invalid type: sequence, expected a string"
    pub identity_handoff_source: Vec<String>, 
}
```

**VERIFICATION METHOD**:
Implement a round-trip backwards compatibility integration test:
```rust
#[test]
fn test_config_backwards_compatibility() {
    let old_format_toml = r#"
        identity-handoff-source = "https://web.example.org,https://try.example.org"
    "#;
    let cfg: WebsocketApiConfig = toml::from_str(old_format_toml).expect("Must parse comma string");
    assert_eq!(cfg.parse_handoff_sources().len(), 2);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:03.983Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194543983",
    "title": "Backward-Compatible Config Serialization for Multi-Host Migrations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "7b838c764b8f3498dac7a4ebb6af9525cde4eada2c958ed15773a4c511682b6f"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:03.983Z"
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
  "auth_token": "648544ca71d63a10476f9c96b3c789f3c9b4cea222242ebdb032c11de9912130"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
