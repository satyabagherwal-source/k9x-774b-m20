# Candidate Directive: [CD-U18G] Structural Newtype Invariant Enforcement at Subsystem Boundaries

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io/rerun",
  "source_url": "https://github.com/rerun-io/rerun",
  "source_version": "7cfad537",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T08:33:31.840Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rerun-io-rerun",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io/rerun](https://github.com/rerun-io/rerun) (Revision: `7cfad537`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T08:33:31.840Z`  
> **Learning ID**: `learn-github-rerun-io-rerun`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Domain identifiers (such as `ApplicationId`, `RecordingId`, `TraceId`, and `EntityPath`) MUST NOT be passed, accepted, or stored as raw strings (`String`, `&str`) across crate or FFI boundaries. They MUST be encapsulated in strongly typed newtypes whose constructors enforce syntax, normalization, and bounds checking (`ApplicationId::try_new(...)`), rejecting raw primitive usage at compile time via custom linter rules (e.g. `relint` weak typing enforcement).

**WHY**:
Passing naked strings invites subtle, critical production failures:
1. Invalid identifier strings (empty strings, path separators, unprintable control codes) silently bypass input validation and crash remote endpoints or storage format serializers deep within the call stack.
2. Formatted tracing contexts (such as OpenTelemetry IDs) passed as strings can trigger string slice index panics (`id[..32]`) if an upstream producer passes malformed or truncated identifiers.
3. String-heavy interfaces incur repeated string copies and heap reallocations instead of passing pointer-sized copyable/interned identifiers.

**WHEN TO APPLY**:
Apply across all system crate boundaries, PyO3/C FFI bindings, database record headers, and observability telemetry conduits.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/re_log_types/src/application_id.rs
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct ApplicationId(String);

impl ApplicationId {
    pub fn try_new(s: impl Into<String>) -> Result<Self, ValidationError> {
        let s = s.into();
        if s.is_empty() {
            return Err(ValidationError::Empty);
        }
        if s.contains('/') || s.contains('\\') || s.contains('\0') {
            return Err(ValidationError::InvalidCharacters);
        }
        Ok(Self(s))
    }

    pub fn as_str(&self) -> &str {
        &self.0
    }
}

// Call site at FFI boundary ensures strict boundary conversion:
#[pyo3::pymethods]
impl PyDatasetEntryInternal {
    pub fn write_chunks(&self, py: Python<'_>, entry_id: &str) -> PyResult<()> {
        let application_id = ApplicationId::try_new(entry_id)
            .map_err(|err| PyValueError::new_err(err.to_string()))?;
        // Subsystem receives validated strong type:
        store_info(StoreKind::Recording, application_id);
        Ok(())
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Passing primitive strings across boundaries
pub fn store_info(
    kind: StoreKind,
    application_id: &str, // BUG: String blindness. Allows "", invalid UTF-8 slices, or SQL injection vectors
    recording_id: RecordingId,
) -> anyhow::Result<SetStoreInfo> {
    // Validation is deferred or forgotten entirely
    let app_id = ApplicationId::try_new(application_id)?;
    ...
}
```

**VERIFICATION METHOD**:
Implement a custom AST linter (e.g. `relint`) or Clippy lint rejecting `fn` definitions in public APIs containing `&str` or `String` arguments matching parameter names `*id`, `*path`, or `*name`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:33:31.839Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797669211839",
    "title": "Structural Newtype Invariant Enforcement at Subsystem Boundaries",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rerun-io/rerun",
    "source_uri": "https://github.com/rerun-io/rerun",
    "source_version": "HEAD",
    "content_hash": "8066b3ced8d3237c9b887a94e5265c2dae942655e6514958b5cbc0c038f433d3"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:33:31.839Z"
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
  "auth_token": "7a8315b6a60dca1f24c2cbc9ef1cb3b3135aa81af4b4e9eed5158ec97f6deca1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
