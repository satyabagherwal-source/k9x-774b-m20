# Candidate Directive: [CD-XLDA] Parity Invariant for Destructive State Engines

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty-worktrunk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:26:16.395Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-max-sixty-worktrunk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty-worktrunk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:26:16.395Z`  
> **Learning ID**: `LEARN-EVO-max-sixty-worktrunk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In any state-management engine offering both an aggregate inspection operation (`state get`) and an aggregate destruction operation (`state clear`), the inspection projection MUST be an exact superset of the mutation target space. An engineering subsystem MUST NOT delete, flush, un-track, or purge any state category during `clear` that is not visible and accounted for during `get`.

**WHY**:
Violating the `get` $\leftrightarrow$ `clear` symmetry breaks the observability contract. If an agent or human runs `state get`, concludes that no critical state exists, and executes `state clear`, silently wiped hidden state (such as detached audit logs, CI width ratchets, or unlisted workspace hints) is lost without recourse. Conversely, debugging phantom mutations becomes impossible if items cleared cannot be introspected.

**WHEN TO APPLY**:
State-store abstractions, database migrations, disk-based cache cleanups, CLI configurations, and memory cache managers where cleanup routines purge multiple distinct subsystems.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};

pub struct StateCategory {
    pub name: &'static str,
    pub is_authoritative: bool, // True = requires user prompt before clearing
    pub inspect: fn(root: &Path) -> Result<CategoryReport, std::io::Error>,
    pub purge: fn(root: &Path) -> Result<ClearReport, std::io::Error>,
}

pub struct CategoryReport {
    pub entry_count: usize,
    pub bytes: u64,
}

pub struct ClearReport {
    pub cleared_count: usize,
}

/// CANONICAL REGISTRY: Both 'get' and 'clear' traverse the EXACT SAME table.
/// No category may be added to 'clear' without living in this slice.
pub const STATE_CATEGORIES: &[StateCategory] = &[
    StateCategory {
        name: "ci-status",
        is_authoritative: false,
        inspect: |p| inspect_dir(&p.join(".cache/ci")),
        purge: |p| remove_dir_entries(&p.join(".cache/ci")),
    },
    StateCategory {
        name: "switch-history",
        is_authoritative: false,
        inspect: |p| inspect_file(&p.join("history.json")),
        purge: |p| remove_file_path(&p.join("history.json")),
    },
    StateCategory {
        name: "branch-markers",
        is_authoritative: true,
        inspect: |p| inspect_markers(p),
        purge: |p| clear_markers(p),

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:26:16.558Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150376558",
    "title": "Parity Invariant for Destructive State Engines",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty-worktrunk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "324f64e50540736496be9450501d33898da79aae9c2ffec7960f996ec5302b96"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-13T08:26:16.558Z"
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
  "auth_token": "8c4485664a540908d457768e21556b0ab9c41951bc0b07d6dc3626d98c5d1df9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
