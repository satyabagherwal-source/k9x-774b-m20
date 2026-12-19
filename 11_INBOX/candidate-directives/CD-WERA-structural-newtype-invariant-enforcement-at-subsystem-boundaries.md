# Candidate Directive: [CD-WERA] Structural Newtype Invariant Enforcement at Subsystem Boundaries

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io-rerun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:35:22.489Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rerun-io-rerun-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io-rerun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:35:22.489Z`  
> **Learning ID**: `LEARN-EVO-rerun-io-rerun-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:35:22.677Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797669322677",
    "title": "Structural Newtype Invariant Enforcement at Subsystem Boundaries",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rerun-io-rerun-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "43882ed250946ed75f587c7d14289c35d42cf55295af3f2d629224e3acc2d01c"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:35:22.677Z"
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
  "auth_token": "800814589805cbf35ce3c39b90a96882a5792e340d403f4e0759d31bd84bcbf6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
