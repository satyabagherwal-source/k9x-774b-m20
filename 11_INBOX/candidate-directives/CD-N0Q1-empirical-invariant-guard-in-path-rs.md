# Candidate Directive: [CD-N0Q1] Empirical Invariant Guard in path.rs

<!-- PROVENANCE_START
{
  "source_repository": "mtkennerly-ludusavi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T05:27:47.024Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mtkennerly-ludusavi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mtkennerly-ludusavi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T05:27:47.024Z`  
> **Learning ID**: `LEARN-EVO-mtkennerly-ludusavi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/path.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mtkennerly/ludusavi. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `87b01e7a`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/path.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        const RANDOM_NAME_LEN: usize = 6;
        #[cfg(windows)]
        let template = parent.join(Self::TEMP_FILE_PREFIX);
        #[cfg(windows)]
        let template = windows_staging_path(&template, RANDOM_NAME_LEN)?;
        #[cfg(windows)]
        let parent = template.parent().unwrap_or(parent);
            .rand_bytes(RANDOM_NAME_LEN)
            let (prefix, rest) = windows_verbatim_parts(&interpreted);
                .chain(rest.encode_utf16())
#[cfg(windows)]
fn windows_verbatim_parts(path: &str) -> (&'static str, &str) {
    use typed_path::Utf8WindowsPrefix::*;

    let (trim, prefix) = match typed_path::Utf8WindowsPath::new(path).components().prefix_kind() {
        Some(DeviceNS(_)) => (r"\\.\".len(), r"\\?\"),
        Some(UNC(_, _)) => (r"\\".len(), r"\\?\UNC\"),
        Some(Disk(_)) => (0, r"\\?\"),
        _ => (0, ""),
    };
    (prefix, &path[trim..])
}

#[cfg(windows)]
fn windows_staging_path(path: &std::path::Path, appended_len: usize) -> std::io::Result<Cow<'_, std::path::Path>> {
    // tempfile persists with Win32 calls that use the path as supplied. The
    // legacy limit of 260 UTF-16 code units includes the terminating NUL.
    use std::os::window
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            use typed_path::Utf8WindowsPrefix::*;
            let path_buf = typed_path::Utf8WindowsPath::new(&interpreted);
            let (trim, prefix) = match path_buf.components().prefix_kind() {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T05:27:47.300Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797744467300",
    "title": "Empirical Invariant Guard in path.rs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mtkennerly-ludusavi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "01e04908eee4c6ba0a4d0e9c41d7ff0b282b85ae655b765a8c9352dc64e6f194"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T05:27:47.301Z"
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
  "auth_token": "819b34ae51a6836370ddeb9d268a9faeb04bc9966e779d8cb6d0808e5197c5c9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
