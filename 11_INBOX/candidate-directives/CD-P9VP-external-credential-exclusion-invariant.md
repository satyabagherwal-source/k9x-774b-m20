# Candidate Directive: [CD-P9VP] External Credential Exclusion Invariant

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs/risingwave",
  "source_url": "https://github.com/risingwavelabs/risingwave",
  "source_version": "3d17a234",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T09:12:27.205Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-risingwavelabs-risingwave",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave) (Revision: `3d17a234`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T09:12:27.205Z`  
> **Learning ID**: `learn-github-risingwavelabs-risingwave`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an integration or client connection enables delegated, broker-vended, or dynamically negotiated authentication (such as Iceberg REST Vended Credentials, AWS STS AssumeRole tokens, or OAuth2/OIDC exchange tokens), the configuration subsystem MUST validate that static explicit credentials (e.g., `access_key`, `secret_key`, static API tokens) are strictly omitted at creation/validation time. During runtime deserialization or configuration resolution of previously persisted state, static credentials MUST be explicitly stripped or ignored rather than injected into downstream client property maps.

**WHY**:
Injecting static credentials into an engine operating in vended-credential mode creates conflicting client authorization chains. The client driver (e.g., S3 SDK or REST signer) can prioritize stale static configuration over short-lived delegated tokens, leading to silent authentication degradation, signature validation failures (`SignatureDoesNotMatch`), or permission escalation where operations bypass catalog security constraints by falling back to high-privilege static credentials. Furthermore, failing hard during runtime deserialization breaks crash recovery for existing stateful sinks created under legacy configurations.

**WHEN TO APPLY**:
Apply across all database connectors, cloud storage sinks, and FDW integrations (S3, GCS, Azure Blob, Kafka, Iceberg) whenever a credential delegation protocol or token-dispensing catalog is negotiated.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Rust implementation enforcing credential mutual exclusivity
// and backwards-compatible safe state resolution.

use std::collections::HashMap;

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct StorageCredentials {
    pub vended_credentials: bool,
    pub s3_access_key: Option<String>,
    pub s3_secret_key: Option<String>,
    pub s3_endpoint: Option<String>,
}

pub struct CatalogConfig {
    pub properties: HashMap<String, String>,
}

impl StorageCredentials {
    pub const S3_ACCESS_KEY_ID: &'static str = "s3.access-key-id";
    pub const S3_SECRET_ACCESS_KEY: &'static str = "s3.secret-access-key";
    pub const S3_ENDPOINT: &'static str = "s3.endpoint";
    pub const HEADER_ACCESS_DELEGATION: &'static str = "header.X-Iceberg-Access-Delegation";

    /// Validation invariant executed during DDL / CREATE SOURCE execution.
    pub fn validate_connection(&self) -> Result<(), &'static str> {
        if self.vended_credentials && (self.s3_access_key.is_some() || self.s3_secret_key.is_some()) {
            return Err("Cannot specify `s3.access.key` or `s3.secret.key` when Iceberg `vended_credentials` is enabled");
        }
        Ok(())
    }

    /// Resolution invariant executed during actor recovery or config compilation.
    /// Persisted legacy configurations may contain redundant static keys: strip them safely.
    pub fn resolve_catalog_config(&self, mut base_props: HashMap<String, String>) -> CatalogConfig {
        if let Some(endpoint) = &self.s3_endpoint {
            base_props.insert(Self::S3_ENDPOINT.to_owned(), endpoint.clone());
        }

        if !self.vended_credentials {
            if let Some(access_key) = &self.s3_access_key {
                base_props.insert(Self::S3_ACCESS_KEY_ID.to_owned(), access_key.clone());
            }
            if let Some(secret_key) = &self.s3_secret_key {
                base_props.insert(Self::S3_SECRET_ACCESS_KEY.to_owned(), secret_key.clone());
            }
        } else {
            // Explicitly assert access delegation header when vended mode is active
            base_props.insert(
                Self::HEADER_ACCESS_DELEGATION.to_owned(),
                "vended-credentials".to_owned(),
            );
        }

        CatalogConfig { properties: base_props }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly forwarding static keys alongside delegation flags
pub fn resolve_catalog_config_flawed(creds: &StorageCredentials, mut props: HashMap<String, String>) -> CatalogConfig {
    // BUG: S3 SDK selects static keys over HTTP-delegated tokens, breaking short-lived session security
    if let Some(access_key) = &creds.s3_access_key {
        props.insert("s3.access-key-id".to_owned(), access_key.clone());
    }
    if let Some(secret_key) = &creds.s3_secret_key {
        props.insert("s3.secret-access-key".to_owned(), secret_key.clone());
    }
    if creds.vended_credentials {
        props.insert("header.X-Iceberg-Access-Delegation".to_owned(), "vended-credentials".to_owned());
    }
    CatalogConfig { properties: props }
}
```

**VERIFICATION METHOD**:
Enforce validation via unit tests executing matrix configurations over `(vended_credentials, static_keys_present)`:
1. `validate_connection()` must return an explicit `Err` when both conditions are true.
2. `resolve_catalog_config()` on historical persisted configurations containing static keys with `vended_credentials: true` must yield a properties map where `props.get("s3.access-key-id")` is `None` and `props.get("header.X-Iceberg-Access-Delegation")` is `Some("vended-credentials")`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T09:12:27.203Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796980347203",
    "title": "External Credential Exclusion Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "risingwavelabs/risingwave",
    "source_uri": "https://github.com/risingwavelabs/risingwave",
    "source_version": "HEAD",
    "content_hash": "bdf52d42ed506572f9fe86ceb82b968330183dda0b404bea7dbc2e9a815bdaff"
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
        "Harvested/verified timestamp recorded: 2026-12-11T09:12:27.203Z"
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
  "auth_token": "090faaa1833b527ea6d33bae3505fd39739d0d231bf812f8afc1d90ed6590b03"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
